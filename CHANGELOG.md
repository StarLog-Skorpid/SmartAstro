# Changelog

All notable changes to SmartAstro. Downloads: [Releases](../../releases).
Version numbers: `1.<month>.<year>` plus a letter for each further release of that month (for example 1.12.26b).

## 1.12.26s · January 2027

### New
- **Fine structure in SmartStretch:** spiral arms, dust lanes and filaments keep more of their contrast when the picture is stretched. The large-scale brightness stays almost the same, and the sky does not get more grain. The new slider **Fine structure** is set to 0.80, also in the Auto workflow. Go up to 1.00 for more, or down to 0 for the result as before. How much you see depends on the picture: a lot in M 42 and Andromeda, hardly anything in faint, noisy galaxies.

### Improved
- **Manual sharpening:** bright parts of galaxies and nebulae are now sharpened too. Before, SmartAstro often took them for stars and left them out. Real stars stay protected, also small ones inside a nebula. The automatic strength is now 1.0 at most; by hand you can still go up to 2.0.
- **Object names:** SmartAstro now knows 347 objects and regions of the sky without internet, under almost 3,000 names and spellings in English, German, Spanish, French and Chinese. Many labels have better names.
- **YouTube button:** it now opens the playlist with the videos in your language.

### Fixed
- **SmartGradient and Andromeda:** in some pictures, SmartGradient removed the glow of the galaxy together with the gradient. This happened with faulty sky maps in the cache, or if the position in the sky was missing. SmartGradient now skips such maps, and without a position it protects the object when too much of its light would be lost.
- **Incomplete position in the file:** SmartAstro now searches for the position again instead of using wrong values.
- **Wrong positions of names:** "Flame Nebula", "Cocoon Galaxy" and "Lobster Nebula" led to the wrong object. The labels of Sh2-129, Ou4, Sh2-104, Sh2-105, Sh2-206 and Melotte 72 were in the wrong place.

### Good to know
- SmartStretch takes about 1 to 5 seconds longer. SmartGradient takes about twice as long if it has to protect an object without a position.
- Saved projects can look slightly different when they are calculated again, if they use manual sharpening or the automatic values of SmartStretch. If you changed the SmartStretch sliders yourself, **Fine structure** stays at 0 there.

## 1.12.26r · December 2026

### New
- **Add Hα colour for nebulae:** this step now also works with two stacks of the same nebula, one without and one with a dual-band filter. Before, it was only for galaxies. SmartAstro asks the same question as for galaxies, also in the Auto workflow. Stars and sky keep their colour, and the default is still a gentle 0.25.
- **Speed test:** under **Settings › Speed test**, SmartAstro measures in one minute at most how fast your computer is with the programs you have set up. The Auto workflow then shows before the start how long it will probably take, and the remaining time while it runs. SmartAstro asks you only once. The results stay on your computer.
- **Object name:** if a file does not say where in the sky it was taken, you can now type what it shows, for example M 31 or NGC 6888. The field is in **Find position** and in the colour calibration. It also appears if the search has failed.

### Improved
- **SmartGradient and SmartMask are faster:** on my PC, SmartMask needs about half the time and SmartGradient about 20 to 50 % less, depending on the picture. Both use the graphics card where it helps, and several processor cores. The result is exactly the same as before in all my test pictures. If something does not work on your computer, and on small computers from the start, SmartAstro calculates as before.
- **DWARF mini, DWARF 3 and Draco:** the colour calibration now sets the official bandwidths of the built-in dual-band filter by itself. The Draco filters "Astro" and "VIS" are recognised as broadband.
- **SmartStretch:** at 1.00, **Mask smaller / larger** now covers the whole picture without leaving anything out. Up to 0.75 nothing changes, so the default stays the same.
- **Find position** also knows common Sharpless numbers such as Sh2-155 without internet.

### Fixed
- **Bandwidth sliders in the colour calibration** only had an effect after you had changed the filter. Now they always work.
- **Folders without write permission:** SmartAstro now also works from folders where Windows does not allow writing, such as C:\Program Files. Before, projects could not be saved there. Projects, workflows, catalogues and the cache are then kept in a SmartAstro folder in your user folder, and SmartAstro tells you once where that is.
- **Check for updates** failed on some Windows PCs because of an old, expired certificate stored in Windows. If SmartAstro did not tell you about new versions, please download this one once by hand.

### Good to know
- With the mask at 1.00 the sky is stretched too, so it shows more grain. This suits nebulae that fill the picture better than galaxies.
- Saved projects with a mask value above 0.75 can look slightly different when they are calculated again.

## 1.12.26q · December 2026

### Improved
- **Stacks with single pixels above 1:** some 32-bit FITS stacks, for example from Siril, contain a few star cores brighter than 1. SmartAstro can now handle such files too. Before, the picture came out almost black.

## 1.12.26p · December 2026

### New
- **Expert mode in the Hubble Studio:** a switch at the top changes between **Simple** and **Expert**. SmartAstro always starts in Simple, which works as before. Expert is for editing by hand and has six steps: Lines, Dynamics, Palette, Colours, Brightness and Finish.
- **Start values measured on your picture:** every slider in Expert starts at a value recommended for your picture. Change only what you like; **Auto** brings the recommended value back.
- **12 palettes** in Expert: Soft, SHO, HSO, Dynamic and Natural, plus the new Natural Gold, HOO, OSH, OHS, OHH, HOS and HSS. **Show all palettes** puts all twelve side by side, computed from your own picture.
- **More control over the colours:** strength of red, green and blue (linked if you like), a view of a single channel, automatic balance, hue, colour strength and brightness for each line, and protection against magenta. Soft and SHO also have the target colours rust, gold and blue and the colour band.
- **SmartMask in every step:** it keeps colour noise out of the sky and can be switched on or off for each step of Expert.

### Improved
- **The three checks in the last step** of the Hubble Studio now really measure your picture, in Simple and in Expert: are the colours of the lines clearly different, does the sky stay calm, do bright cores keep their detail? A dot turns yellow when something is really off. Hover over it to see the measured value.

### Good to know
- The Auto workflow gives the same results as before. Expert settings are saved in your project, but not in workflow files.
- **Very small objects** such as the Ring Nebula can turn grey in Simple with the SHO palette if S-II was recorded separately. Use Expert or the Soft palette for them.

## 1.12.26o · December 2026

### Improved
- **Add Hα colour:** the Hα blending has been refined a little further, based on user feedback.
- **Fine noise reduction:** made it faster, around 50 % (if your graphics card supports it).
- **SmartMask:** the mask is now calculated partly in the background, so the Stretching menu loads faster.

## 1.12.26n · December 2026

### New
- **Add Hα colour** for galaxies: open two stacks of the same galaxy together, one without and one with a dual-band filter (for example Seestar IRCUT and LP). SmartAstro works on the natural picture and adds the red star-forming regions from the other file. A slider sets the strength; the default is gentle. The step is in **Calibrate** and is greyed out and skipped if only one file is open. Nebulae are left out. In the Auto workflow you choose for each pair whether it becomes one picture or each file is processed on its own.
- **PixInsight files (XISF)** can now be opened everywhere FITS files can: one or several files, drag and drop, your own stars and the Auto workflow. Saving stays in FITS, TIFF, PNG or JPG.
- **Processing Clip** in the **Output** menu shows the way from the stack to the finished picture as a short clip with smooth transitions. Save it as MP4 (default) or GIF, 6 to 14 seconds long, with the names of the steps if you like.
- **Star sharpness:** a new slider when the stars are put back makes them slightly slimmer. SmartAstro checks the picture and limits the strength, so that no rings or dark halos appear.
- **Reduce halos:** a second new slider gently draws in the glow around bright stars, for example in pictures taken with an LP filter. No star gets darker than its surroundings.
- **Report a problem** in the **Settings** menu creates a text file with the log and details about your PC, which you can send me by email. It contains no pictures, and nothing is sent automatically.

### Improved
- **Fine noise reduction** and **SmartGradient** are up to about 3 times as fast, with practically the same result. The gain is smaller for very large pictures and on computers without a fast graphics card.
- **Averaging several stacks:** stacks taken with the same telescope and filter now count by their exposure time, so 10 hours and 1 hour are weighted 10 : 1. In all other cases, or if the exposure time is missing in the file, the measured noise decides.
- **Translations:** 73 texts that were still fixed in English or German, mostly messages, are now translated into all five languages.

### Fixed
- **Averaged IRCUT and LP stacks of a galaxy** are now treated as a picture without a filter. Before, they could get the Hubble look by mistake.

## 1.12.26m · December 2026

### New
- **One favourite for everything:** a normal workflow or an Auto workflow can now be your favourite. Every new picture and the Auto workflow start with it. **Reset favourite** goes back to the standard.
- **Choose folder** when you save, load or manage workflows. All three windows use the same folder, and SmartAstro remembers it.

### Changed
- The standard folders for results, projects and workflows are now named in your language. Existing folders stay as they are.

### Fixed
- Problems with saving workflows and using them as favourite are solved. Saved Auto workflows now also appear in **Manage workflows**.

## 1.12.26l · December 2026

### New
- **YouTube button:** a direct link to the channel with the tutorials, which are available in all five languages.

## 1.12.26k · December 2026

### New
- **SyQon notice:** when you choose SyQon for star removal, a short notice explains what to expect and **Don't show again** turns it off.
- **Open Labels settings** is now available in **Export** and in **Blend In**.

### Improved
- **Filter choice** is now detected right away.
- **Blend In:** the lines now move live in the preview while you change the settings.
- **Next step** now passes over switched-off steps, like the Hubble look for files without a set filter. You can still open them by hand.
- **Info box and signature** can now be added right after a picture is loaded.

### Changed
- **New default for saving:** JPG, full resolution, quality 100. A choice you saved yourself is kept.

## 1.12.26j · December 2026

### Fixed
- **Older computers:** after one failed attempt on the graphics card (GPU), the GPU could stay blocked for all later edits, because the failure was wrongly saved. This is fixed, so SmartAstro should run faster again on older systems.

### Known issue
- **SyQon star removal** can still leave a colourful mess. A fix is in progress.

## 1.12.26i · December 2026

### New
- **SyQon** can now be used for deconvolution, denoise and star removal.
- **Gaia DR3 XP spectra** can be downloaded for even faster offline colour calibration (SPCC).

### Changed
- **No automatic star removal before stretching** any more. SmartAstro now only shows a warning.
- **Daily check for updates.** You can turn it off in the settings (not recommended).
- **Folders with "…_SmartAstro" files:** before, such folders were always skipped so the same data was not processed twice. Now a folder is only skipped if it holds both original and already processed files. A folder with only "…_SmartAstro" files can be processed normally.
- The clean-up after StarXTerminator and StarNet (see 1.12.26h) had a bug and is switched off for now. It will come back once it is fixed.

## 1.12.26h · December 2026

### New
- **Clean-up after StarXTerminator:** a new step removes left-over spots, especially around bright stars. It is not perfect yet, and more improvements are coming. If odd spots remain, compare with the StarNet result.
- **"Reddit" format** for before/after pictures, made for smartphones.
- **Flip and rotate.** This can take longer late in the workflow, because all snapshots are recalculated to match the new orientation.

### Improved
- Object names in the workflow picture now follow the settings of the **Object names** dialog.

### Changed
- **Fine noise reduction** now comes after reuniting the stars in the standard workflow. You can still change the order as you like.

### Fixed
- **Plate solving** could cause problems when run twice.

## 1.12.26g · December 2026

### Improved
- **GraXpert sharpening** is now gentler on stars and leaves less coloured stars. More improvements will follow after further testing.

### Changed
- **StarXTerminator** tile overlap raised from 0.2 to 0.4. Automatic detection of the best value will come in one of the next updates.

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
