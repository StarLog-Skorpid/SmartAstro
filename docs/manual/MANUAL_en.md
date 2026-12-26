<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · User Manual</h1>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md) · [PDF](../pdf/SmartAstro_Manual_EN.pdf)

<p align="center"><b>From the first start to the finished picture: every menu, every step, the Hubble Studio with its Expert mode, the Auto workflow and all outputs.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Contents

- [1. Getting started](#1-getting-started)
  - [1.1 What you need](#11-what-you-need)
  - [1.2 Which pictures you can open](#12-which-pictures-you-can-open)
  - [1.3 Your first picture in seven steps](#13-your-first-picture-in-seven-steps)
- [2. The program window](#2-the-program-window)
  - [2.1 Overview](#21-overview)
  - [2.2 Title bar](#22-title-bar)
  - [2.3 Phases and steps](#23-phases-and-steps)
  - [2.4 Options](#24-options)
  - [2.5 Picture and toolbars](#25-picture-and-toolbars)
  - [2.6 Snapshots](#26-snapshots)
  - [2.7 Comparing](#27-comparing)
- [3. The menus](#3-the-menus)
  - [3.1 File](#31-file)
  - [3.2 Output](#32-output)
  - [3.3 View](#33-view)
  - [3.4 Workflow](#34-workflow)
  - [3.5 Blend In, Auto workflow and YouTube](#35-blend-in-auto-workflow-and-youtube)
  - [3.6 Settings](#36-settings)
- [4. Phases and steps](#4-phases-and-steps)
  - [4.1 Phase Prepare](#41-phase-prepare)
  - [4.2 Phase Calibrate](#42-phase-calibrate)
  - [4.3 Phase Clarify](#43-phase-clarify)
  - [4.4 Phase Stretch](#44-phase-stretch)
  - [4.5 Phase Colour](#45-phase-colour)
  - [4.6 Phase Refine](#46-phase-refine)
- [5. The Hubble Studio](#5-the-hubble-studio)
  - [5.1 Three ways to the look](#51-three-ways-to-the-look)
  - [5.2 Simple mode](#52-simple-mode)
  - [5.3 The three checks](#53-the-three-checks)
  - [5.4 Expert mode](#54-expert-mode)
  - [5.5 The twelve palettes](#55-the-twelve-palettes)
  - [5.6 Good to know](#56-good-to-know)
- [6. The Auto workflow](#6-the-auto-workflow)
  - [6.1 Choosing pictures](#61-choosing-pictures)
  - [6.2 Setting the steps](#62-setting-the-steps)
  - [6.3 Choosing the output](#63-choosing-the-output)
  - [6.4 While it is working](#64-while-it-is-working)
  - [6.5 Your own workflows and the favourite](#65-your-own-workflows-and-the-favourite)
- [7. Saving your results](#7-saving-your-results)
  - [7.1 Export](#71-export)
  - [7.2 Labels](#72-labels)
  - [7.3 Workflow picture](#73-workflow-picture)
  - [7.4 Before/after](#74-beforeafter)
  - [7.5 Processing Clip](#75-processing-clip)
  - [7.6 Blend In](#76-blend-in)
- [8. Settings and care](#8-settings-and-care)
  - [8.1 External tools](#81-external-tools)
  - [8.2 Catalogues for working offline](#82-catalogues-for-working-offline)
  - [8.3 Language and updates](#83-language-and-updates)
  - [8.4 Projects and disk space](#84-projects-and-disk-space)
  - [8.5 Reporting a problem](#85-reporting-a-problem)
- [9. Help with problems](#9-help-with-problems)
- [10. Keyboard shortcuts](#10-keyboard-shortcuts)

---

## 1. Getting started

SmartAstro turns the stacked picture from your smart telescope into a finished astrophoto. The program leads you through the processing in six phases. Every step measures your picture and sets its own sliders, so a click on **Run** is often all you need. Your original picture is never changed.

### 1.1 What you need

<img src="../img/manual/en/first_found.jpg" align="right" width="385" alt="What you need">

SmartAstro is a single EXE file for Windows. There is nothing to install: put the file into a folder of its own and start it there. At the first start you choose your language. SmartAstro then looks on your PC for the programs it works with and shows what it has found.

- **GraXpert** (free) removes gradients, reduces noise and sharpens.
- **StarNet** (free) removes the stars so that you can work on the nebula on its own.
- **Cosmic Clarity** (free) sharpens and reduces noise.
- **SyQon** (free account) sharpens, reduces noise and removes stars.
- **RC Astro** (paid, not required) brings BlurXTerminator, NoiseXTerminator and StarXTerminator.

It is best to download at least GraXpert and StarNet before your first picture. Without StarNet, StarXTerminator or SyQon the stars cannot be removed. Chapter 8.1 shows how to set up and test the programs.

<br clear="right">

### 1.2 Which pictures you can open

SmartAstro reads FITS, XISF (PixInsight), TIFF, PNG and JPG. The best choice is the linear stack, just as the telescope or the stacking program saves it. Simply drag the files onto the window or use **File › Open image(s)**. SmartAstro recognises what belongs together and uses the stars to lay the files exactly on top of each other.

| What you open | What SmartAstro makes of it |
|---|---|
| **One file** | A colour picture or a dual-band picture. |
| **Two dual-band files** (Hα/OIII and SII/OIII) | One picture with real sulphur for the Hubble palette. |
| **Two or three single filters** (e.g. Ha, OIII, SII) | One colour picture made from the emission lines. |
| **Several stacks of the same object** | One picture with less noise. Stacks from the same device and filter count by their exposure time. |
| **The same galaxy without and with a dual-band filter** (e.g. Seestar IRCUT and LP) | The natural picture plus the red hydrogen regions from the second file (step **Add Hα colour**, chapter 4.2). |

<img src="../img/manual/en/filter_dialog.jpg" align="right" width="364" alt="Which pictures you can open">

After loading, SmartAstro asks for the **filter of the recording**. Usually the file already names it and you only confirm with **Yes, right**. The answer matters: it decides how the colours are calibrated and whether the Hubble look is offered.

<br clear="right">

### 1.3 Your first picture in seven steps

1. Drag your picture onto the window and confirm the filter.
2. The first step, **Crop**, is waiting on the left. Click **Run**.
3. Click **Next step →** to move on, step by step. **Run** computes a step, **Skip** leaves it out.
4. After **Stretch** the picture becomes bright and you see what is really in it.
5. For nebulae taken with a dual-band filter, choose your colours in the step **Hubble Studio**.
6. **Stars back** puts the stars back into the picture, then **Fine noise reduction** smooths the last bit of grain.
7. Click **Save result** at the top right.

> **In a hurry?** The button **Auto workflow** in the menu bar does all the steps by itself, for one picture or a whole folder (chapter 6).

<p align="center"><img src="../img/manual/en/start_page.jpg" width="614" alt="Your first picture in seven steps"><br><sub>The start page: drop a file, load a project or start the Auto workflow right away. Projects you used recently are listed below.</sub></p>

## 2. The program window

### 2.1 Overview

<p align="center"><img src="../img/manual/en/window_full.jpg" width="100%" alt="Overview"></p>

1. **Title bar** with the buttons for folder and projects and all menus.
2. **Phases:** the six stages of the processing.
3. **Steps** of the chosen phase.
4. **Options** of the chosen step.
5. **Picture** with the toolbars above it.
6. **Snapshots:** every computed step as a small picture.
7. **Save result**, and below it the buttons to flip and rotate.

### 2.2 Title bar

<p align="center"><img src="../img/manual/en/titlebar.jpg" width="100%" alt="Title bar"></p>

- **House:** choose the working folder. SmartAstro keeps all pictures and project data there.
- **Sheet:** clear everything and start again.
- **Disk** and **folder:** save the project and open a project.
- **Menus:** chapter 3 explains every entry.
- **Cup:** version, contact and support on Ko-fi.
- **Question mark:** quick guide, manual, video tutorial and licences.

### 2.3 Phases and steps

<img src="../img/manual/en/phases.jpg" align="right" width="385" alt="Phases and steps">

Each card stands for one phase. Its little constellation gains a star with every finished step. The number below shows how many steps are done. A click on a card shows its steps.

<br clear="right">

<img src="../img/manual/en/steplist.jpg" align="right" width="385" alt="Phases and steps">

In the step list a golden star means done and an empty star means open. Skipped steps are grey. You can move steps within their phase with the mouse. **+ Insert function** adds another step, for example a second **Reduce noise**.

Coloured marks show the way through the night: the sky starts in twilight blue and ends at dawn. So you always see where you are in the workflow.

<br clear="right">

### 2.4 Options

<img src="../img/manual/en/opt_localcontrast.jpg" align="right" width="343" alt="Options">

This is where you set the chosen step. The starting values are measured from your picture.

- **Tool**: when a step offers several methods, choose one here. **Compare all** computes all of them and shows them side by side.
- **Sliders:** **↺ Auto** takes a slider back to the measured value, **Recommended values** takes all of them back.
- **Live preview**: shows every change in the picture at once. It is only applied with **Run**.
- **Use SmartMask**: the step works only in the nebula or galaxy, the sky stays calm. **Mask strength** 1 is close around the object, 0 means the whole picture. **Show mask on the picture** makes the mask visible.
- **Run** computes the step and adds a snapshot.
- **Skip** leaves the step out, **↺** undoes it.
- **← Previous step** and **Next step →** only move on, nothing is computed.

If an external program is not set up yet, the tool shows **⚙ Set up path**. A click takes you straight to the settings.

<br clear="right">

### 2.5 Picture and toolbars

<p align="center"><img src="../img/manual/en/toolbars.jpg" width="100%" alt="Picture and toolbars"></p>

- **Fit** shows the whole picture, **100 %** one screen pixel per picture pixel. The mouse wheel zooms, dragging moves the picture.
- **A/B compare** and **To compare window** compare different states (chapter 2.7).
- **Info**, **Grid**, **Objects** and **Scale** show details on top of the picture. If the position in the sky is not known yet, SmartAstro finds it automatically.
- **Horizontal**, **Vertical** and **90°** flip and rotate the picture. All snapshots are turned along with it, so this takes a little longer late in the workflow.
- On the right you see the size of the picture and its state: **linear** (still dark, as it comes from stacking) or **stretched**.

### 2.6 Snapshots

<img src="../img/manual/en/snapbar.jpg" align="right" width="218" alt="Snapshots">

Every computed step is kept on the right as a snapshot, with a small picture, the tool and the values. Nothing gets lost and you can go back at any time.

- **Double-click:** back to this state. The step opens with the values used then. Later snapshots turn paler and stay until you run a step again.
- **Right-click › Use for A/B compare:** this snapshot becomes the "before" picture. A star marks it.
- **Right-click › To compare window:** opens the snapshot in a window of its own.
- **Right-click › Edit description:** your own words for the snapshot. They also appear on the workflow picture.
- **Add own picture**: did you edit the picture in another program in between? Bring it back here and go on at the same place.
- **Ctrl+Z** undoes the last step.

Snapshots are kept in the working folder. They stay for good when you save the project (chapter 8.4). Should SmartAstro ever end unexpectedly, it offers to continue where you were at the next start.

<br clear="right">

### 2.7 Comparing

<p align="center"><img src="../img/manual/en/ab_compare.jpg" width="48%" alt="Comparing"> <img src="../img/manual/en/layers_on.jpg" width="48%" alt="Comparing"><br><sub>Left: A/B compare between two states. Right: info, object names and scale on top of the picture</sub></p>

- **A/B compare** (Ctrl+B): a line divides the picture. On the left you see the marked "before" state, on the right the current one. Drag the line back and forth. A second line at the edge divides the picture the other way.
- **To compare window** (Ctrl+K): opens as many states as you like in windows of their own, also on a second screen. With **Linked** all windows zoom and move together.

## 3. The menus

### 3.1 File

<p align="center"><img src="../img/manual/en/menu_file.jpg" width="260" alt="File"></p>

| Entry | What it does |
|---|---|
| **New** | Clears everything, as after a new start. |
| **Open image(s)** | Opens one picture or several files that belong together. |
| **Save project** | Saves your work with all snapshots. |
| **Open project** | Opens a project and goes on exactly there. |
| **Show FITS header** | Shows the recording data from the FITS file. |
| **Clean up storage** | Finds old projects and frees space (chapter 8.4). |
| **Quit** | Closes SmartAstro and asks about saving first. |

### 3.2 Output

<p align="center"><img src="../img/manual/en/menu_output.jpg" width="260" alt="Output"></p>

| Entry | What it does |
|---|---|
| **Export** | Saves the picture shown as JPG, PNG, TIFF or FITS. |
| **Object labels** | Names of nebulae, galaxies and clusters in the picture. |
| **Signature** | Your name or logo in the picture. |
| **Info box** | A small box with the facts about the object. |
| **Workflow picture** | All steps as tiles in one picture. |
| **Before/after** | Stack and result side by side. |
| **Processing Clip** | The way to the finished picture as a short video. |

Chapter 7 explains all outputs.

### 3.3 View

<p align="center"><img src="../img/manual/en/menu_view.jpg" width="250" alt="View"></p>

| Entry | What it does |
|---|---|
| **To compare window** | Opens the state shown in a window of its own. |
| **A/B compare** | Switches the comparison of two states on or off. |
| **Fit**, **100 %** | Whole picture or full magnification. |
| **Flip horizontally**, **Flip vertically** | Flips the picture with all snapshots. |
| **Rotate 90° clockwise** | Rotates the picture with all snapshots. |
| **Toggle Tooltips on/off** | Short explanations under the mouse and in the options. |

### 3.4 Workflow

<p align="center"><img src="../img/manual/en/menu_workflow.jpg" width="250" alt="Workflow"></p>

| Entry | What it does |
|---|---|
| **Undo last step** | Takes back the step computed last. |
| **Save workflow** | Saves order, tools and values of the steps. |
| **Load workflow** | Loads a saved workflow. |
| **Manage workflows** | Set a favourite, load or delete workflows (chapter 6.5). |
| **Reset to default** | Back to the standard workflow. |

### 3.5 Blend In, Auto workflow and YouTube

These three entries are buttons and open directly.

- **Blend In** mixes two snapshots with a soft transition (chapter 7.6).
- **Auto workflow** processes one picture or a whole folder by itself (chapter 6).
- **YouTube** opens the channel with the video tutorials in your browser.

### 3.6 Settings

<p align="center"><img src="../img/manual/en/menu_settings.jpg" width="260" alt="Settings"></p>

| Entry | What it does |
|---|---|
| **External tools** | Find, test and set up external programs. |
| **Star catalogue (offline)** | Star catalogues for working without internet. |
| **Language** | Five languages, applied after a restart. |
| **Check for updates** | Looks for a new version. |
| **Report a problem** | Creates a file for a problem report. |
| **Open log file** | Opens the log of the program. |
| **Show log folder** | Shows the folder with the logs. |

You will find more in chapter 8.

## 4. Phases and steps

This chapter goes through all steps in the order of the standard workflow. Next to the text you see the options, with a real example below. The examples show the **North America Nebula (NGC 7000)** and **IC 410**, both taken with a dual-band filter, and the galaxies **M 51** and **M 33** as natural colour pictures.

### 4.1 Phase Prepare

This phase cleans up the stack. The picture is still linear, SmartAstro only brightens it for display.

#### 4.1.1 Crop

<img src="../img/manual/en/opt_crop.jpg" align="right" width="250" alt="Crop">

Cuts off the ragged borders left by stacking. Best as the first step so later steps are not disturbed by the borders.<br><i>Technical term: SmartCrop</i>

Stacking leaves areas at the edges with few frames and a lot of noise. Drag the frame by its handles or have it placed for you:

- **✦ Smart Crop** turns the picture so that the frame keeps as much as possible of the area with a good signal.
- **Remove empty borders** only cuts off the black borders.
- **Show noise** colours the noisy areas.
- **Angle** turns the picture by hand, **Aspect ratio** sets an aspect ratio.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_crop_1.jpg" width="48%" alt="Crop"> <img src="../img/manual/common/step_crop_2.jpg" width="48%" alt="Crop"><br><sub>Stack of IC 410 with ragged borders, and after Smart Crop</sub></p>

#### 4.1.2 Find position

<img src="../img/manual/en/opt_solve.jpg" align="right" width="302" alt="Find position">

Finds out which part of the sky is on the picture by comparing the stars with the Gaia catalogue. Colour calibration, object labels and the info box need it. Internet is only needed the first time for this part of the sky.<br><i>Technical term: Plate solving</i>

Normally **Run** is enough, the search takes a few seconds. SmartAstro then shows the coordinates, the field of view and the rotation. With the star catalogue from chapter 8.2 this also works without internet.

<br clear="right">

#### 4.1.3 Remove hot pixels

<img src="../img/manual/en/opt_cosmetic.jpg" align="right" width="302" alt="Remove hot pixels">

Finds single wrongly bright (hot, red) or too dark (cold, blue) pixels and replaces them by their surroundings. The values come from your picture; star cores are protected.<br><i>Technical term: Cosmetic Correction</i>

The diagram shows how many pixels stand out. The thresholds are measured from your picture. The lower the value, the more pixels are replaced. **Show in picture** marks the places that were found.

<br clear="right">

#### 4.1.4 Remove gradient

<img src="../img/manual/en/opt_gradient.jpg" align="right" width="302" alt="Remove gradient">

Removes light pollution and uneven brightness in the background, so the sky is equally dark everywhere.<br><i>Technical term: Background Extraction</i>

- **SmartGradient** knows where nebulae and galaxies are in the sky and leaves them alone. It needs no external program and is the right choice for most pictures.
- **GraXpert** is the alternative. **Smoothing** sets how soft the model of the background is.
- **Compare both** computes both and shows them side by side. A click chooses, **Take over** makes that variant the result.
- **Show gradient** shows what was removed. If you can see your nebula in it, it was too much.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_gradient_1.jpg" width="31%" alt="Remove gradient"> <img src="../img/manual/common/step_gradient_2.jpg" width="31%" alt="Remove gradient"> <img src="../img/manual/common/step_gradient_3.jpg" width="31%" alt="Remove gradient"><br><sub>North America Nebula: before, the removed gradient, after</sub></p>

#### 4.1.5 Neutralise background

<img src="../img/manual/en/opt_bgneutral.jpg" align="right" width="302" alt="Neutralise background">

Makes the sky background a neutral grey. Automatic: SmartAstro finds the darkest star-free sky areas itself (no rectangle needed) and matches the three colour channels there with an offset. Strength 100 % = fully neutral; less keeps some of the original sky tint.<br><i>Technical term: Background Neutralization</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_bgneutral_1.jpg" width="48%" alt="Neutralise background"> <img src="../img/manual/common/step_bgneutral_2.jpg" width="48%" alt="Neutralise background"><br><sub>M 51: before and after. The colours are boosted here to make the effect visible.</sub></p>

### 4.2 Phase Calibrate

#### 4.2.1 Colour calibration

<img src="../img/manual/en/opt_spcc.jpg" align="right" width="302" alt="Colour calibration">

Gives true colours: the brightness of every star in red, green and blue is compared with its measured Gaia spectrum, matching camera and filter. Afterwards a sun-like star is white and the sky neutral grey.<br><i>Technical term: SPCC</i>

SmartAstro reads camera and filter from the file. Check the choice if you used a filter of your own. For dual-band filters you can set the bandwidths in nanometres. **With a filter only the stars are calibrated. The nebula stays as it is**

The spectra of the stars come from the internet or from the local catalogue (chapter 8.2).

<br clear="right">

<p align="center"><img src="../img/manual/common/step_spcc_1.jpg" width="48%" alt="Colour calibration"> <img src="../img/manual/common/step_spcc_2.jpg" width="48%" alt="Colour calibration"><br><sub>M 51: before and after. The colours are boosted here to make the effect visible.</sub></p>

#### 4.2.2 Remove green cast

<img src="../img/manual/en/opt_scnr.jpg" align="right" width="302" alt="Remove green cast">

Removes a green cast. The strength is measured from the picture; usually far less than 1 is enough, otherwise the sky turns reddish.<br><i>Technical term: SCNR</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_scnr_1.jpg" width="48%" alt="Remove green cast"> <img src="../img/manual/common/step_scnr_2.jpg" width="48%" alt="Remove green cast"><br><sub>M 51: the green cast is gone, the spiral arms are bluish again.</sub></p>

#### 4.2.3 Add Hα colour

<img src="../img/manual/en/opt_halpha.jpg" align="right" width="302" alt="Add Hα colour">

Takes the red hydrogen regions of a galaxy from the picture with a dual band filter and adds them to the picture without that filter. Stars and sky keep their colour. 0.25 is gentle, 0.5 medium, 1 strong, 0 leaves the picture unchanged.<br><i>Technical term: Hα from a second file</i>

This step is meant for galaxies only. It is locked as long as only one file is open and is then simply skipped. This is how it works:

1. Open both stacks together, for example IRCUT and LP.
2. SmartAstro asks what you want to do. Choose **Add Hα colour**.
3. Process the natural picture as usual. This step adds the red regions.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_halpha_1.jpg" width="48%" alt="Add Hα colour"> <img src="../img/manual/common/step_halpha_2.jpg" width="48%" alt="Add Hα colour"><br><sub>M 33: the natural picture, and with added Hα</sub></p>

### 4.3 Phase Clarify

#### 4.3.1 Sharpen

<img src="../img/manual/en/opt_sharpen.jpg" align="right" width="302" alt="Sharpen">

Brings back details blurred by the air and the optics. Works best while the picture is still linear.<br><i>Technical term: Deconvolution</i>

**Find recommended values** tries several strengths on your picture and checks whether noise or dark rings around stars appear. **Manual** needs no external program. GraXpert has to load its sharpening models once, the button **⤓ Load models** explains how.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_sharpen_1.jpg" width="48%" alt="Sharpen"> <img src="../img/manual/common/step_sharpen_2.jpg" width="48%" alt="Sharpen"><br><sub>M 51: spiral arms and stars become finer.</sub></p>

#### 4.3.2 Reduce noise

<img src="../img/manual/en/opt_denoise.jpg" align="right" width="302" alt="Reduce noise">

Smooths the grainy noise, above all in the dark background. Too much makes the picture look like wax.<br><i>Technical term: Noise Reduction</i>

Here, too, **Find recommended values** measures how much your picture can take. **Colour** smooths the coloured noise separately from the brightness. Better leave a little grain: the last step, **Fine noise reduction**, tidies up later.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_denoise_1.jpg" width="48%" alt="Reduce noise"> <img src="../img/manual/common/step_denoise_2.jpg" width="48%" alt="Reduce noise"><br><sub>M 51: the colour noise in the sky disappears, the galaxy keeps its structure.</sub></p>

#### 4.3.3 Remove stars

<img src="../img/manual/en/opt_starless.jpg" align="right" width="302" alt="Remove stars">

Separates the stars from the nebula. The nebula can then be worked on more strongly; the stars come back at the end.<br><i>Technical term: Star Removal</i>

- **Show stars** and **Show star mask** show what was taken out.
- **Thorough (takes longer)** helps when stars are left over. The tool then works more carefully and takes much longer.
- **Compare all** computes all tools that are set up and shows them side by side.

> The free model of SyQon (Axiom Mini) can leave residues and false colours. Check the picture afterwards or use StarNet.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_starless_1.jpg" width="31%" alt="Remove stars"> <img src="../img/manual/common/step_starless_2.jpg" width="31%" alt="Remove stars"> <img src="../img/manual/common/step_starless_3.jpg" width="31%" alt="Remove stars"><br><sub>With stars, without stars, and the stars that were taken out</sub></p>

### 4.4 Phase Stretch

#### 4.4.1 Stretch

<img src="../img/manual/en/opt_stretch.jpg" align="right" width="302" alt="Stretch">

Makes the almost black raw picture visible by brightening its dark parts. The most important step.

Before the first stretch SmartAstro computes the **SmartMask**. It tells the program where your object is and where the sky is. This happens only once per picture and partly runs in the background beforehand.

- **SmartStretch** stretches object and sky separately and suits almost every picture.
- **Balanced stretch** and **Hybrid stretch** stretch evenly and look softer.
- **Midtone stretch** is the classic method.
- **Compare all** shows all four side by side.

The most important sliders of **SmartStretch**:

- **Strength**: Stretches the whole picture more (right) or less (left). 0 = measured from the picture.
- **Background brightness**: How bright the empty sky gets in the finished picture. The strip shows the real sky of your picture at every slider position. Applies to every stretch at once, also to “Compare all”. “Recommended values” gives each stretch its own value again.
- **Structure**: Right: more contrast where the object really has structure. Left: more even.
- **Brightness of the cores**: How bright the brightest parts of the object become. Left keeps more detail in the centre.
- **Colour in the object**: Right stronger, left calmer. The automatic setting keeps the picture from becoming garish.
- **Faint extensions**: Very faint parts that hang on the object (tidal tails, outer arms, a faint plume) are lifted gently as a smooth glow. The empty sky stays as it is. 0 = off.
- **Milky ground**: Lays the structures of SmartStretch on the soft, milky ground of the Hybrid stretch. Only the large-scale brightness comes from Hybrid; fine structures, colours and grain stay those of SmartStretch. 0 = off, 1 = ground fully as Hybrid.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Stretch"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Stretch"><br><sub>The North America Nebula without stars: linear (it really is this dark) and stretched</sub></p>

<p align="center"><img src="../img/manual/en/dock_stretch.jpg" width="650" alt="Stretch"><br><sub>The histogram below the picture: pull a column up and this range of brightness gets brighter. A double click resets it.</sub></p>

#### 4.4.2 Curves

<img src="../img/manual/en/opt_curves.jpg" align="right" width="302" alt="Curves">

Brightens nebula or galaxy or darkens the sky a little. The curve starts neutral and changes nothing. Five points sit at the distinctive places of your picture: sky, fine structures, object, bright structures and cores.

Point at one of the points and SmartAstro marks in the picture where it works. A double click resets the point. There are ready-made curves, too: **Soft**, **Strong**, **Dark sky** and **Brighter object**.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_curves_1.jpg" width="48%" alt="Curves"> <img src="../img/manual/common/step_curves_2.jpg" width="48%" alt="Curves"><br><sub>Before and after: a little more contrast, the sky stays calm.</sub></p>

### 4.5 Phase Colour

#### 4.5.1 Hubble Studio

<img src="../img/manual/en/opt_hubble.jpg" align="right" width="302" alt="Hubble Studio">

Hydrogen turns gold, oxygen blue, like in the well-known Hubble pictures. SmartAstro measures the picture and sets everything up to give the typical Hubble colours; you only pick the variant. In Hubble Studio you can adjust every step on its own: palette, structure, target colours and colour band. Made for dual-band and narrowband pictures.<br><i>Technical term: Hubble Palette</i>

This step is skipped for colour pictures without a filter. Chapter 5 explains everything about the Hubble Studio and its Expert mode.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="Hubble Studio"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="Hubble Studio"><br><sub>The red nebula turns gold and blue, here with the palette Soft.</sub></p>

#### 4.5.2 Colour shift

<img src="../img/manual/en/opt_colorshift.jpg" align="right" width="302" alt="Colour shift">

Turns single colours towards their neighbours without changing the brightness. It happens automatically only after the Hubble look. Pictures with natural colours stay unchanged.<br><i>Technical term: Selective Color</i>

Each slider turns one colour towards its neighbours. The colour strip shows where it goes. A strong yellow becomes orange, for example, or teal becomes blue.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_colorshift_1.jpg" width="48%" alt="Colour shift"> <img src="../img/manual/common/step_colorshift_2.jpg" width="48%" alt="Colour shift"><br><sub>Before and after with the automatic values</sub></p>

#### 4.5.3 Saturation

<img src="../img/manual/en/opt_saturation.jpg" align="right" width="302" alt="Saturation">

Makes the colours stronger or calmer, all together or every colour on its own.

**All colours** changes the whole picture, below it you set every colour on its own. Less is often more: colours that are too strong make gradients look restless.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_saturation_1.jpg" width="48%" alt="Saturation"> <img src="../img/manual/common/step_saturation_2.jpg" width="48%" alt="Saturation"><br><sub>Before and after with the automatic values</sub></p>

### 4.6 Phase Refine

The first three steps are gentle on purpose. The examples use stronger values so that you can see the effect clearly.

#### 4.6.1 Local contrast

<img src="../img/manual/en/opt_localcontrast.jpg" align="right" width="302" alt="Local contrast">

Makes structures in the nebula stand out more, without lifting the noise of the background.

- **Size of structures**: Left fine filaments, right large shapes.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_localcontrast_1.jpg" width="48%" alt="Local contrast"> <img src="../img/manual/common/step_localcontrast_2.jpg" width="48%" alt="Local contrast"><br><sub>Before and after with strength 0.80</sub></p>

#### 4.6.2 Remove veil

<img src="../img/manual/en/opt_veil.jpg" align="right" width="302" alt="Remove veil">

Takes a milky veil off the nebula and gives more depth.<br><i>Technical term: Veil</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_veil_1.jpg" width="48%" alt="Remove veil"> <img src="../img/manual/common/step_veil_2.jpg" width="48%" alt="Remove veil"><br><sub>Before and after with strength 0.70</sub></p>

#### 4.6.3 Nebula transparency

<img src="../img/manual/en/opt_transparency.jpg" align="right" width="302" alt="Nebula transparency">

Makes dense nebulae look more see-through, so layers inside can be seen better.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_transparency_1.jpg" width="48%" alt="Nebula transparency"> <img src="../img/manual/common/step_transparency_2.jpg" width="48%" alt="Nebula transparency"><br><sub>Before and after with strength 0.80</sub></p>

#### 4.6.4 Stars back

<img src="../img/manual/en/opt_stars.jpg" align="right" width="302" alt="Stars back">

Puts the stars back into the picture. You choose their size, brightness and colour.<br><i>Technical term: Recombine stars</i>

- **Star size**: Smaller: fine, discreet stars, the nebula stands out. Larger: faint stars become visible too.
- **Star sharpness**: Makes the edges of the stars slimmer, their centres stay equally bright. 0 = no sharpening. How far it may go is checked on the picture, so that no rings or dark halos appear.
- **Reduce halos**: Draws in the glow around bright stars, for example in pictures taken with an LP filter. The centres of the stars, nebulae and galaxies stay unchanged. No star gets darker than its surroundings, so no holes appear. 0 = off.

**Star brightness** and the three colour sliders change the brightness and colour of the stars. **No stars** leaves the picture starless, **Load stars** takes a star picture of your own.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stars_1.jpg" width="48%" alt="Stars back"> <img src="../img/manual/common/step_stars_2.jpg" width="48%" alt="Stars back"><br><sub>Without stars, and with the stars put back</sub></p>

#### 4.6.5 Fine noise reduction

<img src="../img/manual/en/opt_finedn.jpg" align="right" width="302" alt="Fine noise reduction">

Smooths the remaining grain in the stretched picture. Four AI models based on SCUNet work together, 0.25 is the usual strength. Computing takes one to three minutes depending on the picture, after that any other strength is there at once.<br><i>Technical term: SCUNet</i>

SmartAstro estimates the time before it starts. On slow PCs you can choose fewer than four AI networks, the difference is usually hard to see.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_finedn_1.jpg" width="48%" alt="Fine noise reduction"> <img src="../img/manual/common/step_finedn_2.jpg" width="48%" alt="Fine noise reduction"><br><sub>A strongly enlarged piece of sky: the remaining grain is smoothed.</sub></p>

## 5. The Hubble Studio

The Hubble look does not show what the eye would see, but which gases are glowing: hydrogen (Hα) and sulphur (S-II) in gold and rust, oxygen (O-III) in blue. You need a picture taken with a dual-band filter or single narrowband filters.

### 5.1 Three ways to the look

- **One click:** choose a palette in the step **Hubble Studio** and click **Run**. SmartAstro sets everything to match.
- **Simple:** **Open Hubble Studio** leads you through five steps with a few sliders.
- **Expert:** one click on the switch at the top of the studio. It offers twelve palettes and all settings in six steps.

<p align="center"><img src="../img/manual/en/studio_window.jpg" width="780" alt="Three ways to the look"><br><sub>The Hubble Studio in Simple mode. The picture shows every change at once.</sub></p>

The same rules apply everywhere in the studio:

- All sliders start at values measured from your picture. **↺ Auto** brings one value back, **All automatic** resets everything.
- You can go through the steps in order or click a card at the top directly.
- **Apply and go back** computes the look into the picture and adds a snapshot. Until then your picture stays unchanged.
- **Cancel** leaves the studio without changing anything.

### 5.2 Simple mode

<p align="center"><img src="../img/manual/en/st_lines.jpg" width="354" alt="Simple mode"> <img src="../img/manual/en/st_palette.jpg" width="266" alt="Simple mode"><br><sub>Lines and Palette</sub></p>

- **1 · Lines:** SmartAstro detects which lines are in the picture and subtracts the hydrogen light that has leaked into the oxygen channel. You also set the SmartMask here.
- **2 · Palette:** **Soft** (gentle gold and blue), **SHO** (classic), **HSO** (warmer), **Dynamic** (soft from orange to teal) or **Natural** (hydrogen red, oxygen blue).

<img src="../img/manual/en/st_targets.jpg" align="right" width="270" alt="Simple mode">

- **3 · Colours:** the exact hues of **Rust**, **Gold** and **Blue**. Below them is the **colour band**: drag the handles to make a colour wider or narrower, or choose **narrow**, **medium** or **wide**. Target colours and colour band act on **Soft** and **SHO**.
- **4 · Structure:** **Structure** brings out detail and edges, **Calm** smooths the colour noise in dark areas.
- **5 · Finish:** **Colour strength** for the whole look, plus three checks.

<br clear="right">

<p align="center"><img src="../img/manual/en/st_structure.jpg" width="52%" alt="Simple mode"> <img src="../img/manual/en/st_finish.jpg" width="43%" alt="Simple mode"><br><sub>Structure and Finish</sub></p>

### 5.3 The three checks

In the last step SmartAstro measures your picture, in both modes. A green dot means everything is fine. A yellow dot points to a weakness. Hover over it to see the measured value.

| Check | What to do when it turns yellow |
|---|---|
| **The lines have clearly different colours** | Go back to **Colours**: move gold and blue further apart or raise the colour strength. |
| **Noise stays calm** | Switch the SmartMask on, raise **Calm** or take structure and colour strength back. |
| **Bright cores keep their detail** | Take the structure back. In Expert mode the curve shape **Core protection** helps. |

The dots are a hint, not a ban. You can apply the look with a yellow dot, too.

### 5.4 Expert mode

<p align="center"><img src="../img/manual/en/expert_window.jpg" width="780" alt="Expert mode"><br><sub>Expert mode, step Palette</sub></p>

Expert mode is made for editing by hand. It takes over the palette from Simple mode and starts with recommended values. Change only what you don't like. In every step **SmartMask in this step** decides whether the sky stays protected.

#### 5.4.1 Step 1 · Lines

<img src="../img/manual/en/st_ex_lines.jpg" align="right" width="302" alt="Step 1 · Lines">

This is about the light itself, before any colours.

- **Boost O-III**: Factor on the oxygen, 1 = as measured.
- **Subtract Hα from O-III**: Hydrogen light that leaks into the oxygen channel. The recommendation is measured on your picture.
- **Hα structure in Hα**: Strengthens the detail in the hydrogen.
- **Hα structure in O-III**: Gives weak oxygen detail from the hydrogen.
- **Hα structure in S-II**: Gives weak sulphur detail from the hydrogen.
- **S-II from Hα (a)** and **S-II separation (b)**: if your picture has no measured sulphur, SmartAstro makes it up from hydrogen and oxygen. These sliders set how strong it is and how clearly it stands out. With real S-II data you get **Subtract Hα from S-II** and **Subtract S-II residual gradient** instead.

<br clear="right">

#### 5.4.2 Step 2 · Dynamics

<img src="../img/manual/en/st_ex_dynamics.jpg" align="right" width="302" alt="Step 2 · Dynamics">

How bright are the faint parts of a line compared with the cores? The curve shape sets the direction:

- **Gentle**: lifts faint parts softly, right for most pictures.
- **Shells**: brings out very faint shells strongly.
- **Linear**: changes the whole line evenly.
- **Core protection**: holds bright cores back so that they keep their detail.

- **O-III dynamics**: To the right, faint oxygen areas stand out more.
- **S-II dynamics**: To the right, faint sulphur areas stand out more.
- **O-III equalizer**: To the right the shell gets brighter, to the left the core.
- **Denoise O-III and S-II**: Smooths the noise in faint areas of both lines.

<br clear="right">

#### 5.4.3 Step 3 · Palette

<img src="../img/manual/en/st_ex_palette.jpg" align="right" width="302" alt="Step 3 · Palette">

There are twelve palettes to choose from. **Show all palettes** puts them side by side, computed from your own picture.

- **Red, green, blue:** how strong each colour channel is. The line it comes from is given in brackets. **Link red, green and blue** moves all three together.
- **Balance automatically**: measures the three lines in the nebula and brings them to the same strength.
- **View alone**: shows one colour channel only. This is just for looking.
- **Channel separation**: separates oxygen and hydrogen more clearly and makes the colours purer.
- **Hubble lookalike**: 1 gives the typical Hubble colours, 0 the pure mix.

<br clear="right">

#### 5.4.4 Step 4 · Colours

<img src="../img/manual/en/st_ex_colours.jpg" align="right" width="239" alt="Step 4 · Colours">

With **Soft** and **SHO** you find the target colours and the colour band here, as in Simple mode. In addition there are:

- **Magenta protection**: Takes back unwanted magenta. The recommendation depends on how much of it is in the nebula.
- **Shift magenta**: Turns magenta tones only: right towards red, left towards blue.
- **Colour of one line**: choose a line and change **Hue**, **Colour strength** and **Brightness** only where this line prevails.
- **Soft colour edges**: makes the transitions between the colour bands softer.

<br clear="right">

#### 5.4.5 Steps 5 and 6 · Brightness and Finish

<img src="../img/manual/en/st_ex_light.jpg" align="right" width="302" alt="Steps 5 and 6 · Brightness and Finish">

Normally the brightness stays as you stretched it. It can also come from a single line, the colours stay the same. Hα usually has the best detail and the least noise.

- **Share of this line**: 1 = brightness entirely from the line, 0 = as stretched.
- **Depth**: To the right the picture gets darker with more contrast, to the left brighter. 1 = unchanged.

In the last step you set **Colour strength**, **Calm** and **Strength of the look**. The three checks from chapter 5.3 are there as well.

<br clear="right">

### 5.5 The twelve palettes

<p align="center"><img src="../img/manual/en/all_palettes.jpg" width="100%" alt="The twelve palettes"><br><sub>All palettes, computed from the same picture. A click takes the palette over into the studio.</sub></p>

| Palette | Red · green · blue | Effect |
|---|---|---|
| **Soft** | as SHO | Gentle gold and blue tones, good for almost any nebula |
| **SHO** | S-II · Hα · O-III | The classic Hubble look |
| **HSO** | Hα · S-II · O-III | Like SHO, but warmer |
| **Dynamic** | mixed | Soft from orange to teal, depending on the place in the picture |
| **Natural** | mixed | Hydrogen reddish, oxygen blue |
| **Natural Gold** | mixed | Like Natural, with golden sulphur |
| **HOO** | Hα · O-III · O-III | Red and teal, ideal for dual-band pictures |
| **OSH, OHS, OHH** | O-III first | Blue and teal moods for experimenting |
| **HOS, HSS** | Hα first | Red as the main tone, with S-II in blue |

### 5.6 Good to know

- Expert values are saved with your **project**. They are not used in workflow files or in the Auto workflow, because they only fit this one picture.
- Very small objects such as the Ring Nebula can turn grey in **Simple** mode with the SHO palette if S-II was recorded separately. Use **Expert** mode or the palette **Soft** for them.
- The hue is not quite to your taste yet? The steps **Colour shift** and **Saturation** come right afterwards.

## 6. The Auto workflow

The Auto workflow processes one picture or a whole folder by itself. It uses the same functions as the main window and measures the values again for every picture.

<p align="center"><img src="../img/manual/en/auto_dialog.jpg" width="718" alt="The Auto workflow"><br><sub>Three pictures from five files: the three filter files of M 16 become one picture.</sub></p>

### 6.1 Choosing pictures

- **Current file**: goes on with the picture that is open right now. Steps that are already done stay switched off.
- **Choose files** and **Choose folder**: for new pictures. Files that belong together are recognised and shown as one picture. For several stacks or nights you can choose whether they are processed together or one by one.
- **Filter:** check the column on the right. Files marked in gold name no known filter, SmartAstro has guessed there.

### 6.2 Setting the steps

<img src="../img/manual/en/auto_steps.jpg" align="right" width="458" alt="Setting the steps">

- **Recommended settings**: everything as SmartAstro suggests.
- **Last settings**: as at the last start.
- **Favourite**: appears once you have set a favourite.
- **Open settings**: shows the whole list of steps. Switch steps on and off, choose tools and click **Recommended values** to set values of your own.

A tick at a slider means: this value counts for all pictures. Without a tick it is measured again for every picture. SmartAstro leaves out steps a picture does not need.

<br clear="right">

### 6.3 Choosing the output

- **Format, size and quality** as in the export. The default is JPG in full resolution with quality 100.
- **In the picture:** object names, signature and info box.
- **Also:** a FITS file, the workflow picture and a before/after picture.
- **Keep all in-between steps**: saves every picture as a project with all snapshots. You can go on editing it by hand afterwards.

The results go into the folder **SmartAstro Results** next to your pictures. **Target folder** changes the place. Below, SmartAstro estimates time and disk space.

### 6.4 While it is working

A list shows which picture is being processed, what is finished and what was left out. **Stop** halts after the current step. At the end **Open folder** takes you straight to the results.

### 6.5 Your own workflows and the favourite

<img src="../img/manual/en/workflow_dialog.jpg" align="right" width="406" alt="Your own workflows and the favourite">

You can save two things: the workflow of the main window (**Workflow › Save workflow**) and the settings of the Auto workflow (**Save Auto-Workflow**). Both are kept in the same folder, which you can set with **Choose folder**.

Under **Workflow › Manage workflows** you turn one of them into the **favourite** with **Make favourite**. Every new picture and the Auto workflow then start with it. **Reset favourite** brings the standard back, the saved file stays.

<br clear="right">

## 7. Saving your results

### 7.1 Export

<img src="../img/manual/en/export_dialog.jpg" align="right" width="478" alt="Export">

**Save result** or **Ctrl+E** saves the picture you see at the moment. The preview shows exactly what goes into the file.

- **JPG** is small and readable everywhere, ideal for sharing.
- **PNG** and **TIFF** save 16 bits without loss, for printing or picture editing.
- **FITS** is made for other astronomy programs: with sky coordinates and always without labels.
- **Size**: full resolution or smaller, for example for forums, Full HD or Instagram.
- **In the picture**: object names, grid, scale, signature and info box.

If the stars are not back in the picture yet, SmartAstro points this out before saving.

<br clear="right">

### 7.2 Labels

<p align="center"><img src="../img/manual/en/deco_objects.jpg" width="37%" alt="Labels"> <img src="../img/manual/en/deco_sign.jpg" width="34%" alt="Labels"> <img src="../img/manual/en/deco_info.jpg" width="24%" alt="Labels"><br><sub>Objects, Signature and Info box</sub></p>

- **Objects:** names nebulae, galaxies and star clusters. Choose style, number, text size and colour. **Star chart (colour by type)** colours them by type.
- **Signature:** your name or a logo, with font, position, size and opacity.
- **Info box:** SmartAstro fills in name, catalogue numbers, distance, device and exposure by itself. Every line can be changed or switched off. If the object is not recognised, type for example M 51 into the field **Name**.

These settings count for all outputs and for the Auto workflow. In the windows for export and Blend In you open them with **Open Labels settings**.

### 7.3 Workflow picture

<img src="../img/manual/en/poster_dialog.jpg" align="right" width="478" alt="Workflow picture">

The workflow picture shows the whole way from the stack to the result, step by step as tiles.

- Title, second line and your name can be chosen freely.
- **Show these steps**: untick the steps you don't want to show.
- **Show the result large below**: the finished picture large below the tiles, with grid, object names and scale if you like.
- **Choose the cut-out in the picture**: all tiles then show exactly this part. This pays off with small objects.

<br clear="right">

### 7.4 Before/after

<img src="../img/manual/en/beforeafter_dialog.jpg" align="right" width="478" alt="Before/after">

The stack on the left, your result on the right, showing the same part of the sky.

- **Picture format**: **16:9** for the web and Facebook, **1:1** for Instagram, **4:5** for Reddit and phones (here one picture is above the other) or the whole picture.
- **Choose the cut-out in the picture**: set the area shown yourself.
- **Show in the after picture**: object names, signature and info box.

<br clear="right">

### 7.5 Processing Clip

<img src="../img/manual/en/clip_dialog.jpg" align="right" width="478" alt="Processing Clip">

The Processing Clip shows your processing as a short video. The steps melt softly into each other.

- **Show these steps**: at least two steps.
- **Show the names of the steps**: the name of every step appears at the bottom left of the picture.
- **Length**: 6 to 14 seconds.
- **MP4 (video)**: all colours, small file, good for Reddit, YouTube, Instagram and Facebook.
- **GIF (animation)**: plays endlessly everywhere, but has fewer colours and gets much larger.

<br clear="right">

### 7.6 Blend In

<p align="center"><img src="../img/manual/en/blend_dialog.jpg" width="666" alt="Blend In"><br><sub>The processed core of the nebula (A) in the calmer version after stretching (B), with a circular transition</sub></p>

**Blend In** mixes two snapshots into a new picture. You can place a strongly processed nebula core into a calm sky, for example, or let natural colours flow into the Hubble look.

1. **Pictures:** choose picture A and picture B. **Swap A and B** exchanges them.
2. **Direction:** the transition comes from one side, from a corner or as a circle around a point.
3. **Transition:** drag the line right in the picture or use the sliders **Position**, **Soft edge**, **Strength** and **Balance B ↔ A**.
4. **View:** check the blend, each picture on its own or the mask.
5. **Output:** save as JPG, PNG or TIFF, with signature and info box if you like.

Your snapshots stay unchanged. If you want to go on working with the blend, bring it into the snapshot bar with **Add own picture**.

## 8. Settings and care

### 8.1 External tools

<img src="../img/manual/en/tools_dialog.jpg" align="right" width="458" alt="External tools">

**Settings › External tools** shows all programs SmartAstro works with.

- **Search** finds an installed program by itself. With **…** you choose the file by hand.
- **Test** processes a small test picture. If you see a green tick afterwards, everything works.
- **Download** opens the maker's page.
- **GraXpert runs on:** **Automatic** uses the graphics card and changes to the processor if there are problems. **Graphics card** tries again after a failure.
- **SyQon:** start SyQon Studio once and sign in so that it loads its AI models.

<br clear="right">

### 8.2 Catalogues for working offline

<p align="center"><img src="../img/manual/en/catalog_dialog.jpg" width="395" alt="Catalogues for working offline"></p>

Both catalogues are optional. Without them SmartAstro gets the data it needs for each field from the internet.

| Catalogue | Used for | Size |
|---|---|---|
| **Star catalogue** | **Find position** | about 1.1 GB |
| **Spectra catalogue** | **Colour calibration** | 20.9 GB in 48 parts |

The download runs in the background. You can cancel it and continue later. With the spectra catalogue every finished part is used at once. The files are kept in the SmartAstro folder under `catalog`.

### 8.3 Language and updates

<img src="../img/manual/en/update_dialog.jpg" align="right" width="364" alt="Language and updates">

SmartAstro speaks English, German, Spanish, French and Chinese. You change the language under **Settings › Language**.

Once a day SmartAstro looks for a new version when it starts and shows what has changed. To update, simply replace the old EXE with the new one. Projects, workflows and settings stay.

<br clear="right">

### 8.4 Projects and disk space

A project holds all snapshots in full quality, so it easily takes one to four gigabytes. **File › Clean up storage** lists all projects in the working folder with their size:

- **Delete in-between steps**: only the first and the last picture stay as FITS. The project can no longer be opened afterwards.
- **Delete completely**: the whole project goes to the recycle bin.

Your original pictures are never touched. SmartAstro reminds you at the start when projects take up a lot of space. You can switch this reminder off. To change the working folder, for example to a larger drive, use the **house** in the title bar.

### 8.5 Reporting a problem

**Settings › Report a problem** creates a text file with details about your PC and the log of the program. Send it to the e-mail address shown and briefly explain what happened. Nothing is sent by itself. The file contains no pictures, no user name and no names of your folders. File names can appear in it, and you can open and read it first.

## 9. Help with problems

| What you see | What helps |
|---|---|
| **The picture is almost black.** | This is normal until the step **Stretch**. SmartAstro brightens it for display, the data stay linear. |
| **The Hubble look is skipped.** | It needs a dual-band or narrowband filter. Check the filter in the step **Colour calibration**. |
| **Add Hα colour is locked.** | The step needs two files of the same galaxy, without and with a dual-band filter. Open both together. |
| **The position is not found.** | Check the internet connection or download the star catalogue. Remove the stars only afterwards. |
| **Stars are left after Remove stars.** | Tick **Thorough (takes longer)** or compare with another tool. |
| **The sky is blotchy or colourful.** | Switch the SmartMask on and take the saturation back. In the Hubble Studio **Calm** helps. |
| **Cores are burnt out.** | In the step **Stretch**, take the slider **Brightness of the cores** back. |
| **A step takes very long.** | Without a fast graphics card the AI tools run on the processor. SmartAstro shows how far it is. **Test** in the settings shows whether the program works. |
| **A yellow dot in the Hubble Studio.** | Hover over it and look it up in chapter 5.3. |
| **SmartAstro ended unexpectedly.** | Start it again and click **Continue**. Your steps are still there. |

## 10. Keyboard shortcuts

| Keys | Function | Keys | Function |
|---|---|---|---|
| `Ctrl+N` | **New** | `Ctrl+K` | **To compare window** |
| `Ctrl+O` | **Open image(s)** | `Ctrl+B` | **A/B compare** |
| `Ctrl+S` | **Save project** | `Ctrl+0` | **Fit** |
| `Ctrl+L` | **Open project** | `Ctrl+1` | **100 %** |
| `Ctrl+Q` | **Quit** | `Ctrl+Z` | **Undo last step** |
| `Ctrl+E` | **Export** |  |  |

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>Clear skies from SmartAstro! This is IC 410, the Tadpoles, processed with the Auto workflow.</sub></p>

