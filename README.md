# Reword

Reword turns spoken Ukrainian into text and types it into the app you are working in. Hold Ctrl+Alt+H and dictate. Words appear while you speak, and the last fragment is typed when the keys are released.

![Dictating into Codex CLI with Reword](assets/demo.gif)

## Features

- Local dictation with no internet connection once the speech model is downloaded. Audio never leaves the computer.
- Recognition on the CPU or accelerated on a compatible NVIDIA GPU.
- Several computers can share one recognition server, so clients don't need the model.
- Configurable dictation hotkey and panel appearance.

Local dictation needs no account or subscription.

The interface is in Ukrainian. Labels below are given in English with the original in parentheses.

## Installation

Reword is available for Windows x64. There are no macOS or Linux builds yet.

1. Download [Reword for Windows x64](https://github.com/mEzye/reword/releases/download/v0.3.4/Reword-Windows-x64-v0.3.4.zip) and extract the archive to the folder where the app should live.
2. Open PowerShell in that folder and download the speech model:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup-speech.ps1
```

3. Run `Reword.exe`.

The model is about 740 MB and is downloaded once. The CPU engine is already included in the archive; the script can download it again if needed. Recognition runs on the CPU by default. Updates are published on the [releases page](https://github.com/mEzye/reword/releases).

## Dictation

1. Open the target app and put the cursor where the text should go.
2. Hold Ctrl+Alt+H and speak.
3. Release the keys when done.

Reword records the microphone only while the keys are held. Recognition latency depends on the hardware. A single dictation is limited to ten minutes.

If you switch to another window during dictation, Reword stops typing. The full result can be copied from the "Last result" (Останній результат) field in the settings.

To type into an app running as administrator, run Reword with the same privileges.

## Settings

Click the Reword icon in the system tray and open "Settings" (Налаштування).

- "Dictation" (Диктування): choose recognition on this computer or a connection to a server.
- "Hotkeys" (Гарячі клавіші): set your own combination instead of Ctrl+Alt+H. No restart needed.
- "Colors" (Кольори): pick a preset or click a color swatch to open the color picker. A custom scheme can be saved under its own name.
- "Animation" (Анімація): change how fast the panel appears and disappears.

See [SPEECH.md](SPEECH.md) for NVIDIA setup and running a standalone server.

All data is stored in the Reword folder: settings in `config`, logs in `logs`, internal files in `runtime`. Each of the two logs is capped at 1 MiB. Settings from older versions stored next to the exe are moved to `config` automatically.

## Development

The app is written in Rust and Slint. `build.ps1` produces `Reword.exe` in the project root. Pass `-ReleaseBuild` for a fully optimized build.

Requires Git, Rust with Cargo and a C++ compiler for Windows.

```powershell
git clone https://github.com/mEzye/reword.git
cd reword
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

```powershell
cargo test --locked --profile fast
```

Recognition and the server API are described in [SPEECH.md](SPEECH.md). Changes to vendored dependencies are listed in [vendor/REWORD-PATCHES.md](vendor/REWORD-PATCHES.md).

## Dependency licenses

- [Slint](assets/SLINT-LICENSE.md), Slint Royalty-free Desktop, Mobile, and Web Applications License 2.0.
- [Lucide](assets/LUCIDE-LICENSE.txt), ISC.
- Parakeet UK, CC BY 4.0. transcribe.cpp, MIT. [Model and engine attribution](assets/PARAKEET-NOTICE.md).
