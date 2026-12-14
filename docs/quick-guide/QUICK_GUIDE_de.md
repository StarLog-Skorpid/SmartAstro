<p align="center"><img src="../img/logo.png" width="96" alt="SmartAstro logo"></p>

<h1 align="center">SmartAstro · Kurzanleitung</h1>

<p align="center"><b>Vom gestackten Smart-Teleskop-Bild zum fertigen Astrofoto in wenigen Klicks.</b><br>
Beispiel in dieser Anleitung: <b>NGC 2237, der Rosettennebel</b>, Dualband-Aufnahme, fertiggestellt mit dem Hubble-Look <b>„Soft“</b>.</p>

🌐 [English](README.md) · [Deutsch](QUICK_GUIDE_de.md) · [Español](QUICK_GUIDE_es.md) · [Français](QUICK_GUIDE_fr.md) · [简体中文](QUICK_GUIDE_zh.md)

---

## Inhalt

- [1. Bevor du anfängst](#1-bevor-du-anfängst)
- [2. Erster Start](#2-erster-start)
  - [2.1 Sprache wählen](#21-sprache-wählen)
  - [2.2 Externe Werkzeuge](#22-externe-werkzeuge)
- [3. Weg 1: der schnelle Weg (Auto-Workflow)](#3-weg-1-der-schnelle-weg-auto-workflow)
  - [3.1 Bild öffnen](#31-bild-öffnen)
  - [3.2 Auto-Workflow starten](#32-auto-workflow-starten)
  - [3.3 Speichern und exportieren](#33-speichern-und-exportieren)
- [4. Weg 2: Schritt für Schritt](#4-weg-2-schritt-für-schritt)
  - [4.1 So funktioniert ein Schritt](#41-so-funktioniert-ein-schritt)
  - [4.2 Der letzte Schritt: Ergebnis speichern](#42-der-letzte-schritt-ergebnis-speichern)
- [5. Gut zu wissen](#5-gut-zu-wissen)

---

## 1. Bevor du anfängst

Lade die neueste `SmartAstro.exe` von der Seite **Releases** dieses Repositorys herunter und starte sie mit einem Doppelklick. Eine Installation ist nicht nötig.

> **Windows SmartScreen:** SmartAstro ist ein kostenloses Programm und nicht mit einem kostenpflichtigen Zertifikat signiert. Beim ersten Start zeigt Windows eventuell *„Der Computer wurde durch Windows geschützt“*. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Das ist nur einmal nötig.

Was du brauchst: ein gestacktes Bild deines Smart-Teleskops (FITS, TIFF, PNG oder JPG). Eine FITS-Datei direkt vom Teleskop (noch *linear*, also sehr dunkel) liefert die besten Ergebnisse.

<!-- pagebreak -->

## 2. Erster Start

Beim allerersten Start stellt SmartAstro zwei kurze Fragen. Danach öffnet es immer direkt das Hauptfenster.

### 2.1 Sprache wählen

<img src="../img/de/first_language.png" align="right" width="340" alt="2.1 Sprache wählen">

Wähle deine Sprache aus der Liste und bestätige. Du kannst sie jederzeit unter **Einstellungen › Sprache** ändern (wirksam nach einem Neustart).

### 2.2 Externe Werkzeuge

SmartAstro erledigt das meiste selbst. Einige Schritte können zusätzlich bekannte kostenlose oder kostenpflichtige Programme nutzen. Beim ersten Start sucht SmartAstro auf deinem PC danach und zeigt, was es gefunden hat:

<p align="center"><img src="../img/de/first_found.png" width="400" alt="2.2 Externe Werkzeuge"> <img src="../img/de/tools_dialog.png" width="470" alt="2.2 Externe Werkzeuge"></p>

- ✓ grün: gefunden und einsatzbereit.
- ✗ rot: nicht gefunden. Der Link **Download** öffnet die Seite des Herstellers. Alle Schritte funktionieren auch ohne diese Programme; du hast nur weniger Werkzeuge zur Auswahl.
- RC Astro ist kostenpflichtig und völlig optional.

Klicke auf **Weiter zu den Einstellungen**, dann öffnet sich das Fenster **Externe Werkzeuge**. Hier kannst du die Pfade prüfen oder ändern. **Suchen** sucht erneut, mit **…** wählst du die Programmdatei selbst und **Testen** verarbeitet ein kleines Testbild, damit du weißt, dass alles funktioniert. Dieses Fenster erreichst du jederzeit wieder unter **Einstellungen › Externe Werkzeuge**.

<!-- pagebreak -->

## 3. Weg 1: der schnelle Weg (Auto-Workflow)

Der Auto-Workflow führt alle Schritte selbstständig aus, immer mit den Werten, die SmartAstro aus deinem Bild misst. Das ist der schnellste Weg zu einem guten Ergebnis.

### 3.1 Bild öffnen

<img src="../img/quick/de/start_page.png" align="right" width="440" alt="3.1 Bild öffnen">

**Zieh deine Datei einfach auf das Fenster** oder klicke auf das große Feld in der Mitte. Alternativ über **Datei › Bild(er) laden** (Strg+O).

Dualband-Bilder werden an der Datei erkannt. Der Hubble-Look wird dann automatisch eingeschaltet; bei einer einzelnen Dualband-Datei wählt SmartAstro die Variante **Soft**.

### 3.2 Auto-Workflow starten

Der Auto-Workflow lässt sich an zwei Stellen starten:

| Wo | Schaltfläche |
|---|---|
| Menüleiste, immer sichtbar | <img src="../img/quick/de/btn_auto.png" height="30" alt="3.2 Auto-Workflow starten"> |
| Startseite, bevor ein Bild geöffnet ist | **Auto-Workflow starten** |

<img src="../img/quick/de/auto_dialog.png" align="right" width="440" alt="3.2 Auto-Workflow starten">

Das Fenster Auto-Workflow öffnet sich:

1. **Dateien wählen …** oder **Ordner wählen …**: ein Bild oder ein ganzer Ordner mit FITS-Dateien. Dateien desselben Objekts mit verschiedenen Filtern werden zu einem Bild kombiniert.
2. Einstellungen wählen: **Empfohlene Einstellungen** (am besten für den Anfang), **Letzte Einstellungen** oder **Einstellungen öffnen**, um einzelne Schritte ein- oder auszuschalten und Werkzeuge zu wählen.
3. Prüfe beim Rosettennebel, dass der Schritt **Hubble-Look** die Variante **Soft** verwendet.
4. Optional: **Alle Zwischenschritte behalten**. Dann wird jeder Schritt als Snapshot gespeichert und das Bild öffnet sich danach im Hauptfenster, sodass du einzelne Schritte noch ändern kannst.
5. Klicke auf **Ausführen**. SmartAstro zeigt den Fortschritt sowie eine Schätzung der Zeit und des nötigen Speicherplatzes.

### 3.3 Speichern und exportieren

Wenn der Auto-Workflow fertig ist, liegen die Ergebnisse im Ordner **SmartAstro Ergebnisse** neben deinem Bild: das fertige Bild als **JPG, PNG, TIFF oder FITS**, auf Wunsch ein **Vorher/Nachher**-Bild (Original-Stack neben dem Ergebnis) und ein **Workflow-Bild**, das jeden Schritt als kleine Kachel zeigt.

<p align="center"><img src="../img/quick/de/rosette_window.jpg" width="520" alt="Der fertige Rosettennebel im Hauptfenster"> <img src="../img/quick/de/export_dialog.png" width="330" alt="Exportfenster"></p>

Hast du die Zwischenschritte behalten, ist das Bild im Hauptfenster geöffnet. Klicke oben rechts auf **Ergebnis speichern** (Strg+E):

<p align="center"><img src="../img/quick/de/btn_save.png" height="34" alt="3.3 Speichern und exportieren"></p>

- **Format**: JPG oder PNG zum Teilen, TIFF zum Drucken, FITS zum Weiterarbeiten in anderen Programmen (mit Himmelskoordinaten, ohne Beschriftung).
- **Größe**: volle Auflösung oder gängige Größen wie 4K, Web und Foren, Full HD oder Instagram.
- **Ins Bild**: Objektnamen, Gitter, Maßstab, deine Signatur und ein Infokasten können in JPG- und PNG-Dateien eingezeichnet werden. Eingerichtet wird das im Menü **Ausgabe**.

<!-- pagebreak -->

## 4. Weg 2: Schritt für Schritt

Wenn du jeden Schritt selbst sehen und entscheiden willst, arbeite die Phasen links nacheinander ab. Du musst nicht jeden Regler verstehen: Jeder Schritt öffnet mit den Werten, die SmartAstro für dein Bild empfiehlt.

### 4.1 So funktioniert ein Schritt

<img src="../img/quick/de/rosette_stretch.jpg" align="right" width="460" alt="4.1 So funktioniert ein Schritt">

1. **Phasen** (oben links): Vorbereiten, Kalibrieren, Klären, Strecken, Farbe, Veredeln. Die kleinen Sternbilder füllen sich mit Sternen, je mehr Schritte erledigt sind.
2. Darunter die **Schritte** der gewählten Phase.
3. **Optionen** des Schritts: Werkzeug wählen und bei Bedarf die Regler verschieben. Live-Werkzeuge zeigen jede Änderung sofort im Bild.
4. Klicke auf **Ausführen**. Der Schritt wird berechnet und du bleibst im Schritt, um zu vergleichen und nachzujustieren. Die Schaltfläche **Schritt vor** ist jetzt hervorgehoben.
5. Verschiebst du erneut einen Regler, ist wieder **Ausführen** hervorgehoben. Bist du zufrieden, klicke auf **Schritt vor**.

Jedes Ergebnis bleibt als **Snapshot** in der Spalte rechts erhalten. Ein Klick auf einen Snapshot zeigt diesen Stand wieder; **Strg+Z** macht den letzten Schritt rückgängig.

### 4.2 Der letzte Schritt: Ergebnis speichern

<img src="../img/quick/de/rosette_done.jpg" align="right" width="380" alt="4.2 Der letzte Schritt: Ergebnis speichern">

Nach dem letzten Schritt (**Sterne zurück**) meldet SmartAstro, dass dein Bild fertig ist:

- **Ergebnis speichern …** öffnet das Exportfenster aus 3.3.
- **Noch mehr daraus machen**: Objektbeschriftung, Signatur, Infokasten, Workflow-Bild und Vorher/Nachher-Bild.
- **Zurück zum letzten Schritt**, wenn du noch etwas ändern möchtest.

Tipp: **Datei › Projekt speichern** (Strg+S) behält alle Snapshots, sodass du später genau dort weitermachen kannst.

## 5. Gut zu wissen

- **Tooltips**: Lass die Maus auf einer Schaltfläche oder einem Regler ruhen, um eine kurze Erklärung zu sehen. Abschaltbar unter **Ansicht**.
- Die **A/B-Wippe** (Strg+B) zeigt einen Vorher/Nachher-Schieber im Bild; **In Vergleichsfenster** (Strg+K) öffnet einen Stand in einem eigenen Fenster.
- **Workflows**: deine eigene Reihenfolge von Schritten, Werkzeugen und Werten lässt sich unter **Workflow › Workflow speichern** sichern.
- Das vollständige Handbuch erklärt jedes Menü, jeden Schritt und jeden Regler: siehe [Handbuch](../manual/MANUAL_de.md).

<p align="center"><sub>SmartAstro ist kostenlose Software. Erwähnte Fremdprogramme (GraXpert, Cosmic Clarity, RC Astro, StarNet) gehören ihren Herstellern.</sub></p>
