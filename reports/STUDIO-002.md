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

## Unabhängige QA zu STUDIO-002-T1 am 14.12.2026

**Bestanden für den beaufsichtigten Einzeltest.** R-009 empfiehlt der Studioleitung die Abnahme von T1. Kein blockierender Befund im Prüfgegenstand. Die vorstehenden Warte- und Sperrvermerke beschreiben frühere Checkpoints. Aktueller Status ist Review.

### Wiederaufnahme und Prüfkontext

Die Studioleitung hat die QA in dieser frischen Codex-Sitzung ausdrücklich wieder freigegeben. Ich übernahm ausschließlich R-009 für Konsistenz und Prüfbarkeit, ohne Beteiligung an Planung oder Lieferung und ohne weitere Delegation. Der erste Aufruf von `git status -sb` in /workspace scheiterte wegen fehlender Arbeitskopie. Der Sitzungswechsel hatte den Repository-Stand hier nicht bereitgestellt. Erst nach separater Einmalfreigabe erfolgte der Zugriff mit `git clone --single-branch --branch feature/studio-002-readiness https://github.com/wlkns-dev/game-studio.git /workspace/game-studio`. Die Wiederaufnahme gelang danach aus dem versionierten Stand. Keine weiteren externen Git-Aktionen.

Im Klon zeigten `git status --short --branch` und `git log -1 --oneline` den erwarteten Branch ohne Änderungen und HEAD f8a481e. `git log -4 --format='%H %P'` belegte die Kette vom Checkpoint K über Ergebnis E, Übergabe D und 5145e6a zur Basis B. Die Basiszugehörigkeit ist historisch geprüft. Der aktuelle Stand von develop war kein Prüfziel.

Gelesene QA-Quellen waren AGENTS.md, README.md, STATE.md, handbook/OPERATING-MODEL.md, handbook/operations/ROLLENMODELL.md und ARBEITSANWEISUNGEN.md im selben Verzeichnis, decisions/STUDIO-002-rollenmodell.md, roles/R-009.md, dieser Auftrag und reports/STUDIO-002-TEST.md. Ergänzend habe ich die Profilanfänge in roles/R-005.md, roles/R-041.md und information/I-31.md abgeglichen. Für die Umgebung nutzte ich den Skill cloud-environment-runtime.

### Eigener Prüflauf

Im Repository-Stamm ausgeführte Befehle. Der Python-Test liest die Git-Objekte direkt. Der letzte Abschnitt wiederholt ergänzend den gelesenen Liefercheck auf dem Archiv von E mit dem Git-HEAD des Klons bei K.

```sh
set -e
B=0795116475ef4067f22f946fb053c8a4de493bef
D=d7d0ae9d35fd9b24f2f6cf04c4303d6dba477f0b
E=5ffdebf400eea409cdd752e70632e0982f8aca5f
K=f8a481eee8934020f1aa670b79bd7eb7729851eb
git merge-base --is-ancestor "$B" "$D"
test "$(git rev-parse "$K^")" = "$E"
test "$(git rev-parse "$E^")" = "$D"
git diff --name-status "$D" "$E"
git diff --exit-code "$E" "$K" -- reports/STUDIO-002-TEST.md
python3 - "$B" "$D" "$E" <<'PY'
import sys, subprocess, re, posixpath
b,d,e=sys.argv[1:]
def git(*args):
    return subprocess.check_output(['git',*args],text=True)
doc=git('show',e+':reports/STUDIO-002-TEST.md').split('```sh')[0]
assert doc.split()[0:2]==['#','STUDIO-002-T1']
assert re.findall(r'[` ]([0-9a-f]{40})`',doc)==[b,d]
links=re.findall(r'\]\(([^)]+)\)',doc)
paths=[posixpath.normpath(posixpath.join('reports',x)) for x in links]
assert len(paths)==len(set(paths))==9
for p in paths:
    assert not p.startswith(('/', '../'))
    assert git('ls-tree',e,'--',p).startswith('100644 blob ')
    assert git('rev-parse',e+':'+p)==git('rev-parse',d+':'+p)
    print(p,git('show',e+':'+p).splitlines()[0])
model=git('show',e+':handbook/operations/ROLLENMODELL.md')
ids=re.findall(r'\(../../roles/(R-\d{3})\.md\)',model)
assert sorted(ids)==['R-%03d'%i for i in range(1,42)]
for role in ids:
    assert git('show',e+':roles/'+role+'.md').startswith('# '+role+' ')
print(len(ids))
PY
tmp=$(mktemp -d)
git archive "$E" | tar -x -C "$tmp"
export GIT_DIR="$(git rev-parse --absolute-git-dir)"
(cd "$tmp" && sed -n '/^```sh$/,/^```$/p' reports/STUDIO-002-TEST.md | sed '1d;$d' | sh)
```

Der Lauf endete mit Status 0. Die ID im Titel und beide vollständigen Hashes in den zugehörigen Feldern stimmen. Der Diff D gegen E ergab ausschließlich `A reports/STUDIO-002-TEST.md`. Bis K blieb diese Datei unverändert. Alle neun verschiedenen relativen Ziele waren reguläre Dateien mit identischem Inhalt bei D und E. Die ausgegebenen Überschriften passen zu den oben genannten sieben Auftrags- und Regelquellen sowie R-041 und I-31. Auch der Liefercheck meldete neun Ziele. Er prüft Dateien im Arbeitsverzeichnis und Abstammung von HEAD. Den Umfang des Commits und die historischen Zielinhalte belegt der eigene Prüflauf.

### Rollen, Personas und sechs Arbeitsanweisungen

| Arbeitsanweisung | Befund |
| --- | --- |
| Auftragsannahme und Mandat | R-005 reservierte laut Auftrag genau T1. Die Pfadgrenze ist im Diff bestätigt. QA hielt beim fehlenden Zugriff bis zur Freigabe an. |
| Rollen- und Fachreferenzauswahl | R-005 passt zur Koordination, R-041 zum Wissenstransfer mit I-31 gemäß Kapitel 9 und R-009 zur Prüfung. Alle 41 Profil-IDs sind im Modell je einmal verlinkt und stimmen mit ihren Dateiköpfen überein. |
| Arbeitsplanung und Delegation | Auftrag und Rückgabe nennen übereinstimmend fachagent_r041, D und den Einzelpfad. Laut Testdatei sicherte der Producer den Commit nach Rückgabe der Datei. Damit wich die Commit-Erstellung von der allgemeinen Zuordnung zum Fachagenten ab. Die konkrete T1-Übergabe erlaubt diese Integration und der Prüfstand ist eindeutig. |
| Unabhängige Qualitätsprüfung | Die Fachinstanz dokumentierte einen Ausführungscheck und ließ QA offen. Die Studioleitung übergab die Prüfung separat an R-009. Die eigenen Tests oben lassen sich am fixierten Stand wiederholen. |
| Entscheidungsdokumentation | Liefernachweis und Auftrag begründen die Fachauswahl. R-009 dokumentiert hier das Urteil innerhalb des Mandats. Die Abnahme verbleibt bei der Studioleitung. |
| Checkpoint und Wiederaufnahme | AGENTS.md, STATE.md und der letzte Übergabeabschnitt ermöglichten die Rekonstruktion von Besetzung, Kriterien, Arbeitsanweisungen und nächstem Schritt. Ältere Statusangaben erfordern den Abgleich mit dem jüngsten Checkpoint. |

**Reichweite des Urteils.** Das Rollen- und Personamodell funktionierte für diese Übergabe. Die frühere Trennung von Producer und Fachagent sowie deren Quellenabrufe sind protokolliert, aus Git allein aber nicht unabhängig beobachtbar. Die eigene Trennung von der Lieferung und die Wiederaufnahme wurden praktisch erprobt. Die acht möglichen Personas wurden nicht operativ durchgespielt.

Verbrauch dieser QA umfasste einen Klon, einen eigenen Prüflauf mit ergänzendem Liefercheck und keine weiteren Agenten. Belastbare Kosten, Tokenzahlen und menschliche Prüfzeit lagen nicht vor. Technische Gesamtlimits, A0-Sperren einschließlich Publikationsschutz und ein sitzungsübergreifender menschlicher Stopp laufender Agenten bis zur Wiederfreigabe bleiben unbelegt. Betroffene autonome Arbeit bleibt gesperrt. Keine Freigabe des Gesamtstudios. Nächster Schritt ist die Abnahmeentscheidung der Studioleitung.

## Abnahme durch die Studioleitung am 14.12.2026

**STUDIO-002-T1 ist abgenommen.** Die Studioleitung bestätigt den beaufsichtigten Einzeltest auf Grundlage von Ergebnis `5ffdebf400eea409cdd752e70632e0982f8aca5f` und unabhängiger QA `0858cc9b23c024eed355072e435615712369b5ba`. Diese Entscheidung ersetzt den früheren Review-Status. Sie erlaubt den Push des vollständigen Feature-Branches und den Pull Request gegen develop. Der Merge bleibt vorbehalten. Unbeaufsichtigter autonomer Betrieb ist ausdrücklich nicht freigegeben.

Für STUDIO-003 übernimmt die Studioleitung den Nachweis für auftragsbezogene Rollenwahl, dokumentierte Fachübergabe, begrenzte Lieferung, unabhängige Prüfung und Wiederaufnahme nach Freigabe. Es gab keinen zweiten Testlauf. Die frühere Fachdelegation ist dokumentiert, die weiteren Personas wurden nicht praktisch validiert.

Für den Abschluss übernahm dieselbe Codex-Sitzung nach dem QA-Urteil die Koordination gemäß R-005. Sie nutzte die oben genannten Auftragsquellen, die Arbeitsanweisungen zu Mandat, Rollenwahl, Entscheidungen und Wiederaufnahme sowie den bestehenden QA-Nachweis. Keine neue Delegation oder unabhängige Prüfung der Abschlussänderungen. Die [sechs Arbeitsanweisungen](../handbook/operations/ARBEITSANWEISUNGEN.md) enthalten nun die Erkenntnisse zur Übergabe und den mandatsbezogenen Lesezugriff.

### Offene technische Befunde

| Befund | Auswirkung und fehlender Nachweis |
| --- | --- |
| Gesamtbudget und Messung | Kosten, Tokens, Rechen- und Sitzungszeit sind nicht als Gesamtverbrauch mit erzwungenem Grenzstopp belegt. Ein Prozess-Timeout deckt keine Sitzung ab. Verlässliche menschliche Prüfzeit fehlt ebenfalls. |
| A0 und externe Rechte | Der Schreibschutz einzelner Pfade belegt keine auftragsspezifische Sperre für sonstige Pfade oder Veröffentlichungen. Die Trennung von Lese- und Schreibfreigaben ist organisatorisch geregelt. |
| Menschlicher Stopp | Unterbrechung und Wiederfreigabe gelangen organisatorisch. Technisches Anhalten aller laufenden Instanzen, Sperren neuer Arbeit und externer Aktionen über Sitzungen hinweg sowie kontrolliertes Entsperren sind ungeprüft. |
| Wiederherstellung | Arbeitskopie und Zugriff sind in frischen Umgebungen nicht garantiert. Lokal verbliebene Commits sind aus einem Remote-Klon allein nicht wiederherstellbar. |
| Kontextnachweis | Git belegt Inhalte und Abstammung. Ein unabhängig überprüfbares Laufprotokoll der früheren Instanzen und Quellenzugriffe fehlt. |

Betroffene autonome Arbeit bleibt gemäß Kapitel 2 gesperrt. Die Abnahme schließt keinen dieser Befunde.

GitHub wies den ersten Push wegen geschützter E-Mail-Metadaten ab (GH007). Die lokalen Originale bleiben unter local/studio-002-original erhalten. Der veröffentlichungsfähige QA-Commit `d5fd39d814ea961f124271c0c5374df3514c88d3` verwendet die bisherige GitHub-Noreply-Adresse des Branches. Der Vergleich mit `git diff --exit-code 0858cc9 d5fd39d` ergab identische Dateiinhalte. Die Abnahme verweist auf beide Stände.
