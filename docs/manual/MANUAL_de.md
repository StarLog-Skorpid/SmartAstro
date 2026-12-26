<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Benutzerhandbuch</h1>

🌐 [English](MANUAL_en.md) · [Deutsch](MANUAL_de.md) · [Español](MANUAL_es.md) · [Français](MANUAL_fr.md) · [简体中文](MANUAL_zh.md) · [PDF](../pdf/SmartAstro_Manual_DE.pdf)

<p align="center"><b>Vom ersten Start bis zum fertigen Bild: alle Menüs, alle Schritte, das Hubble-Studio mit Expertenmodus, der Auto-Workflow und alle Ausgaben.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Inhalt

- [1. Erste Schritte](#1-erste-schritte)
  - [1.1 Was du brauchst](#11-was-du-brauchst)
  - [1.2 Welche Bilder du öffnen kannst](#12-welche-bilder-du-öffnen-kannst)
  - [1.3 Das erste Bild in sieben Schritten](#13-das-erste-bild-in-sieben-schritten)
- [2. Das Programmfenster](#2-das-programmfenster)
  - [2.1 Überblick](#21-überblick)
  - [2.2 Titelleiste](#22-titelleiste)
  - [2.3 Phasen und Schritte](#23-phasen-und-schritte)
  - [2.4 Optionen](#24-optionen)
  - [2.5 Bild und Werkzeugleisten](#25-bild-und-werkzeugleisten)
  - [2.6 Snapshots](#26-snapshots)
  - [2.7 Vergleichen](#27-vergleichen)
- [3. Die Menüs](#3-die-menüs)
  - [3.1 Datei](#31-datei)
  - [3.2 Ausgabe](#32-ausgabe)
  - [3.3 Ansicht](#33-ansicht)
  - [3.4 Workflow](#34-workflow)
  - [3.5 Blend In, Auto-Workflow und YouTube](#35-blend-in-auto-workflow-und-youtube)
  - [3.6 Einstellungen](#36-einstellungen)
- [4. Phasen und Schritte](#4-phasen-und-schritte)
  - [4.1 Phase Vorbereiten](#41-phase-vorbereiten)
  - [4.2 Phase Kalibrieren](#42-phase-kalibrieren)
  - [4.3 Phase Klären](#43-phase-klären)
  - [4.4 Phase Strecken](#44-phase-strecken)
  - [4.5 Phase Farbe](#45-phase-farbe)
  - [4.6 Phase Veredeln](#46-phase-veredeln)
- [5. Das Hubble-Studio](#5-das-hubble-studio)
  - [5.1 Drei Wege zum Look](#51-drei-wege-zum-look)
  - [5.2 Modus Einfach](#52-modus-einfach)
  - [5.3 Die drei Prüfpunkte](#53-die-drei-prüfpunkte)
  - [5.4 Modus Experte](#54-modus-experte)
  - [5.5 Die zwölf Paletten](#55-die-zwölf-paletten)
  - [5.6 Gut zu wissen](#56-gut-zu-wissen)
- [6. Der Auto-Workflow](#6-der-auto-workflow)
  - [6.1 Bilder wählen](#61-bilder-wählen)
  - [6.2 Schritte einstellen](#62-schritte-einstellen)
  - [6.3 Ausgabe wählen](#63-ausgabe-wählen)
  - [6.4 Während der Arbeit](#64-während-der-arbeit)
  - [6.5 Eigene Workflows und der Favorit](#65-eigene-workflows-und-der-favorit)
- [7. Ergebnisse ausgeben](#7-ergebnisse-ausgeben)
  - [7.1 Exportieren](#71-exportieren)
  - [7.2 Beschriften](#72-beschriften)
  - [7.3 Workflow-Bild](#73-workflow-bild)
  - [7.4 Vorher/Nachher](#74-vorhernachher)
  - [7.5 Processing Clip](#75-processing-clip)
  - [7.6 Blend In](#76-blend-in)
- [8. Einstellungen und Pflege](#8-einstellungen-und-pflege)
  - [8.1 Externe Werkzeuge](#81-externe-werkzeuge)
  - [8.2 Kataloge für die Arbeit ohne Internet](#82-kataloge-für-die-arbeit-ohne-internet)
  - [8.3 Sprache und Updates](#83-sprache-und-updates)
  - [8.4 Projekte und Speicherplatz](#84-projekte-und-speicherplatz)
  - [8.5 Einen Fehler melden](#85-einen-fehler-melden)
- [9. Hilfe bei Problemen](#9-hilfe-bei-problemen)
- [10. Tastenkürzel](#10-tastenkürzel)

---

## 1. Erste Schritte

SmartAstro macht aus dem gestackten Bild deines Smart-Teleskops ein fertiges Astrofoto. Das Programm führt dich in sechs Phasen durch die Bearbeitung. Jeder Schritt misst dein Bild und stellt seine Regler selbst ein. Oft reicht deshalb ein Klick auf **Ausführen**. Dein Originalbild wird dabei nie verändert.

### 1.1 Was du brauchst

<img src="../img/manual/de/first_found.jpg" align="right" width="385" alt="Was du brauchst">

SmartAstro ist eine einzelne EXE-Datei für Windows. Du musst nichts installieren: Lege die Datei in einen eigenen Ordner und starte sie dort. Beim ersten Start wählst du deine Sprache. Danach sucht SmartAstro auf deinem PC nach den Programmen, mit denen es zusammenarbeitet, und zeigt, was gefunden wurde.

- **GraXpert** (kostenlos) entfernt Gradienten, entrauscht und schärft.
- **StarNet** (kostenlos) entfernt die Sterne, damit du den Nebel getrennt bearbeiten kannst.
- **Cosmic Clarity** (kostenlos) schärft und entrauscht.
- **SyQon** (kostenloses Konto) schärft, entrauscht und entfernt Sterne.
- **RC Astro** (kostenpflichtig, nicht nötig) bringt BlurXTerminator, NoiseXTerminator und StarXTerminator mit.

Lade am besten vor dem ersten Bild wenigstens GraXpert und StarNet herunter. Ohne StarNet, StarXTerminator oder SyQon lassen sich die Sterne nicht entfernen. Wie du die Programme einrichtest und testest, steht in Kapitel 8.1.

<br clear="right">

### 1.2 Welche Bilder du öffnen kannst

SmartAstro liest FITS, XISF (PixInsight), TIFF, PNG und JPG. Am besten ist der lineare Stack, so wie ihn das Teleskop oder das Stacking-Programm speichert. Ziehe die Dateien einfach auf das Fenster oder nimm **Datei › Bild(er) laden**. SmartAstro erkennt selbst, was zusammengehört, und legt die Dateien anhand der Sterne genau übereinander.

| Was du öffnest | Was SmartAstro daraus macht |
|---|---|
| **Eine Datei** | Ein Farbbild oder ein Duo-Band-Bild. |
| **Zwei Duo-Band-Dateien** (Hα/OIII und SII/OIII) | Ein Bild mit echtem Schwefel für die Hubble-Palette. |
| **Zwei bis drei Einzelfilter** (z. B. Ha, OIII, SII) | Ein Farbbild aus den Emissionslinien. |
| **Mehrere Stacks desselben Objekts** | Ein Bild mit weniger Rauschen. Stacks mit gleichem Gerät und Filter zählen nach ihrer Belichtungszeit. |
| **Dieselbe Galaxie ohne und mit Duo-Band-Filter** (z. B. Seestar IRCUT und LP) | Das natürliche Bild, dazu die roten Wasserstoffgebiete aus der zweiten Datei (Schritt **Hα einfärben**, Kapitel 4.2). |

<img src="../img/manual/de/filter_dialog.jpg" align="right" width="364" alt="Welche Bilder du öffnen kannst">

Nach dem Laden fragt SmartAstro nach dem **Filter der Aufnahme**. Meist steht er schon in der Datei und du bestätigst nur mit **Ja, stimmt**. Die Antwort ist wichtig: Von ihr hängt ab, wie die Farben kalibriert werden und ob der Hubble-Look angeboten wird.

<br clear="right">

### 1.3 Das erste Bild in sieben Schritten

1. Ziehe dein Bild auf das Fenster und bestätige den Filter.
2. Links steht der erste Schritt, **Zuschneiden**. Klicke auf **Ausführen**.
3. Klicke auf **Schritt vor →**. So gehst du Schritt für Schritt weiter. Mit **Ausführen** rechnest du einen Schritt, mit **Überspringen** lässt du ihn aus.
4. Nach **Strecken** wird das Bild hell und du siehst, was wirklich darin steckt.
5. Bei Nebeln mit Duo-Band-Filter wählst du im Schritt **Hubble-Studio** deinen Farblook.
6. Mit **Sterne zurück** kommen die Sterne wieder ins Bild, danach glättet **Feinentrauschen** das letzte Korn.
7. Klicke oben rechts auf **Ergebnis speichern**.

> **Wenn es schnell gehen soll:** Der Knopf **Auto-Workflow** in der Menüleiste erledigt alle Schritte allein, für ein Bild oder einen ganzen Ordner (Kapitel 6).

<p align="center"><img src="../img/manual/de/start_page.jpg" width="614" alt="Das erste Bild in sieben Schritten"><br><sub>Die Startseite: Datei ablegen, Projekt laden oder gleich den Auto-Workflow starten. Zuletzt benutzte Projekte stehen darunter.</sub></p>

## 2. Das Programmfenster

### 2.1 Überblick

<p align="center"><img src="../img/manual/de/window_full.jpg" width="100%" alt="Überblick"></p>

1. **Titelleiste** mit den Knöpfen für Ordner und Projekte und allen Menüs.
2. **Phasen:** die sechs Abschnitte der Bearbeitung.
3. **Schritte** der gewählten Phase.
4. **Optionen** des gewählten Schritts.
5. **Bild** mit den Werkzeugleisten darüber.
6. **Snapshots:** jeder gerechnete Schritt als kleines Bild.
7. **Ergebnis speichern** und darunter die Knöpfe zum Spiegeln und Drehen.

### 2.2 Titelleiste

<p align="center"><img src="../img/manual/de/titlebar.jpg" width="100%" alt="Titelleiste"></p>

- **Haus:** Arbeitsordner wählen. Dort legt SmartAstro alle Bilder und Projektdaten ab.
- **Blatt:** alles leeren und neu anfangen.
- **Diskette** und **Ordner:** Projekt speichern und Projekt laden.
- **Menüs:** Kapitel 3 erklärt jeden Eintrag.
- **Tasse:** Version, Kontakt und Unterstützung auf Ko-fi.
- **Fragezeichen:** Kurzanleitung, Handbuch, Video-Anleitung und Lizenzen.

### 2.3 Phasen und Schritte

<img src="../img/manual/de/phases.jpg" align="right" width="385" alt="Phasen und Schritte">

Jede Karte steht für eine Phase. Ihr kleines Sternbild bekommt mit jedem erledigten Schritt einen Stern dazu. Die Zahl darunter zeigt, wie viele Schritte fertig sind. Ein Klick auf eine Karte zeigt ihre Schritte.

<br clear="right">

<img src="../img/manual/de/steplist.jpg" align="right" width="385" alt="Phasen und Schritte">

In der Schrittliste bedeutet ein goldener Stern erledigt und ein leerer Stern offen. Übersprungene Schritte sind grau. Du kannst Schritte innerhalb ihrer Phase mit der Maus verschieben. **+ Funktion einfügen** fügt einen weiteren Schritt ein, zum Beispiel ein zweites Mal **Entrauschen**.

Farbige Striche zeigen den Weg durch die Nacht: Am Anfang ist der Himmel dämmrig blau, am Ende wird es Morgen. So siehst du immer, wo du im Ablauf stehst.

<br clear="right">

### 2.4 Optionen

<img src="../img/manual/de/opt_localcontrast.jpg" align="right" width="343" alt="Optionen">

Hier stellst du den gewählten Schritt ein. Die Startwerte sind aus deinem Bild gemessen.

- **Werkzeug**: Bei mehreren Verfahren wählst du hier eines aus. **Vergleiche alle** rechnet alle und zeigt sie nebeneinander.
- **Regler:** **↺ Auto** setzt einen Regler auf den gemessenen Wert zurück, **Empfohlene Werte** setzt alle zurück.
- **Live-Vorschau**: zeigt jede Änderung sofort im Bild. Übernommen wird sie erst mit **Ausführen**.
- **SmartMask verwenden**: Der Schritt wirkt nur im Nebel oder in der Galaxie, der Himmel bleibt ruhig. **Maskenstärke** 1 liegt eng am Objekt, 0 gilt für das ganze Bild. **Maske im Bild zeigen** macht die Maske sichtbar.
- **Ausführen** rechnet den Schritt und legt einen Snapshot an.
- **Überspringen** lässt den Schritt aus, **↺** macht ihn rückgängig.
- **← Schritt zurück** und **Schritt vor →** blättern nur, ohne etwas zu rechnen.

Ist ein externes Programm noch nicht eingerichtet, steht beim Werkzeug **⚙ Pfad einrichten**. Ein Klick führt direkt in die Einstellungen.

<br clear="right">

### 2.5 Bild und Werkzeugleisten

<p align="center"><img src="../img/manual/de/toolbars.jpg" width="100%" alt="Bild und Werkzeugleisten"></p>

- **Einpassen** zeigt das ganze Bild, **100 %** einen Bildschirmpunkt je Bildpunkt. Das Mausrad zoomt, Ziehen verschiebt das Bild.
- **A/B-Wippe** und **In Vergleichsfenster** vergleichen verschiedene Stände (Kapitel 2.7).
- **Bildinfo**, **Gitter**, **Objekte** und **Maßstab** blenden Angaben über dem Bild ein. Ist die Position am Himmel noch nicht bekannt, sucht SmartAstro sie automatisch.
- **Horizontal**, **Vertikal** und **90°** spiegeln und drehen das Bild. Alle Snapshots werden mitgedreht. Spät im Ablauf dauert das deshalb etwas länger.
- Rechts stehen die Bildgröße und der Zustand: **linear** (noch dunkel, wie aus dem Stacking) oder **gestreckt**.

### 2.6 Snapshots

<img src="../img/manual/de/snapbar.jpg" align="right" width="218" alt="Snapshots">

Jeder gerechnete Schritt bleibt als Snapshot rechts erhalten, mit kleinem Bild, Werkzeug und Werten. So geht nichts verloren und du kannst jederzeit zurück.

- **Doppelklick:** zurück zu diesem Stand. Der Schritt öffnet sich mit den damals benutzten Werten. Spätere Snapshots werden blasser und bleiben erhalten, bis du wieder einen Schritt ausführst.
- **Rechtsklick › Für A/B-Vergleich verwenden:** Dieser Snapshot wird zum Vorher-Bild. Ein Stern markiert ihn.
- **Rechtsklick › In Vergleichsfenster:** öffnet den Snapshot in einem eigenen Fenster.
- **Rechtsklick › Beschreibung bearbeiten:** eigene Worte für den Snapshot. Sie stehen auch auf dem Workflow-Bild.
- **Eigenes Bild einfügen**: Du hast das Bild zwischendurch in einem anderen Programm bearbeitet? Hier holst du es zurück und machst an derselben Stelle weiter.
- **Strg+Z** macht den letzten Schritt rückgängig.

Snapshots liegen im Arbeitsordner. Dauerhaft bleiben sie, wenn du das Projekt speicherst (Kapitel 8.4). Sollte SmartAstro einmal unerwartet enden, bietet es dir beim nächsten Start an, dort weiterzumachen.

<br clear="right">

### 2.7 Vergleichen

<p align="center"><img src="../img/manual/de/ab_compare.jpg" width="48%" alt="Vergleichen"> <img src="../img/manual/de/layers_on.jpg" width="48%" alt="Vergleichen"><br><sub>Links die A/B-Wippe zwischen zwei Ständen, rechts Bildinfo, Objektnamen und Maßstab über dem Bild</sub></p>

- **A/B-Wippe** (Strg+B): Eine Linie teilt das Bild. Links siehst du den markierten Vorher-Stand, rechts den aktuellen. Ziehe die Linie hin und her. Eine zweite Linie am Rand teilt das Bild auch quer.
- **In Vergleichsfenster** (Strg+K): öffnet beliebig viele Stände in eigenen Fenstern, auch auf einem zweiten Bildschirm. Mit **Verknüpft** zoomen und bewegen sich alle Fenster gemeinsam.

## 3. Die Menüs

### 3.1 Datei

<p align="center"><img src="../img/manual/de/menu_file.jpg" width="260" alt="Datei"></p>

| Eintrag | Was er tut |
|---|---|
| **Neu** | Leert alles, wie nach einem Neustart. |
| **Bild(er) laden** | Öffnet ein Bild oder mehrere zusammengehörige Dateien. |
| **Projekt speichern** | Speichert die Bearbeitung mit allen Snapshots. |
| **Projekt laden** | Öffnet ein Projekt und macht genau dort weiter. |
| **FITS-Header anzeigen** | Zeigt die Aufnahmedaten aus der FITS-Datei. |
| **Speicher bereinigen** | Findet alte Projekte und schafft Platz (Kapitel 8.4). |
| **Beenden** | Beendet SmartAstro und fragt vorher nach dem Speichern. |

### 3.2 Ausgabe

<p align="center"><img src="../img/manual/de/menu_output.jpg" width="260" alt="Ausgabe"></p>

| Eintrag | Was er tut |
|---|---|
| **Exportieren** | Speichert das gezeigte Bild als JPG, PNG, TIFF oder FITS. |
| **Objektbeschriftung** | Namen von Nebeln, Galaxien und Sternhaufen im Bild. |
| **Signatur** | Dein Name oder dein Logo im Bild. |
| **Infokasten** | Ein kleiner Kasten mit den Daten des Objekts. |
| **Workflow-Bild** | Alle Schritte als Kacheln auf einem Bild. |
| **Vorher/Nachher** | Stack und Ergebnis nebeneinander. |
| **Processing Clip** | Der Weg zum fertigen Bild als kurzes Video. |

Alle Ausgaben erklärt Kapitel 7.

### 3.3 Ansicht

<p align="center"><img src="../img/manual/de/menu_view.jpg" width="250" alt="Ansicht"></p>

| Eintrag | Was er tut |
|---|---|
| **In Vergleichsfenster** | Öffnet den gezeigten Stand in einem eigenen Fenster. |
| **A/B-Wippe** | Schaltet die Wippe zwischen zwei Ständen ein oder aus. |
| **Einpassen**, **100 %** | Ganzes Bild oder volle Vergrößerung. |
| **Horizontal spiegeln**, **Vertikal spiegeln** | Spiegelt das Bild mit allen Snapshots. |
| **90° im Uhrzeigersinn drehen** | Dreht das Bild mit allen Snapshots. |
| **Tooltips ein/aus** | Kurze Erklärungen unter der Maus und in den Optionen. |

### 3.4 Workflow

<p align="center"><img src="../img/manual/de/menu_workflow.jpg" width="250" alt="Workflow"></p>

| Eintrag | Was er tut |
|---|---|
| **Letzten Schritt rückgängig** | Nimmt den zuletzt gerechneten Schritt zurück. |
| **Workflow speichern** | Speichert Reihenfolge, Werkzeuge und Werte der Schritte. |
| **Workflow laden** | Lädt einen gespeicherten Workflow. |
| **Workflow verwalten** | Favorit festlegen, Workflows laden oder löschen (Kapitel 6.5). |
| **Auf Standard zurücksetzen** | Zurück zum Standard-Workflow. |

### 3.5 Blend In, Auto-Workflow und YouTube

Diese drei Einträge sind Knöpfe und öffnen sich direkt.

- **Blend In** mischt zwei Snapshots mit einem weichen Übergang (Kapitel 7.6).
- **Auto-Workflow** bearbeitet ein Bild oder einen ganzen Ordner allein (Kapitel 6).
- **YouTube** öffnet den Kanal mit den Video-Anleitungen im Browser.

### 3.6 Einstellungen

<p align="center"><img src="../img/manual/de/menu_settings.jpg" width="260" alt="Einstellungen"></p>

| Eintrag | Was er tut |
|---|---|
| **Externe Werkzeuge** | Externe Programme suchen, testen und einrichten. |
| **Sternkatalog (offline)** | Sternkataloge für die Arbeit ohne Internet. |
| **Sprache** | Fünf Sprachen, gilt nach einem Neustart. |
| **Nach Updates suchen** | Sucht nach einer neuen Version. |
| **Fehler melden** | Erstellt eine Datei für eine Fehlermeldung. |
| **Log-Datei öffnen** | Öffnet das Protokoll des Programms. |
| **Log-Ordner anzeigen** | Zeigt den Ordner mit den Protokollen. |

Mehr dazu in Kapitel 8.

## 4. Phasen und Schritte

Dieses Kapitel geht alle Schritte in der Reihenfolge des Standard-Workflows durch. Neben dem Text siehst du die Optionen, darunter ein echtes Beispiel. Die Beispiele zeigen den **Nordamerikanebel (NGC 7000)** und **IC 410**, beide mit Duo-Band-Filter, sowie die Galaxien **M 51** und **M 33** als natürliche Farbbilder.

### 4.1 Phase Vorbereiten

In dieser Phase wird der Stack sauber. Das Bild ist noch linear, SmartAstro hellt es nur für die Anzeige auf.

#### 4.1.1 Zuschneiden

<img src="../img/manual/de/opt_crop.jpg" align="right" width="250" alt="Zuschneiden">

Schneidet die unsauberen Ränder ab, die beim Stacken entstehen. Am besten als erster Schritt, damit spätere Schritte nicht von den Rändern gestört werden.<br><i>Fachbegriff: SmartCrop</i>

Beim Stacken entstehen am Rand Bereiche mit wenig Aufnahmen und viel Rauschen. Ziehe den Rahmen an seinen Griffen oder lass ihn setzen:

- **✦ Smart Crop** dreht das Bild so, dass der Rahmen möglichst viel von der Fläche mit gutem Signal behält.
- **Leere Ränder entfernen** schneidet nur die schwarzen Ränder ab.
- **Rauschen zeigen** färbt verrauschte Bereiche ein.
- **Winkel** dreht das Bild von Hand, **Format** legt ein Seitenverhältnis fest.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_crop_1.jpg" width="48%" alt="Zuschneiden"> <img src="../img/manual/common/step_crop_2.jpg" width="48%" alt="Zuschneiden"><br><sub>Stack von IC 410 mit ausgefransten Rändern und nach Smart Crop</sub></p>

#### 4.1.2 Position bestimmen

<img src="../img/manual/de/opt_solve.jpg" align="right" width="302" alt="Position bestimmen">

Findet heraus, welcher Himmelsausschnitt auf dem Bild ist, indem die Sterne mit dem Gaia-Katalog verglichen werden. Das braucht die Farbkalibrierung, die Objektbeschriftung und der Infokasten. Internet ist nur beim ersten Mal für diesen Himmelsbereich nötig.<br><i>Fachbegriff: Plate Solving</i>

Normalerweise genügt **Ausführen**, die Suche dauert wenige Sekunden. Danach zeigt SmartAstro Koordinaten, Bildfeld und Drehung. Mit dem Sternkatalog aus Kapitel 8.2 geht das auch ohne Internet.

<br clear="right">

#### 4.1.3 Hotpixel entfernen

<img src="../img/manual/de/opt_cosmetic.jpg" align="right" width="302" alt="Hotpixel entfernen">

Findet einzelne, falsch leuchtende (heiße, rot) oder zu dunkle (kalte, blau) Pixel und ersetzt sie durch ihre Umgebung. Die Werte werden aus deinem Bild ermittelt; Sternkerne werden geschützt.<br><i>Fachbegriff: Cosmetic Correction</i>

Das Diagramm zeigt, wie viele Pixel auffällig sind. Die Schwellen sind aus deinem Bild gemessen. Je kleiner der Wert, desto mehr Pixel werden ersetzt. **Im Bild zeigen** markiert die gefundenen Stellen.

<br clear="right">

#### 4.1.4 Gradient entfernen

<img src="../img/manual/de/opt_gradient.jpg" align="right" width="302" alt="Gradient entfernen">

Entfernt Lichtverschmutzung und ungleichmäßige Helligkeit im Hintergrund, damit der Himmel überall gleich dunkel ist.<br><i>Fachbegriff: Background Extraction</i>

- **SmartGradient** weiß, wo am Himmel Nebel und Galaxien liegen, und lässt sie in Ruhe. Es braucht kein externes Programm und ist die richtige Wahl für die meisten Bilder.
- **GraXpert** ist die Alternative. **Glättung** bestimmt, wie weich das Modell des Hintergrunds ist.
- **Vergleiche beide** rechnet beide und zeigt sie nebeneinander. Ein Klick wählt, **Übernehmen** macht die Variante zum Ergebnis.
- **Gradient zeigen** zeigt, was entfernt wurde. Siehst du darin deinen Nebel, war es zu viel.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_gradient_1.jpg" width="31%" alt="Gradient entfernen"> <img src="../img/manual/common/step_gradient_2.jpg" width="31%" alt="Gradient entfernen"> <img src="../img/manual/common/step_gradient_3.jpg" width="31%" alt="Gradient entfernen"><br><sub>Nordamerikanebel: vorher, der entfernte Gradient, nachher</sub></p>

#### 4.1.5 Hintergrund neutralisieren

<img src="../img/manual/de/opt_bgneutral.jpg" align="right" width="302" alt="Hintergrund neutralisieren">

Macht den Himmelshintergrund farbneutral grau. Automatisch: SmartAstro sucht die dunkelsten sternfreien Himmelsstellen selbst (keine Rechteckauswahl nötig) und gleicht die drei Farbkanäle dort per Versatz an. Stärke 100 % = ganz neutral, kleiner = etwas von der ursprünglichen Himmelsfarbe bleibt.<br><i>Fachbegriff: Background Neutralization</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_bgneutral_1.jpg" width="48%" alt="Hintergrund neutralisieren"> <img src="../img/manual/common/step_bgneutral_2.jpg" width="48%" alt="Hintergrund neutralisieren"><br><sub>M 51: vorher und nachher. Die Farben sind hier zur Verdeutlichung verstärkt.</sub></p>

### 4.2 Phase Kalibrieren

#### 4.2.1 Farbkalibrierung

<img src="../img/manual/de/opt_spcc.jpg" align="right" width="302" alt="Farbkalibrierung">

Stellt echte Farben her: Die Helligkeit jedes Sterns in Rot, Grün und Blau wird mit seinem gemessenen Gaia-Spektrum verglichen, passend zu Kamera und Filter. Danach ist ein sonnenähnlicher Stern weiß und der Himmel neutral grau.<br><i>Fachbegriff: SPCC</i>

SmartAstro liest Kamera und Filter aus der Datei. Prüfe die Auswahl, wenn du einen eigenen Filter benutzt hast. Bei Duo-Band-Filtern stellst du die Bandbreiten in Nanometern ein. **Bei Bildern mit Filter werden nur die Sterne kalibriert. Der Nebel bleibt, wie er ist**

Die Spektren der Sterne kommen aus dem Internet oder aus dem lokalen Katalog (Kapitel 8.2).

<br clear="right">

<p align="center"><img src="../img/manual/common/step_spcc_1.jpg" width="48%" alt="Farbkalibrierung"> <img src="../img/manual/common/step_spcc_2.jpg" width="48%" alt="Farbkalibrierung"><br><sub>M 51: vorher und nachher. Die Farben sind hier zur Verdeutlichung verstärkt.</sub></p>

#### 4.2.2 Grünstich entfernen

<img src="../img/manual/de/opt_scnr.jpg" align="right" width="302" alt="Grünstich entfernen">

Entfernt einen grünen Farbstich. Die Stärke wird aus dem Bild bestimmt, meist reicht viel weniger als 1, sonst wird der Himmel rötlich.<br><i>Fachbegriff: SCNR</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_scnr_1.jpg" width="48%" alt="Grünstich entfernen"> <img src="../img/manual/common/step_scnr_2.jpg" width="48%" alt="Grünstich entfernen"><br><sub>M 51: Der Grünstich ist weg, die Spiralarme sind wieder bläulich.</sub></p>

#### 4.2.3 Hα einfärben

<img src="../img/manual/de/opt_halpha.jpg" align="right" width="302" alt="Hα einfärben">

Holt die roten Wasserstoffgebiete einer Galaxie aus der Aufnahme mit Duo-Band-Filter und gibt sie in das Bild ohne diesen Filter. Sterne und Himmel behalten ihre Farbe. 0,25 ist dezent, 0,5 mittel, 1 kräftig, 0 lässt das Bild unverändert.<br><i>Fachbegriff: Hα aus zweiter Datei</i>

Dieser Schritt ist nur für Galaxien gedacht. Er ist gesperrt, solange nur eine Datei offen ist, und wird dann einfach übersprungen. So gehst du vor:

1. Öffne beide Stacks zusammen, zum Beispiel IRCUT und LP.
2. SmartAstro fragt, was du möchtest. Wähle **Hα einfärben**.
3. Bearbeite das natürliche Bild wie gewohnt. In diesem Schritt kommen die roten Gebiete dazu.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_halpha_1.jpg" width="48%" alt="Hα einfärben"> <img src="../img/manual/common/step_halpha_2.jpg" width="48%" alt="Hα einfärben"><br><sub>M 33: natürliches Bild und mit eingefärbtem Hα</sub></p>

### 4.3 Phase Klären

#### 4.3.1 Schärfen

<img src="../img/manual/de/opt_sharpen.jpg" align="right" width="302" alt="Schärfen">

Holt Details zurück, die durch Luftunruhe und Optik verwaschen wurden. Wirkt am besten auf dem noch linearen Bild.<br><i>Fachbegriff: Deconvolution</i>

**Empfohlene Werte ermitteln** probiert mehrere Stärken an deinem Bild aus und prüft dabei, ob Rauschen oder dunkle Ringe um Sterne entstehen. **Manuell** braucht kein externes Programm. Für GraXpert müssen einmalig die Modelle zum Schärfen geladen werden, der Knopf **⤓ Modelle laden** erklärt den Weg.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_sharpen_1.jpg" width="48%" alt="Schärfen"> <img src="../img/manual/common/step_sharpen_2.jpg" width="48%" alt="Schärfen"><br><sub>M 51: Spiralarme und Sterne werden feiner.</sub></p>

#### 4.3.2 Entrauschen

<img src="../img/manual/de/opt_denoise.jpg" align="right" width="302" alt="Entrauschen">

Glättet das körnige Rauschen, vor allem im dunklen Hintergrund. Zu viel macht das Bild wachsartig.<br><i>Fachbegriff: Noise Reduction</i>

Auch hier misst **Empfohlene Werte ermitteln**, wie viel dein Bild verträgt. **Farbe** glättet das bunte Farbrauschen getrennt von der Helligkeit. Lieber etwas Korn stehen lassen: Der letzte Schritt **Feinentrauschen** räumt später auf.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_denoise_1.jpg" width="48%" alt="Entrauschen"> <img src="../img/manual/common/step_denoise_2.jpg" width="48%" alt="Entrauschen"><br><sub>M 51: Das Farbrauschen im Himmel verschwindet, die Galaxie behält ihre Struktur.</sub></p>

#### 4.3.3 Sterne entfernen

<img src="../img/manual/de/opt_starless.jpg" align="right" width="302" alt="Sterne entfernen">

Trennt die Sterne vom Nebel. Der Nebel kann dann kräftiger bearbeitet werden; die Sterne kommen am Ende wieder dazu.<br><i>Fachbegriff: Star Removal</i>

- **Sterne anzeigen** und **Sternmaske anzeigen** zeigen, was herausgenommen wurde.
- **Gründlich (dauert länger)** hilft, wenn Sterne übrig bleiben. Das Werkzeug rechnet dann sorgfältiger und deutlich länger.
- **Vergleiche alle** rechnet alle eingerichteten Werkzeuge und zeigt sie nebeneinander.

> Das kostenlose Modell von SyQon (Axiom Mini) kann Reste und falsche Farben hinterlassen. Prüfe das Bild danach oder nimm StarNet.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_starless_1.jpg" width="31%" alt="Sterne entfernen"> <img src="../img/manual/common/step_starless_2.jpg" width="31%" alt="Sterne entfernen"> <img src="../img/manual/common/step_starless_3.jpg" width="31%" alt="Sterne entfernen"><br><sub>Mit Sternen, ohne Sterne und die herausgenommenen Sterne</sub></p>

### 4.4 Phase Strecken

#### 4.4.1 Strecken

<img src="../img/manual/de/opt_stretch.jpg" align="right" width="302" alt="Strecken">

Macht das fast schwarze Rohbild sichtbar, indem dunkle Bereiche aufgehellt werden. Der wichtigste Schritt.<br><i>Fachbegriff: Stretch</i>

Vor dem ersten Strecken berechnet SmartAstro die **SmartMask**. Sie sagt dem Programm, wo dein Objekt und wo der Himmel ist. Das passiert nur einmal je Bild und läuft teilweise schon im Hintergrund.

- **SmartStretch** streckt Objekt und Himmel getrennt und passt für fast alle Bilder.
- **Ausgewogener Stretch** und **Hybrid-Stretch** strecken gleichmäßig und wirken weicher.
- **Mitteltöne-Stretch** ist die klassische Methode.
- **Vergleiche alle** zeigt alle vier nebeneinander.

Die wichtigsten Regler von **SmartStretch**:

- **Stärke**: Streckt das ganze Bild stärker (rechts) oder schwächer (links). 0 = aus dem Bild gemessen.
- **Hintergrund-Helligkeit**: Wie hell der leere Himmel im fertigen Bild wird. Der Streifen zeigt den echten Himmel deines Bildes bei jeder Reglerstellung. Gilt für alle Streckungen gleichzeitig, auch für „Vergleiche alle“. „Empfohlene Werte“ gibt jeder Streckung wieder ihren eigenen Wert.
- **Struktur**: Rechts mehr Kontrast dort, wo das Objekt wirklich Struktur hat. Links gleichmäßiger.
- **Helligkeit der Kerne**: So hell werden die hellsten Stellen des Objekts. Links bleibt mehr Zeichnung in der Mitte.
- **Farbe im Objekt**: Rechts kräftiger, links ruhiger. Die Automatik stellt sie so ein, dass das Bild nicht zu bunt wird.
- **Schwache Ausläufer**: Sehr schwache Teile, die am Objekt hängen (Gezeitenschweife, äußere Arme, ein schwacher Ausläufer), werden als sanfter Schimmer leicht angehoben. Der leere Himmel bleibt, wie er ist. 0 = aus.
- **Milchiger Grundton**: Legt die Strukturen von SmartStretch auf den weichen, milchigen Grundton des Hybrid-Streckens. Nur die großflächige Helligkeit kommt von Hybrid, feine Strukturen, Farben und Körnung bleiben von SmartStretch. 0 = aus, 1 = Grundton ganz wie Hybrid.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Strecken"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Strecken"><br><sub>Der Nordamerikanebel ohne Sterne: linear (so dunkel ist es wirklich) und gestreckt</sub></p>

<p align="center"><img src="../img/manual/de/dock_stretch.jpg" width="650" alt="Strecken"><br><sub>Das Histogramm unter dem Bild: Ziehe eine Säule hoch, und dieser Helligkeitsbereich wird heller. Ein Doppelklick setzt sie zurück.</sub></p>

#### 4.4.2 Kurven

<img src="../img/manual/de/opt_curves.jpg" align="right" width="302" alt="Kurven">

Hellt Nebel oder Galaxie auf oder macht den Himmel etwas dunkler. Am Anfang ist die Kurve neutral und verändert nichts. Fünf Punkte sitzen an den markanten Stellen deines Bildes: Himmel, feine Strukturen, Objekt, helle Strukturen und Kerne.<br><i>Fachbegriff: Curves</i>

Zeige auf einen Punkt, und SmartAstro markiert im Bild, wo er wirkt. Ein Doppelklick setzt den Punkt zurück. Fertige Kurven gibt es auch: **Sanft**, **Kräftig**, **Dunkler Himmel** und **Helleres Objekt**.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_curves_1.jpg" width="48%" alt="Kurven"> <img src="../img/manual/common/step_curves_2.jpg" width="48%" alt="Kurven"><br><sub>Vorher und nachher: etwas mehr Kontrast, der Himmel bleibt ruhig.</sub></p>

### 4.5 Phase Farbe

#### 4.5.1 Hubble-Studio

<img src="../img/manual/de/opt_hubble.jpg" align="right" width="302" alt="Hubble-Studio">

Wasserstoff wird gold, Sauerstoff blau, wie bei den bekannten Hubble-Bildern. SmartAstro misst das Bild aus und stellt alles so ein, dass die typischen Hubble-Farben entstehen. Du wählst nur die Variante. Im Hubble-Studio kannst du jeden Schritt einzeln einstellen: Palette, Struktur, Zielfarben und Farbband. Gedacht für Duo-Band-Bilder und Schmalband-Aufnahmen.<br><i>Fachbegriff: Hubble Palette</i>

Für Farbbilder ohne Filter wird dieser Schritt übersprungen. Alles über das Hubble-Studio und seinen Expertenmodus steht in Kapitel 5.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="Hubble-Studio"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="Hubble-Studio"><br><sub>Aus dem roten Nebel wird Gold und Blau, hier mit der Palette Soft.</sub></p>

#### 4.5.2 Farbverschiebung

<img src="../img/manual/de/opt_colorshift.jpg" align="right" width="302" alt="Farbverschiebung">

Dreht einzelne Farben in Richtung ihrer Nachbarn, ohne die Helligkeit zu verändern. Automatisch geschieht das nur nach dem Hubble-Look. Bilder mit natürlichen Farben bleiben unverändert.<br><i>Fachbegriff: Selective Color</i>

Jeder Regler dreht eine Farbe zu ihren Nachbarn. Der Farbstreifen zeigt, wohin. So wird ein kräftiges Gelb zu Orange oder ein Türkis zu Blau.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_colorshift_1.jpg" width="48%" alt="Farbverschiebung"> <img src="../img/manual/common/step_colorshift_2.jpg" width="48%" alt="Farbverschiebung"><br><sub>Vorher und nachher mit den automatischen Werten</sub></p>

#### 4.5.3 Sättigung

<img src="../img/manual/de/opt_saturation.jpg" align="right" width="302" alt="Sättigung">

Macht die Farben kräftiger oder ruhiger, alle zusammen oder jede Farbe einzeln.<br><i>Fachbegriff: Saturation</i>

**Alle Farben** ändert das ganze Bild, darunter regelst du jede Farbe einzeln. Weniger ist oft mehr: Zu starke Farben machen Verläufe unruhig.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_saturation_1.jpg" width="48%" alt="Sättigung"> <img src="../img/manual/common/step_saturation_2.jpg" width="48%" alt="Sättigung"><br><sub>Vorher und nachher mit den automatischen Werten</sub></p>

### 4.6 Phase Veredeln

Die ersten drei Schritte sind absichtlich dezent voreingestellt. In den Beispielen sind sie kräftiger eingestellt, damit du die Wirkung gut siehst.

#### 4.6.1 Lokaler Kontrast

<img src="../img/manual/de/opt_localcontrast.jpg" align="right" width="302" alt="Lokaler Kontrast">

Lässt Strukturen im Nebel plastischer hervortreten, ohne das Rauschen im Hintergrund zu verstärken.<br><i>Fachbegriff: Local Contrast</i>

- **Strukturgröße**: Links feine Filamente, rechts große Formen.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_localcontrast_1.jpg" width="48%" alt="Lokaler Kontrast"> <img src="../img/manual/common/step_localcontrast_2.jpg" width="48%" alt="Lokaler Kontrast"><br><sub>Vorher und nachher mit Stärke 0,80</sub></p>

#### 4.6.2 Schleier entfernen

<img src="../img/manual/de/opt_veil.jpg" align="right" width="302" alt="Schleier entfernen">

Nimmt einen milchigen Schleier über dem Nebel weg und gibt mehr Tiefe.<br><i>Fachbegriff: Veil</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_veil_1.jpg" width="48%" alt="Schleier entfernen"> <img src="../img/manual/common/step_veil_2.jpg" width="48%" alt="Schleier entfernen"><br><sub>Vorher und nachher mit Stärke 0,70</sub></p>

#### 4.6.3 Nebel-Transparenz

<img src="../img/manual/de/opt_transparency.jpg" align="right" width="302" alt="Nebel-Transparenz">

Macht dichte Nebel durchscheinender, sodass Schichten im Inneren besser sichtbar werden.<br><i>Fachbegriff: Nebula Transparency</i>

<br clear="right">

<p align="center"><img src="../img/manual/common/step_transparency_1.jpg" width="48%" alt="Nebel-Transparenz"> <img src="../img/manual/common/step_transparency_2.jpg" width="48%" alt="Nebel-Transparenz"><br><sub>Vorher und nachher mit Stärke 0,80</sub></p>

#### 4.6.4 Sterne zurück

<img src="../img/manual/de/opt_stars.jpg" align="right" width="302" alt="Sterne zurück">

Setzt die Sterne wieder ins Bild. Du bestimmst ihre Größe, Helligkeit und Farbe.<br><i>Fachbegriff: Sterne wieder einsetzen</i>

- **Sterngröße**: Kleiner: feine, dezente Sterne, der Nebel steht im Vordergrund. Größer: auch schwache Sterne werden sichtbar.
- **Sternschärfe**: Macht den Rand der Sterne schmaler, ihre Mitte bleibt gleich hell. 0 = ohne Schärfung. Wie weit es gehen darf, wird am Bild geprüft, damit keine Ringe oder dunklen Höfe entstehen.
- **Halos abschwächen**: Zieht den Lichthof heller Sterne enger zusammen, zum Beispiel bei Aufnahmen mit LP-Filter. Die Mitte der Sterne, Nebel und Galaxien bleiben unverändert. Kein Stern wird dunkler als seine Umgebung, damit keine Löcher entstehen. 0 = aus.

**Helligkeit der Sterne** und die drei Farbregler ändern Helligkeit und Farbkraft der Sterne. Mit **Keine Sterne** bleibt das Bild sternlos, mit **Sterne laden** nimmst du ein eigenes Sternbild.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_stars_1.jpg" width="48%" alt="Sterne zurück"> <img src="../img/manual/common/step_stars_2.jpg" width="48%" alt="Sterne zurück"><br><sub>Ohne Sterne und mit den zurückgesetzten Sternen</sub></p>

#### 4.6.5 Feinentrauschen

<img src="../img/manual/de/opt_finedn.jpg" align="right" width="302" alt="Feinentrauschen">

Glättet das restliche Korn im gestreckten Bild. Vier KI-Modelle auf Basis von SCUNet arbeiten zusammen, 0,25 ist die übliche Stärke. Das Rechnen dauert je nach Bild ein bis drei Minuten, danach ist jede andere Stärke sofort da.<br><i>Fachbegriff: SCUNet</i>

Vor dem Rechnen schätzt SmartAstro die Dauer. Auf langsamen PCs kannst du weniger als vier KI-Netze wählen, der Unterschied ist meist kaum zu sehen.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_finedn_1.jpg" width="48%" alt="Feinentrauschen"> <img src="../img/manual/common/step_finedn_2.jpg" width="48%" alt="Feinentrauschen"><br><sub>Stark vergrößerter Himmel: Das restliche Korn ist geglättet.</sub></p>

## 5. Das Hubble-Studio

Der Hubble-Look zeigt nicht, was das Auge sehen würde, sondern welche Gase leuchten: Wasserstoff (Hα) und Schwefel (S-II) in Gold und Rost, Sauerstoff (O-III) in Blau. Du brauchst dafür ein Bild mit Duo-Band-Filter oder einzelne Schmalbandfilter.

### 5.1 Drei Wege zum Look

- **Ein Klick:** Wähle im Schritt **Hubble-Studio** eine Palette und klicke auf **Ausführen**. SmartAstro stellt alles passend ein.
- **Einfach:** **Hubble-Studio öffnen** führt dich mit wenigen Reglern durch fünf Schritte.
- **Experte:** ein Klick auf den Schalter oben im Studio. Hier gibt es zwölf Paletten und alle Einstellungen in sechs Schritten.

<p align="center"><img src="../img/manual/de/studio_window.jpg" width="780" alt="Drei Wege zum Look"><br><sub>Das Hubble-Studio, Modus Einfach. Das Bild zeigt jede Änderung sofort.</sub></p>

Im Studio gilt immer dasselbe:

- Alle Regler starten mit Werten, die aus deinem Bild gemessen sind. **↺ Auto** holt einen Wert zurück, **Alles automatisch** setzt alles zurück.
- Du kannst die Schritte der Reihe nach durchgehen oder oben direkt auf eine Karte klicken.
- **Übernehmen und zurück** rechnet den Look ins Bild und legt einen Snapshot an. Bis dahin bleibt dein Bild unverändert.
- **Abbrechen** verlässt das Studio, ohne etwas zu ändern.

### 5.2 Modus Einfach

<p align="center"><img src="../img/manual/de/st_lines.jpg" width="354" alt="Modus Einfach"> <img src="../img/manual/de/st_palette.jpg" width="266" alt="Modus Einfach"><br><sub>Linien und Palette</sub></p>

- **1 · Linien:** SmartAstro erkennt selbst, welche Linien im Bild stecken, und zieht das Wasserstofflicht ab, das in den Sauerstoffkanal gestreut ist. Hier stellst du auch die SmartMask ein.
- **2 · Palette:** **Soft** (zartes Gold und Blau), **SHO** (klassisch), **HSO** (wärmer), **Dynamisch** (weich von Orange nach Türkis) oder **Natürlich** (Wasserstoff rot, Sauerstoff blau).

<img src="../img/manual/de/st_targets.jpg" align="right" width="270" alt="Modus Einfach">

- **3 · Farben:** die genauen Farbtöne für **Rost**, **Gold** und **Blau**. Darunter liegt das **Farbband**: Ziehe die Griffe, um eine Farbe breiter oder schmaler zu machen, oder nimm **schmal**, **mittel** oder **breit**. Zielfarben und Farbband wirken bei **Soft** und **SHO**.
- **4 · Struktur:** **Struktur** holt Zeichnung und Kanten heraus, **Ruhe** glättet das Farbrauschen in dunklen Bereichen.
- **5 · Abschluss:** **Farbkraft** für den ganzen Look, dazu drei Prüfpunkte.

<br clear="right">

<p align="center"><img src="../img/manual/de/st_structure.jpg" width="52%" alt="Modus Einfach"> <img src="../img/manual/de/st_finish.jpg" width="43%" alt="Modus Einfach"><br><sub>Struktur und Abschluss</sub></p>

### 5.3 Die drei Prüfpunkte

Im letzten Schritt misst SmartAstro dein Bild, in beiden Modi. Ein grüner Punkt heißt: alles in Ordnung. Ein gelber Punkt weist auf eine Schwäche hin. Halte die Maus darüber, dann siehst du den gemessenen Wert.

| Prüfpunkt | Wenn er gelb wird |
|---|---|
| **Die Linien haben klar verschiedene Farben** | Gehe zurück zu **Farben**: Schiebe Gold und Blau weiter auseinander oder erhöhe die Farbkraft. |
| **Das Rauschen bleibt ruhig** | Schalte die SmartMask ein, erhöhe **Ruhe** oder nimm Struktur und Farbkraft zurück. |
| **Helle Kerne behalten Zeichnung** | Nimm die Struktur zurück. Im Expertenmodus hilft die Kurvenform **Kernschutz**. |

Die Punkte sind ein Hinweis, kein Verbot. Du kannst den Look auch mit gelbem Punkt übernehmen.

### 5.4 Modus Experte

<p align="center"><img src="../img/manual/de/expert_window.jpg" width="780" alt="Modus Experte"><br><sub>Der Expertenmodus, Schritt Palette</sub></p>

Der Expertenmodus ist für die Bearbeitung von Hand gedacht. Er übernimmt die Palette aus dem einfachen Modus und startet mit empfohlenen Werten. Ändere nur, was dir nicht gefällt. In jedem Schritt entscheidet **SmartMask in diesem Schritt**, ob der Himmel geschützt bleibt.

#### 5.4.1 Schritt 1 · Linien

<img src="../img/manual/de/st_ex_lines.jpg" align="right" width="302" alt="Schritt 1 · Linien">

Hier geht es um das Licht selbst, noch vor den Farben.

- **O-III verstärken**: Faktor auf den Sauerstoff, 1 = wie gemessen.
- **Hα aus O-III abziehen**: Wasserstoff-Licht, das im Sauerstoff-Kanal mitläuft. Der Vorschlag ist an deinem Bild gemessen.
- **Hα-Struktur in Hα**: Verstärkt die Zeichnung im Wasserstoff.
- **Hα-Struktur in O-III**: Gibt schwachem Sauerstoff Zeichnung aus dem Wasserstoff.
- **Hα-Struktur in S-II**: Gibt schwachem Schwefel Zeichnung aus dem Wasserstoff.
- **S-II aus Hα (a)** und **S-II-Abgrenzung (b)**: Hat dein Bild keinen gemessenen Schwefel, bildet SmartAstro ihn aus Wasserstoff und Sauerstoff nach. Diese Regler bestimmen, wie stark er ist und wie deutlich er sich abhebt. Bei echten S-II-Daten gibt es dafür **Hα aus S-II abziehen** und **S-II-Restverlauf abziehen**.

<br clear="right">

#### 5.4.2 Schritt 2 · Dynamik

<img src="../img/manual/de/st_ex_dynamics.jpg" align="right" width="302" alt="Schritt 2 · Dynamik">

Wie hell sind die schwachen Teile einer Linie im Vergleich zu den Kernen? Die Kurvenform gibt die Richtung vor:

- **Sanft**: hebt schwache Teile weich an, richtig für die meisten Bilder.
- **Hüllen**: holt sehr schwache Hüllen kräftig heraus.
- **Linear**: ändert die ganze Linie gleichmäßig.
- **Kernschutz**: hält helle Kerne zurück, damit sie Zeichnung behalten.

- **O-III-Dynamik**: Rechts treten schwache Sauerstoff-Bereiche stärker hervor.
- **S-II-Dynamik**: Rechts treten schwache Schwefel-Bereiche stärker hervor.
- **O-III-Equalizer**: Rechts wird die Hülle heller, links der Kern.
- **O-III und S-II entrauschen**: Glättet das Rauschen in schwachen Bereichen beider Linien.

<br clear="right">

#### 5.4.3 Schritt 3 · Palette

<img src="../img/manual/de/st_ex_palette.jpg" align="right" width="302" alt="Schritt 3 · Palette">

Zwölf Paletten stehen zur Wahl. **Alle Paletten zeigen** zeigt alle nebeneinander, berechnet aus deinem eigenen Bild.

- **Rot, Grün, Blau:** wie stark jeder Farbkanal ist. In Klammern steht, aus welcher Linie er kommt. **Rot, Grün und Blau koppeln** bewegt alle drei gemeinsam.
- **Automatisch ausgleichen**: misst die drei Linien im Nebel und bringt sie auf gleiche Stärke.
- **Einzeln ansehen**: zeigt nur einen Farbkanal. Das ist nur zum Ansehen gedacht.
- **Kanaltrennung**: trennt Sauerstoff und Wasserstoff deutlicher und macht die Farben reiner.
- **Hubble-Ähnlichkeit**: 1 sind die typischen Hubble-Farben, 0 ist die reine Mischung.

<br clear="right">

#### 5.4.4 Schritt 4 · Farben

<img src="../img/manual/de/st_ex_colours.jpg" align="right" width="239" alt="Schritt 4 · Farben">

Bei **Soft** und **SHO** findest du hier Zielfarben und Farbband wie im einfachen Modus. Dazu kommt:

- **Magenta-Schutz**: Nimmt unerwünschtes Magenta zurück. Der Vorschlag richtet sich danach, wie viel davon im Nebel steckt.
- **Magenta verschieben**: Dreht nur Magentatöne: rechts Richtung Rot, links Richtung Blau.
- **Farbe einer Linie**: Wähle eine Linie und ändere **Farbton**, **Farbkraft** und **Helligkeit** nur dort, wo diese Linie überwiegt.
- **Weiche Farbränder**: macht die Übergänge zwischen den Farbbändern weicher.

<br clear="right">

#### 5.4.5 Schritte 5 und 6 · Helligkeit und Abschluss

<img src="../img/manual/de/st_ex_light.jpg" align="right" width="302" alt="Schritte 5 und 6 · Helligkeit und Abschluss">

Normalerweise bleibt die Helligkeit so, wie du gestreckt hast. Sie kann aber auch aus einer einzelnen Linie kommen, die Farben bleiben dabei gleich. Hα zeigt meist die beste Zeichnung und das wenigste Rauschen.

- **Anteil dieser Linie**: 1 = Helligkeit ganz aus der Linie, 0 = wie gestreckt.
- **Tiefe**: Rechts wird das Bild dunkler und kontrastreicher, links heller. 1 = unverändert.

Im letzten Schritt stellst du **Farbkraft**, **Ruhe** und **Stärke des Looks** ein. Dazu kommen die drei Prüfpunkte aus Kapitel 5.3.

<br clear="right">

### 5.5 Die zwölf Paletten

<p align="center"><img src="../img/manual/de/all_palettes.jpg" width="100%" alt="Die zwölf Paletten"><br><sub>Alle Paletten, berechnet aus demselben Bild. Ein Klick übernimmt die Palette ins Studio.</sub></p>

| Palette | Rot · Grün · Blau | Wirkung |
|---|---|---|
| **Soft** | wie SHO | Zarte Gold- und Blautöne, gut für fast jeden Nebel |
| **SHO** | S-II · Hα · O-III | Der klassische Hubble-Look |
| **HSO** | Hα · S-II · O-III | Wie SHO, aber wärmer |
| **Dynamisch** | gemischt | Weich von Orange nach Türkis, je nach Stelle im Bild |
| **Natürlich** | gemischt | Wasserstoff rötlich, Sauerstoff blau |
| **Natürlich Gold** | gemischt | Wie Natürlich, mit goldenem Schwefel |
| **HOO** | Hα · O-III · O-III | Rot und Türkis, ideal für Duo-Band-Bilder |
| **OSH, OHS, OHH** | O-III zuerst | Blaue und türkise Stimmungen zum Experimentieren |
| **HOS, HSS** | Hα zuerst | Rote Grundstimmung mit S-II in Blau |

### 5.6 Gut zu wissen

- Expertenwerte werden mit deinem **Projekt** gespeichert. In Workflow-Dateien und im Auto-Workflow werden sie nicht benutzt, denn sie passen nur zu diesem einen Bild.
- Sehr kleine Objekte wie der Ringnebel können im Modus **Einfach** mit der Palette SHO grau werden, wenn S-II einzeln aufgenommen wurde. Nimm dann den Modus **Experte** oder die Palette **Soft**.
- Der Farbton ist noch nicht ganz dein Geschmack? Die Schritte **Farbverschiebung** und **Sättigung** kommen direkt danach.

## 6. Der Auto-Workflow

Der Auto-Workflow bearbeitet ein Bild oder einen ganzen Ordner allein. Er benutzt dieselben Funktionen wie das Hauptfenster und misst die Werte für jedes Bild neu.

<p align="center"><img src="../img/manual/de/auto_dialog.jpg" width="718" alt="Der Auto-Workflow"><br><sub>Drei Bilder aus fünf Dateien: Die drei Filterdateien von M 16 werden zu einem Bild.</sub></p>

### 6.1 Bilder wählen

- **Aktuelles Bild**: macht mit dem gerade offenen Bild weiter. Schritte, die schon erledigt sind, bleiben aus.
- **Dateien wählen** und **Ordner wählen**: für neue Bilder. Dateien, die zusammengehören, werden erkannt und als ein Bild angezeigt. Bei mehreren Stacks oder Nächten kannst du wählen, ob sie gemeinsam oder einzeln bearbeitet werden.
- **Filter:** Prüfe die rechte Spalte. Golden markierte Dateien nennen keinen bekannten Filter, dort hat SmartAstro geraten.

### 6.2 Schritte einstellen

<img src="../img/manual/de/auto_steps.jpg" align="right" width="458" alt="Schritte einstellen">

- **Empfohlene Einstellungen**: alles so, wie SmartAstro es vorschlägt.
- **Letzte Einstellungen**: wie beim letzten Start.
- **Favorit**: erscheint, sobald du einen Favoriten festgelegt hast.
- **Einstellungen öffnen**: zeigt die ganze Schrittliste. Hier schaltest du Schritte ein und aus, wählst Werkzeuge und setzt mit einem Klick auf **Empfohlene Werte** eigene Werte.

Ein Haken an einem Regler heißt: Dieser Wert gilt für alle Bilder. Ohne Haken wird er für jedes Bild neu gemessen. Schritte, die ein Bild nicht braucht, lässt SmartAstro von selbst aus.

<br clear="right">

### 6.3 Ausgabe wählen

- **Format, Größe und Qualität** wie beim Export. Voreingestellt ist JPG in voller Auflösung mit Qualität 100.
- **Ins Bild:** Objektnamen, Signatur und Infokasten.
- **Dazu:** eine FITS-Datei, das Workflow-Bild und ein Vorher/Nachher-Bild.
- **Alle Zwischenschritte behalten**: speichert jedes Bild als Projekt mit allen Snapshots. Du kannst es danach von Hand weiterbearbeiten.

Die Ergebnisse liegen im Ordner **SmartAstro Ergebnisse** neben deinen Bildern. **Zielordner** ändert den Ort. Darunter schätzt SmartAstro Dauer und Speicherplatz.

### 6.4 Während der Arbeit

Eine Liste zeigt, welches Bild gerade an der Reihe ist, was fertig ist und was ausgelassen wurde. **Anhalten** hält nach dem laufenden Schritt an. Am Ende bringt dich **Ordner öffnen** direkt zu den Ergebnissen.

### 6.5 Eigene Workflows und der Favorit

<img src="../img/manual/de/workflow_dialog.jpg" align="right" width="406" alt="Eigene Workflows und der Favorit">

Du kannst zwei Dinge speichern: den Ablauf im Hauptfenster (**Workflow › Workflow speichern**) und die Einstellungen des Auto-Workflows (**Auto-Workflow speichern**). Beide liegen im selben Ordner, den du mit **Ordner wählen** frei bestimmst.

Unter **Workflow › Workflow verwalten** machst du einen davon mit **Als Favorit** zum **Favoriten**. Jedes neue Bild und der Auto-Workflow starten dann damit. **Favorit zurücksetzen** stellt den Standard wieder her, die gespeicherte Datei bleibt erhalten.

<br clear="right">

## 7. Ergebnisse ausgeben

### 7.1 Exportieren

<img src="../img/manual/de/export_dialog.jpg" align="right" width="478" alt="Exportieren">

**Ergebnis speichern** oder **Strg+E** speichert das Bild, das gerade zu sehen ist. Die Vorschau zeigt genau, was in die Datei kommt.

- **JPG** ist klein und überall lesbar, ideal zum Teilen.
- **PNG** und **TIFF** speichern mit 16 Bit ohne Verlust, für den Druck oder die Bildbearbeitung.
- **FITS** ist für andere Astroprogramme gedacht: mit Himmelskoordinaten und immer ohne Beschriftung.
- **Größe**: volle Auflösung oder kleiner, zum Beispiel für Foren, Full HD oder Instagram.
- **Ins Bild**: Objektnamen, Gitter, Maßstab, Signatur und Infokasten.

Sind die Sterne noch nicht wieder im Bild, weist SmartAstro vor dem Speichern darauf hin.

<br clear="right">

### 7.2 Beschriften

<p align="center"><img src="../img/manual/de/deco_objects.jpg" width="37%" alt="Beschriften"> <img src="../img/manual/de/deco_sign.jpg" width="34%" alt="Beschriften"> <img src="../img/manual/de/deco_info.jpg" width="24%" alt="Beschriften"><br><sub>Objekte, Signatur und Infokasten</sub></p>

- **Objekte:** benennt Nebel, Galaxien und Sternhaufen. Wähle Stil, Anzahl, Schriftgröße und Farbe. **Sternkarte (farbig nach Objektart)** färbt nach Objektart.
- **Signatur:** dein Name oder ein Logo, mit Schrift, Position, Größe und Deckkraft.
- **Infokasten:** SmartAstro füllt Name, Katalognummern, Entfernung, Gerät und Belichtung selbst aus. Jede Zeile lässt sich ändern oder ausschalten. Wird das Objekt nicht erkannt, tippe zum Beispiel M 51 in das Feld **Name**.

Diese Einstellungen gelten für alle Ausgaben und für den Auto-Workflow. In den Fenstern für Export und Blend In öffnest du sie mit **Beschriftungs-Einstellungen öffnen**.

### 7.3 Workflow-Bild

<img src="../img/manual/de/poster_dialog.jpg" align="right" width="478" alt="Workflow-Bild">

Das Workflow-Bild zeigt den ganzen Weg vom Stack bis zum Ergebnis, Schritt für Schritt als Kacheln.

- Titel, zweite Zeile und dein Name sind frei wählbar.
- **Diese Schritte zeigen**: Entferne den Haken bei Schritten, die du nicht zeigen möchtest.
- **Ergebnis groß darunter zeigen**: das fertige Bild groß unter den Kacheln, auf Wunsch mit Gitter, Objektnamen und Maßstab.
- **Ausschnitt im Bild wählen**: Alle Kacheln zeigen dann genau diesen Ausschnitt. Das lohnt sich bei kleinen Objekten.

<br clear="right">

### 7.4 Vorher/Nachher

<img src="../img/manual/de/beforeafter_dialog.jpg" align="right" width="478" alt="Vorher/Nachher">

Links der Stack, rechts dein Ergebnis, im selben Himmelsausschnitt.

- **Bildformat**: **16:9** für Web und Facebook, **1:1** für Instagram, **4:5** für Reddit und das Handy (hier stehen die Bilder übereinander) oder das ganze Bild.
- **Ausschnitt im Bild wählen**: den gezeigten Bereich selbst festlegen.
- **Im Nachher-Bild zeigen**: Objektnamen, Signatur und Infokasten.

<br clear="right">

### 7.5 Processing Clip

<img src="../img/manual/de/clip_dialog.jpg" align="right" width="478" alt="Processing Clip">

Der Processing Clip zeigt die Bearbeitung als kurzes Video. Die Schritte gehen weich ineinander über.

- **Diese Schritte zeigen**: mindestens zwei Schritte.
- **Namen der Schritte einblenden**: Der Name jedes Schritts steht unten links im Bild.
- **Dauer**: 6 bis 14 Sekunden.
- **MP4 (Video)**: alle Farben, kleine Datei, gut für Reddit, YouTube, Instagram und Facebook.
- **GIF (Animation)**: läuft überall endlos, hat aber weniger Farben und wird viel größer.

<br clear="right">

### 7.6 Blend In

<p align="center"><img src="../img/manual/de/blend_dialog.jpg" width="666" alt="Blend In"><br><sub>Der bearbeitete Nebelkern (A) in der ruhigeren Fassung nach dem Strecken (B), Übergang als Kreis</sub></p>

**Blend In** mischt zwei Snapshots zu einem neuen Bild. Damit setzt du zum Beispiel einen kräftig bearbeiteten Nebelkern in einen ruhigen Himmel oder lässt natürliche Farben in den Hubble-Look übergehen.

1. **Bilder:** Wähle Bild A und Bild B. **A und B tauschen** tauscht sie.
2. **Richtung:** Der Übergang kommt von einer Seite, aus einer Ecke oder als Kreis um einen Punkt.
3. **Übergang:** Ziehe die Linie direkt im Bild oder nimm die Regler **Position**, **Weicher Rand**, **Stärke** und **Gewicht B ↔ A**.
4. **Ansicht:** Prüfe die Mischung, jedes Bild einzeln oder die Maske.
5. **Ausgabe:** Speichere als JPG, PNG oder TIFF, auf Wunsch mit Signatur und Infokasten.

Deine Snapshots bleiben unverändert. Möchtest du mit der Mischung weiterarbeiten, hole sie mit **Eigenes Bild einfügen** in die Snapshot-Leiste.

## 8. Einstellungen und Pflege

### 8.1 Externe Werkzeuge

<img src="../img/manual/de/tools_dialog.jpg" align="right" width="458" alt="Externe Werkzeuge">

**Einstellungen › Externe Werkzeuge** zeigt alle Programme, mit denen SmartAstro zusammenarbeitet.

- **Suchen** findet ein installiertes Programm von selbst. Mit **…** wählst du die Datei von Hand.
- **Testen** rechnet ein kleines Testbild. Steht danach ein grüner Haken da, funktioniert alles.
- **Download** öffnet die Seite des Herstellers.
- **GraXpert rechnet mit:** **Automatisch** nimmt die Grafikkarte und wechselt bei Problemen auf den Prozessor. **Grafikkarte** versucht es nach einem Ausfall noch einmal.
- **SyQon:** Starte SyQon Studio einmal und melde dich an, damit es seine KI-Modelle lädt.

<br clear="right">

### 8.2 Kataloge für die Arbeit ohne Internet

<p align="center"><img src="../img/manual/de/catalog_dialog.jpg" width="395" alt="Kataloge für die Arbeit ohne Internet"></p>

Beide Kataloge sind freiwillig. Ohne sie holt SmartAstro die nötigen Daten für jedes Bildfeld aus dem Internet.

| Katalog | Wofür | Größe |
|---|---|---|
| **Sternkatalog** | **Position bestimmen** | ca. 1,1 GB |
| **Spektren-Katalog** | **Farbkalibrierung** | 20,9 GB in 48 Teilen |

Der Download läuft im Hintergrund. Du kannst ihn abbrechen und später fortsetzen. Beim Spektren-Katalog wird jeder fertige Teil sofort benutzt. Die Dateien liegen im SmartAstro-Ordner unter `catalog`.

### 8.3 Sprache und Updates

<img src="../img/manual/de/update_dialog.jpg" align="right" width="364" alt="Sprache und Updates">

SmartAstro spricht Deutsch, Englisch, Spanisch, Französisch und Chinesisch. Die Sprache wechselst du unter **Einstellungen › Sprache**.

Einmal am Tag sucht SmartAstro beim Start nach einer neuen Version und zeigt, was sich geändert hat. Zum Aktualisieren ersetzt du nur die alte EXE durch die neue. Projekte, Workflows und Einstellungen bleiben erhalten.

<br clear="right">

### 8.4 Projekte und Speicherplatz

Ein Projekt enthält alle Snapshots in voller Qualität und braucht deshalb schnell ein bis vier Gigabyte. **Datei › Speicher bereinigen** zeigt alle Projekte im Arbeitsordner mit ihrer Größe:

- **Nur Zwischenschritte löschen**: Nur das erste und das letzte Bild bleiben als FITS. Das Projekt lässt sich danach nicht mehr laden.
- **Ganz löschen**: Das ganze Projekt wandert in den Papierkorb.

Deine Originalbilder werden dabei nie angefasst. SmartAstro erinnert dich beim Start, wenn die Projekte viel Platz belegen. Den Hinweis kannst du abschalten. Den Arbeitsordner änderst du mit dem **Haus** in der Titelleiste, zum Beispiel auf ein größeres Laufwerk.

### 8.5 Einen Fehler melden

**Einstellungen › Fehler melden** erstellt eine Textdatei mit Angaben zu deinem PC und dem Protokoll des Programms. Schicke sie an die angezeigte E-Mail-Adresse und schreibe kurz dazu, was passiert ist. Von allein wird nichts gesendet. In der Datei stehen keine Bilder, kein Benutzername und keine Namen deiner Ordner. Dateinamen können vorkommen, du kannst sie vorher öffnen und lesen.

## 9. Hilfe bei Problemen

| Was du siehst | Was hilft |
|---|---|
| **Das Bild ist fast schwarz.** | Bis zum Schritt **Strecken** ist das normal. SmartAstro hellt es für die Anzeige auf, die Daten bleiben linear. |
| **Der Hubble-Look wird übersprungen.** | Er braucht einen Duo-Band- oder Schmalbandfilter. Prüfe den Filter im Schritt **Farbkalibrierung**. |
| **Hα einfärben ist gesperrt.** | Der Schritt braucht zwei Dateien derselben Galaxie, ohne und mit Duo-Band-Filter. Öffne beide zusammen. |
| **Die Position wird nicht gefunden.** | Prüfe die Internetverbindung oder lade den Sternkatalog. Entferne die Sterne erst danach. |
| **Nach Sterne entfernen bleiben Sterne übrig.** | Setze den Haken bei **Gründlich (dauert länger)** oder vergleiche mit einem anderen Werkzeug. |
| **Der Himmel ist fleckig oder bunt.** | Schalte die SmartMask ein und nimm die Sättigung zurück. Im Hubble-Studio hilft **Ruhe**. |
| **Kerne sind ausgebrannt.** | Nimm im Schritt **Strecken** den Regler **Helligkeit der Kerne** zurück. |
| **Ein Schritt dauert sehr lange.** | Ohne schnelle Grafikkarte rechnen die KI-Werkzeuge auf dem Prozessor. SmartAstro zeigt, wie weit es ist. **Testen** in den Einstellungen zeigt, ob das Programm läuft. |
| **Ein gelber Punkt im Hubble-Studio.** | Halte die Maus darüber und schau in Kapitel 5.3 nach. |
| **SmartAstro wurde unerwartet beendet.** | Starte es neu und klicke auf **Weiterarbeiten**. Deine Schritte sind noch da. |

## 10. Tastenkürzel

| Tasten | Funktion | Tasten | Funktion |
|---|---|---|---|
| `Strg+N` | **Neu** | `Strg+K` | **In Vergleichsfenster** |
| `Strg+O` | **Bild(er) laden** | `Strg+B` | **A/B-Wippe** |
| `Strg+S` | **Projekt speichern** | `Strg+0` | **Einpassen** |
| `Strg+L` | **Projekt laden** | `Strg+1` | **100 %** |
| `Strg+Q` | **Beenden** | `Strg+Z` | **Letzten Schritt rückgängig** |
| `Strg+E` | **Exportieren** |  |  |

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>Klaren Himmel wünscht dir SmartAstro! Hier IC 410, die Kaulquappen, mit dem Auto-Workflow bearbeitet.</sub></p>

