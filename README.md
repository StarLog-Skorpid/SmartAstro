# SmartAstro

**Turn the stacked pictures of your smart telescope into finished astrophotos, step by step, with a single click if you like. A free Windows program.**

[Download (Releases)](../../releases/latest) · [Support on Ko-fi](https://ko-fi.com/skorpid) · Contact: starlog.developer@gmail.com

🌐 **English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [中文](README.zh-CN.md)

![Rosette Nebula before and after SmartAstro](images/rosette_before_after.jpg)
*Rosette Nebula (NGC 2237): master stack from the telescope on the left, the same data after SmartAstro on the right. 2 h 30 min exposure.*

---

## What is SmartAstro for?

Smart telescopes such as the ZWO Seestar or the DWARF deliver a stacked picture after a night under the stars. It holds far more than the little preview on the phone shows, but getting it out normally means learning big astro programs with hundreds of functions.

SmartAstro takes you through it in a fixed, sensible order. You open your stacked file, and the program leads you from cleaning up to the finished picture. Every step measures your picture and suggests its own values, so a click on **Run** is usually enough. If you want more control, every slider is there, every step can be compared, undone or skipped, and you can change the order.

Short on time? The **Auto workflow** edits one picture or a whole folder by itself with the recommended values.

## The interface

![SmartAstro main window](images/ui_main.jpg)
*Main window: the phases with their steps and options on the left, the picture in the middle, a snapshot of every step on the right. Here a crop has been moved into its own compare window.*

![Andromeda Galaxy processed with SmartAstro](images/m31_andromeda.jpg)
*Andromeda Galaxy (M31), DWARF 3, 3 h 07 min. Object name and data are drawn in by SmartAstro if you like.*

## What can SmartAstro do?

**Prepare** (linear data)
- **SmartCrop** finds and removes the uneven borders of a stack by itself, rotation and picture formats included
- **Find position** (plate solving) with its own solver, no other program needed
- **Remove hot pixels**, with automatically measured limits
- **Remove gradient** with **SmartGradient**, my own gradient removal that knows where galaxies and nebulae are in the sky, or with GraXpert. "Compare both" shows the two side by side.
- **Neutralise background**

**Calibrate**
- **Colour calibration** against the measured star colours of the Gaia catalogue, with the sensor and filter curves of common smart telescopes
- **Remove green cast**, its strength measured from your picture

**Clarify**
- **Sharpen**, **reduce noise** and **remove stars** with the programs you have installed, or with SmartAstro's own methods
- **Compare all** runs every installed tool with its recommended values and shows the results next to each other

**Stretch, colour and refine**
- **Stretch with SmartMask**: the brightness is stretched according to the object, galaxies and faint nebulae differently from bright emission nebulae
- **Curves**, **saturation**, **colour shift** and a **Hubble look** for duo-band and narrowband data
- **Local contrast**, **remove veil**, **nebula transparency**
- **Fine noise reduction** with built-in AI models
- **Stars back**, with their own size and brightness

**Output**
- Export as **JPG**, **PNG (16 bit)**, **TIFF (16 bit)** or **FITS (32 bit)**
- **Before / after picture** and **workflow picture** with all steps, ready to share
- Object names, coordinate grid, scale and an info box can be drawn into the picture

**Everywhere**
- A **snapshot** of every step, **A/B compare**, separate **compare windows** with linked zoom
- **Auto workflow** for single pictures, several files or whole folders. Filter files that belong together become one picture.
- Save your own **workflows** and mark a favourite
- Works **offline**. Only finding the position and the colour calibration need the internet.
- Interface in **English, German, French, Spanish and Chinese**

## Why SmartAstro?

| Usual way | With SmartAstro |
|---|---|
| Several programs, each with its own handling | One program, one clear route from the stack to the export |
| You have to know which step comes when | Six phases in a sensible order, every step explained |
| Values by feeling | Every step measures your picture and suggests its values |
| You see only at the end whether a step made it worse | Snapshot after every step, A/B compare, undo |
| Trying out several tools takes ages | "Compare all": every tool with its best values side by side |
| Every picture by hand | Auto workflow for a whole folder |

## How to use it

1. **Open** your stacked picture (FITS, TIFF, PNG or JPG). Several filter files of the same object can be opened together.
2. Go through the phases **Prepare → Calibrate → Clarify → Stretch → Colour → Refine**. In each step, click **Run**, or **Skip** if your picture does not need it.
3. Not happy with a step? Change the slider and run it again, or click an earlier snapshot to go back.
4. Click **Save result** at the top right, or use the **Output** menu for the before/after and workflow pictures.

Or click **✦ Auto workflow** in the menu bar, choose files or a folder, and let SmartAstro do it all.

## Recommended additional programs

SmartAstro works on its own. If one of the following programs is installed, SmartAstro finds it at the first start and offers it as an extra tool in the matching steps (**Settings → External tools**):

| Program | Used for | Price |
|---|---|---|
| [GraXpert](https://github.com/Steffenhir/GraXpert/releases) | Remove gradient, reduce noise, sharpen | free |
| [RC Astro](https://www.rc-astro.com) (BlurXTerminator, NoiseXTerminator, StarXTerminator) | Sharpen, reduce noise, remove stars | paid |
| [Cosmic Clarity](https://www.setiastro.com/cosmic-clarity) | Sharpen, reduce noise | free |
| [StarNet](https://www.starnetastro.com) | Remove stars | free |

These programs are not part of SmartAstro and are not included. Their own licences apply.

## System requirements

- **Windows 10 or 11, 64 bit**
- **Memory:** 16 GB recommended
- **Screen:** 1600 × 900 or more recommended
- **Input:** stacked pictures from a smart telescope or any other camera: RGB, duo-band, dual duo-band or single filter files
- **Internet:** only for finding the position and for the colour calibration

## Installation

1. Download the latest version from [Releases](../../releases/latest)
2. Start `SmartAstro.exe`. No installation needed.
3. At the first start, choose your language. SmartAstro then looks for the additional programs by itself.

> Windows sometimes shows a SmartScreen warning for new programs. "More info → Run anyway" starts SmartAstro.

SmartAstro checks every few days whether a new version is out, and you can check at any time under **Settings → Check for updates**.

## Licence

SmartAstro is **free**, but **not open source**. All rights belong to Benjamin Bender. You may use the released program free of charge for your own, non-commercial use. Copying, modifying, redistributing or selling the program or its code is not allowed without my permission. Details: [LICENSE.txt](LICENSE.txt). Components of others that are used: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The pictures you create with SmartAstro belong to you.

## Support and contact

This program holds countless evenings and weekends and a lot of my own money. If SmartAstro helps you with your pictures, I am glad about your support for this and my other projects:

[![Support me on Ko-fi](images/kofi.png)](https://ko-fi.com/skorpid)

Feedback, ideas and bug reports: **starlog.developer@gmail.com** or as an [issue](../../issues) here on GitHub.

Also by me: [Quick Hubble Creator (QHC)](https://github.com/StarLog-Skorpid/Quick-Hubble-Creator---QHC), from narrowband data to the Hubble look.

*SmartAstro, by Benjamin Bender*
