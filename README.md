# Tracksmith Feedback

**Free Windows audio editor, metadata manager and batch audio converter.** Edit music tags and album artwork, trim audio, rename tracks and convert MP3, WAV, FLAC and more — locally on your PC, without an account.

[![Latest beta](https://img.shields.io/github/v/release/GhostyBoi21/Tracksmith-Feedback?include_prereleases&label=Latest%20beta)](https://github.com/GhostyBoi21/Tracksmith-Feedback/releases) [![Total downloads](https://img.shields.io/github/downloads/GhostyBoi21/Tracksmith-Feedback/total?label=Downloads)](https://github.com/GhostyBoi21/Tracksmith-Feedback/releases) [![GitHub stars](https://img.shields.io/github/stars/GhostyBoi21/Tracksmith-Feedback?style=flat)](https://github.com/GhostyBoi21/Tracksmith-Feedback/stargazers) ![Windows x64](https://img.shields.io/badge/Windows-x64-0078D4) ![Freeware](https://img.shields.io/badge/License-Freeware-2ea44f)

Welcome to the public feedback and download hub for **Tracksmith**, currently in beta development.

## Download Tracksmith

[![Download Tracksmith](https://img.shields.io/badge/Download-Tracksmith-2ea44f?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/GhostyBoi21/Tracksmith-Feedback/releases)

[**Visit GitHub Releases to download the latest Tracksmith beta**](https://github.com/GhostyBoi21/Tracksmith-Feedback/releases).

Open the newest release and download the Windows installer from its **Assets** section.

> [!IMPORTANT]
> **Windows security warning: Tracksmith beta installers are currently unsigned.**
>
> When you run a beta installer, Windows may show **“Windows protected your PC”**, identify the publisher as **Unknown**, or display a reputation-based warning. This can happen because the installer is not code-signed and Windows has not built up a reputation for it. It does **not** by itself prove the installer contains a virus, but it also does **not** prove that the file is safe.
>
> **Please stay cautious:**
> - Only download a build from a download link explicitly shared by the Tracksmith maintainer.
> - Check that the filename and version match the release announcement.
> - Keep Microsoft Defender and other security protections enabled. Do not disable antivirus or ignore a malware detection just to install the beta.
> - If Microsoft Defender or another security product reports a malware detection (rather than only an unknown-publisher or reputation warning), do not run the file. Report the warning to the maintainer and include a screenshot with any personal information hidden.
>
> Tracksmith is still in beta and may contain bugs. Use copies of your audio files and keep backups of anything important.

## What is Tracksmith?

Tracksmith is a Windows desktop **audio toolkit** for editing, converting and organising your audio files. It started as a personal project to make local Spotify tracks feel less empty by giving them proper artwork and complete metadata, and has grown into two connected workspaces: **Audio Editor** and **Audio Converter**.

Audio processing takes place locally on your computer. You can switch between the workspaces without losing pending edits or the current conversion queue, and choose which workspace opens on startup.

## What can you do with it?

### Audio Editor

- **Edit music metadata:** update titles, artists, albums, genres, years, track and disc numbers, album artists, composers, comments, BPM and lyrics, plus extended fields such as record label, publisher, copyright and ISRC.
- **Edit multiple values:** add, edit and remove multiple artists, genres, album artists and composers using editable chips where the file format supports them.
- **Manage artwork:** import JPG, JPEG, PNG or WEBP images, crop artwork, manage multiple embedded images, reorder them and choose a primary cover. Image types and descriptions are available where supported.
- **Preview and trim audio:** listen to tracks, view waveforms, zoom and pan the timeline, and select the start and end points you want to keep. Invalid trim ranges are rejected and Save Review shows how much audio will be removed. The artwork panel stays in view while you scroll through metadata. Trimming methods depend on the audio format.
- **Work with multiple tracks:** import files or folders (including optional subfolders), use drag-and-drop, copy metadata and artwork between tracks, and save changes individually or in batches.
- **Bulk Edit and Clean Up:** apply metadata changes across selected tracks, remove extra spaces, fix capitalisation conservatively and clean invalid filename characters from one dialog.
- **Rename files from metadata:** create reusable filename templates, review proposed names and safely rename tracks without overwriting existing files.
- **Organise your editing session:** use sorting, filters and Tracksmith Quick Fix to find incomplete metadata and tracks with save errors.
- **Keep control of edits:** use per-track Undo and Redo, review changes before saving, and choose between Save As (the recommended default, including bulk copies) and Save to update originals. Review overwrite warnings and switch methods for an individual operation.

### Audio Converter

- **Convert audio locally:** convert between the seven supported formats, including AAC and Apple Lossless (ALAC) in M4A.
- **Choose output quality:** use Recommended, Highest quality, Small file size or Custom settings; adjust bitrate, sample rate, channels, bit depth and compression where supported.
- **Convert in batches:** select individual files or the whole queue (up to 1,000 targeted files per batch, even in larger queues), review output filenames and settings, see blocked-file reasons, follow progress, cancel individual conversions or the batch, and retry unsuccessful files.
- **Preserve metadata and artwork:** independently control standard metadata, additional metadata and embedded artwork preservation. Review format-specific limitations before starting.
- **Choose the destination:** save converted files beside their sources or use a persistent custom output folder, with per-operation overrides.
- **Protect existing files:** converted outputs are validated before publication, existing files are not overwritten, and original audio is left untouched.

### Connected workspaces and application features

- **Move tracks between workspaces:** move selected tracks or entire sessions between Audio Editor and Audio Converter, or open successful conversion outputs in Audio Editor without clearing the converter queue.
- **Work safely across both workspaces:** Tracksmith coordinates conflicting file operations, keeps pending edits protected and warns when conversion uses the last saved version of an edited file.
- **Manage your queues:** select, remove and deselect multiple entries without deleting the actual audio files.
- **Customise Tracksmith:** choose an accent colour, startup page and Quick Fix preferences.
- **Eight interface languages:** English, Polish, Spanish, European Portuguese, French, German, Italian and Dutch, with immediate switching and remembered preferences. Translations are AI-assisted and may contain mistakes.
- **Windows installation and first-time setup:** choose an installation directory and shortcuts; new profiles receive a four-step setup with Windows language detection, appearance and file-management preferences. Updates and reinstalls with retained settings preserve those choices.
- **File Management:** configure separate default output folders for Editor Save As and Converter, and choose Save As or Save as the primary action (Ctrl+S); Ctrl+Shift+S uses the alternative. Review single and bulk saves before overwriting originals.
- **Diagnostics and file safety:** preview and export privacy-conscious diagnostic reports, review estimated storage requirements and available space, and open output folders after successful saves or conversions.
- **Installation recovery:** recognised Tracksmith installations can be repaired after confirmation, preserving valid settings and unrelated files. Startup is protected while updates are applied.
- **Session restoration and crash recovery:** restore editing sessions and conversion queues, recover pending edits after unexpected shutdowns and remember converter settings.
- **Explorer and recent history:** open supported audio files from Windows Explorer and reuse recent files, folders and output destinations, with configurable local history.
- **Custom keyboard shortcuts:** search, customise, enable or disable shortcuts and restore defaults.
- **Playback controls:** adjust preview speed and volume, mute and repeat tracks or trim selections without changing saved audio.
- **Update progress:** view installation progress and recovery information when updating from a supported version.
- **Stay up to date:** check automatically or manually in Settings → Updates, review release notes and choose whether to download and install a newer version.

## Supported audio formats

Tracksmith currently supports **MP3, WAV, FLAC, M4A (AAC and ALAC), AAC (ADTS), AIFF and Ogg Vorbis**.

Audio Editor and Audio Converter support these formats, subject to their individual codec, metadata, artwork and audio-property limitations. Tracksmith explains incompatible settings and may refuse an operation that cannot be validated safely. Converting a lossy file to a lossless format cannot restore quality that was already lost.

Supported writable NTFS, FAT32 and exFAT drives include USB sticks and external drives, subject to filesystem limits. Network audio can be opened and previewed, with Save As available for local copies. Tracksmith is a Windows x64 application; macOS is not currently supported.

Tracksmith is free for personal and commercial use under its freeware agreement, without limiting earlier MIT permissions or third-party licence rights. The agreement is available in Settings → About.

Tracksmith uses a local LGPL-licensed FFmpeg build for audio processing. Third-party notices, corresponding FFmpeg source and build instructions are available with applicable releases and through the application's About section.

## Planned roadmap

The ideas below are **plans, not promises or released features**. Priorities and version targets may change as development progresses. A feature appearing here does not guarantee it will ship in that version.

### 0.9.x — Redesign, optimisation and stable release preparation (in development)

- **0.9.0 — Audio Converter redesign (in development):** simplify conversion settings, improve the queue layout and introduce reusable custom conversion presets.
- **0.9.1 — Updates redesign:** improve update status, release notes history and recovery presentation.
- **0.9.2 — Filename Templates redesign:** improve template management, editing and live previews.
- **0.9.3 — Performance optimisation:** improve startup speed, resource usage and handling of large audio collections.
- **0.9.4 — Accessibility and polish:** improve keyboard navigation, accessibility, translations, responsive layouts and display scaling.
- **0.9.5 — Production readiness:** test supported Windows configurations, audit file safety, recovery, installation, updates, rollback and uninstallation, review third-party licences, investigate code signing and address remaining beta bugs.

### 1.0.0 — First stable Windows public release

- Finalise testing, packaging and polish for the first stable Windows release.
- Prioritise reliability, compatibility and a stable user experience.
- Continue regular updates for bug fixes and feature improvements.

### 1.0.0+ — Expanded audio toolkit (proposed)

| Potential tool | Purpose |
| --- | --- |
| Audio Analyser | Inspect audio properties, frequency spectrum, loudness, clipping and integrity; flag possible lossy-to-lossless transcodes. |
| Audio Normaliser | Adjust perceived loudness and gain while preventing clipping. |
| Audio Merger | Combine tracks, reorder them, add gaps and crossfade. |
| Audio Splitter | Split recordings, mixes and albums by timestamps or silence detection. |
| Audio Enhancer | Explore EQ, bass boost, noise reduction, fades, speed and pitch adjustments with preview. |
| Audio Library Manager | Find duplicates, incomplete metadata, missing artwork and damaged files; create playlists. |
| Audio Identifier | Identify unknown songs using acoustic fingerprinting and retrieve available metadata, subject to database access and terms. |
| Audio Separator | Separate vocals and instrumentals using local AI, with additional instrument stems as a possible later expansion. |

Other ideas include automatic BPM and musical key detection, automatic track numbering, artwork extraction, audio extraction from video, additional formats, optional community add-ons and app-wide themes.

The proposed Audio Separator would use free, locally processed AI with optional downloadable model packs, CPU fallback and GPU acceleration where supported. No paid AI credits, subscriptions or mandatory cloud processing would be required. Model and engine licences must be reviewed before distribution.

macOS compatibility may be reconsidered as a small exploratory idea after the stable Windows release. It is not a committed milestone and may be dropped entirely.

## Screenshots

Explore Tracksmith's Home screen, Audio Editor, Audio Converter and Settings using example audio files. These screenshots are from an earlier beta; the current interface includes newer File Management and localisation features. The converter image uses a fictional output path.

### Home
![Tracksmith Home screen](images/home.png)

### Audio Editor
![Tracksmith Audio Editor with metadata, artwork and waveform](images/audio-editor.png)

### Audio Converter
![Tracksmith Audio Converter with output settings and batch conversion preview](images/audio-converter.png)

### Settings
![Tracksmith General settings with startup page and accent colour options](images/settings.png)

This repository is for:
- Reporting bugs and unexpected behaviour
- Suggesting features and improvements
- Sharing general feedback about usability and the beta experience

**This repository is separate from the private Tracksmith source-code repository.** Tracksmith's application source code is not published here; corresponding third-party source materials are provided with applicable releases.

## Support Tracksmith

Enjoy using Tracksmith? Give this repository a ⭐ to help others discover it. You can also [report bugs or suggest features](https://github.com/GhostyBoi21/Tracksmith-Feedback/issues/new/choose), share the project with friends, or help test new beta releases. Feedback is welcome — no contribution or payment is required to use the app.

## Before submitting

1. Check the existing [open issues](https://github.com/GhostyBoi21/Tracksmith-Feedback/issues) to avoid creating a duplicate.
2. Choose the appropriate issue form: Bug report, Feature suggestion or General feedback.
3. Include your Tracksmith version and Windows version where relevant.
4. For bugs, include clear steps to reproduce the problem and what you expected to happen.
5. Screenshots can be attached to an issue. Please redact personal information first.

## Important privacy and safety notes

- Tracksmith is beta software. Bugs and unexpected behaviour are possible.
- Keep backups of important audio files and test using copies. Do not use your only copy of valuable music.
- **Do not upload private music/audio files, copyrighted material you do not have permission to share, personal information, passwords, licence keys, tokens, or unredacted diagnostic logs.**
- Screenshots and short, redacted logs are usually enough to explain a problem.
- Do not include private file paths, usernames or other identifying details unless essential; redact them where possible.
- Please do not report security vulnerabilities as public issues. Contact the maintainer privately instead.

## What happens after submission?

The maintainer will review reports, ask for more information if needed, and may apply labels such as severity or confirmed status. A reported issue is not automatically confirmed or scheduled for a particular release. When a fix is made, it will be tested and the issue may be linked to the relevant release before being closed.

Please be respectful and constructive. Thank you for helping improve Tracksmith!
