<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro"></p>

<h1 align="center">SmartAstro · Kurzanleitung</h1>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md) · [PDF](../pdf/SmartAstro_Quick_Guide_DE.pdf)

<p align="center"><b>Vom gestackten Smart-Teleskop-Bild zum fertigen Astrofoto in wenigen Klicks.</b><br><sub>SmartAstro 1.12.26p</sub></p>

---

## Inhalt

- [1. Bevor es losgeht](#1-bevor-es-losgeht)
  - [1.1 Herunterladen und starten](#11-herunterladen-und-starten)
  - [1.2 Zusatzprogramme](#12-zusatzprogramme)
  - [1.3 Dein Bild](#13-dein-bild)
- [2. Der schnelle Weg: Auto-Workflow](#2-der-schnelle-weg-auto-workflow)
- [3. Der genaue Weg: Schritt für Schritt](#3-der-genaue-weg-schritt-für-schritt)
  - [3.1 Die sechs Phasen](#31-die-sechs-phasen)
  - [3.2 Der Hubble-Look](#32-der-hubble-look)
- [4. Speichern und teilen](#4-speichern-und-teilen)
- [5. Gut zu wissen](#5-gut-zu-wissen)

---

## 1. Bevor es losgeht

### 1.1 Herunterladen und starten

Lade die neueste `SmartAstro.exe` von der Seite **Releases** auf GitHub herunter, lege sie in einen eigenen Ordner und starte sie mit einem Doppelklick. Eine Installation ist nicht nötig. Beim ersten Start wählst du deine Sprache.

> **Windows SmartScreen:** SmartAstro ist kostenlos und nicht mit einem gekauften Zertifikat signiert. Deshalb meldet Windows beim ersten Start eventuell „Der Computer wurde durch Windows geschützt“. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

### 1.2 Zusatzprogramme

<img src="../img/manual/de/first_found.jpg" align="right" width="364" alt="Zusatzprogramme">

SmartAstro sucht beim ersten Start auf deinem PC nach den Programmen, mit denen es zusammenarbeitet. Für den Anfang genügen zwei kostenlose:

- **GraXpert** entrauscht, schärft und entfernt Gradienten.
- **StarNet** entfernt die Sterne, damit du den Nebel getrennt bearbeiten kannst.

Auch Cosmic Clarity, SyQon und RC Astro (kostenpflichtig) werden unterstützt, sind aber nicht nötig. Unter **Einstellungen › Externe Werkzeuge** führt **Download** zur Seite des Herstellers. **Testen** prüft mit einem kleinen Bild, ob alles funktioniert.

<br clear="right">

### 1.3 Dein Bild

<img src="../img/manual/de/filter_dialog.jpg" align="right" width="364" alt="Dein Bild">

Am besten ist der lineare Stack, so wie ihn dein Teleskop speichert. Er sieht noch sehr dunkel aus. SmartAstro liest FITS, XISF, TIFF, PNG und JPG. **Zieh die Datei einfach auf das Fenster** oder nimm **Datei › Bild(er) laden**. Mehrere Dateien desselben Objekts öffnest du zusammen.

Danach fragt SmartAstro nach dem Filter der Aufnahme. Meist steht er schon in der Datei und du bestätigst nur mit **Ja, stimmt**.

<br clear="right">

## 2. Der schnelle Weg: Auto-Workflow

Der Auto-Workflow bearbeitet ein Bild oder einen ganzen Ordner allein. Er misst jedes Bild und wählt die passenden Werte selbst.

1. Klicke oben in der Menüleiste auf **Auto-Workflow**.
2. Wähle mit **Dateien wählen** oder **Ordner wählen** deine Bilder. Ist schon ein Bild offen, nimm **Aktuelles Bild**.
3. Lass **Empfohlene Einstellungen** eingestellt und prüfe in der rechten Spalte den Filter.
4. Möchtest du später noch etwas ändern? Dann setze den Haken bei **Alle Zwischenschritte behalten**.
5. Klicke auf **Starten**. Darüber steht, wie lange es ungefähr dauert.

<p align="center"><img src="../img/manual/de/auto_dialog.jpg" width="728" alt="Der schnelle Weg: Auto-Workflow"><br><sub>Drei Bilder aus fünf Dateien: Was zusammengehört, erkennt SmartAstro selbst.</sub></p>

Die fertigen Bilder liegen im Ordner **SmartAstro Ergebnisse** neben deinen Aufnahmen. Bei Nebeln mit Duo-Band-Filter ist der Hubble-Look schon dabei.

## 3. Der genaue Weg: Schritt für Schritt

Hier entscheidest du selbst. Jeder Schritt öffnet sich mit den Werten, die SmartAstro für dein Bild empfiehlt. Du musst also nicht jeden Regler verstehen.

<p align="center"><img src="../img/manual/de/window_full.jpg" width="100%" alt="Der genaue Weg: Schritt für Schritt"><br><sub>1 Menüs · 2 Phasen · 3 Schritte · 4 Optionen · 5 Bild · 6 Snapshots · 7 Ergebnis speichern</sub></p>

1. Links oben siehst du die sechs **Phasen**, darunter die **Schritte** der gewählten Phase.
2. Klicke auf **Ausführen**. Der Schritt wird gerechnet und du siehst das Ergebnis im Bild.
3. Gefällt es dir nicht? Verschiebe einen Regler und klicke noch einmal auf **Ausführen**. **↺ Auto** holt den empfohlenen Wert zurück.
4. Mit **Schritt vor →** geht es weiter, mit **Überspringen** lässt du einen Schritt aus.

Jeder gerechnete Schritt bleibt rechts als **Snapshot** erhalten. Ein Doppelklick bringt dich dorthin zurück, **Strg+Z** macht den letzten Schritt rückgängig. Dein Originalbild wird nie verändert.

### 3.1 Die sechs Phasen

| Phase | Was passiert |
|---|---|
| **Vorbereiten** | Ränder abschneiden, Position am Himmel bestimmen, Hotpixel, Gradient und Farbstich im Hintergrund entfernen |
| **Kalibrieren** | Natürliche Farben anhand der Sterne, Grünstich entfernen, bei Galaxien auf Wunsch Hα einfärben |
| **Klären** | Schärfen, entrauschen und die Sterne herausnehmen |
| **Strecken** | Das dunkle Bild wird hell, danach feiner Kontrast mit Kurven |
| **Farbe** | Hubble-Look, Farben verschieben und Sättigung |
| **Veredeln** | Lokaler Kontrast, Schleier entfernen, Sterne zurück und das letzte Korn glätten |

<p align="center"><img src="../img/manual/common/step_stretch_1.jpg" width="48%" alt="Die sechs Phasen"> <img src="../img/manual/common/step_stretch_2.jpg" width="48%" alt="Die sechs Phasen"><br><sub>Der wichtigste Moment: Beim Strecken wird sichtbar, was im Bild steckt.</sub></p>

### 3.2 Der Hubble-Look

<img src="../img/manual/de/opt_hubble.jpg" align="right" width="260" alt="Der Hubble-Look">

Für Nebel mit Duo-Band- oder Schmalbandfilter gibt es den Schritt **Hubble-Studio**. Er färbt Wasserstoff und Schwefel golden und Sauerstoff blau.

- Am einfachsten: **Soft** wählen und auf **Ausführen** klicken.
- Mit mehr Einfluss: **Hubble-Studio öffnen** führt dich in fünf Schritten durch Palette, Farben und Struktur.
- Für Erfahrene: Der Modus **Experte** im Studio bietet zwölf Paletten und alle Einstellungen.

Bei normalen Farbbildern wird dieser Schritt übersprungen.

<br clear="right">

<p align="center"><img src="../img/manual/common/step_hubble_1.jpg" width="48%" alt="Der Hubble-Look"> <img src="../img/manual/common/step_hubble_2.jpg" width="48%" alt="Der Hubble-Look"><br><sub>Vorher und nachher mit der Palette Soft</sub></p>

## 4. Speichern und teilen

<img src="../img/manual/de/export_dialog.jpg" align="right" width="458" alt="Speichern und teilen">

Klicke oben rechts auf **Ergebnis speichern** oder drücke **Strg+E**.

- **JPG** zum Teilen, **PNG** oder **TIFF** für Druck und Bildbearbeitung, **FITS** für andere Astroprogramme.
- **Größe**: volle Auflösung oder kleiner, zum Beispiel für Foren oder Instagram.
- **Ins Bild**: Objektnamen, Signatur, Infokasten und mehr.

<br clear="right">

<img src="../img/manual/de/beforeafter_dialog.jpg" align="right" width="458" alt="Speichern und teilen">

Im Menü **Ausgabe** findest du noch mehr:

- **Vorher/Nachher**: Stack und Ergebnis nebeneinander.
- **Workflow-Bild**: alle Schritte als Kacheln auf einem Bild.
- **Processing Clip**: der Weg zum fertigen Bild als kurzes Video.

<br clear="right">

## 5. Gut zu wissen

- Später weitermachen: **Datei › Projekt speichern** (Strg+S) speichert alle Snapshots.
- Vergleichen: **A/B-Wippe** (Strg+B) teilt das Bild in Vorher und Nachher.
- Erklärungen: Lass die Maus auf einem Knopf oder Regler ruhen.
- Eigener Ablauf: **Workflow › Workflow speichern** merkt sich Schritte, Werkzeuge und Werte.
- Etwas klappt nicht? **Einstellungen › Fehler melden** erstellt eine Datei, die du an die angezeigte Adresse schicken kannst.
- Mehr lesen: Das ausführliche Handbuch und die Video-Anleitungen öffnest du mit dem **Fragezeichen** oben rechts.

<p align="center"><img src="../img/manual/common/closing.jpg" width="100%" alt="IC 410"><br><sub>IC 410, bearbeitet mit SmartAstro</sub></p>

---

📖 **[Jeder Schritt und jeder Regler im Detail: das ausführliche Handbuch](../manual/MANUAL_de.md)**

