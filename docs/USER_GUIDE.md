# FastTranscriber User Guide

**Version 0.8.7 · Windows**

FastTranscriber turns audio and video recordings into text and subtitles on your computer. You can use it to read recorded classes, make study notes, review interviews or create subtitles without uploading your recordings to a transcription service.

You do not need Python, programming knowledge or a cloud account to use the desktop application.

[Back to FastTranscriber](../README.md)

## Contents

- [1. Before you start](#1-before-you-start)
- [2. Get to know the workspace](#2-get-to-know-the-workspace)
- [3. Download or import a model](#3-download-or-import-a-model)
- [4. Choose the right settings](#4-choose-the-right-settings)
- [5. Add recordings and start transcription](#5-add-recordings-and-start-transcription)
- [6. Save and use the results](#6-save-and-use-the-results)
- [7. Review, listen and edit](#7-review-listen-and-edit)
- [8. Advanced transcription settings](#8-advanced-transcription-settings)
- [9. Customize the workspace](#9-customize-the-workspace)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Privacy and file management](#11-privacy-and-file-management)

## 1. Before you start

### What you need

- A 64-bit Windows x64 computer. FastTranscriber has been tested on Windows 11.
- Free disk space for the application, downloaded speech recognition models and output files.
- An internet connection to download a model for the first time.
- A compatible NVIDIA GPU and driver if you want to use CUDA acceleration. A GPU is not required: CPU mode works too.

### Install and open the app

[Download the Windows x64 installer (version 0.8.7)](https://github.com/borhanibarbod/FastTranscriber/releases/download/v0.8.7/FastTranscriber-0.8.7-Setup.exe). The [release page](https://github.com/borhanibarbod/FastTranscriber/releases/tag/v0.8.7) also contains third-party reference materials; only the Setup file is needed for installation.

1. Double-click `FastTranscriber-0.8.7-Setup.exe`.
2. Follow the installation wizard. Choose an installation folder or keep the default.
3. Leave **Create a desktop shortcut** selected if you want an icon on your desktop.
4. Finish installation, then open FastTranscriber from the Start menu or desktop shortcut.
5. Wait until the status bar reports that the runtime is ready.

Use a trusted installer. Do not disable Windows security protections to install software.

Model weights are not included in the installer. Choose and download a model before your first transcription, or import a compatible model you already have.

### Your first transcription in five steps

1. Open **Models**, select **tiny** or **base**, and choose **Download model**. Wait until it is ready.
2. Open **Settings** if the right panel is hidden. Set **Language** to **Auto detect** and **Device** to **CPU / int8** if you are unsure which device to choose.
3. Select **TXT** and **JSON** under **Export formats**. Choose a folder under **Save to**.
4. Click **Add files** and choose a short recording.
5. Click **Start queue**. When it finishes, click **Open output** to find your transcript.

Once you are comfortable with this process, try a larger model or CUDA if your hardware supports it.

## 2. Get to know the workspace

[![Main workspace](../assets/screenshots/workspace.webp)](../assets/screenshots/workspace.webp)

The workspace is divided into three areas:

| Area | What it does |
| --- | --- |
| Left — Queue | Add, select, reorder and remove recordings. Start all files or only the selected ones. Watch each file's status and progress. |
| Center — Live transcript | Read the text as it is produced. Use **Review** to open a completed transcript or **Focus** to expand the reading area. |
| Right — Transcription settings | Choose a model, language, device, batch size, output formats and destination. Open **Advanced settings** for additional controls. |

The top navigation contains:

- **Workspace:** return to your transcription queue and live viewer.
- **Models:** download, import, select and refresh speech recognition models.
- **History:** reopen previous results.
- **Appearance:** change colors, theme, material, animations and interface language.
- **Settings:** show or hide the transcription settings panel.
- **Help & About:** open the built-in offline quick-start guide.

The bottom status bar reports runtime readiness. On supported NVIDIA hardware, it may also show GPU usage and video memory (VRAM). These figures describe the device as a whole, including other running applications.

## 3. Download or import a model

A model is the speech recognition component that listens to recordings and converts spoken words into text. Larger models can recognize difficult speech better, but usually require more memory and processing time.

[![Model manager](../assets/screenshots/model-manager.webp)](../assets/screenshots/model-manager.webp)

### Download a model

1. Click **Models** at the top or **Download model...** in Transcription settings.
2. Select a model in the table. Read its **Best for** and **Suggested system** columns.
3. If the status is **Available**, click **Download model**, then confirm the download.
4. Wait for the connection, transfer and verification to finish. The download display shows progress, available transfer statistics and an estimated time when possible.
5. When the model is ready, it can be selected under **Local model**. Open **Models**, select an **Installed** model and click **Use model** to switch models.

A download needs internet access and sufficient disk space. Cancelling a download keeps cached data, which may be reused when you retry. **Refresh models** rescans local model locations without starting a download.

### Which model should I choose?

| Model | Good starting point for |
| --- | --- |
| tiny / tiny.en | Quick drafts, limited RAM, slower computers. |
| base / base.en | Everyday notes and clear recorded speech. |
| small / small.en | More detail in general recordings and lectures. |
| medium / medium.en | More difficult speech; a capable GPU is recommended. |
| large-v3 | Higher-quality multilingual transcription or translation; more memory is useful. |
| turbo / large-v3-turbo | Fast multilingual transcription and long recordings; NVIDIA GPU recommended. |
| distil-large-v3 | Fast long-form English transcription; NVIDIA GPU recommended. |

Names ending in `.en` and the Distil model are intended for English. If you record in Persian, Turkish or another language, choose a multilingual model. For automatic detection of unknown languages, a multilingual model is the better starting point.

The reference VRAM numbers displayed by the model catalog describe the original Whisper implementation rather than fixed FastTranscriber memory requirements. Actual memory use depends on the model, device, compute type, batch size and other applications.

### Import a model you already have

1. Click **Browse** next to Local model, or **Import local model** in Models.
2. Select the complete local CTranslate2 Whisper model folder, not a ZIP file or an individual weight file.
3. Wait for model verification.
4. Select the imported model in Local model.

Imported weights are registered at their existing location rather than copied. Keep that folder available. A model from another runtime or an incomplete folder may not work.

## 4. Choose the right settings

The right-hand **Transcription settings** panel controls how a recording is processed. The settings shown in the screenshots are an example, not the required configuration for every computer.

### Quick setup

Click **Quick setup** and select a goal:

| Goal | When to use it |
| --- | --- |
| Recommended for my hardware | A balanced starting point for your detected hardware and installed models. |
| Fast drafts | Rough notes when speed is more important than additional decoding work. |
| Quality first | More challenging recordings when the installed model and memory allow. |
| Low memory | When available memory is limited. |
| CPU only | If you have no compatible NVIDIA GPU or prefer CPU processing. |

Review the proposed model, device, batch size and other settings, then click **Apply setup**. Quick setup only recommends installed models; it never downloads one automatically. If no compatible model is installed, open Models first.

### Manual settings

| Setting | What to select |
| --- | --- |
| Local model | The speech recognition model you downloaded or imported. |
| Language | **Auto detect** if unsure, or select the actual spoken language. This does not change the interface language. |
| Device | **CPU / int8** for a memory-efficient CPU starting point. **CUDA / float16** for compatible NVIDIA GPUs. Other compute options depend on detected support. |
| Batch size | How many audio chunks can be processed together. Start with 1 on CPU or limited memory, then increase cautiously if useful. |
| Reduce batch on GPU OOM | Retries the file at a smaller batch size if a GPU memory allocation error occurs. OOM means out of memory. This does not switch models or precision. |
| Auto-start transcription | Automatically starts eligible newly added files when the app is ready. Leave this off while learning the manual workflow. |
| Export formats | Choose at least one format. Select JSON if you want to use the built-in editor. |
| Combine TXT / group by week | Join successful transcripts from the current batch and create week files when filenames contain recognizable week information. Requires TXT. |
| Save to | Choose the destination folder for the results. |

**CPU or GPU?** Start with CPU / int8 when unsure. CUDA is optional and only supported for compatible NVIDIA hardware. AMD and Intel graphics users can use CPU mode. A larger batch may improve speed on a GPU, but increases memory use; it does not automatically improve transcription quality.

## 5. Add recordings and start transcription

### Add and organize recordings

Use whichever method is easiest:

- **Add files:** select one or more recordings from a file dialog.
- **Add folder:** add supported media files directly inside the chosen folder. Nested folders are not scanned recursively.
- **Drag and drop:** drag media files or a folder from File Explorer into the workspace.

Supported extensions include MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, WMA, M4B, MP4, MKV, MOV, WEBM and AVI. A file must also contain readable audio in a supported encoding; the extension alone does not guarantee decoding.

Click a queue row to select it, or use Ctrl/Shift to select multiple rows. Select one row and use the up and down arrow buttons to change processing order. The trash button removes selected entries from the queue; it does not delete the original recordings.

### Start processing

- **Start queue:** processes the entire queue.
- **Play icon** next to Add folder: processes only selected rows. You can also right-click a selected row and choose **Start selected**.
- **Auto-start transcription:** starts newly added files automatically when settings are ready. New files added during an active transcription wait for the next batch after a successful run; a failed or cancelled batch stops automatic follow-up. Existing queue entries are not automatically restarted after reopening the app.

[![A queue beginning to process](../assets/screenshots/queue-start.webp)](../assets/screenshots/queue-start.webp)

At first, the app reads media duration and loads the model. Wait for this preparation stage. Processing progress follows as audio chunks are transcribed.

[![Live transcription, progress and device metrics](../assets/screenshots/transcribing.webp)](../assets/screenshots/transcribing.webp)

During processing:

- The queue shows the status and progress of each recording.
- The center viewer displays timestamped text as it becomes available when **Show live transcript** is enabled.
- The progress bar and estimated remaining time help you monitor the active file.
- **Pause after file** stops at the boundary between recordings rather than pausing in the middle of one. Click **Keep processing** before the boundary to withdraw the request.
- **Cancel** asks for confirmation and stops at the next safe point. Completed outputs remain available.

When rerunning an existing queue, FastTranscriber may reuse matching verified outputs instead of repeating work. **Verified** means a matching saved result was accepted. **Completed** means processing finished; if a row reports a failure, inspect its status and see the troubleshooting section.

## 6. Save and use the results

[![Completed recording with status and elapsed time](../assets/screenshots/completed.webp)](../assets/screenshots/completed.webp)

When the queue finishes, check the completed count and failure count. The bottom of the queue reports elapsed time and, when available, the end-to-end processing speed.

Click **Open output** to open the destination folder. To open a particular result folder, right-click its queue row and choose **Open output**. Double-clicking a completed row opens Review if a JSON export exists.

### Choose the right export format

| Format | What it contains | How to use it |
| --- | --- | --- |
| TXT | Readable transcript | Open in a text editor, copy into a document or make study notes. |
| SRT | Timed subtitles | Import into a video editor or open with a media player that supports subtitles. |
| VTT | WebVTT timed subtitles | Use in compatible web video players and subtitle tools. |
| JSON | Structured transcript, segment times and metadata | Open and edit inside FastTranscriber or process with another application. |

A result folder contains the formats you selected. Keep the JSON file if you plan to edit the text in FastTranscriber later.

### Combine lecture transcripts

For study notes across multiple recordings:

1. Add the lecture files you want to combine.
2. Select **TXT** under Export formats.
3. Enable **Combine TXT / group by week**.
4. Start the queue.
5. After it finishes, open the output folder and look inside the newly created `Combined-...` folder.

It contains `ALL_TRANSCRIPTS.txt` with successful transcripts from that batch. Recognizable week labels in filenames also produce individual files such as `WEEK_03.txt`. Use consistent names such as `Week 3 Part 1.mp3` and `Week 3 Part 2.mp3`.

Automatic batches produce their own combined result folders. If you want several recordings in one combined file, add them together with auto-start off and then start the queue.

### Understand the speed display

A completed example in the screenshot processed approximately 24 minutes of audio in 23.39 seconds, or 61.66 times real-time speed, using large-v3-turbo, CUDA FP16 and batch size 8. This is one run, not a guaranteed speed. Hardware, model, recording and settings affect performance.

## 7. Review, listen and edit

The live transcript is a preview of the worker's output. To search or correct a finished transcript, use **Review** with a completed JSON export.

1. Select a completed file in the queue and click **Review**. The top **Review** control is visible in the completed screenshot above.
2. Type a word or phrase into **Search transcript** to find matching segments.
3. Double-click a transcript segment to edit its text.
4. Use **Play** or **Pause** to listen to the original recording. Click a segment timestamp or move the seek slider to jump to that point.
5. Choose playback speed from the available options (0.75× to 2×).
6. If available, click **Build waveform** to create an audio overview for easier navigation. Short recordings may be analyzed automatically; long recordings need an explicit request. Waveform analysis pauses during transcription.
7. Click **Export edited copy**. The app saves TXT, SRT, VTT and JSON to a separate folder and keeps the original results unchanged.
8. Click **Back to live** to return to the workspace.

If media playback or waveform generation is unavailable for a recording, use **Open media** to open it in your default local player. Keep the source recording in its original location to use integrated playback later.

Editing text does not regenerate speech alignment. Word-level timing is removed from edited segments because the old alignment may no longer match.

### Open previous work

Click **History** at the top. The history lists earlier files, results and dates. Double-click a result with a readable JSON export to reopen it for review.

## 8. Advanced transcription settings

Click **Advanced settings...** at the bottom of Transcription settings. Save to apply your changes or Cancel to leave them unchanged.

| Control | Explanation |
| --- | --- |
| Task | **Transcribe in original language** preserves the spoken language. **Translate speech into English** produces English text from supported non-English speech. Translation requires a compatible multilingual non-Turbo model, such as large-v3. |
| Beam size (1–10) | Controls how many decoding alternatives are considered. Lower values can be faster; higher values may help in some recordings but cost more processing time. Keep the default unless you have a reason to change it. |
| Voice activity detection (VAD) | Helps identify speech and avoid long silent sections. Disabling it uses sequential inference instead of batching, so batch size and adaptive batch controls are disabled. |
| Word-level timestamps (JSON) | Stores estimated time positions for individual words. Requires JSON export and may slow processing. |
| Show live transcript | Displays timestamped text during processing. Turning it off hides the live preview; export settings still determine the saved files. |

For most users, the default settings or Quick setup are sufficient. Change one setting at a time if you want to compare speed and output.

## 9. Customize the workspace

### Focus and Settings

[![Expanded workspace](../assets/screenshots/focus-mode.webp)](../assets/screenshots/focus-mode.webp)

The screenshot above shows the workspace with the settings panel hidden. Use **Settings** to show or hide that panel. Use **Focus** to hide the queue as well and make more room for reading; click **Exit focus** to restore the queue. At narrow window widths, opening Settings may temporarily hide the queue; close Settings or use **Show queue** to restore it.

### Appearance

[![Appearance dialog with palettes, materials, motion and interface language](../assets/screenshots/appearance.webp)](../assets/screenshots/appearance.webp)

Click **Appearance** in the top navigation.

| Control | What it changes |
| --- | --- |
| Theme mode | Palette default, Dark, Light or System appearance. |
| Color palette | Ten choices, including Lime & slate, Midnight iris, Ocean, Graphite and Forest. |
| Visual material | Solid, Frosted glass or Liquid glass-inspired effects. |
| Glass intensity | Adjusts visual strength from 0% to 200%. |
| Animation level | Off, Subtle or Full. |
| Ambient light | Enables or disables ambient visual effects. |
| Performance mode during transcription | Reduces decorative effects while processing. |
| Follow Windows visual accessibility settings | Respects supported system visual preferences. |
| Interface language | English, Persian or Turkish. This is independent of the selected recording language. |

Changes preview live. Click **Save** to keep them or **Cancel** to restore the previous appearance. A language change requires a restart; save your work first. Persian uses a right-to-left layout. Some technical diagnostics may remain in English.

## 10. Troubleshooting

| Problem | What to do |
| --- | --- |
| Start queue is disabled | Wait until runtime checks finish. Add a recording, select a valid local model and device, choose an export format and check that no download or job is active. |
| No model is available | Open Models and download a suitable model, or import a complete CTranslate2 Whisper folder. Use Refresh models to rescan. |
| Model download stops | Check internet access and free disk space. Retry through Models; retained cache data may be reused. |
| CUDA is missing or fails | Check that your NVIDIA GPU and driver are compatible. If CUDA is unavailable, choose CPU / int8 and a smaller model. |
| GPU runs out of memory | Enable Reduce batch on GPU OOM, lower Batch size, close other GPU-heavy applications or choose a smaller model. CPU mode is also available. |
| Transcription is slow | Try a smaller model, a faster compute option if supported, or Quick setup. Check whether VAD and GPU acceleration are available. |
| Wrong spoken language | Select the actual language rather than Auto detect, and choose a multilingual model when necessary. |
| Translation does not start | Choose a compatible multilingual non-Turbo model and select Translate speech into English in Advanced settings. Do not use English-only or Turbo models for translation. |
| Word timing or combined TXT will not start | Enable JSON for word timing and TXT for combined transcripts. |
| Audio file cannot be processed | Check that the file is readable and contains an audio track. Try another accessible copy or a commonly supported audio format. |
| Review does not open | Select a completed result with a valid JSON export. If JSON was not selected originally, enable it and process the recording again. |
| Playback or waveform is unavailable | Check that the original media still exists and is readable. Use Open media to play it externally. |
| Cannot find output files | Check Save to, click Open output, or right-click the completed queue row and choose Open output. |
| Need to stop the current job | Use Pause after file to finish the current recording or Cancel to request a safe stop. Previously completed results are kept. |

If the output contains recognition errors, review the recording manually, correct the text and export an edited copy. No automatic speech recognition model is perfect, particularly with background noise, overlapping speakers, names and specialized vocabulary.

## 11. Privacy and file management

- Transcription runs locally; recordings are not sent to a cloud transcription service.
- Model downloads require internet access and use separate local model storage. Once the chosen model is ready, its transcription can run without an internet connection.
- Keep your original recordings, downloaded models and result folders in locations you can access. Do not delete the hidden result metadata if you want verified output reuse.
- Removing an item from the queue does not delete its original media or saved results.
- An edited transcript is exported as a separate copy.
- To uninstall, use Windows **Settings > Apps > Installed apps > FastTranscriber > Uninstall**. Keep a backup of your recordings and exports. Model caches and results are stored separately from the installed application, so removing the app does not intentionally delete them.

For quick instructions while using the application, open **Help & About**.

Developed by [Barbod Borhani](https://github.com/borhanibarbod).
