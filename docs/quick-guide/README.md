<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro logo"></p>

<h1 align="center">SmartAstro · Quick Guide</h1>

<p align="center"><b>From a stacked smart-telescope picture to a finished astrophoto in a few clicks.</b><br>
Example throughout this guide: <b>NGC 2237, the Rosette Nebula</b>, dual-band recording, finished with the Hubble look <b>“Soft”</b>.</p>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md)

---

## Contents

- [1. Before you start](#1-before-you-start)
- [2. First start](#2-first-start)
  - [2.1 Choose your language](#21-choose-your-language)
  - [2.2 External tools](#22-external-tools)
- [3. Way 1: the fast way (Auto workflow)](#3-way-1-the-fast-way-auto-workflow)
  - [3.1 Open your picture](#31-open-your-picture)
  - [3.2 Start the Auto workflow](#32-start-the-auto-workflow)
  - [3.3 Save and export](#33-save-and-export)
- [4. Way 2: step by step](#4-way-2-step-by-step)
  - [4.1 How a step works](#41-how-a-step-works)
  - [4.2 The last step: save your result](#42-the-last-step-save-your-result)
- [5. Good to know](#5-good-to-know)

---

## 1. Before you start

Download the latest `SmartAstro.exe` from the **Releases** page of this repository and start it with a double-click. No installation is needed.

> **Windows SmartScreen:** SmartAstro is a free program and is not signed with a paid certificate. On the first start Windows may show *“Windows protected your PC”*. Click **More info** and then **Run anyway**. You only have to do this once.

What you need: a stacked picture from your smart telescope (FITS, TIFF, PNG or JPG). A FITS file straight from the telescope (still *linear*, that is very dark) gives the best results.

<!-- pagebreak -->

## 2. First start

On the very first start SmartAstro asks two short questions. After that it always opens straight into the main window.

### 2.1 Choose your language

<img src="../img/en/first_language.png" align="right" width="340" alt="2.1 Choose your language">

Pick your language from the list and confirm. You can change it later at any time under **Settings › Language** (it takes effect after a restart).

### 2.2 External tools

SmartAstro does most of the work on its own. A few steps can additionally use well-known free or paid programs. On the first start SmartAstro searches your computer for them and shows what it found:

<p align="center"><img src="../img/en/first_found.png" width="400" alt="2.2 External tools"> <img src="../img/en/tools_dialog.png" width="470" alt="2.2 External tools"></p>

- ✓ green: found and ready to use.
- ✗ red: not found. The link **Download** opens the maker’s page. All steps also work without these programs; you just have fewer tools to choose from.
- RC Astro is a paid product and entirely optional.

Click **Continue to the settings** and the window **External tools** opens. Here you can check or change the paths. **Search** looks again, **…** lets you pick the program file by hand and **Test** processes a small test picture so you know that everything works. You can open this window again at any time under **Settings › External tools**.

<!-- pagebreak -->

## 3. Way 1: the fast way (Auto workflow)

The Auto workflow runs all steps by itself, always with the values SmartAstro measures from your picture. It is the quickest way to a good result.

### 3.1 Open your picture

<img src="../img/quick/start_page.png" align="right" width="440" alt="3.1 Open your picture">

Simply **drag your file onto the window**, or click the large field in the middle. You can also use **File › Open image(s)** (Ctrl+O).

Dual-band pictures are recognised from the file. The Hubble look is then switched on automatically; for a single dual-band file SmartAstro chooses the variant **Soft**.

### 3.2 Start the Auto workflow

The Auto workflow can be started from two places:

| Where | Button |
|---|---|
| Menu bar, always visible | <img src="../img/quick/btn_auto.png" height="30" alt="3.2 Start the Auto workflow"> |
| Start page, before a picture is open | **Start Auto-Workflow** |

<img src="../img/quick/auto_dialog.png" align="right" width="440" alt="3.2 Start the Auto workflow">

The Auto workflow window opens:

1. **Choose files …** or **Choose folder …**: one picture or a whole folder of FITS files. Files of the same object taken with different filters are combined into one picture.
2. Choose the settings: **Recommended settings** (best for a start), **Last settings** or **Open settings** to switch single steps on or off and to choose tools.
3. For the Rosette Nebula check that the step **Hubble look** uses **Soft**.
4. Optional: **Keep all in-between steps**. Then every step is saved as a snapshot and the picture opens in the main window afterwards, so you can still change single steps.
5. Click **Run**. SmartAstro shows the progress and an estimate of the time and the disk space needed.

### 3.3 Save and export

When the Auto workflow is finished, the results are in the folder **SmartAstro Ergebnisse** next to your picture: the finished picture as **JPG, PNG, TIFF or FITS**, if you like a **Before/after** picture (the original stack next to the result) and a **Workflow picture** that shows every step as a small tile.

<p align="center"><img src="../img/quick/rosette_window.jpg" width="520" alt="The finished Rosette Nebula in the main window"> <img src="../img/quick/export_dialog.png" width="330" alt="Export window"></p>

If you kept the in-between steps, the picture is open in the main window. Click **Save result** at the top right (Ctrl+E):

<p align="center"><img src="../img/quick/btn_save.png" height="34" alt="3.3 Save and export"></p>

- **Format**: JPG or PNG to share, TIFF for printing, FITS to keep working in other programs (with sky coordinates, without labels).
- **Size**: full resolution or common sizes such as 4K, web and forums, Full HD or Instagram.
- **In the picture**: object names, grid, scale, your signature and an info box can be drawn into JPG and PNG files. Set them up under the menu **Output**.

<!-- pagebreak -->

## 4. Way 2: step by step

If you want to see and decide every step yourself, work through the phases on the left. You do not have to understand every slider: every step opens with the values SmartAstro recommends for your picture.

### 4.1 How a step works

<img src="../img/quick/rosette_stretch.jpg" align="right" width="460" alt="4.1 How a step works">

1. **Phases** (top left): Prepare, Calibrate, Clarify, Stretch, Colour, Refine. The little constellations fill up with stars as you finish steps.
2. **Steps** of the chosen phase below them.
3. **Options** of the step: choose a tool and, if you like, move the sliders. Live tools show every change in the picture at once.
4. Click **Run**. The step is computed and you stay in the step, so you can compare and adjust. The **Next step** button is now highlighted.
5. If you move a slider again, **Run** is highlighted again. When you are happy, click **Next step**.

Every result is kept as a **snapshot** in the column on the right. A click on a snapshot shows that state again; **Ctrl+Z** undoes the last step.

### 4.2 The last step: save your result

<img src="../img/quick/rosette_done.jpg" align="right" width="380" alt="4.2 The last step: save your result">

After the last step (**Stars back**) SmartAstro tells you that your picture is finished:

- **Save result …** opens the export window shown in 3.3.
- **Make even more of it**: object labels, signature, info box, workflow picture and before/after picture.
- **Back to the last step** if you want to change something.

Tip: **File › Save project** (Ctrl+S) keeps all snapshots, so you can continue later exactly where you stopped.

## 5. Good to know

- **Tooltips**: rest the mouse on any button or slider for a short explanation. They can be switched off under **View**.
- **A/B compare** (Ctrl+B) shows a before/after wipe in the picture; **To compare window** (Ctrl+K) opens a state in its own window.
- **Workflows**: your own order of steps, tools and values can be saved under **Workflow › Save workflow**.
- The complete manual explains every menu, every step and every slider: see the [manual](../manual/MANUAL_en.md).

<p align="center"><sub>SmartAstro is free software. Mentioned third-party programs (GraXpert, Cosmic Clarity, RC Astro, StarNet) belong to their makers.</sub></p>
