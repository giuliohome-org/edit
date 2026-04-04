# Session Notes: --no-terminal-queries flag

## What was done

Added a `--no-terminal-queries` CLI flag to `edit` that lets users explicitly
skip the OSC 4/10/11 color queries, ambiguous-width test, and DA1 capability
query at startup.

### Changes in `crates/edit/src/bin/edit/main.rs`

1. **New `ArgsResult` struct** — replaces the `bool` return from `handle_args()`.
   Two fields: `exit_early` (was the old bool), `no_terminal_queries` (new flag).

2. **`--no-terminal-queries` argument parsing** — added alongside `-h`/`-v`
   in the CLI argument loop.

3. **`setup_terminal()` gets the flag** — `skip_queries` now checks
   `no_terminal_queries || SSH_CONNECTION || SSH_TTY`.

4. **Help text updated** — describes the flag, its use case, and notes that
   it's automatically enabled over SSH.

### Files changed

- `crates/edit/src/bin/edit/main.rs` (+31 -13)

## Why

The existing SSH auto-detection (`SSH_CONNECTION`/`SSH_TTY`) covers the common
case, but `--no-terminal-queries` gives users an escape hatch for edge cases:

- SSH forwarding chains where env vars get stripped
- Non-SSH setups with broken ConPTY (e.g. WezTerm bundling old conhost)
- Any terminal that doesn't respond to OSC queries

## What to do next (on Fedora)

```bash
cd ~/rust/edit
git pull
cargo build --release
# Test:
./target/release/edit --help          # verify flag shows up
./target/release/edit --no-terminal-queries /tmp/test_main.txt  # verify it works
```

## What the flag costs (when used)

The editor uses hardcoded `DEFAULT_THEME` colors instead of reading the
terminal's actual color palette. `ambiguous_width` defaults to 1. The editor
is fully functional, just not color-adaptive.

## Context: issue 109

This is a configurable workaround for https://github.com/microsoft/edit/issues/109.

The root causes are in ConPTY (fixed in WT Preview 1.25) and Win32-OpenSSH
(fix merged in PowerShell/openssh-portable#806 but not released). Until those
fixes ship to stable Windows, this flag and the SSH auto-detect give users a
working editor.
