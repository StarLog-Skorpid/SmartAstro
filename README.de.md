# SmartAstro

**Aus den gestackten Bildern deines Smart-Teleskops Schritt für Schritt fertige Astrofotos machen, auf Wunsch mit einem einzigen Klick. Ein kostenloses Windows-Programm.**

[Download (Releases)](../../releases/latest) · [Support auf Ko-fi](https://ko-fi.com/skorpid) · Kontakt: starlog.developer@gmail.com

🌐 [English](README.md) · **Deutsch** · [Français](README.fr.md) · [Español](README.es.md) · [中文](README.zh-CN.md)

![Flammensternnebel vorher und nachher](images/ic405_vorher_nachher.jpg)
*Flammensternnebel (IC 405), Seestar S50: links der Master-Stack aus dem Teleskop, rechts dieselben Daten nach SmartAstro.*

---

## Wofür ist SmartAstro gedacht?

Smart-Teleskope wie das ZWO Seestar oder das DWARF liefern nach einer Nacht unter den Sternen ein gestacktes Bild. Darin steckt viel mehr, als die kleine Vorschau auf dem Handy zeigt. Um es herauszuholen, muss man normalerweise große Astro-Programme mit Hunderten von Funktionen lernen.

SmartAstro führt dich in einer festen, sinnvollen Reihenfolge hindurch. Du öffnest deine gestackte Datei, und das Programm leitet dich vom Säubern bis zum fertigen Bild. Jeder Schritt misst dein Bild und schlägt eigene Werte vor, meist reicht deshalb ein Klick auf **Ausführen**. Wer mehr Kontrolle möchte, hat alle Regler, kann jeden Schritt vergleichen, rückgängig machen oder überspringen und die Reihenfolge ändern.

Wenig Zeit? Der **Auto-Workflow** bearbeitet ein Bild oder einen ganzen Ordner selbstständig mit den empfohlenen Werten.

## Die Oberfläche

![Hauptfenster von SmartAstro](images/ui_main.jpg)
*Hauptfenster: links die Phasen mit ihren Schritten und Optionen, in der Mitte das Bild, rechts ein Snapshot von jedem Schritt. Hier wurde ein Zuschnitt in ein eigenes Vergleichsfenster ausgelagert.*

![Workflow-Bild Flammensternnebel](images/ic405_workflow.jpg)
*Das Workflow-Bild zeigt jeden Schritt mit Werkzeug und Werten, unten das Ergebnis. SmartAstro erstellt es auf Knopfdruck.*

## Was kann SmartAstro?

**Vorbereiten** (lineare Daten)
- **SmartCrop** findet und entfernt die ungleichen Ränder eines Stacks selbst, mit Drehen und Bildformaten
- **Position bestimmen** (Plate Solving) mit eigenem Solver, kein weiteres Programm nötig
- **Hotpixel entfernen** mit automatisch gemessenen Grenzen
- **Gradient entfernen** mit **SmartGradient**, meiner eigenen Gradientenentfernung, die weiß, wo am Himmel Galaxien und Nebel liegen, oder mit GraXpert. „Vergleiche beide“ zeigt beide nebeneinander.
- **Hintergrund neutralisieren**

**Kalibrieren**
- **Farbkalibrierung** an den gemessenen Sternfarben des Gaia-Katalogs, mit den Sensor- und Filterkurven gängiger Smart-Teleskope
- **Grünstich entfernen**, die Stärke wird aus deinem Bild gemessen

**Klären**
- **Schärfen**, **Entrauschen** und **Sterne entfernen** mit den installierten Programmen oder mit SmartAstros eigenen Verfahren
- **Vergleiche alle** rechnet jedes installierte Werkzeug mit seinen empfohlenen Werten und zeigt die Ergebnisse nebeneinander

**Strecken, Farbe und Veredeln**
- **Strecken mit SmartMask**: Die Helligkeit wird passend zum Objekt gestreckt, Galaxien und schwache Nebel anders als helle Emissionsnebel
- **Kurven**, **Sättigung**, **Farbverschiebung** und ein **Hubble-Look** für Duo-Band- und Schmalbanddaten
- **Lokaler Kontrast**, **Schleier entfernen**, **Nebel-Transparenz**
- **Feinentrauschen** mit eingebauten KI-Modellen
- **Sterne zurück** mit eigener Größe und Helligkeit

**Ausgabe**
- Export als **JPG**, **PNG (16 Bit)**, **TIFF (16 Bit)** oder **FITS (32 Bit)**
- **Vorher-Nachher-Bild** und **Workflow-Bild** mit allen Schritten, fertig zum Teilen
- Objektnamen, Koordinatengitter, Maßstab und ein Infokasten lassen sich ins Bild zeichnen

**Überall**
- Ein **Snapshot** nach jedem Schritt, **A/B-Vergleich**, eigene **Vergleichsfenster** mit gemeinsamem Zoom
- **Auto-Workflow** für einzelne Bilder, mehrere Dateien oder ganze Ordner. Filterdateien, die zusammengehören, werden zu einem Bild.
- Eigene **Workflows** speichern und einen Favoriten festlegen
- Läuft auch **offline**. Nur Position bestimmen und Farbkalibrierung brauchen Internet.
- Oberfläche in **Englisch, Deutsch, Französisch, Spanisch und Chinesisch**

## Warum SmartAstro?

| Bisher | Mit SmartAstro |
|---|---|
| Mehrere Programme, jedes mit eigener Bedienung | Ein Programm, ein klarer Weg vom Stack bis zum Export |
| Man muss wissen, welcher Schritt wann kommt | Sechs Phasen in sinnvoller Reihenfolge, jeder Schritt erklärt |
| Werte nach Gefühl | Jeder Schritt misst dein Bild und schlägt Werte vor |
| Erst am Ende sieht man, ob ein Schritt geschadet hat | Snapshot nach jedem Schritt, A/B-Vergleich, Rückgängig |
| Mehrere Werkzeuge ausprobieren dauert ewig | „Vergleiche alle“: jedes Werkzeug mit seinen besten Werten nebeneinander |
| Jedes Bild von Hand | Auto-Workflow für einen ganzen Ordner |

## So benutzt du es

1. **Öffne** dein gestacktes Bild (FITS, TIFF, PNG oder JPG). Mehrere Filterdateien desselben Objekts können zusammen geöffnet werden.
2. Gehe die Phasen **Vorbereiten → Kalibrieren → Klären → Strecken → Farbe → Veredeln** durch. Klicke in jedem Schritt auf **Ausführen**, oder auf **Überspringen**, wenn dein Bild ihn nicht braucht.
3. Nicht zufrieden mit einem Schritt? Regler ändern und neu ausführen, oder einen früheren Snapshot anklicken, um zurückzugehen.
4. Klicke oben rechts auf **Ergebnis speichern**, oder nutze das Menü **Ausgabe** für Vorher-Nachher- und Workflow-Bild.

Oder klicke in der Menüleiste auf **✦ Auto-Workflow**, wähle Dateien oder einen Ordner und lass SmartAstro alles machen.

## Empfohlene Zusatzprogramme

SmartAstro funktioniert allein. Ist eines der folgenden Programme installiert, findet SmartAstro es beim ersten Start und bietet es in den passenden Schritten als zusätzliches Werkzeug an (**Einstellungen → Externe Werkzeuge**):

| Programm | Wofür | Preis |
|---|---|---|
| [GraXpert](https://github.com/Steffenhir/GraXpert/releases) | Gradient entfernen, Entrauschen, Schärfen | kostenlos |
| [RC Astro](https://www.rc-astro.com) (BlurXTerminator, NoiseXTerminator, StarXTerminator) | Schärfen, Entrauschen, Sterne entfernen | kostenpflichtig |
| [Cosmic Clarity](https://www.setiastro.com/cosmic-clarity) | Schärfen, Entrauschen | kostenlos |
| [StarNet](https://www.starnetastro.com) | Sterne entfernen | kostenlos |

Diese Programme gehören nicht zu SmartAstro und werden nicht mitgeliefert. Es gelten ihre eigenen Lizenzen.

## Systemvoraussetzungen

- **Windows 10 oder 11, 64 Bit**
- **Arbeitsspeicher:** 16 GB empfohlen
- **Bildschirm:** 1600 × 900 oder mehr empfohlen
- **Eingang:** gestackte Bilder aus einem Smart-Teleskop oder jeder anderen Kamera: RGB, Duo-Band, Dual-Duo-Band oder einzelne Filterdateien
- **Internet:** nur für Position bestimmen und Farbkalibrierung

## Installation

1. Die neueste Version unter [Releases](../../releases/latest) herunterladen
2. `SmartAstro.exe` starten. Keine Installation nötig.
3. Beim ersten Start die Sprache wählen. SmartAstro sucht danach selbst nach den Zusatzprogrammen.

> Windows zeigt bei neuen Programmen manchmal eine SmartScreen-Warnung. „Weitere Informationen → Trotzdem ausführen“ startet SmartAstro.

SmartAstro prüft alle paar Tage, ob es eine neue Version gibt. Unter **Einstellungen → Nach Updates suchen** kannst du jederzeit selbst nachsehen.

## Lizenz

SmartAstro ist **kostenlos**, aber **kein Open Source**. Alle Rechte liegen bei Benjamin Bender. Das veröffentlichte Programm darf kostenlos für den eigenen, nicht kommerziellen Gebrauch benutzt werden. Kopieren, Verändern, Weitergeben oder Verkaufen des Programms oder seines Codes ist ohne meine Erlaubnis nicht erlaubt. Details: [LICENSE.txt](LICENSE.txt). Verwendete Bestandteile Dritter: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Bilder, die du mit SmartAstro erstellst, gehören dir.

## Support und Kontakt

In diesem Programm stecken unzählige Abende und Wochenenden und viel eigenes Geld. Wenn SmartAstro dir bei deinen Bildern hilft, freue ich mich über deine Unterstützung für dieses und meine anderen Projekte:

[![Support me on Ko-fi](images/kofi.png)](https://ko-fi.com/skorpid)

Feedback, Ideen und Fehlermeldungen: **starlog.developer@gmail.com** oder als [Issue](../../issues) hier auf GitHub.

Ebenfalls von mir: [Quick Hubble Creator (QHC)](https://github.com/StarLog-Skorpid/Quick-Hubble-Creator---QHC), aus Schmalbanddaten zum Hubble-Look.

*SmartAstro, von Benjamin Bender*
