# Reword: constitution for agents

Read this first. It applies to every agent working in this repo: the orchestrator, its subagents and any cloud session.

## What this is
Reword is local Ukrainian dictation for Windows: hold Ctrl+Alt+H, speak, and the text is typed into the active app. It is written in Rust (edition 2024) with a Slint UI (`ui/reword.slint`) and talks to a local speech server (Parakeet model, see `SPEECH.md`). Version 0.3.4. Public repo: `github.com/mEzye/reword`.

- `src/main.rs`: app entry, tray, settings window wiring
- `src/hotkeys.rs`: global hotkeys (Win32 via `windows-sys`)
- `src/speech/`: client for the recognition server
- `src/platform.rs`, `launcher.rs`, `runtime.rs`: Windows integration and runtime files
- `src/palettes.rs`, `color_picker.rs`, `motion.rs`, `speeds.rs`: appearance and animation
- `vendor/`: patched crates (`[patch.crates-io]` in Cargo.toml). Do not update them casually.
- `legacy-wpf/`: old C# version, reference only

## Hard rules
1. **Never commit to or push `main`.** Work on a feature branch and open a **draft** PR. Never merge it; the owner merges.
2. Never commit binaries or local data: `Reword.exe`, `models/`, `speech-runtime/`, `config/`, `logs/`, `runtime/`, `*.ini`, tokens. `.gitignore` covers them, so keep it that way.
3. Keep public docs (README, SPEECH.md, code comments, commit messages) in **English**. Talk to the owner in **Ukrainian**.
4. Keep commits small with clear messages. Before pushing, run at least `cargo check` (see Build).
5. Do not bump the version or cut a release unless asked.

## Build and verify
- On the owner's Windows machine, run `build.ps1` (fast profile) or `build.ps1 -ReleaseBuild`. The script uses a portable toolchain from `D:\Tools` when present and puts `Reword.exe` in the repo root.
- In the cloud (Linux), the app is Windows-only and cannot be run. Use `cargo check --target x86_64-pc-windows-gnu` if the target can be installed, otherwise `cargo check` plus careful reading. Say plainly in the PR what was **not** verified at runtime (hotkeys, tray, typing into other apps). The owner tests it on Windows.
- The packaged build the owner uses daily lives outside the repo (`D:\Victor\Project\UTILS`). Do not touch it.

## Handoff: current work
Keep this section current; the next agent continues from here.

- **Branch / PR:** `feat/hotkey-capture` (draft PR into `main`)
- **Goal:** In Settings → Hotkeys, let the user *press* a new combination (key capture) instead of typing it, and accept every key that capture can produce.
- **Done so far (uncommitted work from a local session, committed as WIP):**
  - `src/hotkeys.rs`: `parse()` accepts named keys (Enter, Tab, Backspace, Delete, Insert, Home, End, PageUp/Down, arrows), digits (`3` / `Digit3`), and Cyrillic letters from the UA/RU layout mapped to physical keys (`Р` → H). `friendly()` and `windows_release_keys()` cover the new keys. Unit test `parses_named_keys_produced_by_key_capture` added.
  - `src/main.rs`: `set_hotkey_capture()` unregisters the global hotkey while capturing and re-registers it afterwards. Wired to the `hotkey_capture` callback, and restored on window close mid-capture.
  - `ui/reword.slint`: capture UI (recording state `hotkey-recording`, `hotkey-capture` callback).
- **Next steps:**
  1. Review the diff for consistency between the UI and Rust callbacks, and compile (`cargo check`, `cargo test` for `hotkeys`).
  2. Check edge cases. The UI already handles Esc (cancels capture) and focus loss (ends capture). Make sure a modifier-only press is not saved and that a failed re-register shows a message.
  3. Update README "Settings → Hotkeys" if the behaviour changed.
  4. Write in the PR exactly what the owner must test on Windows.
- **Known issues / open questions:** This WIP was **not compiled or run** when committed; the authoring session was closed before it finished. The Cyrillic map is ЙЦУКЕН only, so `Ї`, `Є` and punctuation keys are rejected by design.
