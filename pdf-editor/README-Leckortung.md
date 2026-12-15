# PDF-Editor (eingebettet in die Leckortungs-App)

Angepasste Kopie des PDF-Editors (flojaeger-ai/pdf-editor, Version 7; pdf.js Apache-2.0, pdf-lib MIT).
Änderungen gegenüber dem Original:
- läuft nur im iframe der Leckortungs-App; Export/Öffnen per postMessage (Export über `saveFiles` der App)
- Keine eigene dauerhafte Speicherung im Editor (keine Unterschriften-Liste, kein Editor-IndexedDB). Ab v38 übergibt der eingebettete Editor den Zustand (PDF + Bearbeitung) an die Leckortungs-App, die ihn pro Auftrag speichert und in der Sicherung mitführt – nur wenn tatsächlich eine PDF geladen ist.
- eigener Service Worker / Manifest entfernt, Dateisystem-Zugriff (FSA) aus
- Speicher-Präfixe getrennt (`lkpdfed.*`), Farbschema an die App angepasst

## Schriftgröße (ab Editor v8 / App v56)
Statt fest 11 pt wird die Größe neuer Einträge aus dem PDF abgeleitet: Felder, Linien und Zellen übernehmen die Größe der Beschriftung direkt davor/darüber; freier Text die häufigste Textgröße der Seite (nach Zeichen gewichtet, sonst des Dokuments); Scans ohne Textebene 11 pt × Seitenbreite/595,28. Immer 6–24 pt, auf 0,5 pt gerundet. Bereits gespeicherte Texte und Feldwerte älterer Stände behalten ihre Größe (Stand-Version `sv`/`formSizes` pro Auftrag).
