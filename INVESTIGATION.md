# edit zero-size terminal crash — investigation notes

## Problem
Running `target/release/edit Cargo.toml` via SSH from stable Windows Terminal causes:
- SIGILL / "Illegal instruction (core dumped)" — a `ud2` instruction placed by Rust for `panic = "abort"`
- Actual panic: `chunk size must be non-zero` at `crates/edit/src/framebuffer.rs:841`
- Related GitHub issue: microsoft/edit#109, comment thread at issuecomment-4182928187
- WT Preview fixes this on the terminal side, but edit should be robust

## Root cause analysis

1. `Tui::new()` initializes `size: Size { width: 0, height: 0 }` — see `crates/edit/src/tui.rs:401`
2. `inject_window_size_into_stdin()` sets a flag to inject a resize event on the next `read_stdin`
3. `get_window_size()` at `crates/edit/src/sys/unix.rs:146` calls `ioctl(TIOCGWINSZ)`. If ioctl returns `-1` (stdout not a real TTY — common with SSH/ConPTY), it returns `(0, 0)`
4. The guard at `sys/unix.rs:282` (`if w > 0 && h > 0`) skips injecting the resize sequence
5. Main loop calls `tui.render()` with `self.size` still `{0, 0}`
6. `flip(size)` creates a `Bitmap` with `width: 0`, then `render()` → `iter()` → `chunks_exact(0)` → **panic**

## Call chain
```
main.rs:179  tui.render(&scratch)
  → tui.rs:853  self.framebuffer.flip(self.size)    // size is {0,0}
  → tui.rs:858  self.framebuffer.render(arena)
    → framebuffer.rs:440  front.bg_bitmap.iter()
      → framebuffer.rs:841  self.data.chunks_exact(self.size.width as usize)  // width=0 → PANIC
```

## Key files
- `crates/edit/src/tui.rs` — Tui struct, render(), flip() call, size initialization at line 401
- `crates/edit/src/framebuffer.rs` — Bitmap::iter() at line 841, AttributeBuffer::iter() at line 927
- `crates/edit/src/sys/unix.rs` — get_window_size() at line 146, inject logic at line 279
- `crates/edit/src/sys/windows.rs` — Windows equivalent, get_console_size() at line 230
- `crates/edit/src/bin/edit/main.rs` — main loop, render call at line 179
- `crates/edit/src/input.rs` — Input::Resize parsing at line 477

## Fixes applied so far (local, uncommitted)

### Fix 1: `crates/edit/src/sys/unix.rs` — get_window_size() robustness
- Try ioctl on BOTH stdout AND stdin (stdin may be reopened from /dev/tty and succeed when stdout fails)
- Fall back to 80x24 only if both fds fail

### Fix 2: `crates/edit/src/tui.rs` — render() guard
Added early return when size is zero (defense in depth):
```rust
// BEFORE (line 852):
    pub fn render<'a>(&mut self, arena: &'a Arena) -> BString<'a> {
        self.framebuffer.flip(self.size);

// AFTER:
    pub fn render<'a>(&mut self, arena: &'a Arena) -> BString<'a> {
        if self.size.width == 0 || self.size.height == 0 {
            return BString::empty();
        }
        self.framebuffer.flip(self.size);
```

## Deeper issue: setup_terminal() never receives terminal responses

After fixing the panic, the editor still renders broken ("just a few dots").

### The startup query flow (main.rs:561-679)

`setup_terminal()` sends a big batch of queries to the terminal:
- OSC 4 (indexed colors 0-15) — lines 572-573
- OSC 10/11 (foreground/background colors) — line 575
- CPR via `\r…\x1b[6n` (ambiguous width detection) — line 581
- DA1 via `\x1b[c` (terminal capabilities — used as "end of responses" sentinel) — line 585

It then reads responses in a loop (line 594-666) with a 3-second timeout, waiting for DA1 (`c` final byte at line 608) to signal "done".

### What goes wrong through SSH + stable ConPTY

The garbled terminal dump after exit proves that ALL responses arrive AFTER edit exits:
```
4;1;rgb:c5c5/0f0f/1f1f    ← OSC 4 color 1 response
4;2;rgb:1313/a1a1/0e0e    ← OSC 4 color 2 response
...
10;rgb:cccc/cccc/cccc      ← OSC 10 foreground color
11;rgb:0c0c/0c0c/0c0c      ← OSC 11 background color
;2R                         ← CPR (cursor at col 2 → "…" is 1 col wide)
61;4;6;7;14;21;22;23;24;28;32;42;52c  ← DA1 capabilities
```

Stable ConPTY through SSH is so slow at relaying these responses that:
1. The setup loop times out (3 sec) or the editor crashes before any response arrives
2. Without DA1, setup exits with no colors, no capability info, wrong defaults
3. The responses pile up in the stdin buffer and get dumped to the shell on exit

The WT Preview apparently fixes this ConPTY latency on the terminal side.

### Additional problem with inject_resize after the fix

The `get_window_size()` fix (fallback to 80x24) makes `inject_resize` inject a resize sequence into stdin. But `read_stdin` is called by the `setup_terminal()` loop (line 600) BEFORE the main loop. So the resize gets consumed during setup and silently ignored (doesn't match any expected CSI/OSC token). The main loop then never sees a resize event.

## Committed fix — commit d001a6c (2026-04-03)

Three fixes landed in branch `fix/ssh-conpty-terminal-queries`:

1. **Panic** (`render()` zero-size guard) — `tui.rs:853`
2. **Window size detection** — tries ioctl on both stdout AND stdin, falls back to 80×24
3. **Hang / garbage on exit** — skip ALL terminal queries (`setup_terminal`) when `SSH_CONNECTION` or `SSH_TTY` is set; fall back to `DEFAULT_THEME` colors and `ambiguous_width=1`

### Root cause clarification (from upstream comments, Apr 3 2026)
- **j4james** identified the SSH-specific root cause as a win32-openssh bug: PowerShell/Win32-OpenSSH#2275 — fix exists but not yet released
- **lhecker** confirmed it is a combo of: WT bug (fix shipped in WT Preview) + win32-openssh bug (fix pending)
- **DHowett** clarified: SSH allocates a proper PTY via sshd on the Linux side, so `ioctl(TIOCGWINSZ)` on stdout DOES work — the 80×24 fallback is still useful as defense-in-depth, but "stdout not a TTY" was a slight misdiagnosis
- **lhecker** is hesitant to merge the edit-side workaround; prefers pushing OpenSSH to ship their fix

## E2E test results (2026-04-04, ssh -tt giulio@192.168.1.202)

Tested via: `ssh -i ~/.ssh/id_ed25519_ai -tt giulio@192.168.1.202` (self-SSH, so `SSH_CONNECTION` and `SSH_TTY` are set for real).

### Confirmed working
- No SIGILL/panic on startup
- No `…` blocking the screen — queries skipped immediately
- Full TUI renders correctly: menu bar, line numbers, file content, status bar, scrollbar
- Zero OSC garbage in the session output
- `DEFAULT_THEME` colors usable (dark blue header `#0c2462`, dark bg `#000000`)
- Editor waited for input indefinitely → killed by timeout (exit 124/143), never crashed

### Remaining concern: SIGTERM doesn't clean up terminal
On `kill -TERM`, `stty` shows `-icanon -echo rows 0; cols 0` after the editor exits.
Rust with `panic = "abort"` does NOT run Drop destructors on SIGTERM — so `RestoreModes` never fires.
This is **pre-existing behavior** (not introduced by the SSH fix), but means abrupt kills leave the terminal in raw mode.
In normal usage (Ctrl+Q), Drop runs fine. In real SSH sessions kill via signal is rare.

### What's NOT needed anymore
- Flushing/draining stdin before exit (queries are never sent when SSH env vars are set)
- Any further edit-side workaround — the fix is complete for the edit side

## Build & test
```bash
cargo build --release -p edit
# Local test (simulates SSH via self-SSH):
ssh -i ~/.ssh/id_ed25519_ai -tt giulio@192.168.1.202 'cd ~/rust/edit && TERM=xterm-256color timeout 10 ./target/release/edit /tmp/test.txt; echo "Exit: $?"'
```
