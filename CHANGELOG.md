# Changelog

All notable changes to SmartAstro. Downloads: [Releases](../../releases).
Version numbers: `1.<month>.<year>` plus a letter for each further release of that month (for example 1.12.26b).

## 1.12.26d · December 2026

### New
- **Combine several stacks:** stacks of the same object, even from different telescopes, are detected, aligned on the stars and merged into one picture.
- **Auto-Workflow from the current picture:** the new button **Current file** continues with the open picture. Steps up to this point are already unticked.
- **Progress window** for Sharpening, Denoise, Fine noise reduction and Stretch, with progress, expected time and **Cancel**.
- **Crash recovery and recent projects:** after a crash, the start page offers to continue where you left off. It also lists your latest projects.
- **Add own picture** below the snapshots, and **Edit description** by right-click.
- **Help menu ("?"):** Quick Guide, User Manual and video tutorials in the language of the program.

### Improved
- **StarNet** leaves far fewer coloured star remnants when the background is not neutral yet.
- **GraXpert sharpening:** if its AI models are missing, SmartAstro now shows how to load them (GraXpert 3.1 or newer).
- **First start:** clear recommendation to install the external tools before editing the first picture.
- **Annotation:** object names no longer overlap each other.

### Changed
- **Compare all** was removed from Sharpening and Denoise because it took too long. It is still available in the other steps.

### Fixed
- The **Compare all** window could be taller than the screen, so its lower edge and buttons were cut off.
- The total exposure time of some Seestar stacks was read incorrectly.
- An error in the live preview of Stretch that could occur while a calculation was running.

## 1.12.26b · December 2026

### New
- **Offline star catalogue (optional):** the local Gaia DR3 star catalogue can be downloaded once (about 1.1 GB) under
  **Settings › Star catalogue (offline)** or directly in the step **Find position**. Finding the position is then faster and works without internet.
  The download can be cancelled and continued later.
- **Log file for support:** **Settings › Open log file** and **Show log folder**. Please attach the log file to bug reports.
- **Documentation:** Quick Guide and User Manual in English, German, Spanish, French and Chinese, as web pages and PDFs (folder [docs](docs/README.md)).
- **Video tutorials** in five languages (see the [README](README.md#video-tutorials)).

### Fixed
- Symbols in the options (↺, ●, ○, ⓘ) were shown as garbled characters.

## 1.12.26a · December 2026

- First public release.
