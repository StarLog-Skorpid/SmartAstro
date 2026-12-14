# SmartAstro · Third-party notices / Hinweise zu Komponenten Dritter

SmartAstro is closed source and free to use (see [LICENSE.txt](LICENSE.txt)). It contains or uses the following components and data by others,
which remain under their own licences. The full licence texts are in the folder [licenses](licenses/).

SmartAstro ist Closed Source und kostenlos (siehe [LICENSE.txt](LICENSE.txt)). Die folgenden Bestandteile und Daten stammen von Dritten
und bleiben unter ihren eigenen Lizenzen. Die vollständigen Lizenztexte liegen im Ordner [licenses](licenses/).

| Component / Bestandteil | Licence / Lizenz | Full text / Volltext |
|---|---|---|
| SCUNet models (fine noise reduction) | Apache 2.0 | [SCUNet_LICENSE_Apache-2.0.txt](licenses/SCUNet_LICENSE_Apache-2.0.txt) |
| KAIR (source of the SCUNet weights) | MIT | [KAIR_LICENSE_MIT.txt](licenses/KAIR_LICENSE_MIT.txt) |
| Font Exo 2 | SIL OFL 1.1 | [OFL_Exo2.txt](licenses/OFL_Exo2.txt) |
| Font Source Sans 3 | SIL OFL 1.1 | [OFL_SourceSans3.txt](licenses/OFL_SourceSans3.txt) |
| OpenNGC object catalogue | CC BY-SA 4.0 | https://creativecommons.org/licenses/by-sa/4.0/ |
| Gaia DR3 star catalogue (optional download) | CC BY 4.0 | https://creativecommons.org/licenses/by/4.0/ |

## Details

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

GAIA DR3 STERNKATALOG / STAR CATALOGUE  ("Find position", optional download)
-----------------------------------------------------------------------------
- Datei / file:  catalog/gaia/siril_cat_healpix8_astro.dat (wird nur auf Wunsch heruntergeladen / downloaded only on request;
  liegt nicht im Programm / not shipped with the program; Hinweis auch in catalog/gaia/GAIA_CATALOG_LICENSE.txt)
- Quelle / source:  "Siril Astrometry Catalogue extracted from Gaia DR3", Cyril Richard et al., Zenodo,
  DOI 10.5281/zenodo.14692304, https://zenodo.org/records/14692304
- Lizenz / licence:  CC BY 4.0, https://creativecommons.org/licenses/by/4.0/ ; unverändert benutzt / used unchanged.
- Online-Abfragen / online queries:  Gaia DR3 über / via ESA Gaia Archive, ARI Heidelberg, VizieR (CDS) und Siril-Mirrors.
- This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
  processed by the Gaia Data Processing and Analysis Consortium (DPAC,
  https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions,
  in particular the institutions participating in the Gaia Multilateral Agreement.
```
