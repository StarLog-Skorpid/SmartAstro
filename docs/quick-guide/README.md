<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Quick Guide</h1>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md) · [PDF](../pdf/SmartAstro_Quick_Guide_EN.pdf)

<p align="center"><b>From the stacked smart telescope picture to a finished astrophoto in a few clicks.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Contents

- [1. Before you start](#1-before-you-start)
  - [1.1 Download and start](#11-download-and-start)
  - [1.2 Additional programs](#12-additional-programs)
  - [1.3 Your picture](#13-your-picture)
- [2. The quick way: Auto workflow](#2-the-quick-way-auto-workflow)
- [3. The detailed way: step by step](#3-the-detailed-way-step-by-step)
  - [3.1 The six phases](#31-the-six-phases)
  - [3.2 The Hubble look](#32-the-hubble-look)
- [4. Saving and sharing](#4-saving-and-sharing)
- [5. Good to know](#5-good-to-know)

---

## 1. Before you start

### 1.1 Download and start

Download the latest `SmartAstro.exe` from the **Releases** page on GitHub, put it into a folder of its own and start it with a double-click. There is nothing to install. At the first start you choose your language.

> **Windows SmartScreen:** SmartAstro is free and not signed with a purchased certificate. That is why Windows may show “Windows protected your PC” at the first start. Click **More info** and then **Run anyway**.

### 1.2 Additional programs

<img src="../img/manual/en/first_found.jpg" align="right" width="364" alt="Additional programs">

At the first start SmartAstro looks on your PC for the programs it works with. Two free ones are enough to begin with:

- **GraXpert** reduces noise, sharpens and removes gradients.
- **StarNet** removes the stars so that you can work on the nebula on its own.

Cosmic Clarity, SyQon and RC Astro (paid) are supported too, but not required. Under **Settings › External tools**, **Download** takes you to the maker's page. **Test** uses a small picture to check that everything works.

<br clear="right">

### 1.3 Your picture

<img src="../img/manual/en/filter_dialog.jpg" align="right" width="364" alt="Your picture">

The best choice is the linear stack, just as your telescope saves it. It still looks very dark. SmartAstro reads FITS, XISF, TIFF, PNG and JPG. **Simply drag the file onto the window** or use **File › Open image(s)**. Open several files of the same object together.

SmartAstro then asks for the filter of the recording. Usually the file already names it and you only confirm with **Yes, right**.

<br clear="right">

## 2. The quick way: Auto workflow

The Auto workflow processes one picture or a whole folder by itself. It measures every picture and chooses the right values.

1. Click **Auto workflow** in the menu bar at the top.
2. Choose your pictures with **Choose files** or **Choose folder**. If a picture is already open, use **Current file**.
3. Leave **Recommended settings** selected and check the filter in the column on the right.
4. Would you like to change something later? Then tick **Keep all in-between steps**.
5. Click **Run**. The line above tells you roughly how long it takes.

<p align="center"><img src="../img/manual/en/auto_dialog.jpg" width="728" alt="The quick way: Auto workflow"><br><sub>Three pictures from five files: SmartAstro recognises what belongs together.</sub></p>

The finished pictures are in the folder **SmartAstro Results** next to your recordings. For nebulae taken with a dual-band filter, the Hubble look is already included.

## 3. The detailed way: step by step

Here you decide for yourself. Every step opens with the values SmartAstro recommends for your picture, so you don't have to understand every slider.

<p align="center"><img src="../img/manual/en/window_full.jpg" width="100%" alt="The detailed way: step by step"><br><sub>1 Menus · 2 Phases · 3 Steps · 4 Options · 5 Picture · 6 Snapshots · 7 Save result</sub></p>

1. At the top left you see the six **phases**, and below them the **steps** of the chosen phase.
2. Click **Run**. The step is computed and you see the result in the picture.
3. You don't like it? Move a slider and click **Run** again. **↺ Auto** brings the recommended value back.
4. **Next step →** moves on, **Skip** leaves a step out.

Every computed step stays on the right as a **snapshot**. A double-click takes you back to it, **Ctrl+Z** undoes the last step. Your original picture is never changed.

### 3.1 The six phases

| Phase | What happens |
|---|---|
| **Prepare** | Cut off the edges, find the position in the sky, remove hot pixels, the gradient and the colour cast of the background |
| **Calibrate** | Natural colours based on the stars, remove the green cast, add Hα colour to galaxies if you like |
| **Clarify** | Sharpen, reduce noise and take out the stars |
| **Stretch** | The dark picture becomes bright, then curves refine the contrast |
| **Colour** | Hubble look, colour shift and saturation |
| **Refine** | Local contrast, remove veil, stars back and smooth the last grain |

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="The six phases"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="The six phases"><br><sub>The most important moment: stretching reveals what is in the picture.</sub></p>

### 3.2 The Hubble look

<img src="../img/manual/en/opt_hubble.jpg" align="right" width="260" alt="The Hubble look">

For nebulae taken with a dual-band or narrowband filter there is the step **Hubble Studio**. It colours hydrogen and sulphur golden and oxygen blue.

- The easiest way: choose **Soft** and click **Run**.
- With more control: **Open Hubble Studio** leads you through palette, colours and structure in five steps.
- For experienced users: **Expert** mode in the studio offers twelve palettes and all settings.

For normal colour pictures this step is skipped.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="The Hubble look"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="The Hubble look"><br><sub>Before and after with the palette Soft</sub></p>

## 4. Saving and sharing

<img src="../img/manual/en/export_dialog.jpg" align="right" width="458" alt="Saving and sharing">

Click **Save result** at the top right or press **Ctrl+E**.

- **JPG** for sharing, **PNG** or **TIFF** for printing and picture editing, **FITS** for other astronomy programs.
- **Size**: full resolution or smaller, for example for forums or Instagram.
- **In the picture**: object names, signature, info box and more.

<br clear="right">

<img src="../img/manual/en/beforeafter_dialog.jpg" align="right" width="458" alt="Saving and sharing">

The menu **Output** has even more:

- **Before/after**: stack and result side by side.
- **Workflow picture**: all steps as tiles in one picture.
- **Processing Clip**: the way to the finished picture as a short video.

<br clear="right">

## 5. Good to know

- Go on later: **File › Save project** (Ctrl+S) saves all snapshots.
- Compare: **A/B compare** (Ctrl+B) splits the picture into before and after.
- Explanations: let the mouse rest on a button or slider.
- Your own workflow: **Workflow › Save workflow** remembers steps, tools and values.
- Something doesn't work? **Settings › Report a problem** creates a file that you can send to the address shown.
- Read more: the **question mark** at the top right opens the full manual and the video tutorials.

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>IC 410, processed with SmartAstro</sub></p>

---

📖 **[Every step and every slider in detail: the full manual](../manual/MANUAL_en.md)**

