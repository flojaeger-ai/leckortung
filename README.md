# Web-App Leckortung

PWA zur Auftragsbearbeitung (Leckortung). Alle Daten bleiben auf dem Gerät; Sicherungsdateien („Berichte sichern / laden“) sind JSON.

## Notiz mit Fett / Kursiv / Unterstrichen (ab Version 58)

Das Feld **Notiz** (Mitarbeiter → „Zeiten und Notizen“) ist ein Rich-Text-Feld. Die Formatierung kommt **nur** in die Word-Datei `…_Notizen.docx` (damit das Büro die Räume unterscheiden kann) – nie in die PDFs und nicht an den Server.

**Bedienung**
- Mac (Safari): Text markieren → Zwei-Finger-Klick → *Schrift → Fett* (auch Kursiv/Unterstrichen), oder **⌘B** / **⌘I** / **⌘U**.
- iPhone/iPad: Text markieren → im Auswahlmenü **B I U** antippen.
- Überall (auch Android/Windows): die Knöpfe **F K U** direkt unter dem Notizfeld bzw. im Vollbild-Editor.
- Einfügen aus der Zwischenablage übernimmt nur Fett/Kursiv/Unterstrichen und Zeilenumbrüche; Schriften, Farben, Links, Bilder usw. werden entfernt.
- Textbausteine werden an der Cursorstelle eingefügt, die Formatierung des restlichen Texts bleibt.

**Speicherformat** (`mitarbeiter` im Auftrag, gilt auch in der Sicherungsdatei)
- `notiz` – **reiner Text** (Zeilen mit `\n`), exakt wie bisher. Alte Notizen funktionieren unverändert; Suche, Zeichenzähler (EasyTec-Limit 2048) und Server-Übertragung nutzen nur dieses Feld.
- `notizHtml` – *optional*, nur wenn etwas formatiert ist: bereinigtes HTML mit ausschließlich `<b>`, `<i>`, `<u>` und `<br>` (Zeilenumbruch), Sonderzeichen als `&amp;` `&lt;` `&gt;`.
- Regel beim Laden: Passt `notizHtml` (als Text gelesen) zu `notiz` – oder ist `notiz` leer –, gilt die Formatierung. Weicht `notiz` ab (z. B. nur den Text in der Sicherungsdatei geändert), gilt der **reine Text**, `notizHtml` wird verworfen. Fremdes HTML wird beim Laden bereinigt (`<div>`/`<p>` → Zeilen; `font-weight: bold` → `<b>`; alles andere fliegt raus).

**Fett in der Sicherungsdatei (z. B. nach dem Diktieren) schreiben**
1. In der Sicherungsdatei (`leckortung-sicherung`) beim Auftrag unter `auftraege[…].auftrag.mitarbeiter` arbeiten.
2. Am einfachsten: `"notiz": ""` lassen (oder leeren) und nur `notizHtml` schreiben, Zeilen mit `<br>`:
   ```json
   "mitarbeiter": {
     "notiz": "",
     "notizHtml": "<b>Küche</b><br>Wand links feucht<br><br><b>Bad</b><br>Silikonfuge defekt"
   }
   ```
   Beim Laden wird `notiz` daraus automatisch als reiner Text gefüllt („Küche\nWand links feucht\n\nBad\nSilikonfuge defekt“). Alternativ beide Felder passend schreiben.
3. „Berichte laden“ übernimmt einen Auftrag nur, wenn der Stand in der Datei **neuer** ist als der auf dem Gerät: am Auftrag `"changedAt"` (sonst `"updatedAt"`) auf einen neueren Zeitpunkt setzen, z. B. `"changedAt": "2026-12-20T12:00:00.000Z"`.
4. Nur Text ohne Formatierung ändern: einfach `notiz` ändern und `notizHtml` löschen (sonst gilt – bei abweichendem Text – ebenfalls der reine Text).

## Version 59 – Fett/Kursiv/Unterstrichen im Foto-Kommentar

Der **Kommentar** eines Fotos (Fotodetails) ist wie die Notiz ein Rich-Text-Feld (Mac: Zwei-Finger-Klick → *Schrift → Fett* oder **⌘B**; iPhone: **B I U**; überall: Knöpfe **F K U**, auch im Vollbild-Editor). Textbausteine (Gruppe „Fotos“) werden an der Cursorstelle eingefügt.

- Die Formatierung erscheint **nur** auf den Fotoseiten des **Leckortungsberichts** (PDF, 3 Fotos je Seite, Text links). Dort werden Helvetica-Bold / -Oblique / -BoldOblique genutzt, Unterstrichen als Linie; Schriftgröße und Zeilenumbruch passen auch bei gemischten Formaten.
- **Nicht** formatiert: Liste/Kachel-Vorschau, Suche, „Kommentar fehlt“, EasyTec-Export und Server – dort gilt weiterhin nur der reine Text.
- Speicherformat am Foto (`auftraege[…].photos[…]`): `comment` = reiner Text mit `\n` (wie bisher, alte Sicherungen unverändert), optional `commentHtml` mit nur `<b>` `<i>` `<u>` `<br>`. Regel wie bei der Notiz: `commentHtml` gilt nur, wenn sein Text zu `comment` passt oder `comment` leer ist; sonst gilt der reine Text.
- Fett in der Sicherungsdatei schreiben: `"comment": ""` lassen und `"commentHtml": "<b>Küche</b><br>Wand links feucht"` setzen; am Auftrag `changedAt` auf einen neueren Zeitpunkt setzen, damit „Berichte laden“ ihn übernimmt. Hinweis: Der komplette JSON-Export (`exportJson`) enthält `commentHtml`, EasyTec-Export und Server-Payload nicht.

## Version 60 – Ziehen von Fotos in der Kachelansicht

Beim Verschieben eines Fotos am Griff ≡ wird eine Kopie der Karte als Zieh-Abbild („Ghost“) an `<body>` gehängt. In der Kachelansicht lag diese Kopie außerhalb von `.foto-kacheln` und bekam deshalb das Listen-Layout in Kachelbreite: Der Text brach mit einem Zeichen pro Zeile um und die Kopie wurde bildschirmhoch. Seit Version 60 bekommt das Zieh-Abbild in der Kachelansicht die Klasse `foto-ghost-kachel` und damit dieselbe Kachel-Darstellung wie die Kachel selbst. Datenmodell und PDF sind unverändert.

## Version 61 – Fotos per Zahlenfeld oder „Reihenfolge tippen“ sortieren

- **Zahlenfeld:** Jedes Foto (Liste und Kacheln) hat ein kleines Zahlenfeld mit seiner Position 1…N. Antippen markiert die Zahl; Zielnummer tippen und mit Enter bestätigen (oder Feld verlassen). Das Foto springt an diese Stelle, die anderen rücken nach. Werte über N gehen ans Ende, 0 an den Anfang; leere, ungültige oder unveränderte Eingaben setzen das Feld zurück.
- **Reihenfolge tippen:** Der Button neben „Liste | Kacheln“ (ab 2 Fotos) startet den Klickmodus. Fotos der Reihe nach antippen, sie bekommen Nummern 1, 2, 3 …; erneutes Antippen nimmt ein Foto wieder heraus und nummeriert neu. „Übernehmen“ stellt die gewählten Fotos in dieser Reihenfolge an den Anfang, der Rest folgt in der bisherigen Reihenfolge. „Abbrechen“ oder ein Ansichtswechsel beendet den Modus ohne Änderung. Während des Modus sind Ziehen, Öffnen und Zahlenfelder pausiert.
- Gespeichert wird wie beim Ziehen (`sortiernummer`, eigene Reihenfolge). Auf schmalen Bildschirmen ist die Listenansicht jetzt zweizeilig, damit Text und Zahlenfeld Platz haben.

## Tests
Playwright-Tests liegen außerhalb des Repos (`v45`–`v68`). Testdaten sind erfunden, keine echten Kundendaten.

### v62
- Zahlenfeld-Umsortierung (Liste & Kacheln): Ansicht springt nicht mehr zum verschobenen Foto; Scrollposition bleibt exakt, Fokus bleibt im angetippten nächsten Zahlenfeld (direkt weitertippen möglich).

### v63
- Fotodetails → zurück zur Fotoübersicht (Liste & Kacheln): Scroll-Position bleibt erhalten (auch nach Kommentar bearbeiten, Speichern, Löschen – geclampt). Auftragswechsel startet weiterhin oben.

### v64
- Regression-Fix Ziehen: Zieh-Abbild (Ghost) bleibt `position: fixed` (v61-Regel `.foto-item { position: relative }` hatte es überschrieben → Ghost im Dokumentfluss, untere Bildschirmhälfte grau).

### v65
- Foto-Kategorien (vom Test-Server übernommen): Kategorien anlegen/umbenennen/löschen, Filterleiste (Alle / Kategorie / Ohne Kategorie) mit Zählern, Kategorie-Dropdown im Foto-Detail; Kategorie steht fett als erste Kommentarzeile (auch im PDF). Upload in aktive Kategorie ordnet automatisch zu; Mehrfach-Upload bleibt in der Fotoliste.
- „Alle Fotos löschen“ mit Sicherheitsabfrage (Kategorien bleiben erhalten).
- Kategorien bleiben bei Sicherung/Laden erhalten.

### v66
- App startet direkt in der Auftragsübersicht (wie Test-Server).
- Zurück-Pfeil in der Auftragsübersicht entfernt; schließen per Auftrag antippen, „Neuer Auftrag“ oder Tippen neben die Übersicht. Zurück in die Übersicht über den Menü-Button im Auftrags-Header.
- Tests: ältere Tests (v45–v65) entfernen im Test-Setup den Start-Aufruf, damit sie wie bisher ohne offene Übersicht starten.

### v67
- Fotodetails Kommentarfeld (`#photoComment`): nach Kategorie-Auswahl/Wechsel wird `richSyncEmpty(ed)` aufgerufen, damit der graue Platzhaltertext die fette Kategoriezeile nicht überlagert.

### v68
- Foto-Markierungs-Editor (`.annot-editor`): Eingefügter Text ist direkt ausgewählt (blauer/weißer Rahmen, Eck-Griff unten rechts zum stufenlosen Verkleinern/Vergrößern, `✕`-Griff oben rechts zum Löschen), frei verschiebbar (Touch & Maus), per Doppeltipp bearbeitbar und im ausgewählten Zustand direkt umfärbbar; volle Undo/Redo-Unterstützung, keine Griffe im gespeicherten Bild.
