# Genos Style Analyzer – Genos 1

Browserbasierter Analyzer für Yamaha-Genos-1-Style-Dateien.

## Funktionen
- Analyse von PRS-, STY-, SST-, FPS- und SCP-Dateien sowie ZIP-Archiven
- Auswertung der acht Style-Parts auf MIDI-Kanälen 9–16
- Anzeige von MSB, LSB, Program Change (Yamaha-Zählweise 1–128) und Voice-Namen
- Anzeige späterer Programmwechsel innerhalb eines Parts
- Suche und Filterung nach Kategorie und Zuordnungsstatus
- Excel-Export und Druck/PDF
- Manuelle Korrekturen lokal im Browser speichern und exportieren

## Eingepflegte Korrekturen
Die Datei `Genos1_Korrekturen.json` wurde in `index.html` eingebettet.
Enthalten sind **583 style- und partbezogene Korrekturen**. Die Korrekturen
werden anhand von Kategorie, Style-Dateiname und Part angewendet.
Eigene manuelle Korrekturen im Browser haben Vorrang vor den eingebauten
Korrekturen.

## Lokal testen
`index.html` direkt in einem aktuellen Browser öffnen. Die Excel- und ZIP-
Bibliotheken werden derzeit über jsDelivr geladen; für diese Funktionen ist
eine Internetverbindung erforderlich. Die Style-Dateien selbst werden lokal
im Browser verarbeitet und nicht hochgeladen.

## GitHub Pages veröffentlichen
1. Repository öffnen.
2. `index.html` im Hauptverzeichnis (`main`-Branch) hochladen/ersetzen.
3. Unter **Settings → Pages** `Deploy from a branch` auswählen.
4. Branch `main`, Ordner `/ (root)` auswählen und speichern.

## Datenschutz
Style-Dateien und manuelle Korrekturen werden im Browser verarbeitet bzw.
lokal gespeichert. Beim Löschen der Browserdaten können lokale manuelle
Korrekturen verloren gehen; vorher über **Korrekturen exportieren** sichern.
