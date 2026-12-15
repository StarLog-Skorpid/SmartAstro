<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · User Manual</h1>

<p align="center"><b>Every menu, every phase, every step and every slider of SmartAstro explained.</b><br><sub>SmartAstro 1.12.26a</sub></p>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md)

---

## Contents

- [1. The program window](#1-the-program-window)
  - [1.1 Title bar](#11-title-bar)
  - [1.2 Menu bar](#12-menu-bar)
- [2. The main window](#2-the-main-window)
  - [2.1 Phases](#21-phases)
  - [2.2 Step list](#22-step-list)
  - [2.3 Options](#23-options)
  - [2.4 Picture area and toolbars](#24-picture-area-and-toolbars)
  - [2.5 Snapshot bar](#25-snapshot-bar)
- [3. Phases and steps](#3-phases-and-steps)
  - [3.1 Phase Prepare](#31-phase-prepare)
  - [3.2 Phase Calibrate](#32-phase-calibrate)
  - [3.3 Phase Clarify](#33-phase-clarify)
  - [3.4 Phase Stretch](#34-phase-stretch)
  - [3.5 Phase Colour](#35-phase-colour)
  - [3.6 Phase Refine](#36-phase-refine)
- [4. Auto workflow](#4-auto-workflow)
- [5. Output menu](#5-output-menu)
  - [5.1 Export](#51-export)
  - [5.2 Object labels](#52-object-labels)
  - [5.3 Signature](#53-signature)
  - [5.4 Info box](#54-info-box)
  - [5.5 Workflow picture](#55-workflow-picture)
  - [5.6 Before/after](#56-beforeafter)
- [6. Snapshots](#6-snapshots)
- [7. Keyboard shortcuts](#7-keyboard-shortcuts)

---


## 1. The program window

The SmartAstro window has four areas: the title bar with the menus at the top, the column with phases, steps and options on the left, the picture in the middle and the snapshots on the right.

<p align="center"><img src="../img/en/window_full.jpg" alt="The program window"></p>


### 1.1 Title bar

<p align="center"><img src="../img/en/titlebar.png" alt="Title bar"></p>

- **House**: choose the working folder in which SmartAstro keeps pictures and project data.
- **Sheet**: new start with an empty window (like File › New).
- **Disk**: save the project with all snapshots.
- **Folder**: open a saved project.
- **?**: about SmartAstro, version and licences.
- **Cup**: support the free development of SmartAstro.
- On the right: the name of the open project and the usual window buttons.


### 1.2 Menu bar

Each menu is shown opened below, followed by what its entries do.


#### 1.2.1 File

<p align="center"><img src="../img/en/menu_0.png" width="520" alt="File"></p>

| Entry | What it does |
|---|---|
| **New** | Empty window, as after a new start. |
| **Open image(s)** | Opens one picture, or two or three single-filter pictures at once. |
| **Save project** | Saves all snapshots as a project. |
| **Open project** | Opens a saved project and continues where you stopped. |
| **Show FITS header** | Shows the FITS header (recording data) of the picture. |
| **Clean up storage** | Finds old project files and moves them to the recycle bin. |
| **Quit** | Closes SmartAstro (asks first if something is not saved). |


#### 1.2.2 Output

<p align="center"><img src="../img/en/menu_1.png" width="520" alt="Output"></p>

| Entry | What it does |
|---|---|
| **Export** | Saves the current picture as JPG, PNG, TIFF or FITS. |
| **Object labels** | Names of nebulae, galaxies and clusters. |
| **Signature** | Your name or logo in the picture. |
| **Info box** | Box with the facts of the picture. |
| **Workflow picture** | All steps as tiles in one picture. |
| **Before/after** | Original stack and result side by side. |


#### 1.2.3 View

<p align="center"><img src="../img/en/menu_2.png" width="520" alt="View"></p>

| Entry | What it does |
|---|---|
| **To compare window** | Opens the shown state in its own window. |
| **A/B compare** | Wipe between the A/B state and the current one. |
| **Fit** | Whole picture in the window. |
| **100 %** | One screen pixel per picture pixel. |
| **Toggle Tooltips on/off** | Switches the short explanations under the mouse on or off. |


#### 1.2.4 Workflow

<p align="center"><img src="../img/en/menu_3.png" width="520" alt="Workflow"></p>

| Entry | What it does |
|---|---|
| **Undo last step** | Removes the last computed step. |
| **Save workflow** | Saves order, tools and values of the steps. |
| **Load workflow** | Loads a saved workflow. |
| **Manage workflows** | Rename, delete or mark a workflow as favourite (loaded at every start). |
| **Reset to default** | Back to the standard workflow. |


#### 1.2.5 Auto workflow

**✦ Auto workflow** is a button directly in the menu bar. It opens the Auto workflow window (chapter 4).


#### 1.2.6 Settings

<p align="center"><img src="../img/en/menu_5.png" width="520" alt="Settings"></p>

<p align="center"><img src="../img/en/menu_5_sub.png" width="560" alt="Language"></p>

| Entry | What it does |
|---|---|
| **External tools** | Paths of GraXpert, Cosmic Clarity, RC Astro and StarNet, with test. |
| **Star catalogue (offline)** | Optional local Gaia star catalogue: download (about 1.1 GB), status, delete. Makes “Find position” faster and usable offline. |
| **Language** | Language of the program (after a restart). |
| **Check for updates** | Looks for a newer version on GitHub. |


## 2. The main window


### 2.1 Phases

<p align="center"><img src="../img/en/phases.png" width="340" alt="Phases"></p>

The six cards at the top left are the phases of the processing. Each shows a small constellation that gains stars as steps are finished, and the number of finished steps. A click on a card shows its steps. The coloured line follows a night sky from dusk to dawn: it shows where you are in the whole workflow.


### 2.2 Step list

<p align="center"><img src="../img/en/steplist.png" width="340" alt="Step list"></p>

The steps of the chosen phase. A filled star means done, an empty star open, a grey entry skipped. Steps can be moved by drag and drop within their phase. **+ Insert function** adds another step (also one that is already there, for example a second noise reduction).


### 2.3 Options

<p align="center"><img src="../img/en/options.png" width="340" alt="Options"></p>

- **Tool**: the methods available for the step. **Compare all** computes several of them and shows them side by side.
- **Sliders**: every slider starts with the value measured from your picture. **↺ Auto** next to a slider takes it back to that value; **Recommended values** sets all of them.
- **Live preview**: live tools show every change in the picture at once. It is applied only with **Run**.
- **SmartMask**: limits the step to the nebula or galaxy. **Mask strength** 1 = close around the object, 0 = whole picture. **Show mask on the picture** shows the area.
- **Run** computes the step. You stay in the step and **Next step** is highlighted. When you change a value again, **Run** is highlighted again.
- **Skip** leaves the step out, **↺** (reset) undoes it. **← Previous step** and **Next step →** move through the workflow without computing anything.
- Tools that need an external program show **⚙ Set up path …** when the program is not set up yet.


### 2.4 Picture area and toolbars

<p align="center"><img src="../img/en/toolbars.png" alt="Picture area and toolbars"></p>

- **Fit** shows the whole picture, **100 %** one screen pixel per picture pixel. Mouse wheel zooms, dragging moves the picture.
- **A/B compare** (Ctrl+B) lays a wipe over the picture: left the state marked for A/B, right the current one.
- **To compare window** (Ctrl+K) opens the current state in its own window. **Linked**: zoom and pan act alike in all windows.
- **Save result** (Ctrl+E) opens the export (chapter 5.1).
- Row **Image**: **Info** (object, field of view, exposure, device), **Grid** (sky coordinates), **Objects** (names of nebulae, galaxies and clusters), **Scale** (scale and compass). The position in the sky is found automatically when needed.
- At the right of the row: size of the picture and whether it is still linear or already stretched. The status bar at the bottom shows the file.

<p align="center"><img src="../img/en/ab_compare.jpg" width="420" alt="A/B compare: wipe between two states"> <img src="../img/en/layers_on.jpg" width="420" alt="Info box and object names shown over the picture"><br><sub>A/B compare: wipe between two states  ·  Info box and object names shown over the picture</sub></p>


### 2.5 Snapshot bar

Every computed step is kept as a snapshot with a small picture, the tool and the values used. Chapter 6 explains everything about it.

<!-- pagebreak -->

## 3. Phases and steps

This chapter goes through every step in the order of the standard workflow. Each step shows two real examples side by side: on the left the **Waterbug Galaxy (NGC 5033)**, a broadband colour picture, on the right **NGC 7000** with a dual-band filter, finished with the Hubble look **Soft**. Each half shows the left column of the window with the options used and the result in the picture.


### 3.1 Phase Prepare

*linear · clean up*


#### 3.1.1 Crop

Cuts off the ragged borders left by stacking. Best as the first step so later steps are not disturbed by the borders.  
*Technical term: SmartCrop*

**Controls:**

- **Angle**
- **Remove empty borders**
- **Show noise**

<p align="center"><img src="../img/en/step_crop.jpg" alt="Example · Crop"></p>


#### 3.1.2 Find position

Finds out which part of the sky is on the picture by comparing the stars with the Gaia catalogue. Colour calibration, object labels and the info box need it. Internet is only needed the first time for this part of the sky.  
*Technical term: Plate solving*

**Offline star catalogue (optional)**

<img src="../img/en/catalog_dialog.png" align="right" width="400" alt="Settings › Star catalogue (offline)">

Without further downloads **Find position** asks online servers for the stars of each new part of the sky. Optionally a local Gaia DR3 star catalogue can be downloaded once: then **Find position** is faster and works without internet. In the options of the step the box **Star catalogue** shows whether it is installed; if not, **Download Gaia catalogue** starts the download. The same is available under **Settings › Star catalogue (offline)**, together with **Delete**.

- Download: about 1.1 GB, about 1.5 GB unpacked, kept in the SmartAstro folder under `catalog\gaia`.
- Progress shows megabytes, speed and remaining time. **Cancel** stops the download; starting it again continues where it stopped. The download runs in the background, so you can keep working.
- Data: Gaia DR3 (ESA/Gaia/DPAC), Siril Astrometry Catalogue, licence CC BY 4.0.

<p align="center"><img src="../img/en/step_solve.jpg" alt="Example · Find position"></p>


#### 3.1.3 Remove hot pixels

Finds single wrongly bright (hot, red) or too dark (cold, blue) pixels and replaces them by their surroundings. The values come from your picture; star cores are protected.  
*Technical term: Cosmetic Correction*

**Controls:**

- **Hot pixels**
- **Cold pixels**
- **Show in picture**

<p align="center"><img src="../img/en/step_cosmetic.jpg" alt="Example · Remove hot pixels"></p>


#### 3.1.4 Remove gradient

Removes light pollution and uneven brightness in the background, so the sky is equally dark everywhere.  
*Technical term: Background Extraction*

**Tools:** **SmartGradient** · **GraXpert** ¹ · **Compare both**

**Controls:**

- **Strength**

<p align="center"><img src="../img/en/step_gradient.jpg" alt="Example · Remove gradient"></p>


#### 3.1.5 Neutralise background

Makes the sky background a neutral grey. Automatic: SmartAstro finds the darkest star-free sky areas itself (no rectangle needed) and matches the three colour channels there with an offset. Strength 100 % = fully neutral; less keeps some of the original sky tint.  
*Technical term: Background Neutralization*

**Tools:** **Automatic**

**Controls:**

- **Strength**

<p align="center"><img src="../img/en/step_bgneutral.jpg" alt="Example · Neutralise background"></p>


### 3.2 Phase Calibrate

*linear · colour*


#### 3.2.1 Colour calibration

Gives true colours: the brightness of every star in red, green and blue is compared with its measured Gaia spectrum, matching camera and filter. Afterwards a sun-like star is white and the sky neutral grey.  
*Technical term: SPCC*

**Controls:**

- **Bandwidth Hα / SII (nm)**
- **Bandwidth OIII (nm)**

<p align="center"><img src="../img/en/step_spcc.jpg" alt="Example · Colour calibration"></p>


#### 3.2.2 Remove green cast

Removes a green cast. The strength is measured from the picture; usually far less than 1 is enough, otherwise the sky turns reddish.  
*Technical term: SCNR*

**Controls:**

- **Strength**

<p align="center"><img src="../img/en/step_scnr.jpg" alt="Example · Remove green cast"></p>


### 3.3 Phase Clarify

*linear · sharpness, noise, stars*


#### 3.3.1 Sharpen

Brings back details blurred by the air and the optics. Works best while the picture is still linear.  
*Technical term: Deconvolution*

**Tools:** **BlurXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manual** · **Compare all**

**Controls:**

- **Strength**

<p align="center"><img src="../img/en/step_sharpen.jpg" alt="Example · Sharpen"></p>


#### 3.3.2 Reduce noise

Smooths the grainy noise, above all in the dark background. Too much makes the picture look like wax.  
*Technical term: Noise Reduction*

**Tools:** **NoiseXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manual** · **Compare all**

**Controls:**

- **Strength**
- **Colour**

<p align="center"><img src="../img/en/step_denoise.jpg" alt="Example · Reduce noise"></p>


#### 3.3.3 Remove stars

Separates the stars from the nebula. The nebula can then be worked on more strongly; the stars come back at the end.  
*Technical term: Star Removal*

**Tools:** **StarXTerminator** ¹ · **StarNet** ¹ · **Compare all**

<p align="center"><img src="../img/en/step_starless.jpg" alt="Example · Remove stars"></p>


### 3.4 Phase Stretch

*tones*


#### 3.4.1 Stretch

Makes the almost black raw picture visible by brightening its dark parts. The most important step.  
*Technical term: Stretch*

**Tools:** **SmartStretch** · **Balanced stretch** · **Hybrid stretch** · **Midtone stretch** · **Compare all**

**Controls:**

- **Strength**: Stretches the whole picture more (right) or less (left). 0 = measured from the picture.
- **Background brightness**: How bright the empty sky gets in the finished picture. The strip shows the real sky of your picture at every slider position. Applies to every stretch at once, also to “Compare all”. “Recommended values” gives each stretch its own value again.
- **Shadow clipping**: Everything darker than this limit becomes black. Further right: more contrast, but faint nebulae can get lost.
- **Show faint nebula**: Brings out nebula that hardly stands out from the sky, without making the grain stronger. With clearly visible objects the slider stays at 0.
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Brightness of the object**
- **Structure**: Right: more contrast where the object really has structure. Left: more even.
- **Brightness of the cores**: How bright the brightest parts of the object become. Left keeps more detail in the centre.
- **Colour in the object**: Right stronger, left calmer. The automatic setting keeps the picture from becoming garish.
- **Faint extensions**: Very faint parts that hang on the object (tidal tails, outer arms, a faint plume) are lifted gently as a smooth glow. The empty sky stays as it is. 0 = off.
- **Milky ground**: Lays the structures of SmartStretch on the soft, milky ground of the Hybrid stretch. Only the large-scale brightness comes from Hybrid; fine structures, colours and grain stay those of SmartStretch. 0 = off, 1 = ground fully as Hybrid.
- **Mask smaller / larger**
- **Show mask on the picture**

<p align="center"><img src="../img/en/step_stretch.jpg" alt="Example · Stretch"></p>


#### 3.4.2 Curves

Brightens nebula or galaxy or darkens the sky a little. The curve starts neutral and changes nothing. Five points sit at the distinctive places of your picture: sky, fine structures, object, bright structures and cores.  
*Technical term: Curves*

**Controls:**

- **Sky**
- **Fine structures**
- **Object**
- **Bright structures**
- **Cores**
- **Mask strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Use SmartMask**
- **Show mask on the picture**

<p align="center"><img src="../img/en/step_curves.jpg" alt="Example · Curves"></p>


### 3.5 Phase Colour

*stretched · shape the colours*


#### 3.5.1 Hubble look

Hydrogen turns gold, oxygen blue, like in the well-known Hubble pictures. SmartAstro searches the setting closest to the typical Hubble colours in the background; you only pick the variant. Made for dual-band and narrowband pictures. For more palettes and more adjustments of the colours, use the QHC - Quick Hubble Creator program.  
*Technical term: Hubble Palette*

**Tools:** **Soft**: Gentle gold and blue · **SHO**: Classic Hubble look: gold and blue · **HSO**: Like SHO, but warmer · **Dynamic**: Soft from orange to teal · **Natural**: Hydrogen red, oxygen blue · **Compare all**: All five side by side

**Controls:**

- **Amount of blue (oxygen)**: Right: more of the nebula turns blue, left: more gold
- **Amount of red (sulphur)**: Right: more of the nebula turns rust red, left: more gold
- **Colour strength**
- **Strength of the look**
- **Target colour gold**: Hue of hydrogen and sulphur: left redder, right more yellow
- **Target colour dark parts**: Hue of the dark, faint parts of the gold: left rust red, right orange
- **Target colour blue**: Hue of oxygen: left teal, right deep blue
- **Mask strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Use SmartMask**
- **Show mask on the picture**

> The Waterbug Galaxy is a broadband picture: the Hubble look is skipped there and only works on the dual-band picture.

<p align="center"><img src="../img/en/step_hubble.jpg" alt="Example · Hubble look"></p>


#### 3.5.2 Colour shift

Turns single colours towards their neighbours without changing the brightness. It happens automatically only after the Hubble look. Pictures with natural colours stay unchanged.  
*Technical term: Selective Color*

**Tools:** **Colour shift**

**Controls:**

- **Red**
- **Yellow**
- **Green**
- **Cyan**
- **Blue**
- **Magenta**
- **Mask strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Use SmartMask**
- **Show mask on the picture**

<p align="center"><img src="../img/en/step_colorshift.jpg" alt="Example · Colour shift"></p>


#### 3.5.3 Saturation

Makes the colours stronger or calmer, all together or every colour on its own.  
*Technical term: Saturation*

**Controls:**

- **All colours**: 1 = unchanged
- **Red**
- **Yellow**
- **Green**
- **Cyan**
- **Blue**
- **Magenta**
- **Mask strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Use SmartMask**
- **Show mask on the picture**

<p align="center"><img src="../img/en/step_saturation.jpg" alt="Example · Saturation"></p>


### 3.6 Phase Refine

*stretched · stars back at the end*


#### 3.6.1 Local contrast

Makes structures in the nebula stand out more, without lifting the noise of the background.  
*Technical term: Local Contrast*

**Tools:** **Local contrast**

**Controls:**

- **Strength**
- **Size of structures**: Left fine filaments, right large shapes
- **Mask strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Use SmartMask**
- **Show mask on the picture**

<p align="center"><img src="../img/en/step_localcontrast.jpg" alt="Example · Local contrast"></p>


#### 3.6.2 Remove veil

Takes a milky veil off the nebula and gives more depth.  
*Technical term: Veil*

**Controls:**

- **Mask strength**
- **Use SmartMask**
- **Show mask on the picture**
- **Strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.

<p align="center"><img src="../img/en/step_veil.jpg" alt="Example · Remove veil"></p>


#### 3.6.3 Nebula transparency

Makes dense nebulae look more see-through, so layers inside can be seen better.  
*Technical term: Nebula Transparency*

**Controls:**

- **Strength**
- **Mask strength**
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.
- **Use SmartMask**
- **Show mask on the picture**

<p align="center"><img src="../img/en/step_transparency.jpg" alt="Example · Nebula transparency"></p>


#### 3.6.4 Fine noise reduction

Smooths the remaining grain in the stretched picture. Four AI models based on SCUNet work together, 0.25 is the usual strength. Computing takes one to three minutes depending on the picture, after that any other strength is there at once.  
*Technical term: SCUNet*

**Tools:** **SCUNet Unified Smoothing**: Four AI models in one

**Controls:**

- **Strength**

<p align="center"><img src="../img/en/step_finedn.jpg" alt="Example · Fine noise reduction"></p>


#### 3.6.5 Stars back

Puts the stars back into the picture. You choose their size, brightness and colour.  
*Technical term: Recombine stars*

**Tools:** **Stars back**

**Controls:**

- **Star size**: Smaller: fine, discreet stars, the nebula stands out. Larger: faint stars become visible too.
- **Star brightness**
- **Red stars**: Colour strength of the reddish, cool stars. 1 = colour from the calibration, left paler, right stronger.
- **Yellow stars**: Colour strength of the yellowish stars, similar to our sun. 1 = colour from the calibration, left paler, right stronger.
- **Blue stars**: Colour strength of the bluish, hot stars. 1 = colour from the calibration, left paler, right stronger.
- **Live preview**: Shows every change in the picture at once. It is only applied with “Run”.

<p align="center"><img src="../img/en/step_stars.jpg" alt="Example · Stars back"></p>

¹ GraXpert, Cosmic Clarity, RC Astro, StarNet: External tools

<!-- pagebreak -->

## 4. Auto workflow

<p align="center"><img src="../img/en/auto_dialog.png" alt="Auto workflow"></p>

The Auto workflow processes one picture or every FITS file of a folder with all steps, always with the values SmartAstro measures from each picture. It uses exactly the same functions as **Run** in the main window.

- **Choose files …** / **Choose folder …**: the pictures. Files of the same object with different filters (for example Ha, OIII, SII) are combined into one picture; the filter of each file can be checked and changed in the list.
- **Recommended settings**, **Last settings** or **Open settings**: in the list of steps each step can be switched on and off, a tool chosen and own values set (column on the right).
- **Output**: file type, size and quality as in the export, labels in the picture, additionally a FITS file, the workflow picture and the before/after picture.
- **Keep all in-between steps**: each picture is saved as a project with all snapshots. With a single picture it opens in the main window afterwards.
- Before the start SmartAstro estimates the time and the disk space. The results are saved in the folder *SmartAstro Ergebnisse* next to the pictures.


## 5. Output menu

<img src="../img/en/menu_1.png" align="right" width="460" alt="Output menu">

The menu **Output** collects everything that turns the finished picture into a picture to share. Settings made here are kept and are also used by the Auto workflow.


### 5.1 Export

<p align="center"><img src="../img/en/export_dialog.png" width="420" alt="Export"> <img src="../img/examples/result.jpg" width="300" alt="Example: finished picture of NGC 7000"><br><sub>Example: finished picture of NGC 7000</sub></p>

- **Format**: JPG, PNG, TIFF or FITS. FITS keeps the sky coordinates and never contains labels.
- **Size**: full resolution or a common size (4K screen, web and forums, Full HD, Instagram and messengers). The expected file size is shown.
- **Quality** for JPG.
- **In the picture**: object names, grid, scale, signature and info box are drawn into JPG and PNG files.


### 5.2 Object labels

<p align="center"><img src="../img/en/deco_objects.png" width="300" alt="Object labels"> <img src="../img/en/deco_sign.png" width="300" alt="Signature"> <img src="../img/en/deco_info.png" width="300" alt="Info box"><br><sub>Object labels  ·  Signature  ·  Info box</sub></p>

Names the nebulae, galaxies and star clusters in the picture. **Style** (minimal, classic, star chart with colours by type), **At most this many**, **Text size**, **Show common names** and **Colour**.


### 5.3 Signature

Your name or a logo in the picture: **Text**, **Logo**, **Font**, **Position**, **Text size**, **Opacity** and **Colour**.


### 5.4 Info box

A small box with the facts of the picture: name, catalogue numbers, type, distance, brightness and size, device and exposure. Every line can be switched on or off.


### 5.5 Workflow picture

A picture that shows every step as a tile, from the raw stack to the result, with title, second line and author. Choose which steps are shown and whether the result is shown large below.

<p align="center"><img src="../img/en/poster_dialog.png" width="420" alt="Workflow picture"> <img src="../img/examples/workflow.jpg" width="420" alt="Example: workflow picture"><br><sub>Example: workflow picture</sub></p>


### 5.6 Before/after

On the left the original stack, on the right the result, from the same part of the sky. Shapes 16:9, 1:1 or the whole picture; small objects are enlarged.

<p align="center"><img src="../img/en/beforeafter_dialog.jpg" width="420" alt="Before/after"> <img src="../img/examples/beforeafter.jpg" width="420" alt="Example: before/after picture"><br><sub>Example: before/after picture</sub></p>


## 6. Snapshots

<p align="center"><img src="../img/en/snapbar.png" width="200" alt="Snapshots"></p>

- Every **Run** adds a snapshot to the column on the right: picture, step, tool and values.
- **Click** on a snapshot: shows this state and opens its step with the values used then. You can change the values and run the step again; later states stay until you run a step again (they are shown paler).
- **Double-click** or **Go back to this state** (right-click menu): continues from this state.
- **Use for A/B compare** (right-click menu, star symbol): this snapshot is the left side of the A/B wipe (Ctrl+B).
- **To compare window** (right-click menu or Ctrl+K): opens the snapshot in its own window to compare several states next to each other.
- **Ctrl+Z** (Workflow › Undo last step) removes the last step; **↺** in the options undoes the shown step.
- **File › Save project** keeps all snapshots on disk; **File › Open project** continues later exactly there. **File › Clean up storage** moves old project files to the recycle bin.

<p align="center"><img src="../img/en/compare_window.png" width="620" alt="Compare window"></p>


## 7. Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl+N` | New |
| `Ctrl+O` | Open image(s) |
| `Ctrl+S` | Save project |
| `Ctrl+L` | Open project |
| `Ctrl+Q` | Quit |
| `Ctrl+E` | Export |
| `Ctrl+K` | To compare window |
| `Ctrl+B` | A/B compare |
| `Ctrl+0` | Fit |
| `Ctrl+1` | 100 % |
| `Ctrl+Z` | Undo last step |

