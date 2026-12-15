<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Benutzerhandbuch</h1>

<p align="center"><b>Alle Menüs, alle Phasen, alle Schritte und alle Regler von SmartAstro erklärt.</b><br><sub>SmartAstro 1.12.26a</sub></p>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md)

---

## Inhalt

- [1. Das Programmfenster](#1-das-programmfenster)
  - [1.1 Titelleiste](#11-titelleiste)
  - [1.2 Menüleiste](#12-menüleiste)
- [2. Das Hauptfenster](#2-das-hauptfenster)
  - [2.1 Phasen](#21-phasen)
  - [2.2 Schrittliste](#22-schrittliste)
  - [2.3 Optionen](#23-optionen)
  - [2.4 Bildfläche und Werkzeugleisten](#24-bildfläche-und-werkzeugleisten)
  - [2.5 Snapshot-Leiste](#25-snapshot-leiste)
- [3. Phasen und Schritte](#3-phasen-und-schritte)
  - [3.1 Phase Vorbereiten](#31-phase-vorbereiten)
  - [3.2 Phase Kalibrieren](#32-phase-kalibrieren)
  - [3.3 Phase Klären](#33-phase-klären)
  - [3.4 Phase Strecken](#34-phase-strecken)
  - [3.5 Phase Farbe](#35-phase-farbe)
  - [3.6 Phase Veredeln](#36-phase-veredeln)
- [4. Auto-Workflow](#4-auto-workflow)
- [5. Menü Ausgabe](#5-menü-ausgabe)
  - [5.1 Exportieren](#51-exportieren)
  - [5.2 Objektbeschriftung](#52-objektbeschriftung)
  - [5.3 Signatur](#53-signatur)
  - [5.4 Infobox](#54-infobox)
  - [5.5 Workflow-Bild](#55-workflow-bild)
  - [5.6 Vorher/Nachher](#56-vorhernachher)
- [6. Snapshots](#6-snapshots)
- [7. Tastenkürzel](#7-tastenkürzel)

---


## 1. Das Programmfenster

Das Fenster von SmartAstro hat vier Bereiche: oben die Titelleiste mit den Menüs, links die Spalte mit Phasen, Schritten und Optionen, in der Mitte das Bild und rechts die Snapshots.

<p align="center"><img src="../img/de/window_full.jpg" alt="Das Programmfenster"></p>


### 1.1 Titelleiste

<p align="center"><img src="../img/de/titlebar.png" alt="Titelleiste"></p>

- **Haus**: Arbeitsordner wählen, in dem SmartAstro Bilder und Projektdaten ablegt.
- **Blatt**: Neustart mit leerem Fenster (wie Datei › Neu).
- **Diskette**: Projekt mit allen Snapshots speichern.
- **Ordner**: gespeichertes Projekt öffnen.
- **?**: über SmartAstro, Version und Lizenzen.
- **Tasse**: die kostenlose Entwicklung von SmartAstro unterstützen.
- Rechts: Name des offenen Projekts und die üblichen Fensterknöpfe.


### 1.2 Menüleiste

Jedes Menü ist unten geöffnet abgebildet, danach steht, was seine Einträge tun.


#### 1.2.1 Datei

<p align="center"><img src="../img/de/menu_0.png" width="520" alt="Datei"></p>

| Eintrag | Funktion |
|---|---|
| **Neu** | Leeres Fenster wie nach einem Neustart. |
| **Bild(er) laden** | Öffnet ein Bild oder zwei bis drei Einzelfilter-Bilder auf einmal. |
| **Projekt speichern** | Speichert alle Snapshots als Projekt. |
| **Projekt laden** | Öffnet ein gespeichertes Projekt und setzt dort fort. |
| **FITS-Header anzeigen** | Zeigt den FITS-Header (Aufnahmedaten) des Bildes. |
| **Speicher bereinigen** | Findet alte Projektdateien und verschiebt sie in den Papierkorb. |
| **Beenden** | Beendet SmartAstro (fragt vorher, wenn etwas nicht gespeichert ist). |


#### 1.2.2 Ausgabe

<p align="center"><img src="../img/de/menu_1.png" width="520" alt="Ausgabe"></p>

| Eintrag | Funktion |
|---|---|
| **Exportieren** | Speichert das aktuelle Bild als JPG, PNG, TIFF oder FITS. |
| **Objektbeschriftung** | Namen von Nebeln, Galaxien und Sternhaufen. |
| **Signatur** | Ihr Name oder Logo im Bild. |
| **Infokasten** | Kasten mit den Daten des Bildes. |
| **Workflow-Bild** | Alle Schritte als Kacheln in einem Bild. |
| **Vorher/Nachher** | Original-Stack und Ergebnis nebeneinander. |


#### 1.2.3 Ansicht

<p align="center"><img src="../img/de/menu_2.png" width="520" alt="Ansicht"></p>

| Eintrag | Funktion |
|---|---|
| **In Vergleichsfenster** | Öffnet den gezeigten Stand in einem eigenen Fenster. |
| **A/B-Wippe** | Wippe zwischen A/B-Stand und aktuellem Stand. |
| **Einpassen** | Ganzes Bild im Fenster. |
| **100 %** | Ein Bildschirmpunkt je Bildpunkt. |
| **Tooltips ein/aus** | Schaltet die kurzen Erklärungen unter der Maus ein oder aus. |


#### 1.2.4 Workflow

<p align="center"><img src="../img/de/menu_3.png" width="520" alt="Workflow"></p>

| Eintrag | Funktion |
|---|---|
| **Letzten Schritt rückgängig** | Entfernt den zuletzt gerechneten Schritt. |
| **Workflow speichern** | Speichert Reihenfolge, Werkzeuge und Werte der Schritte. |
| **Workflow laden** | Lädt einen gespeicherten Workflow. |
| **Workflow verwalten** | Workflow löschen oder als Favorit markieren (wird bei jedem Start geladen). |
| **Auf Standard zurücksetzen** | Zurück zum Standard-Workflow. |


#### 1.2.5 Auto-Workflow

**✦ Auto-Workflow** ist ein Knopf direkt in der Menüleiste. Er öffnet das Fenster Auto-Workflow (Kapitel 4).


#### 1.2.6 Einstellungen

<p align="center"><img src="../img/de/menu_5.png" width="520" alt="Einstellungen"></p>

<p align="center"><img src="../img/de/menu_5_sub.png" width="560" alt="Sprache"></p>

| Eintrag | Funktion |
|---|---|
| **Externe Werkzeuge** | Pfade von GraXpert, Cosmic Clarity, RC Astro und StarNet, mit Test. |
| **Sternkatalog (offline)** | Optionaler lokaler Gaia-Sternkatalog: herunterladen (ca. 1,1 GB), Status, löschen. Macht „Position bestimmen“ schneller und offline nutzbar. |
| **Sprache** | Sprache des Programms (nach Neustart). |
| **Nach Updates suchen** | Sucht auf GitHub nach einer neueren Version. |


## 2. Das Hauptfenster


### 2.1 Phasen

<p align="center"><img src="../img/de/phases.png" width="340" alt="Phasen"></p>

Die sechs Karten oben links sind die Phasen der Bearbeitung. Jede zeigt ein kleines Sternbild, das mit jedem erledigten Schritt Sterne dazubekommt, und die Zahl der erledigten Schritte. Ein Klick auf eine Karte zeigt ihre Schritte. Die farbige Linie folgt einem Nachthimmel von der Dämmerung bis zum Morgen: Sie zeigt, wo Sie im ganzen Ablauf stehen.


### 2.2 Schrittliste

<p align="center"><img src="../img/de/steplist.png" width="340" alt="Schrittliste"></p>

Die Schritte der gewählten Phase. Gefüllter Stern = erledigt, leerer Stern = offen, grau = übersprungen. Schritte lassen sich innerhalb ihrer Phase per Drag & Drop verschieben. **+ Funktion einfügen** fügt einen weiteren Schritt hinzu (auch einen schon vorhandenen, z. B. ein zweites Entrauschen).


### 2.3 Optionen

<p align="center"><img src="../img/de/options.png" width="340" alt="Optionen"></p>

- **Werkzeug**: die Verfahren für diesen Schritt. **Alle vergleichen** rechnet mehrere davon und zeigt sie nebeneinander.
- **Regler**: Jeder Regler startet mit dem Wert, der aus Ihrem Bild gemessen wurde. **↺ Auto** neben einem Regler setzt ihn darauf zurück, **Empfohlene Werte** setzt alle.
- **Live-Vorschau**: Live-Werkzeuge zeigen jede Änderung sofort im Bild. Übernommen wird sie erst mit **Ausführen**.
- **SmartMask**: beschränkt den Schritt auf Nebel oder Galaxie. **Maskenstärke** 1 = eng am Objekt, 0 = ganzes Bild. **Maske im Bild zeigen** zeigt den Bereich.
- **Ausführen** rechnet den Schritt. Sie bleiben im Schritt, und **Nächster Schritt** wird hervorgehoben. Ändern Sie danach einen Wert, ist wieder **Ausführen** hervorgehoben.
- **Überspringen** lässt den Schritt aus, **↺** (Zurücksetzen) macht ihn rückgängig. **← Vorheriger Schritt** und **Nächster Schritt →** wechseln den Schritt, ohne etwas zu rechnen.
- Werkzeuge, die ein externes Programm brauchen, zeigen **⚙ Pfad einrichten …**, solange es nicht eingerichtet ist.


### 2.4 Bildfläche und Werkzeugleisten

<p align="center"><img src="../img/de/toolbars.png" alt="Bildfläche und Werkzeugleisten"></p>

- **Einpassen** zeigt das ganze Bild, **100 %** einen Bildschirmpunkt je Bildpunkt. Mausrad zoomt, Ziehen verschiebt das Bild.
- **A/B-Vergleich** (Strg+B) legt eine Wippe über das Bild: links der für A/B markierte Stand, rechts der aktuelle.
- **Ins Vergleichsfenster** (Strg+K) öffnet den aktuellen Stand in einem eigenen Fenster. **Verknüpft**: Zoom und Verschieben wirken in allen Fenstern gleich.
- **Ergebnis speichern** (Strg+E) öffnet den Export (Kapitel 5.1).
- Zeile **Bild**: **Info** (Objekt, Bildfeld, Belichtung, Gerät), **Gitter** (Himmelskoordinaten), **Objekte** (Namen von Nebeln, Galaxien und Sternhaufen), **Maßstab** (Maßstab und Kompass). Die Position am Himmel wird bei Bedarf automatisch bestimmt.
- Rechts in der Zeile: Bildgröße und ob das Bild noch linear oder schon gestreckt ist. Die Statusleiste unten zeigt die Datei.

<p align="center"><img src="../img/de/ab_compare.jpg" width="420" alt="A/B-Vergleich: Wippe zwischen zwei Ständen"> <img src="../img/de/layers_on.jpg" width="420" alt="Infobox und Objektnamen über dem Bild"><br><sub>A/B-Vergleich: Wippe zwischen zwei Ständen  ·  Infobox und Objektnamen über dem Bild</sub></p>


### 2.5 Snapshot-Leiste

Jeder gerechnete Schritt bleibt als Snapshot mit kleinem Bild, Werkzeug und verwendeten Werten erhalten. Kapitel 6 erklärt alles dazu.

<!-- pagebreak -->

## 3. Phasen und Schritte

Dieses Kapitel geht jeden Schritt in der Reihenfolge des Standard-Workflows durch. Zu jedem Schritt stehen zwei echte Beispiele nebeneinander: links die **Waterbug-Galaxie (NGC 5033)**, ein Breitband-Farbbild, rechts **NGC 7000** mit Duo-Band-Filter, veredelt mit dem Hubble-Look **Soft**. Jede Hälfte zeigt die linke Fensterspalte mit den verwendeten Optionen und das Ergebnis im Bild.


### 3.1 Phase Vorbereiten

*linear · Bild säubern*


#### 3.1.1 Zuschneiden

Schneidet die unsauberen Ränder ab, die beim Stacken entstehen. Am besten als erster Schritt, damit spätere Schritte nicht von den Rändern gestört werden.  
*Fachbegriff: SmartCrop*

**Bedienelemente:**

- **Winkel**
- **Leere Ränder entfernen**
- **Rauschen zeigen**

<p align="center"><img src="../img/de/step_crop.jpg" alt="Beispiel · Zuschneiden"></p>


#### 3.1.2 Position bestimmen

Findet heraus, welcher Himmelsausschnitt auf dem Bild ist, indem die Sterne mit dem Gaia-Katalog verglichen werden. Das braucht die Farbkalibrierung, die Objektbeschriftung und der Infokasten. Internet ist nur beim ersten Mal für diesen Himmelsbereich nötig.  
*Fachbegriff: Plate Solving*

**Sternkatalog offline (optional)**

<img src="../img/de/catalog_dialog.png" align="right" width="400" alt="Einstellungen › Sternkatalog (offline)">

Ohne weiteren Download fragt **Position bestimmen** die Sterne jedes neuen Himmelsausschnitts bei Online-Servern ab. Optional lässt sich einmalig ein lokaler Gaia-DR3-Sternkatalog herunterladen: Dann ist **Position bestimmen** schneller und funktioniert ohne Internet. In den Optionen des Schritts zeigt der Bereich **Sternkatalog**, ob er installiert ist; wenn nicht, startet **Gaia-Katalog herunterladen** den Download. Dasselbe gibt es unter **Einstellungen › Sternkatalog (offline)**, dort zusätzlich **Löschen**.

- Download: ca. 1,1 GB, entpackt ca. 1,5 GB, abgelegt im SmartAstro-Ordner unter `catalog\gaia`.
- Der Fortschritt zeigt Megabyte, Geschwindigkeit und Restzeit. **Abbrechen** hält den Download an; ein erneuter Start setzt ihn dort fort. Der Download läuft im Hintergrund, du kannst weiterarbeiten.
- Daten: Gaia DR3 (ESA/Gaia/DPAC), Siril Astrometry Catalogue, Lizenz CC BY 4.0.

<p align="center"><img src="../img/de/step_solve.jpg" alt="Beispiel · Position bestimmen"></p>


#### 3.1.3 Hotpixel entfernen

Findet einzelne, falsch leuchtende (heiße, rot) oder zu dunkle (kalte, blau) Pixel und ersetzt sie durch ihre Umgebung. Die Werte werden aus deinem Bild ermittelt; Sternkerne werden geschützt.  
*Fachbegriff: Cosmetic Correction*

**Bedienelemente:**

- **Heiße Pixel (Hot)**
- **Kalte Pixel (Cold)**
- **Im Bild zeigen**

<p align="center"><img src="../img/de/step_cosmetic.jpg" alt="Beispiel · Hotpixel entfernen"></p>


#### 3.1.4 Gradient entfernen

Entfernt Lichtverschmutzung und ungleichmäßige Helligkeit im Hintergrund, damit der Himmel überall gleich dunkel ist.  
*Fachbegriff: Background Extraction*

**Werkzeuge:** **SmartGradient** · **GraXpert** ¹ · **Vergleiche beide**

**Bedienelemente:**

- **Stärke**

<p align="center"><img src="../img/de/step_gradient.jpg" alt="Beispiel · Gradient entfernen"></p>


#### 3.1.5 Hintergrund neutralisieren

Macht den Himmelshintergrund farbneutral grau. Automatisch: SmartAstro sucht die dunkelsten sternfreien Himmelsstellen selbst (keine Rechteckauswahl nötig) und gleicht die drei Farbkanäle dort per Versatz an. Stärke 100 % = ganz neutral, kleiner = etwas von der ursprünglichen Himmelsfarbe bleibt.  
*Fachbegriff: Background Neutralization*

**Werkzeuge:** **Automatisch**

**Bedienelemente:**

- **Stärke**

<p align="center"><img src="../img/de/step_bgneutral.jpg" alt="Beispiel · Hintergrund neutralisieren"></p>


### 3.2 Phase Kalibrieren

*linear · Farbe*


#### 3.2.1 Farbkalibrierung

Stellt echte Farben her: Die Helligkeit jedes Sterns in Rot, Grün und Blau wird mit seinem gemessenen Gaia-Spektrum verglichen, passend zu Kamera und Filter. Danach ist ein sonnenähnlicher Stern weiß und der Himmel neutral grau.  
*Fachbegriff: SPCC*

**Bedienelemente:**

- **Bandbreite Hα / SII (nm)**
- **Bandbreite OIII (nm)**

<p align="center"><img src="../img/de/step_spcc.jpg" alt="Beispiel · Farbkalibrierung"></p>


#### 3.2.2 Grünstich entfernen

Entfernt einen grünen Farbstich. Die Stärke wird aus dem Bild bestimmt, meist reicht viel weniger als 1, sonst wird der Himmel rötlich.  
*Fachbegriff: SCNR*

**Bedienelemente:**

- **Stärke**

<p align="center"><img src="../img/de/step_scnr.jpg" alt="Beispiel · Grünstich entfernen"></p>


### 3.3 Phase Klären

*linear · Schärfe, Rauschen, Sterne lösen*


#### 3.3.1 Schärfen

Holt Details zurück, die durch Luftunruhe und Optik verwaschen wurden. Wirkt am besten auf dem noch linearen Bild.  
*Fachbegriff: Deconvolution*

**Werkzeuge:** **BlurXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manuell** · **Vergleiche alle**

**Bedienelemente:**

- **Stärke**

<p align="center"><img src="../img/de/step_sharpen.jpg" alt="Beispiel · Schärfen"></p>


#### 3.3.2 Entrauschen

Glättet das körnige Rauschen, vor allem im dunklen Hintergrund. Zu viel macht das Bild wachsartig.  
*Fachbegriff: Noise Reduction*

**Werkzeuge:** **NoiseXTerminator** ¹ · **GraXpert** ¹ · **Cosmic Clarity** ¹ · **Manuell** · **Vergleiche alle**

**Bedienelemente:**

- **Stärke**
- **Farbe**

<p align="center"><img src="../img/de/step_denoise.jpg" alt="Beispiel · Entrauschen"></p>


#### 3.3.3 Sterne entfernen

Trennt die Sterne vom Nebel. Der Nebel kann dann kräftiger bearbeitet werden; die Sterne kommen am Ende wieder dazu.  
*Fachbegriff: Star Removal*

**Werkzeuge:** **StarXTerminator** ¹ · **StarNet** ¹ · **Vergleiche alle**

<p align="center"><img src="../img/de/step_starless.jpg" alt="Beispiel · Sterne entfernen"></p>


### 3.4 Phase Strecken

*Tonwerte*


#### 3.4.1 Strecken

Macht das fast schwarze Rohbild sichtbar, indem dunkle Bereiche aufgehellt werden. Der wichtigste Schritt.  
*Fachbegriff: Stretch*

**Werkzeuge:** **SmartStretch** · **Ausgewogener Stretch** · **Hybrid-Stretch** · **Mitteltöne-Stretch** · **Vergleiche alle**

**Bedienelemente:**

- **Stärke**: Streckt das ganze Bild stärker (rechts) oder schwächer (links). 0 = aus dem Bild gemessen.
- **Hintergrund-Helligkeit**: Wie hell der leere Himmel im fertigen Bild wird. Der Streifen zeigt den echten Himmel deines Bildes bei jeder Reglerstellung. Gilt für alle Streckungen gleichzeitig, auch für „Vergleiche alle“. „Empfohlene Werte“ gibt jeder Streckung wieder ihren eigenen Wert.
- **Schatten-Beschnitt**: Alles, was dunkler ist als diese Grenze, wird schwarz. Weiter rechts: mehr Kontrast, aber schwache Nebel können verloren gehen.
- **Schwachen Nebel zeigen**: Holt Nebel hervor, der sich kaum vom Himmel abhebt. Das Korn wird dabei nicht stärker. Bei gut sichtbaren Objekten steht der Regler auf 0.
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **Helligkeit des Objekts**
- **Struktur**: Rechts mehr Kontrast dort, wo das Objekt wirklich Struktur hat. Links gleichmäßiger.
- **Helligkeit der Kerne**: So hell werden die hellsten Stellen des Objekts. Links bleibt mehr Zeichnung in der Mitte.
- **Farbe im Objekt**: Rechts kräftiger, links ruhiger. Die Automatik stellt sie so ein, dass das Bild nicht zu bunt wird.
- **Schwache Ausläufer**: Sehr schwache Teile, die am Objekt hängen (Gezeitenschweife, äußere Arme, ein schwacher Ausläufer), werden als sanfter Schimmer leicht angehoben. Der leere Himmel bleibt, wie er ist. 0 = aus.
- **Milchiger Grundton**: Legt die Strukturen von SmartStretch auf den weichen, milchigen Grundton des Hybrid-Streckens. Nur die großflächige Helligkeit kommt von Hybrid, feine Strukturen, Farben und Körnung bleiben von SmartStretch. 0 = aus, 1 = Grundton ganz wie Hybrid.
- **Maske kleiner / größer**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_stretch.jpg" alt="Beispiel · Strecken"></p>


#### 3.4.2 Kurven

Hellt Nebel oder Galaxie auf oder macht den Himmel etwas dunkler. Am Anfang ist die Kurve neutral und verändert nichts. Fünf Punkte sitzen an den markanten Stellen deines Bildes: Himmel, feine Strukturen, Objekt, helle Strukturen und Kerne.  
*Fachbegriff: Curves*

**Bedienelemente:**

- **Himmel**
- **Feine Strukturen**
- **Objekt**
- **Helle Strukturen**
- **Kerne**
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_curves.jpg" alt="Beispiel · Kurven"></p>


### 3.5 Phase Farbe

*gestreckt · Farben gestalten*


#### 3.5.1 Hubble-Look

Wasserstoff wird gold, Sauerstoff blau, wie bei den bekannten Hubble-Bildern. SmartAstro sucht im Hintergrund die Einstellung, die den typischen Hubble-Farben am nächsten kommt. Du wählst nur die Variante. Gedacht für Duo-Band-Bilder und Schmalband-Aufnahmen. Für mehr Paletten und mehr Einstellungen der Farben nutze das Programm QHC - Quick Hubble Creator.  
*Fachbegriff: Hubble Palette*

**Werkzeuge:** **Soft**: Zarte Gold- und Blautöne · **SHO**: Klassischer Hubble-Look: Gold und Blau · **HSO**: Wie SHO, aber wärmer · **Dynamisch**: Weich von Orange bis Türkisblau · **Natürlich**: Wasserstoff rot, Sauerstoff blau · **Vergleiche alle**: Alle fünf nebeneinander

**Bedienelemente:**

- **Anteil Blau (Sauerstoff)**: Rechts wird mehr vom Nebel blau, links mehr gold
- **Anteil Rot (Schwefel)**: Rechts wird mehr vom Nebel rostrot, links mehr gold
- **Farbkraft**
- **Stärke des Looks**
- **Zielfarbe Gold**: Farbton von Wasserstoff und Schwefel: links rötlicher, rechts gelber
- **Zielfarbe dunkle Bereiche**: Farbton der dunklen, schwachen Teile des Golds: links rostrot, rechts orange
- **Zielfarbe Blau**: Farbton von Sauerstoff: links türkis, rechts tiefblau
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

> Die Waterbug-Galaxie ist ein Breitbandbild: Dort wird der Hubble-Look übersprungen, er wirkt nur beim Duo-Band-Bild.

<p align="center"><img src="../img/de/step_hubble.jpg" alt="Beispiel · Hubble-Look"></p>


#### 3.5.2 Farbverschiebung

Dreht einzelne Farben in Richtung ihrer Nachbarn, ohne die Helligkeit zu verändern. Automatisch geschieht das nur nach dem Hubble-Look. Bilder mit natürlichen Farben bleiben unverändert.  
*Fachbegriff: Selective Color*

**Werkzeuge:** **Farbverschiebung**

**Bedienelemente:**

- **Rot**
- **Gelb**
- **Grün**
- **Türkis**
- **Blau**
- **Magenta**
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_colorshift.jpg" alt="Beispiel · Farbverschiebung"></p>


#### 3.5.3 Sättigung

Macht die Farben kräftiger oder ruhiger, alle zusammen oder jede Farbe einzeln.  
*Fachbegriff: Saturation*

**Bedienelemente:**

- **Alle Farben**: 1 = unverändert
- **Rot**
- **Gelb**
- **Grün**
- **Türkis**
- **Blau**
- **Magenta**
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_saturation.jpg" alt="Beispiel · Sättigung"></p>


### 3.6 Phase Veredeln

*gestreckt · zum Schluss Sterne zurück*


#### 3.6.1 Lokaler Kontrast

Lässt Strukturen im Nebel plastischer hervortreten, ohne das Rauschen im Hintergrund zu verstärken.  
*Fachbegriff: Local Contrast*

**Werkzeuge:** **Lokaler Kontrast**

**Bedienelemente:**

- **Stärke**
- **Strukturgröße**: Links feine Filamente, rechts große Formen
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_localcontrast.jpg" alt="Beispiel · Lokaler Kontrast"></p>


#### 3.6.2 Schleier entfernen

Nimmt einen milchigen Schleier über dem Nebel weg und gibt mehr Tiefe.  
*Fachbegriff: Veil*

**Bedienelemente:**

- **Stärke**
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_veil.jpg" alt="Beispiel · Schleier entfernen"></p>


#### 3.6.3 Nebel-Transparenz

Macht dichte Nebel durchscheinender, sodass Schichten im Inneren besser sichtbar werden.  
*Fachbegriff: Nebula Transparency*

**Bedienelemente:**

- **Stärke**
- **Maskenstärke**
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.
- **SmartMask verwenden**
- **Maske im Bild zeigen**

<p align="center"><img src="../img/de/step_transparency.jpg" alt="Beispiel · Nebel-Transparenz"></p>


#### 3.6.4 Feinentrauschen

Glättet das restliche Korn im gestreckten Bild. Vier KI-Modelle auf Basis von SCUNet arbeiten zusammen, 0,25 ist die übliche Stärke. Das Rechnen dauert je nach Bild ein bis drei Minuten, danach ist jede andere Stärke sofort da.  
*Fachbegriff: SCUNet*

**Werkzeuge:** **SCUNet Unified Smoothing**: Vier KI-Modelle in einem

**Bedienelemente:**

- **Stärke**

<p align="center"><img src="../img/de/step_finedn.jpg" alt="Beispiel · Feinentrauschen"></p>


#### 3.6.5 Sterne zurück

Setzt die Sterne wieder ins Bild. Du bestimmst ihre Größe, Helligkeit und Farbe.  
*Fachbegriff: Sterne wieder einsetzen*

**Werkzeuge:** **Sterne zurück**

**Bedienelemente:**

- **Sterngröße**: Kleiner: feine, dezente Sterne, der Nebel steht im Vordergrund. Größer: auch schwache Sterne werden sichtbar.
- **Helligkeit der Sterne**
- **Rote Sterne**: Farbkraft der rötlichen, kühlen Sterne. 1 = Farbe aus der Kalibrierung, links blasser, rechts kräftiger.
- **Gelbe Sterne**: Farbkraft der gelblichen Sterne, ähnlich unserer Sonne. 1 = Farbe aus der Kalibrierung, links blasser, rechts kräftiger.
- **Blaue Sterne**: Farbkraft der bläulichen, heißen Sterne. 1 = Farbe aus der Kalibrierung, links blasser, rechts kräftiger.
- **Live-Vorschau**: Zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit „Ausführen“.

<p align="center"><img src="../img/de/step_stars.jpg" alt="Beispiel · Sterne zurück"></p>

¹ GraXpert, Cosmic Clarity, RC Astro, StarNet: Externe Werkzeuge

<!-- pagebreak -->

## 4. Auto-Workflow

<p align="center"><img src="../img/de/auto_dialog.png" alt="Auto-Workflow"></p>

Der Auto-Workflow bearbeitet ein Bild oder alle FITS-Dateien eines Ordners mit allen Schritten, immer mit den Werten, die SmartAstro aus jedem Bild misst. Er nutzt genau dieselben Funktionen wie **Ausführen** im Hauptfenster.

- **Dateien wählen …** / **Ordner wählen …**: die Bilder. Dateien desselben Objekts mit verschiedenen Filtern (z. B. Ha, OIII, SII) werden zu einem Bild; der Filter jeder Datei lässt sich in der Liste prüfen und ändern.
- **Empfohlene Einstellungen**, **Letzte Einstellungen** oder **Einstellungen öffnen**: In der Schrittliste lässt sich jeder Schritt ein- und ausschalten, ein Werkzeug wählen und eigene Werte setzen (rechte Spalte).
- **Ausgabe**: Dateityp, Größe und Qualität wie beim Export, Beschriftungen im Bild, zusätzlich eine FITS-Datei, das Workflow-Bild und das Vorher/Nachher-Bild.
- **Alle Zwischenschritte behalten**: Jedes Bild wird als Projekt mit allen Snapshots gespeichert. Bei einem einzelnen Bild öffnet es sich danach im Hauptfenster.
- Vor dem Start schätzt SmartAstro Zeit und Speicherplatz. Die Ergebnisse liegen im Ordner *SmartAstro Ergebnisse* neben den Bildern.


## 5. Menü Ausgabe

<img src="../img/de/menu_1.png" align="right" width="460" alt="Menü Ausgabe">

Das Menü **Ausgabe** sammelt alles, was aus dem fertigen Bild ein Bild zum Teilen macht. Die Einstellungen bleiben erhalten und gelten auch für den Auto-Workflow.


### 5.1 Exportieren

<p align="center"><img src="../img/de/export_dialog.png" width="420" alt="Exportieren"> <img src="../img/examples/result.jpg" width="300" alt="Beispiel: fertiges Bild von NGC 7000"><br><sub>Beispiel: fertiges Bild von NGC 7000</sub></p>

- **Format**: JPG, PNG, TIFF oder FITS. FITS behält die Himmelskoordinaten und enthält nie Beschriftungen.
- **Größe**: volle Auflösung oder eine übliche Größe (4K-Bildschirm, Web und Foren, Full HD, Instagram und Messenger). Die zu erwartende Dateigröße wird angezeigt.
- **Qualität** bei JPG.
- **Im Bild**: Objektnamen, Gitter, Maßstab, Signatur und Infobox werden in JPG- und PNG-Dateien eingezeichnet.


### 5.2 Objektbeschriftung

<p align="center"><img src="../img/de/deco_objects.png" width="300" alt="Objektbeschriftung"> <img src="../img/de/deco_sign.png" width="300" alt="Signatur"> <img src="../img/de/deco_info.png" width="300" alt="Infobox"><br><sub>Objektbeschriftung  ·  Signatur  ·  Infobox</sub></p>

Benennt Nebel, Galaxien und Sternhaufen im Bild. **Stil** (minimal, klassisch, Sternkarte mit Farben nach Typ), **Höchstens so viele**, **Schriftgröße**, **Gebräuchliche Namen zeigen** und **Farbe**.


### 5.3 Signatur

Ihr Name oder ein Logo im Bild: **Text**, **Logo**, **Schrift**, **Position**, **Schriftgröße**, **Deckkraft** und **Farbe**.


### 5.4 Infobox

Ein kleiner Kasten mit den Daten des Bildes: Name, Katalognummern, Typ, Entfernung, Helligkeit und Größe, Gerät und Belichtung. Jede Zeile lässt sich ein- und ausschalten.


### 5.5 Workflow-Bild

Ein Bild, das jeden Schritt als Kachel zeigt, vom Roh-Stack bis zum Ergebnis, mit Titel, zweiter Zeile und Autor. Wählbar ist, welche Schritte gezeigt werden und ob das Ergebnis groß darunter steht.

<p align="center"><img src="../img/de/poster_dialog.png" width="420" alt="Workflow-Bild"> <img src="../img/examples/workflow.jpg" width="420" alt="Beispiel: Workflow-Bild"><br><sub>Beispiel: Workflow-Bild</sub></p>


### 5.6 Vorher/Nachher

Links der Original-Stack, rechts das Ergebnis, im selben Himmelsausschnitt. Formate 16:9, 1:1 oder ganzes Bild; kleine Objekte werden vergrößert.

<p align="center"><img src="../img/de/beforeafter_dialog.jpg" width="420" alt="Vorher/Nachher"> <img src="../img/examples/beforeafter.jpg" width="420" alt="Beispiel: Vorher/Nachher-Bild"><br><sub>Beispiel: Vorher/Nachher-Bild</sub></p>


## 6. Snapshots

<p align="center"><img src="../img/de/snapbar.png" width="200" alt="Snapshots"></p>

- Jedes **Ausführen** legt rechts einen Snapshot an: Bild, Schritt, Werkzeug und Werte.
- **Klick** auf einen Snapshot: zeigt diesen Stand und öffnet seinen Schritt mit den damals verwendeten Werten. Sie können die Werte ändern und den Schritt neu rechnen; spätere Stände bleiben erhalten, bis Sie einen Schritt neu ausführen (sie erscheinen blasser).
- **Doppelklick** oder **Zu diesem Stand zurück** (Rechtsklick-Menü): von diesem Stand aus weiterarbeiten.
- **Für A/B-Vergleich verwenden** (Rechtsklick, Sternsymbol): Dieser Snapshot ist die linke Seite der A/B-Wippe (Strg+B).
- **Ins Vergleichsfenster** (Rechtsklick oder Strg+K): öffnet den Snapshot in einem eigenen Fenster, um mehrere Stände nebeneinander zu vergleichen.
- **Strg+Z** (Workflow › Letzten Schritt rückgängig) entfernt den letzten Schritt; **↺** in den Optionen macht den gezeigten Schritt rückgängig.
- **Datei › Projekt speichern** sichert alle Snapshots auf der Festplatte; **Datei › Projekt öffnen** setzt später genau dort fort. **Datei › Speicher bereinigen** verschiebt alte Projektdateien in den Papierkorb.

<p align="center"><img src="../img/de/compare_window.png" width="620" alt="Vergleichsfenster"></p>


## 7. Tastenkürzel

| Tasten | Aktion |
|---|---|
| `Ctrl+N` | Neu |
| `Ctrl+O` | Bild(er) laden |
| `Ctrl+S` | Projekt speichern |
| `Ctrl+L` | Projekt laden |
| `Ctrl+Q` | Beenden |
| `Ctrl+E` | Exportieren |
| `Ctrl+K` | In Vergleichsfenster |
| `Ctrl+B` | A/B-Wippe |
| `Ctrl+0` | Einpassen |
| `Ctrl+1` | 100 % |
| `Ctrl+Z` | Letzten Schritt rückgängig |

