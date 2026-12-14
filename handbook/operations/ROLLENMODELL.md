# Operatives Rollen- und Personamodell

Grundlage sind die [Entscheidung der Studioleitung](../../decisions/STUDIO-002-rollenmodell.md) und das [Operating Model](../OPERATING-MODEL.md), insbesondere Kapitel 2, 4 und 5.

Eine **Rolle** beschreibt eine Kompetenz und Verantwortung. Eine **Persona** bündelt auftragsrelevante Rollen und Arbeitsweisen. Ein **Agent** ist eine tatsächlich eingesetzte ausführende Instanz. Ein **Skill** ist eine wiederverwendbare Arbeitsanweisung für mehrere Personas. Mandat und Pilotstandard bestimmen die Befugnisse.

## Aktive Funktionen für STUDIO-002

| Persona oder Funktion | Aktivierung und Ergebnis | Grenze |
| --- | --- | --- |
| Producer | Nimmt den Auftrag an, reserviert ihn, wählt Fachrolle und Quellen, plant die Übergabe und hält Entscheidungen und Checkpoints fest. R-005 dient als Fachreferenz. | Delegiert nur im Mandat. Hält QA-Befunde für die Studioleitung fest. |
| Fachagent | Übernimmt in einem eigenen Ausführungskontext die benötigten Fachrollen. Für den Readiness-Test ist R-041 vorgesehen. Liefert den Ergebniscommit, Nachweise und die Übergabe. | Bearbeitet den zugewiesenen Umfang. Gibt die eigene Arbeit nicht unabhängig frei. |
| QA Lead | Prüft das fixierte Ergebnis in einem getrennten Kontext. R-009 dient als Fachreferenz. Liefert eigene Tests, Befunde und Urteil. | Bleibt unabhängig vom Lieferverantwortlichen und kann an die Studioleitung eskalieren. |

Die menschliche Studioleitung behält Mandat, vorbehaltene Entscheidungen und Abnahme gemäß Pilotstandard. Die drei Definitionen werden pro Auftrag verwendet. Die folgende Zuordnung legt mögliche Verantwortungsbereiche fest, ohne weitere Instanzen einzurichten.

## Mögliche Kernpersonas und Kompetenzzuordnung

| Mögliche Kernpersona | Rollenprofile |
| --- | --- |
| Producer | [R-005 – Producer](../../roles/R-005.md), [R-024 – Project Manager](../../roles/R-024.md) |
| Game Director | [R-002 – Game Director](../../roles/R-002.md), [R-003 – Game Designer](../../roles/R-003.md), [R-004 – Research Analyst](../../roles/R-004.md), [R-008 – UX Designer](../../roles/R-008.md), [R-022 – Narrative Designer](../../roles/R-022.md), [R-026 – Level Designer](../../roles/R-026.md), [R-030 – Content Designer](../../roles/R-030.md) |
| Technical Director | [R-006 – Technical Director](../../roles/R-006.md), [R-010 – Software Architect](../../roles/R-010.md), [R-013 – DevOps Engineer](../../roles/R-013.md), [R-014 – Security Engineer](../../roles/R-014.md), [R-029 – Build Engineer](../../roles/R-029.md), [R-034 – Performance Engineer](../../roles/R-034.md) |
| Lead Developer | [R-012 – Software Engineer](../../roles/R-012.md), [R-032 – Technical Writer](../../roles/R-032.md), [R-033 – Test Automation Engineer](../../roles/R-033.md) |
| Art Director | [R-007 – Art Director](../../roles/R-007.md), [R-011 – Technical Artist](../../roles/R-011.md), [R-015 – Concept Artist](../../roles/R-015.md), [R-016 – Game Artist](../../roles/R-016.md), [R-017 – Animator](../../roles/R-017.md), [R-021 – UI Designer](../../roles/R-021.md), [R-023 – VFX Artist](../../roles/R-023.md) |
| Audio Director | [R-018 – Audio Director](../../roles/R-018.md), [R-019 – Sound Designer](../../roles/R-019.md), [R-020 – Composer](../../roles/R-020.md) |
| QA Lead | [R-009 – QA Lead](../../roles/R-009.md), [R-027 – QA Tester](../../roles/R-027.md), [R-028 – Playtest Coordinator](../../roles/R-028.md), [R-035 – Accessibility Specialist](../../roles/R-035.md) |
| Business & Operations | [R-001 – Product Owner](../../roles/R-001.md), [R-025 – Release Manager](../../roles/R-025.md), [R-031 – Localization Specialist](../../roles/R-031.md), [R-036 – Marketing Manager](../../roles/R-036.md), [R-037 – Community Manager](../../roles/R-037.md), [R-038 – Legal & Compliance Specialist](../../roles/R-038.md), [R-039 – Support Specialist](../../roles/R-039.md), [R-040 – Operations Manager](../../roles/R-040.md), [R-041 – Knowledge Manager](../../roles/R-041.md) |

## Verantwortungstrennung und Konflikte

- **R-001 und Business & Operations.** Die Zuordnung gilt für vorbereitende Kompetenz. Das Operating Model bindet die Auftraggeberfunktion R-001 an die menschliche Studioleitung. Mandat, Vision und strategische Entscheidungen bleiben dort.
- **Lieferung und unabhängige Prüfung.** Wer ein Ergebnis verantwortet, erstellt oder daran mitwirkt, darf dafür nicht als unabhängige QA gezählt werden. Das gilt auch für Testautomatisierung, Sicherheit, Barrierefreiheit, Compliance und Playtest-Auswertung, wenn dieselbe Instanz an der Lieferung beteiligt ist. QA prüft in eigenem Kontext anhand der Kriterien und des Ergebnisses und erhebt eigene Nachweise. Menschliche Playtest-Nachweise und weitere Pflichtprüfungen richten sich nach dem jeweiligen Gate.
- **Release und Freigabe.** R-025 bereitet Releases vor. Release-Mandat, unabhängige QA und die vorbehaltene menschliche Entscheidung richten sich nach G6. Die Zuordnung von R-024 überträgt keine Budgethoheit.
- Die Zuordnung dient der Besetzung. Fachliche Entscheidungsrechte, Gates und Eskalationswege folgen dem Operating Model. Bei einem konkreten Widerspruch hält der Producer Rolle, Regelstelle und Auswirkung im Auftrag fest und legt die Entscheidung der Studioleitung vor. Die betroffene Zuweisung wartet auf Klärung.

## Auswahl, Aktivierung und Weitergabe

1. Der Producer leitet aus Mandat, Ergebnis und Abnahmekriterien die benötigte Kompetenz ab. Er wählt die kleinste passende Besetzung, Rollen-IDs und Fachreferenzen. Die sechs [Arbeitsanweisungen](ARBEITSANWEISUNGEN.md) gelten funktionsübergreifend.
2. Der Auftrag hält Funktionsinhaber, Kontext, Rollen-IDs, Auswahlgrund, geladene Quellen, verwendete Skills, Rechte und Prüfer fest. Aktivierung erfolgt durch eine tatsächliche Übergabe an die Instanz. Nach Lieferung und QA endet der Einsatz mit dokumentiertem Ergebnis oder Checkpoint.
3. Bei wiederkehrendem ausgeprägtem Bedarf schlägt der Producer eine zusätzliche Persona mit Rollen, Aufgaben, Rechten und Prüfschranken vor. Die Studioleitung entscheidet. Für einen einzelnen Spezialauftrag genügt die gezielte Übernahme einer vorhandenen Rolle.
4. Eine neue Sitzung lädt AGENTS.md und STATE.md und nutzt den versionierten Auftrag oder Checkpoint. Ein später autorisiertes Spielprojekt verankert in seinem AGENTS.md den freigegebenen Studio-Commit oder Tag, dieses Modell, die Arbeitsanweisungen und sein eigenes Mandat. Der referenzierte Studio-Stand wird nur nach ausdrücklicher Übernahme gewechselt.
