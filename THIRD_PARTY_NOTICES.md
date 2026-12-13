# SmartAstro: third-party notices / Hinweise zu Komponenten Dritter

```text
SmartAstro - Hinweise zu Komponenten Dritter / Third-party notices
==================================================================
SmartAstro ist Closed Source. Die folgenden Bestandteile stammen von Dritten und bleiben unter ihren eigenen Lizenzen.
SmartAstro is closed source. The following components are by third parties and remain under their own licences.

1. SCUNet (KI-Modelle "Feinentrauschen" / AI models for the fine noise reduction)
   Dateien / files:  smartastro/engine/scunet/scunet_color_real_psnr.onnx, scunet_color_real_gan.onnx
   Urheber / copyright:  Copyright 2022 Kai Zhang (https://cszn.github.io/). All rights reserved.
   Lizenz / licence:  Apache License 2.0, Volltext / full text: SCUNet_LICENSE_Apache-2.0.txt
   Quelle / source:  https://github.com/cszn/SCUNet
                     Gewichte / weights: https://github.com/cszn/KAIR/releases/tag/v1.0
                     (KAIR: Copyright (c) 2019 Kai Zhang, MIT, siehe / see KAIR_LICENSE_MIT.txt)
   Änderungen / changes:  Die Gewichte wurden vom PyTorch-Format (.pth) in das ONNX-Format mit fester Kachelgröße
                     256 x 256 und halber Genauigkeit (16 Bit) umgewandelt (Dezember 2026). Ansteuerung, Auswahl und Mischung sind eigener Code.
                     The weights were converted from PyTorch (.pth) to ONNX with a fixed tile size of 256 x 256
                     and half precision (16 bit) (December 2026). Tiling, selection and mixing are own code.
   Das Projekt SCUNet liefert keine NOTICE-Datei mit. / The SCUNet project ships no NOTICE file.
   Zitat / citation:  Kai Zhang et al., "Practical Blind Image Denoising via Swin-Conv-UNet and Data Synthesis", arXiv:2203.13278.

   UberSmooth (Modelle auf Basis von SCUNet / models based on SCUNet)
   Dateien / files:  smartastro/engine/scunet/ubersmooth_dso_stars_v01.onnx, ubersmooth_dso_stars_v02.onnx
   Quelle / source:  https://ubersmooth.com/
   Lizenz / licence:  nach Angabe des Herausgebers von SmartAstro dieselbe wie SCUNet (Apache License 2.0). Den Dateien selbst
                     liegt kein Lizenztext bei.
                     according to the publisher of SmartAstro the same as SCUNet (Apache License 2.0). The files themselves
                     come without a licence text.
   Änderungen / changes:  wie oben in ONNX umgewandelt (16 Bit). / converted to ONNX as above (16 bit).

2. OpenNGC (Objektkatalog / object catalogue)
   Dateien / files:  objects_ongc.json.gz, Teile von / parts of himmelsobjekte.json.gz
   Urheber / copyright:  Mattia Verga and contributors
   Lizenz / licence:  CC-BY-SA-4.0, https://creativecommons.org/licenses/by-sa/4.0/
   Quelle / source:  https://github.com/mattiaverga/OpenNGC
   Änderungen / changes:  Auszug, umgewandelt in JSON. / Extract, converted to JSON.

3. HyperLeda (Galaxienkatalog / galaxy catalogue)
   Datei / file:  smartastro/engine/smartmask/himmelsobjekte/hyperleda.npz
   Quelle / source:  http://leda.univ-lyon1.fr (Makarov et al. 2014, A&A 570, A13)
   Verwendet werden Positionen, Größen und Lagen von Galaxien (Messwerte), mit Quellenangabe.
   Used are positions, sizes and orientations of galaxies (measured values), with attribution.

4. Schriften / fonts
   Exo 2, (c) Natanael Gama, SIL Open Font License 1.1 (OFL_Exo2.txt)
   Source Sans 3, (c) Adobe, SIL Open Font License 1.1 (OFL_SourceSans3.txt), https://github.com/adobe-fonts/source-sans

5. Programmbibliotheken / libraries
   Qt for Python (PySide6)  LGPL-3.0        https://doc.qt.io/qtforpython-6/
   NumPy, SciPy, Astropy    BSD-3-Clause    https://numpy.org  https://scipy.org  https://www.astropy.org
   OpenCV (opencv-python)   Apache-2.0/MIT  https://opencv.org
   tifffile                 BSD-3-Clause    https://github.com/cgohlke/tifffile
   ONNX Runtime (DirectML)  MIT             https://onnxruntime.ai

6. Nicht mitgeliefert / not included
   RC Astro (BlurX, NoiseX, StarX), GraXpert mit seinen KI-Modellen (CC BY-NC-SA 4.0), StarNet und Cosmic Clarity werden nur
   benutzt, wenn sie auf dem Rechner eingerichtet sind.
   These programs are only used when they are installed on the computer.


OBJEKTKATALOG  (data/objects.json.gz, data/objects_ongc.json.gz)
----------------------------------------------------------------
- OpenNGC von Mattia Verga, https://github.com/mattiaverga/OpenNGC, Lizenz CC BY-SA 4.0
  (https://creativecommons.org/licenses/by-sa/4.0/). Änderungen: in ein eigenes Format umgewandelt, mit weiteren Objekten,
  deutschen Namen und Entfernungen ergänzt. Der daraus entstandene Katalog data/objects.json.gz steht deshalb ebenfalls
  unter CC BY-SA 4.0 (gilt nur für diese Datendatei, nicht für das Programm).
- Wikidata (https://www.wikidata.org), CC0 1.0: Positionen, Namen und ein Teil der Entfernungen.
- Entfernungen bekannter Objekte: gerundete Werte aus allgemeiner Fachliteratur.

```
