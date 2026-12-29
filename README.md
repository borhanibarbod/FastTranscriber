# FastTranscriber

<img src="assets/fasttranscriber.png" alt="FastTranscriber app icon" width="96" align="right" />

**Local speech-to-text for Windows.**

I built FastTranscriber because I wanted a quick way to turn my recorded online classes into text I could read, review and use to make study notes. It grew into a desktop application for transcribing lectures, interviews and other audio or video recordings, entirely on the local device.

![FastTranscriber workspace with queue and transcription settings](assets/screenshots/workspace.webp)

[**Download for Windows x64**](https://github.com/borhanibarbod/FastTranscriber/releases/download/v0.8.7/FastTranscriber-0.8.7-Setup.exe) · [User Guide](docs/USER_GUIDE.md) · [Release notes](https://github.com/borhanibarbod/FastTranscriber/releases/tag/v0.8.7)

## Features

- Batch transcription with a file queue and optional automatic start.
- Local Whisper model downloads and imports.
- CPU inference and NVIDIA CUDA acceleration.
- Live transcripts, editable review and audio playback with waveform navigation.
- TXT, SRT, VTT and JSON export.
- Customizable appearance, Focus mode and English, Persian and Turkish interface options.

## From recording to transcript

Choose a model, add files and start the queue. The live transcript appears as the recording is processed.

| Starting the queue | Live transcription |
| :---: | :---: |
| [![Queue starting](assets/screenshots/queue-start.webp)](assets/screenshots/queue-start.webp) | [![Live transcription with progress and GPU usage](assets/screenshots/transcribing.webp)](assets/screenshots/transcribing.webp) |

### Performance example

![Completed transcription showing elapsed time and processing speed](assets/screenshots/completed.webp)

In this example, approximately 24 minutes of audio were transcribed in **23.39 seconds (61.66× real time)** using large-v3-turbo, CUDA FP16 and a batch size of 8. A separate local test on an RTX 3070 Ti Laptop GPU reached approximately 60× real time. Actual speed depends on the recording, model and hardware.

## Models and appearance

Choose a Whisper model based on the recording and available hardware. Adjust the theme, color palette and animation preferences to suit your workspace.

| Model manager | Appearance |
| :---: | :---: |
| [![Whisper model manager](assets/screenshots/model-manager.webp)](assets/screenshots/model-manager.webp) | [![Appearance and accessibility preferences](assets/screenshots/appearance.webp)](assets/screenshots/appearance.webp) |

<details>
<summary>Workspace with the settings panel hidden</summary>

![Expanded workspace with the settings panel hidden](assets/screenshots/focus-mode.webp)

</details>

## How it works

The PySide6 desktop interface sends transcription jobs to a separate Python worker using JSON messages. The worker decodes media, runs Whisper through faster-whisper and CTranslate2, then writes the selected output formats. Downloaded models are stored separately from the application.

```mermaid
flowchart LR
    A[Audio or video] --> B[Transcription queue]
    B --> C[Local inference worker]
    D[Whisper model] --> C
    C --> E[Transcript review]
    E --> F[TXT / SRT / VTT / JSON]
```

## System requirements

- Windows x64 (Windows 11 tested).
- Disk space for the application and selected models.
- Internet access for the initial model download.
- A compatible NVIDIA GPU and driver for optional CUDA acceleration. CPU mode works without an NVIDIA GPU.

## Getting started

New to transcription? Read the [illustrated User Guide](docs/USER_GUIDE.md).

1. Open FastTranscriber and choose a Whisper model. Tiny or Base is a good starting point for CPU use.
2. Add audio or video files and choose the output formats.
3. Start transcription, review the results and export the transcript or subtitles.

## Privacy and ownership

Recordings are processed locally rather than uploaded to a cloud transcription service. Model downloads require internet access.

Developed by [Barbod Borhani](https://github.com/borhanibarbod). This repository documents the application; its source code is private. Third-party components retain their own licenses.
