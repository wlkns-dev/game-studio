# STUDIO-002 – Readiness-Checkpoint vor Ausführung

Der Ausführungsplan und die Ergänzungen sind freigegeben. Der Producer hat einen lokalen Testauftrag reserviert. Arbeitsbasis ist develop bei `0795116475ef4067f22f946fb053c8a4de493bef`. Die 246 Prüfsummen von STUDIO-001A wurden am zugehörigen Merge-Commit im Git-Archiv verifiziert. Die Annahmen beruhen auf AGENTS.md, README.md, STATE.md, BOOTSTRAP.md und dem verbindlichen Operating Model. PR #3 ist für diese Basis keine Voraussetzung.

## Auftrag STUDIO-002-T1

- Ziel und Ausgabe. Eine kurze lokale Datei `reports/STUDIO-002-TEST.md` hält Auftrags-ID, Basiscommit, Quellen und einen reproduzierbaren lokalen Prüfbefehl fest. Es gibt einen aktiven Testauftrag.
- Fachrolle. R-041 Knowledge Manager passt zur versionierten Wissensübergabe. Gezielt geladen wurden R-041 für die Ausführung, R-005 für die Producer-Zuständigkeit und R-009 für den unabhängigen Prüfauftrag. Die Rollendateien wurden anhand ihrer Titel identifiziert und gelesen. Maßgeblich bleiben die Regeln des Operating Models.
- Übergabe. Nach Freigabe erhält eine getrennte ausführende Instanz Auftrag, Basis, erlaubten Dateipfad, Kriterien und die sechs Arbeitsanweisungen. Der Producer protokolliert die tatsächliche Übergabe und den Ergebniscommit.
- Abnahme. Die Testdatei benennt den exakten Ausgangscommit, verlinkt auf vorhandene Quellen und enthält einen lokal ausführbaren Prüfbefehl. Die Ausführung dokumentiert angewandte Arbeitsanweisungen, Fachrolle und tatsächlich geladene Quellen. Ein QA Lead in eigenem Kontext erhält Auftrag, Kriterien und Ergebniscommit und prüft selbst. Eigener Testlauf und Urteil werden getrennt dokumentiert.
- Checkpoints. Vor Ausführung Grenzen nachweisen oder einen menschlich beaufsichtigten lokalen Test ausdrücklich freigeben. Nach der Ausführung am Ergebniscommit anhalten. Nach Wiederfreigabe in frischem Kontext anhand des Checkpoints fortsetzen und unabhängige QA zuweisen. Abschluss zur Abnahme vorlegen.

## Grenzen und Nachweise

| Einordnung | Nachweis und Konsequenz |
| --- | --- |
| Technisch durchgesetzt | Verwaltetes Dateisystem mit Schreibbereich im Workspace und temporären Verzeichnissen sowie geschützten Pfaden. Ein lokaler Test `timeout 0.1s sleep 3` beendete den Einzelprozess mit Status 124. Das deckt nur den geprüften Prozess ab. |
| Organisatorisch vereinbart | Ein lokaler Testauftrag, ein definierter Ausgabepfad, externe Schreibaktionen nur mit Freigabe und ausdrückliche Wiederfreigabe am Checkpoint. Der verfügbare GitHub-Zugang bildet keine auftragsspezifische technische Publikationssperre. |
| Für diesen Auftrag nicht verfügbar oder unbelegt | Kein nachgewiesenes technisch erzwungenes Gesamtbudget für Kosten, Tokens und Sitzungszeit. Ein sitzungsübergreifender menschlicher Stopp einschließlich laufender Agenten und Sperre bis zur Wiederfreigabe ist ungetestet. Die Werkzeuge zur Delegation und Unterbrechung sind vorhanden. Getrennte Ausführung, unabhängige QA und Wiederaufnahme wurden in diesem Auftrag noch nicht erprobt. |

Harte Mandatsgrenzen, A0-Sperren und menschlicher Stopp sind nach Kapitel 2 zwingend für betroffene autonome Arbeit. Eine menschliche Freigabe ersetzt deren technische Durchsetzung nicht. Die Studioleitung kann einen einzeln freigegebenen, menschlich beaufsichtigten lokalen Test autorisieren und bei fehlendem getrennten QA-Kontext einen qualifizierten menschlichen Prüfer benennen.

## Wiederaufnahme

Status **Blocked vor Testausführung**. Der Producer hat Quellen ausgewählt, den Auftrag reserviert und die sechs Arbeitsanweisungen abgelegt. Testdatei, Delegation, unabhängige QA und Wiederaufnahme stehen aus. Der lokale Branch `feature/studio-002-readiness` und sein letzter Commit sind der Checkpoint. Verbrauch über Kosten und Tokens war nicht messbar. Vor Fortsetzung per `git status --short --branch` und `git log -1 --oneline` den Stand prüfen und die Entscheidung der Studioleitung zu Ausführungsmodus und Grenzen festhalten.

## Ergänzte Readiness-Kriterien zum Rollenmodell

Grundlage sind der [Entscheidungseintrag](../decisions/STUDIO-002-rollenmodell.md) und das [operative Rollenmodell](../handbook/operations/ROLLENMODELL.md). Bei Wiederaufnahme weist der Producer R-041 im separaten Lieferkontext zu und protokolliert die gezielt geladenen Referenzen und verwendeten Skills. Die Ausführung dokumentiert die konkrete Anwendung anhand der Testdatei und Übergabe. QA prüft in einem eigenen Kontext sowohl das Ergebnis als auch die protokollierte Trennung der Verantwortlichkeiten. Der Checkpoint muss einer neuen Sitzung ermöglichen, die Besetzung und Arbeitsanweisungen über AGENTS.md und den Auftrag zu rekonstruieren. Diese Kriterien sind vorbereitet. Die Ausführung wartet auf die Freigabe am Checkpoint.

## Übergabe am Ergebnis-Checkpoint

Die Studioleitung hat die beaufsichtigte lokale Ausführung und das Rollenmodell für den Test freigegeben. Der Producer hat STUDIO-002-T1 bei Arbeitsstand `d7d0ae9d35fd9b24f2f6cf04c4303d6dba477f0b` tatsächlich an den separaten Codex-Fachkontext `fachagent_r041` delegiert. Dieser hat R-041 und I-31 geladen und als einzige Änderung [den Ausführungsnachweis](STUDIO-002-TEST.md) zurückgegeben. Der Ausführungscheck bestätigte Basiscommit und neun Quellenziele. Der Producer wiederholte den Check und integrierte das Ergebnis in `5ffdebf400eea409cdd752e70632e0982f8aca5f`. Das ist der fixierte Prüfgegenstand. Kosten und Tokens waren für diesen Lauf nicht messbar.

**Stopp erreicht.** Die Fachinstanz hat ihre Arbeit beendet, der Producer hat den Stand gesichert. Dies belegt die organisatorische Unterbrechung. Eine technische Stopp-Sperre über Sitzungen hinweg ist weiterhin unbelegt. Die Arbeitskopie hat keine offenen Änderungen. Es gab keine externen Git-Aktionen.

### Auftrag für die frische Sitzung nach Wiederfreigabe

1. Übernimm STUDIO-002-T1 als QA Lead in einem frischen Codex-Kontext ohne Beteiligung an der Lieferung. Lade AGENTS.md, STATE.md, diesen Auftrag, die Akzeptanzkriterien und R-009. Bestätige Branch, sauberen Git-Status, Basis `0795116475ef4067f22f946fb053c8a4de493bef` und Ergebniscommit `5ffdebf400eea409cdd752e70632e0982f8aca5f`. Bei Abweichung melde den Blocker.
2. Prüfe für den fixierten Ergebniscommit selbständig die Auftrags-ID, Basiszugehörigkeit, relativen Quellenziele und die Beschränkung auf den freigegebenen Ausgabepfad gegenüber `d7d0ae9d35fd9b24f2f6cf04c4303d6dba477f0b`. Prüfe außerdem die belegte Rollenwahl, Auswahl der Quellen, Anwendung der Skills und Trennung der Kontexte. Der Ausführungscheck kann zusätzlich reproduziert werden. Er ersetzt die eigenen Prüfungen nicht.
3. Dokumentiere in diesem Bericht Kontext, geprüften Commit, selbst ausgeführte Befehle und Ergebnisse, Befunde und QA-Urteil. Halte in STATE.md fest, ob die Wiederaufnahme gelungen ist und welche Grenzen offenbleiben. Sichere die Nachweise lokal mit Conventional Commit. Lege das Ergebnis der Studioleitung zur Abnahme vor. Externe Git-Aktionen, Studio-Erweiterungen und Spielarbeit liegen außerhalb dieses Auftrags.
