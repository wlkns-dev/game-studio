# Game Studio – Operativer Studio-Release v0.19.0

Stand 14.12.2026. Die Studioleitung hat die beaufsichtigte, mandatsgebundene Spieleentwicklung freigegeben. Die Betriebsgrenzen stehen im [Release-Bericht](reports/STUDIO-004.md#abnahme-und-betriebsumfang).

## Einstieg

1. `AGENTS.md` lesen.
2. `handbook/OPERATING-MODEL.md` ist der unveränderte normative Pilotstandard v0.17.0.
3. `BOOTSTRAP.md` ist der erste Auftrag an das CLI-Harness.
4. `STATE.md` enthält den Fortsetzungspunkt.

## Quellenhierarchie

Explizit autorisierte Projektmandate gelten innerhalb des Pilotstandards. Der Pilotstandard hat Vorrang vor allen historischen oder aus der Webseite extrahierten Detailansichten. `roles/`, `processes/`, `information/`, `artifacts/`, `quality-gates/` und `reference/` sind bedarfsweise zu ladende Fachreferenzen, keine zusätzlichen Pflichtschritte. Historische Freigaben werden ausschließlich auf die sechs aktuellen Gates abgebildet. Auditbefunde bleiben bis zur nachgewiesenen Abnahme offen. Die unveränderte HTML-Datei dient als menschliche Ansicht.

## Repository-Grenzen

Dieses Repository enthält ausschließlich die dauerhafte Studioorganisation. Jedes Spiel erhält ein separates, benachbartes Git-Repository mit eigenem Mandat, Design, Code, Assets, Tests und Entscheidungen. Das Spiel referenziert den konkreten Studio-Commit oder Tag. Kein automatischer Wechsel des Regelwerks. Erkenntnisse werden als überprüfbare Änderungsvorschläge an das Studio zurückgegeben. Keine zusätzliche Plattform erforderlich.
