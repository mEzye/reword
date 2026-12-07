# Local dictation and a standalone server

Reword uses transcribe.cpp 0.4.2 and Parakeet UK v3 Q8_0 for recognition. No Python, PyTorch or paid APIs are needed.

The interface is in Ukrainian. Labels below are given in English with the original in parentheses.

## On a single computer

After extracting the Reword archive or building `Reword.exe`:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup-speech.ps1
```

The script downloads about 740 MB of model files into `models` and the native engine into `speech-runtime`, verifying SHA-256. An interrupted download resumes when the script is run again. By default the model runs on the CPU with two threads and is loaded once at startup.

Start Reword. The tray menu item **Settings…** (**Налаштування…**) shows the mode, compute device, status, last result and hotkeys. The default combination is **Ctrl+Alt+H**; it can be changed without a restart under **Hotkeys** (**Гарячі клавіші**). While the combination is held, the app records the microphone, recognizes short chunks and types confirmed words into the active field. On release it finishes the last chunk without retyping text that was already entered. Enter is never pressed. On Windows, if the active window changes, typing stops for that recording; the full result stays in the last transcript field in **Settings**. To type into an administrator console, Reword must run with the same privileges. A single recording is limited to ten minutes. The microphone is open only while the keys are held; nothing is recorded in between. The waveform follows the microphone level.

## Recognition while recording

Parakeet UK v3 is a model for complete segments, so streaming is implemented in the client. The first audio snapshot is sent after about a second, then every 800 ms. While the engine is busy, pending intermediate snapshots are replaced by the newest one; final recordings have a separate bounded queue. Stale intermediate results don't pile up.

Words are typed once two consecutive hypotheses agree. A 600 ms pause ends a phrase; finished phrases are not recognized again. For continuous speech the context is limited to about eight seconds, with the cut placed at a quieter point near the end of the window. This keeps latency down on long recordings, but chunk boundaries can affect accuracy.

Typing only appends the newly confirmed suffix and never deletes text in another app. If the model later changes a prefix that was already typed, automatic typing stops for that recording; the corrected full text is available in the last transcript in **Settings**. The same client logic works with the local engine and with a standalone server; the server's HTTP protocol is unchanged.

The local engine runs in a separate child process over loopback, so the heavy C++ build is not part of the Reword build. The UI never waits on the model or an HTTP request. The engine process exits together with its parent, including when the parent crashes.

## CUDA

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup-speech.ps1 -Backend cuda
```

Then select **NVIDIA CUDA** in the dictation section of **Settings** and click **Apply** (**Застосувати**). **Automatic** (**Автоматично**) starts the GPU in a separate process and falls back to the CPU if it fails to start or GPU compute crashes; the same recording is retried without loss. CPU mode does not initialize Vulkan or CUDA. Having CUDA cores does not by itself guarantee that an older card is supported by the prebuilt CUDA engine; the backend actually in use is shown in the status and the log.

## One server for several computers

On the computer with the model:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\start-speech-server.ps1 -Listen 0.0.0.0:8178 -Device cpu
```

For CUDA, replace `-Device cpu` with `-Device cuda`; add `-Threads 4` if needed. The window shows the model log; Ctrl+C stops the server. It generates a random key in `config/speech-server.token`. On client computers, select **Standalone server** (**Окремий сервер**) in the dictation section of **Settings**, then enter an address such as `http://192.168.1.10:8178` and that key. Clients need neither the model nor CUDA. Firewall access is configured on the server computer; Reword does not change firewall rules itself.

Several computers can send recordings, and the single loaded model processes them in turn. A standalone server runs until its console is closed; a local child server belongs to its client. Outside a trusted local network, use HTTPS through a reverse proxy or a VPN.

## Configuration and testing

App and model logs are stored in `logs/app.log` and `logs/speech.log` inside the Reword folder. Each is capped at about 1 MiB.

`config/speech.ini` stores the mode and the address. The server key is kept out of Git, and audio is never written to files. A remote server receives PCM16 WAV, 16 kHz, mono; audio is captured through WASAPI/CPAL and resampled with the Rubato FFT resampler.

To test without a microphone, pass a WAV file in that format:

```powershell
.\Reword.exe --transcribe-file=D:\audio\test.wav --output=D:\audio\result.json
```

The result contains the text and the timing, including the first model load. `GET /health` and `POST /transcribe` accept `Authorization: Bearer <key>`; the POST body is a raw WAV and the response is JSON with `text`, `backend` and `elapsed_seconds`. This is Reword's own protocol, not the OpenAI multipart API.

Windows is the currently tested platform. The audio, HTTP and text input code uses cross-platform libraries; macOS and Linux need a separately built native library, `REWORD_SPEECH_RUNTIME` set, and microphone and input permissions checked. `REWORD_SPEECH_MODEL` sets a custom path to the GGUF model. Packaging and typing on those platforms have not been tested yet.

Model and engine attribution: [PARAKEET-NOTICE.md](assets/PARAKEET-NOTICE.md).

## First integration test

On an i3-6006U, a 5.8 s Ukrainian test WAV was recognized as «Проста перевірка розпізнавання мови» ("A simple speech recognition test"). The first full local request, including model startup, took about 4 s. Also tested: two requests to a shared CPU server, client mode with a standalone server, rejection without a key (401), rejection of a malformed WAV (400), the WAV format and resampler anti-aliasing.

The prebuilt CUDA backend 0.4.2 has no compatible compute kernels for the tested GeForce 940MX (`sm_50`) and crashes during compute. A custom build made with `build-cuda-sm50.ps1` recognized the same WAV on CUDA0 in 2.99 s and 2.09 s over two consecutive requests. Automatic fallback to the CPU was also tested with the incompatible prebuilt engine. This is not a quality measurement on a large corpus and does not guarantee latency for other recordings.

For the 940MX, a separate `ggml-cuda.dll` is built from transcribe.cpp 0.4.2 with CUDA 12.8 and `CMAKE_CUDA_ARCHITECTURES=50`. The `build-cuda-sm50.ps1` script uses portable tools in `D:\Tools`, shows progress and writes `target\cuda-sm50\build.log`. It does not replace the working DLL automatically: the new backend has to be verified by running recognition on the card first. A built DLL alone does not confirm compatibility.
