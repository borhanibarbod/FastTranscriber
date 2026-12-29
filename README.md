# FastTranscriber

<img src="assets/fasttranscriber.png" alt="FastTranscriber app icon" width="96" align="right" />

**Local speech-to-text for Windows.**

FastTranscriber turns audio and video recordings into searchable text and subtitles. I built it for people who need to transcribe lectures, interviews and long recordings on their own computers without sending their media to a cloud transcription service.

## Features

- Batch transcription, selected-file processing and optional automatic queue start.
- Whisper model manager with explicit downloads and local model storage.
- CPU inference and NVIDIA CUDA acceleration on compatible GPUs.
- Live transcription progress, editable transcript review and audio playback with waveform navigation.
- TXT, SRT, VTT and JSON export.
- Customizable appearance and English, Persian and Turkish interface options.

## How it works

A PySide6 desktop interface sends transcription jobs to a separate Python worker using JSON messages. The worker decodes media, runs Whisper through faster-whisper and CTranslate2, then writes the selected output formats. The model manager keeps downloaded models separate from the application.

```mermaid
flowchart LR
    A[Audio or video] --> B[Transcription queue]
    B --> C[Local inference worker]
    D[Whisper model] --> C
    C --> E[Transcript review]
    E --> F[TXT / SRT / VTT / JSON]
```

In one local test on an RTX 3070 Ti Laptop GPU, large-v3-turbo with CUDA FP16 and batch size 8 processed a recording at approximately **60× real time**. Speed depends on the hardware, model and recording; this is a single test, not a general benchmark.

## System requirements

- Windows x64 (Windows 11 tested).
- Disk space for the application and selected models.
- Internet access for the initial model download.
- A compatible NVIDIA GPU and driver for optional CUDA acceleration. CPU mode is available without an NVIDIA GPU.

## Getting started

1. Open FastTranscriber and choose a Whisper model. Tiny or Base is a good starting point for CPU use.
2. Add audio or video files to the queue and select the output formats.
3. Start transcription, review the results and export the transcript or subtitles.

## Privacy and ownership

Transcription takes place locally. Model downloads require internet access; model weights are stored separately.

Developed by [Barbod Borhani](https://github.com/borhanibarbod). This repository documents the application; its source code is private. Third-party components retain their own licenses.
