# Changelog

All notable changes to SmartAstro. Downloads: [Releases](../../releases).
Version numbers: `1.<month>.<year>` plus a letter for each further release of that month (for example 1.12.26b).

## 1.12.26f · December 2026

### New
- **Hubble Studio:** fine-tune the Hubble look step by step: palette, colours, structure and colour band. It opens from the Hubble look step after the stretch and leads through six steps: Lines (automatic), Palette, Structure, Target colours, Colour band and Finish. Each step starts with values measured from your picture, and the picture only changes when you click **Apply**. **Cancel** leaves everything as it was.
- **New colour path for SHO and dual-band pairs:** the colours move from the original towards gold, rust and blue in a more natural way. Small red nebulae are kept, blue only appears where there is more oxygen than sulphur, and bright areas are held back evenly in all colours. The slider **Colour path** (75 % by default) sets how far the colours go.
- **Structure** brings out the detail in the nebula, **Calm** smooths colour noise in dark areas.
- **Colour band:** set the width of rust, gold and blue with handles, or pick narrow, medium or wide. Colour edges stay soft, without grey.
- Switches for **SmartMask** and for removing a faint **S-II residual gradient**.
- **Blend In:** mix two snapshots with a soft transition, e.g. a punchy core into a calm sky. Save with optional signature and info box.
- **Workflow image:** optional grid, object names and scale, also in Auto Workflow.
- **StarNet:** new "Thorough" checkbox for leftover stars (takes much longer).

### Changed
- **Soft** now has 1.3 × colour by default. Who wants more raises the saturation. The menu item **Hubble look** is now called **Hubble Studio**.

### Improved
- GraXpert denoise is about twice as fast.
- Fine noise shows the expected time on slow PCs and offers a faster option.
- StarNet now runs once by default and shows its progress.
- Hue and saturation are available for every image, including galaxies and star clusters.
- Gentler automatic nebula transparency for filter images.
- Auto Workflow is easier to spot in the menu bar.
- **Remove green cast (SCNR)** is now skipped automatically for pictures made of two dual-band files or of separate Ha, O-III and S-II files. Green is hydrogen there, so the step would remove real signal. You can still run it by hand.

## 1.12.26e · December 2026

### New
- **One window for saving:** **Save result** and **Export** now start with the choice **What to save**: the full picture, before/after or the workflow picture, each with its own options.
- **Live preview when saving:** you see the picture as it will be saved, including size, JPG quality and labels.

### Improved
- **Already stretched pictures:** if a quick check finds that an opened picture is already stretched, SmartAstro asks, so it is not stretched twice. Linear pictures open without a question.
- **SmartStretch:** large galaxies that fill much of the picture, such as M 33, now fade softly into the dark sky. Before, their outer edge could look cut out.
- **Progress window for Remove gradient**, with expected time and **Cancel**.
- **Auto-Workflow:** before/after and workflow pictures are now named after the object, as in the **Output** menu. **Target folder …** now looks like a button.

### Changed
- The stretch tool **SmartMask-GHS** is now called **SmartStretch**. Existing projects and workflows still work.

### Fixed
- **Remove empty borders** and **Smart Crop** could leave small empty corners, especially in drizzled stacks. This is fixed, and single empty lines at the edge of a picture are cut off as well.
- After the disk had been full, a project could not be saved any more, even with free space again. Missing files are now written again.
- **Remove stars** without StarXTerminator and StarNet showed a misleading message. It now says which program is needed.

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
