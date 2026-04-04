# Randomly added / inserted numbers on startup — Issue #109 · microsoft/edit

**URL:** https://github.com/microsoft/edit/issues/109
**Status:** Open
**Labels:** `I-bug` (It shouldn't be doing this.), `P-medium` (Important issues, but not urgent.)

---

## Description

**Opened by:** Bios-Marcel — May 20, 2025

> Version: 1.0.0
> Terminal: Wezterm
>
> This does seem to be somehow related to usage within Wezterm, but I don't know where the issue lies. I do not have such behaviour in other shell applications.
> I recorded a video of it. It only happens after opening it twice it seems.

---

## Activity / Comments

---

### lhecker (Member) — May 21, 2025

This is most likely a leftover of the VT responses from WezTerm. The best way to investigate may be to modify this spot to log the received text into a file on disk:

`edit/src/sys/windows.rs` Lines 361–362:
```
text.shrink_to_fit();
Some(text)
```

I suspect that this may be a race condition of some sort (not inside edit, but between edit and the terminal).

> *lhecker added labels `I-bug`, `P-medium`*
> *lhecker changed the title from "Edit sometimes randomly adds numbers to the document" to "Randomly added / inserted numbers on startup" — May 27, 2025*
> *lhecker marked #312 "Inserted characters on start up" as a duplicate of this issue — May 27, 2025*

---

### irmackenzie — May 28, 2025 *(edited)*

I see this added to the start of the opened text file when running edit in git-bash on Windows:

```
;0;rgb:0000/0000/0000;1;rgb:d4d4/2c2c/3a3a;2;rgb:1c1c/a8a8/0000;3;rgb:c0c0/a0a0/0000;4;rgb:0000/5d5d/ffff;5;rgb:b1b1/4848/c6c6;8;rgb:6060/6060/6060;9;rgb:ffff/7676/7676;10;rgb:0000/f2f2/0000;11;rgb:f2f2/f2f2/0000;12;rgb:7d7d/9797/ffff;13;rgb:ffff/7070/ffff;14;rgb:0000/f0f0/f0f0;15;rgb:ffff/ffff/ffff
```

**Edit:** I pulled the latest and now get this text `;0;rgb:0000/0000/0000`
And edit shows a "go to line/column" popup populated with `ffff/ffff/ffff`

---

### lhecker (Member) — May 28, 2025

I do believe everyone here that this is a real issue, because I've seen this exact behavior in other projects a few times already. The only problem is that I cannot reproduce it with Windows Terminal.

---

### Bios-Marcel (Author) — May 28, 2025

If you give me debug code, i can try giving you logs or so. I don't know Rust :D

---

### lhecker (Member) — May 28, 2025

Logs would not be useful in figuring this out, unfortunately.

---

### DHowett (Member) — May 28, 2025

Well, to be fair... if it reproduces on Windows Terminal a log from the debug tap might be helpful! Just to see if there's an issue in input generation.

---

### lhecker (Member) — May 28, 2025

This is trivially reproducible in WezTerm, so it may be specific to the older ConPTY it ships with. In WSL you can test it with:

```sh
sh -c 'printf "\e]4;0;?;1;?;2;?;3;?;4;?;5;?;6;?;7;?\x07\e]4;8;?;9;?;10;?;11;?;12;?;13;?;14;?;15;?\x07\e]10;?\x07\e]11;?\x07\e[c"; read >/dev/null'
```

The expected response should be quite long. In WezTerm I get:

```
^[[?61;6;7;22;23;24;28;32;42c555^[\
```

It also doesn't react the first time I press Enter. I faintly remember an OSC ordering issue with Windows Terminal / ConPTY but I can't find it.

---

### ekmpspete — Jul 24, 2025

I've experienced this issue when using Windows Terminal (1.22.11751.0) and running msedit (1.2.0) within a docker container built from `mcr.microsoft.com/windows/servercore:ltsc2022`. I'm seeing the numbers "626" prepended to the file contents. Hope this helps to replicate the issue.

---

### atsyplenkov — Aug 18, 2025 *(edited)*

I am experiencing the same in wezterm (20240203-110809-5046fc22) and edit (1.2.0) on Windows 10. No matter the shell (cmd, powershell, wsl), edit adds the `626` at the beginning of the file.

However, the same wezterm works fine on Fedora 42 Workstation.

---

### lhecker (Member) — Aug 26, 2025

As mentioned above, wezterm uses an older version of something called ConPTY (which we maintain). It used to be somewhat buggy and has received numerous bug fixes over the last year. I don't believe they use the latest version yet. You can steal `OpenConsole.exe` from a recent Windows Terminal Canary build and replace the same file in your wezterm folder.

I don't have docker installed right now, but I suspect docker also uses ConPTY, but an even older version installed as part of the OS.

I suspect that this will be a recurring issue and likely the only way to hotfix it is by adding a literal `sleep()` in the startup path of edit lol. 🥲

---

### j4james — Aug 26, 2025

> I suspect that this will be a recurring issue and likely the only way to hotfix it is by adding a literal `sleep()` in the startup path of edit lol. 🥲

@lhecker Another solution might be to allow edit to accept OSC query responses out of sequence. You don't necessarily need to process them — if the DA1 response is received before the palette responses, you can just drop them when they eventually do arrive. Worst case is you lose out on the palette detection. The important thing is to not treat the OSC introducer as an Alt+] keystroke, and keep consuming the response until the string terminator. That's assuming the responses don't get intertwined in some way.

---

### lhecker (Member) — Aug 27, 2025

Unless I made a mistake, I actually parse OSC sequences at all times, so this should already work as expected. But you reminded me that I investigated this with wezterm initially, because it made it easy to reproduce and it showed that the broken output arrives straight from ConPTY itself — it's not a mangling of the application. See the earlier comment where you can see a random "555" string after the end of the DA1 response.

---

### j4james — Aug 27, 2025

OK, then it's not just the responses being out of order. It's possible the sequence is being corrupted by conpty's input statemachine, like the issue fixed in PR #16352. If that's the case, I don't see how a delay would help. I think the only solution may be to avoid sending OSC queries to old versions of conhost, but I'm not sure how feasible that is either.

---

### Tabiskabis — Aug 28, 2025

Results on Windows 10, executing `edit.exe newfile` in different consoles/terminal/shells:

**Terminal: Windows Console Host**
- Shell: `cmd.exe` → no issues
- Shell: `git-bash.exe` → no issues
- Shell: `wsl.exe / Debian bash` → no issues

**Modern Windows Terminal**
- Shell: `cmd.exe` → no issues
- Shell: `git-bash.exe` → no issues
- Shell: `wsl.exe / Debian bash` → various new file contents inserted

**Terminal: Mintty (Git for Windows)**
- Shell: `cmd.exe` → starts at "Go to Line:Column..." dialog, new file contents inserted: `;0;rgb:2525/2525/2525`
- Shell: `git-bash.exe` → same
- Shell: `wsl.exe / Debian bash` → almost same, extra `1;rgb:eded/` added

---

### j4james — Aug 28, 2025 *(edited)*

@Tabiskabis That's interesting. Running `edit.exe` (Windows version) from within a WSL shell forces it to go through the system conpty.

Looking at the Windows Terminal debug tap, we can see the OSC 4, OSC 10, and OSC 11 queries being passed through, but not the following DSR-CPR and DA queries (which are handled by conhost). Once edit has got the DA response, it immediately starts drawing the edit window, so that output reaches terminal before it starts replying to the OSC queries.

Counting the bytes in a palette response it looks like it's exactly on the **256-byte boundary**:

```
| v
␛]4;9;rgb:e7e7/4848/5656␛\
```

The trailing `56` gets interpreted as keypresses. The sequences before that (including the truncated one), are safely consumed by conhost. It's just the second half of the split sequence that's an issue.

> ETA: I wonder if it would help to split the startup sequences in the `setup_terminal` function into multiple `write_stdout` calls (along with a flush?), so the terminal doesn't try and respond to them all at the same time.

---

### o-sdn-o — Aug 28, 2025

This may be due to the fact that WSL shreds the outgoing stdin stream from the terminal to the application in 16-byte chunks. That is, the application sees the stdin buffer like this: `Chunk 16 bytes, Empty, Chunk 16 bytes, Empty, Remaining chunk.` If the application has requested something from the terminal, it has to wait until the last byte regardless of whether the buffer is empty, otherwise it will fly to the keyboard input.

---

### j4james — Aug 31, 2025

@o-sdn-o I'm not sure those 16-byte chunks are a problem here (at least for the case where we run `edit.exe` from WSL) because otherwise the break would have occurred halfway through the first OSC response, and not 240 bytes later.

I also did some testing with a simple exe that outputs all the same startup queries as edit, and then tries to read back the responses. It failed in exactly the same place. However, I could get it to work by splitting up the OSC 4 queries so they don't request more than 4 colors at a time, and inserting a DSR-CPR query after each OSC query. The DSR-CPR response needs to be read before proceeding with the next OSC query, and it also seemed to require at least a 1ms sleep between each query — though that seems flaky.

---

### o-sdn-o — Aug 31, 2025

The ability to reproduce this issue directly depends on the program's quick reaction to the appearance of data in the stdin buffer. If the program is not fast enough, these chunks, without being read, are quickly glued together and form a complete original block.

---

### j4james — Aug 31, 2025 (analysis of stack)

The case I'm talking about was a win32 executable run from within a WSL shell. In that case there are two different conpty sessions:

```
Terminal <--> OpenConsole <--> WSL <--> conhost <--> edit.exe
```

When `edit.exe` sends a DA query, it only gets as far as conhost, since conhost understands DA and is able to provide a response. However, when `edit.exe` sends an OSC query, the system conhost doesn't understand it, so it passes it through to WSL → OpenConsole → the terminal. The terminal responds, and that response passes back, until the system conhost tries to parse it. If a sequence doesn't arrive in a single packet, the old conhost parser can get confused, and may interpret the second part of the sequence as individual character keypresses.

Similarly for WezTerm running `edit.exe` directly:
```
WezTerm <--> conhost <--> edit.exe
```

---

### o-sdn-o — Aug 31, 2025 *(detailed stack analysis with C++ snippet)*

The stack layout of a running Linux console application on Windows (in WSL):

```
Terminal -> conhost -> kernel -> wsl -> app
```

WSL reads `INPUT_RECORD`s by blocks of 16 records, converting them to text and sending them as standalone strings to the app's stdin buffer, creating breaks between them.

*(Included a C++ snippet reproducing the issue, with output showing how OSC responses are split across multiple reads in WSL vs. a single read in GNOME Terminal on Ubuntu.)*

---

### j4james — Aug 31, 2025

There's another issue evident in the responses: the DSR-CPR response and DA response are actually out of order. This may relate to [microsoft/terminal#7583](https://github.com/microsoft/terminal/issues/7583).

Also, the 256-byte buffer likely comes from:
https://github.com/microsoft/terminal/blob/986f20e031d8a50321b1a640fe55c81b7e0b61cf/src/host/VtInputThread.cpp#L109-L113

That buffer size was increased in [microsoft/terminal#16470](https://github.com/microsoft/terminal/pull/16470) at the end of 2023.

---

### o-sdn-o — Sep 1, 2025

**TLDR: Fresh `OpenConsole.exe` fixes the issue.**

Testing showed that replacing `C:\WINDOWS\System32\conhost.exe` with the latest `OpenConsole.exe` resolves the corrupted OSC responses for the case `wt <--> wsl.exe <--> conhost <--> edit.exe`.

*(Included detailed test output showing the difference with old vs. new conhost.)*

---

### giuliohome — Sep 28, 2025

@o-sdn-o Thank you for this detailed analysis and testing! By the way, I just noticed that `WezTerm-windows-20250909-070512-bf9a2aee\wezterm.exe ssh` (on the same Windows 10 machine) is not affected by the tmux issue in `wt ssh`.

---

### o-sdn-o — Sep 28, 2025

@giuliohome WezTerm bundles a relatively fresh `OpenConsole.exe`. The WezTerm build from Feb 2024 includes `OpenConsole.exe` at 1,395,712 bytes (dated 02/03/2024).

---

### giuliohome — Sep 28, 2025 *(edited)*

@o-sdn-o but wt is bundled with the latest OpenConsole (it calls OpenConsole from its C++ code) ...or am I missing something?

---

### o-sdn-o — Sep 28, 2025

The bugs are triggered when child processes (e.g., `wsl.exe`), rely on `conhost.exe`, which is shipped with the system.

---

### giuliohome — Sep 28, 2025 *(edited)*

Thanks, @o-sdn-o! Everything is crystal clear now. (well, in my case there's no WSL involved, and conhost.exe does not show up in Task Manager, though)

---

### DHowett (Member) — Sep 29, 2025 *(edited)*

The `__INSIDE_WINDOWS` define is only used in the copy of `winconpty.cpp` which gets built into `kernel32.dll`. It's not defined in `conpty.dll` or the static library version of conpty.

While Terminal and WezTerm use the undocked console hosting infrastructure, SSH and WSL do not. Outside of those two cases, the console host spawned by e.g. `wslhost` is not in the I/O path for the terminal — it was spawned because somebody requested `CREATE_NEW_CONSOLE` during `CreateProcess`, which gives it an isolated console session that cannot communicate with the OpenConsole one.

---

### cdg-jimmysieben — Apr 3, 2026

Nearly a year later, this bug is still open and corrupting files.

**My use case:**
1. Open Windows Terminal on Windows 11
2. SSH to Windows Server 2022 host from `pwsh.exe` prompt
3. Type `edit file.txt`
4. Observe corruption in the first line of the file

Is this somehow an unsupported or unusual use case?

---

### giuliohome — Apr 3, 2026

@cdg-jimmysieben — out of my curiosity, have you tried the latest Windows Terminal Preview version?

---

### j4james — Apr 3, 2026

@cdg-jimmysieben If you're using win32-openssh, it had a bug with the same symptoms ([PowerShell/Win32-OpenSSH#2275](https://github.com/PowerShell/Win32-OpenSSH/issues/2275)). That bug was recently fixed, but the fix has not yet been released. You can work around it by using the ssh in WSL, because that version of ssh doesn't have the bug.

---

### giuliohome — Apr 3, 2026

BTW with the stable channel of Windows Terminal and SSH I can even produce a panic (illegal instruction / core dump on Linux). Root cause:

- `Tui::new()` initializes size to `{width: 0, height: 0}`
- On startup, `inject_window_size_into_stdin()` sets a flag so the next `read_stdin` injects a fake resize event
- `get_window_size()` calls `ioctl(TIOCGWINSZ)`, and if that returns `-1` (e.g. stdout isn't a real TTY), it returns `(0, 0)`
- The guard `if w > 0 && h > 0` skips the resize injection, so the main loop hits `tui.render()` with a zero-sized framebuffer
- This leads to `chunks_exact(0)` at `framebuffer.rs:841`, which panics

The WT Preview already fixes this on its side, but edit should arguably be more robust against a zero-size terminal.

> *giuliohome added a commit referencing this issue: "Fix crash and hang over SSH with older ConPTY"*

---

### giuliohome — Apr 3, 2026

I've forked and fixed just as a Claude + Rust exercise:
https://github.com/giuliohome-org/edit/tree/fix/ssh-conpty-terminal-queries

---

### DHowett (Member) — Apr 3, 2026

> stdout isn't a real TTY — common with SSH or ConPTY

The purpose of ConPTY is to provide a TTY. If you have an application reporting that it does not have a TTY when run under ConPTY, please file a bug on us. That is unexpected.

---

### giuliohome — Apr 3, 2026 *(edited)*

@DHowett Fair point — through SSH, the Linux side does have a proper PTY (allocated by sshd), so `ioctl(TIOCGWINSZ)` likely works fine there.

But the TTY detection isn't the actual issue. Here's what happens with **stable WT → pwsh → OpenSSH → Linux**:

1. `setup_terminal()` sends a batch of VT queries: OSC 4 (color palette), OSC 10/11 (fg/bg), CPR (ambiguous width), and DA1 (capabilities)
2. It then enters a `while !done` loop waiting for the DA1 response as the "all done" sentinel
3. **Stable ConPTY never relays these query responses back through the SSH tunnel**
4. The loop spins forever — each `read_stdin` times out after 3 seconds, `done` stays false
5. The user sees the `…` from the ambiguous width test frozen on a black alternate screen — stuck forever

The buffered query responses eventually surface as garbage in the terminal. So the issue isn't "no TTY" — it's that **stable ConPTY doesn't relay VT query responses back through SSH**, causing edit to hang indefinitely at startup. WT Preview fixes this on the ConPTY side.

---

### lhecker (Member) — Apr 3, 2026

Earlier this turned out to be a combination of bugs in Windows Terminal (fix shipped last year) and the `ssh.exe` that ships with Windows.

Personally, I'm hesitant to fix this with a workaround on our side, because it would be that: a workaround. I'd rather urge the OpenSSH maintainers to ship a fix. The required fix is minimal and containable. There's no strong argument against it.

---

### giuliohome — Apr 3, 2026 *(edited)*

@lhecker Fair enough! Better to push the real fix to OpenSSH rather than pile on workarounds. Users can just use the zip you linked for a quick fix meanwhile. Ultimately, I just loved using this as a real-world excuse to hack around with AI and Rust today. 🦀🤖

---

*Scraped on: 2026-04-04*
