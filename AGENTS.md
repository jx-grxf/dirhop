# dirhop

Fuzzy folder picker for the terminal: one Rust binary (edition 2024) plus a shell function that does the `cd`.
Runs on macOS, Linux and Windows. `README.md` describes the behaviour; keep it in step with keys, settings and commands.

## Commands

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo run -- query weather -n 5 --scores     # ranking without the UI
DIRHOP_TRACE=1 cargo run                     # startup timings, needs a terminal
```

CI runs the first three on all three systems, then checks the `init` output for each shell and parses both install
scripts. The picker has no automated UI test, so try UI changes in a real terminal, full screen and with `compact = true`.

Runs use your real config, history and index. Set `XDG_CONFIG_HOME` and `XDG_DATA_HOME` to a temporary folder to keep
them apart; both work on Windows too.

## Map

| Where | What |
|---|---|
| `main.rs`, `jump.rs` | subcommands; `hop <query>` without the picker |
| `picker.rs`, `preview.rs`, `actions.rs` | picker UI, right-hand pane, copy/open/edit |
| `scan.rs`, `index.rs`, `index_view.rs` | parallel walk, index on disk, `index show` |
| `rank.rs`, `history.rs`, `pins.rs` | scoring and what feeds it |
| `shell.rs` | code printed by `dirhop init` for zsh, bash, fish and PowerShell |
| `config.rs`, `settings.rs`, `paths.rs` | config file, settings screen, platform folders |
| `tui.rs`, `update.rs` | terminal setup and themes; self-update |

## Rules

- **stdout carries only the chosen path.** The shell function `cd`s to whatever is printed there. UI goes to stderr,
  and a `pick` that should not move the shell prints nothing.
- **Never block the first frame or scrolling.** Zoxide, git, previews and scans run on background threads. Starting a
  process costs tens of milliseconds on Windows.
- **Write each frame in one go.** The backend is buffered because ConPTY shows every separate write.
- **Child processes must not hold our stdout**, or PowerShell waits for them before it jumps. See
  `keep_std_handles_private` in `main.rs`; close stdin, stdout and stderr of detached processes.
- **Previews never trigger a download.** Files that exist only in OneDrive or iCloud are skipped.
- **`git_status = false` means no git process at all.** The branch is read from `.git/HEAD`.
- A setting that changes what a scan finds belongs in `index::fingerprint`, otherwise the old index stays in use.
- In `Config`, `aliases` stays the last field: TOML tables have to follow plain values.
- The jump margin in `jump.rs` was measured on a real home folder. Check `query --scores` before changing scores.
- Changes to the integration in `shell.rs` have to cover all four shells.

## Release

Set the version in `Cargo.toml`, run `cargo check` so `Cargo.lock` follows, commit as `Release X.Y.Z`, then push the tag
`vX.Y.Z`. The tag builds six targets, publishes the GitHub release and updates the Homebrew formula. Copies from
the install scripts check once a day and update themselves, so a tag reaches users without further steps. The updater looks for `dirhop-<target>.tar.gz` (`.zip` on
Windows) and a matching `.sha256`; renaming assets cuts off existing installs.
