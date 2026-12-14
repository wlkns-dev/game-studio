# STUDIO-001 – Initialer Repository-Import

Am 14.12.2026 wurde das Startpaket v0.18.0 für wlkns-dev/game-studio auf dem Branch `studio-001/import` vorbereitet. Der leere Startcommit `ca36864` auf main dient als Vergleichsbasis. GitHub lehnte den ersten Push wegen des E-Mail-Schutzes ab. Der Push mit der GitHub-Noreply-Adresse gelang.

## Herkunft und Prüfung

- Archiv `game-studio-startpaket-v0.18.0.zip`, 371140 Bytes, SHA-256 `42635c8b0dd06be847adbaef7a464b916207964ce54a71a1b10b2c6a892fcfb3`. ZIP-CRC für alle Einträge fehlerfrei.
- 243 Paketdateien, davon 241 Markdown-Dateien, eine HTML-Datei und das Manifest. Dieser Bericht kommt separat hinzu.
- Alle 242 Nutzdateien sind im Manifest erfasst. Alle Prüfsummen stimmen. Zur Wiederholung im Repository-Hauptverzeichnis `sha256sum --check MANIFEST.sha256` ausführen. Das Manifest enthält weder sich selbst noch diesen Bericht.
- AGENTS.md, README.md, BOOTSTRAP.md und STATE.md liegen im Hauptverzeichnis. Die in README.md genannten Einstiegspunkte und acht Dokumentationsverzeichnisse sind vorhanden.

## Offene Verweise im Original

- `handbook/OPERATING-MODEL.md` und `reference/home.md` erwähnen jeweils die separate Datei `studio-reference-library-v0.17.0.md`. Sie fehlt in Archiv und Manifest.
- 239 Markdown-Fragmentlinks in 37 Dateien haben keine erkennbaren gleichnamigen lokalen Anker oder passenden einfachen Überschriften. Für jede Zielkennung existiert eine separate Markdown-Datei. Beispielsweise verweist `information/I-06.md` auf `#A-015`, der Inhalt liegt in `artifacts/A-015.md`. Die Navigation kann auf GitHub scheitern. Die Prüfung erfolgte statisch.

## Freigabestand

Die Paketdateien einschließlich HTML und Operating Model bleiben unverändert. Kein Bootstrap, kein Spiel-Repository und kein Merge. Die technische Grundlage liegt zur Prüfung vor. Die Studio-Initialisierung wartet auf die Freigabe der Studioleitung.
