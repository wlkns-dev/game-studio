# STUDIO-004 – Release-Vorschlag v0.19.0

**Zur Abnahme durch die Studioleitung · 14.12.2026**

Empfehlung der Releaseplanung (R-025) ist, v0.19.0 nach Integration als verbindliche Arbeitsgrundlage für das erste separat zu mandatierende Spiel festzulegen. Gegenwärtig ist der beaufsichtigte Einzeltest T1 abgenommen. Der Release ist vorgeschlagen. Es gibt noch keinen Release-Tag und keinen Spielauftrag.

## Vorgeschlagener Betriebsumfang

Die Studioleitung autorisiert und beaufsichtigt klar abgegrenzte Aufträge. Der Producer plant und übergibt die Arbeit. Eine Fachinstanz liefert lokal im vereinbarten Umfang. Ein getrennter QA Lead prüft den fixierten Stand und berichtet an die Studioleitung. Bei einem Stopp wird die Arbeit gesichert und erst nach ausdrücklicher Wiederfreigabe fortgesetzt.

Lesender Git-Zugriff ist im Umfang des jeweiligen Mandats zulässig. Externe Schreibaktionen brauchen gesonderte Freigaben. Unbeaufsichtigter autonomer Betrieb bleibt gesperrt. Die [offenen Befunde](STUDIO-002.md#offene-technische-befunde) betreffen Verbrauchsmessung und technische Limits, A0-Rechte, Stopp über Sitzungen hinweg, Verfügbarkeit lokaler Stände und Nachweis der Kontexttrennung. Aufsicht ersetzt keine vorgeschriebene technische Durchsetzung.

## Bestand und Nachweise

| Bestandteil | Verbindliche Quelle oder Nachweis |
| --- | --- |
| Operating Model | [Pilotstandard v0.17.0](../handbook/OPERATING-MODEL.md) unverändert. v0.19.0 bezeichnet den Studio-Release. |
| 41 Rollenprofile und initiale Besetzung | [Rollenmodell und Profilverzeichnis](../handbook/operations/ROLLENMODELL.md). Producer R-005, Fachagent mit auftragsbezogener Rolle (bei T1 R-041), QA Lead R-009. Die acht möglichen Kernpersonas bleiben Zuordnungen. |
| Sechs Skills | [Arbeitsanweisungen](../handbook/operations/ARBEITSANWEISUNGEN.md) für Mandat, Rollenwahl, Planung und Delegation, unabhängige QA, Entscheidungen sowie Wiederaufnahme. |
| Readiness und QA | [Lieferung](STUDIO-002-TEST.md), [unabhängiger Prüflauf](STUDIO-002.md#unabhängige-qa-zu-studio-002-t1-am-14122026) und [Abnahme](STUDIO-002.md#abnahme-durch-die-studioleitung-am-14122026). STUDIO-003 übernimmt die geprüften Fähigkeiten. T1 deckt weder die nachträglich ergänzten Anweisungen noch Spielproduktion oder sämtliche Personas praktisch ab. |

## Auftrags- und Mandatsvorlagen

Für das Projekt die [ausfüllbare Mandatsvorlage in Kapitel 2](../handbook/OPERATING-MODEL.md#projektmandat--ausfüllbare-vorlage) verwenden. Dort sind auch Messquellen, Durchsetzung, Stopps und menschliche Kapazität einzutragen.

Arbeitsauftrag gemäß Kapitel 5 zum Kopieren

```text
ID / Ziel / Mandatsreferenz =
Verantwortliche Funktion / Rollen-ID / Kontext =
Versionierter Stand / Eingaben / geladene Quellen und Skills =
Erlaubter Umfang / Ergebnis / Übergabe an =
Abhängigkeiten / Budget / Frist =
Akzeptanzkriterien / unabhängiger Prüfer =
```

## Git und Checkpoints

1. Gemäß [AGENTS.md](../AGENTS.md) vom freigegebenen Stand auf dem passenden GitFlow-Branch arbeiten. Repository, Branch, sauberen Arbeitsbaum und Basis mit git status und git log prüfen. Bei fehlender Kopie den mandatierten Lesezugriff nutzen.
2. Übergabestand und erlaubte Pfade festhalten. Ergebnis per Conventional Commit sichern. Für die QA den vollständigen Hash, Kriterien und Eingaben übergeben. QA dokumentiert eigene Prüfungen und Urteil separat.
3. Bei Unterbrechung in [STATE.md](../STATE.md) Branch, letzten Commit, offene Änderungen, Verbrauch, Tests, verfügbare Sicherung und nächsten Schritt festhalten. Nach Wiederfreigabe mit dem tatsächlichen Git-Stand abgleichen.
4. Push, Pull Request und Merge gemäß jeweiliger Freigabe behandeln. Nach genehmigter Integration und Release-Entscheidung den exakten Studio-Commit oder Tag im späteren Spielmandat und dessen AGENTS.md referenzieren. Kein automatischer Versionswechsel.

## Entscheidung

Die Studioleitung entscheidet über Umfang und Verwendung von v0.19.0. Merge und Veröffentlichung bleiben gesonderte Entscheidungen. Der Vorschlag beruht auf dem Abnahmestand 16d685a. Dieselbe Codex-Sitzung nutzte für die Vorbereitung das Profil [R-025](../roles/R-025.md), die genannten Quellen und die Arbeitsanweisungen zur Rollenwahl, Planung und Entscheidungsdokumentation. Keine zusätzliche Instanz oder unabhängige Release-Prüfung wurde eingesetzt.

## Abnahme und Betriebsumfang

Die Studioleitung hat PR #4 und den Vorschlag am 14.12.2026 abgenommen. Freigegeben ist beaufsichtigte, mandatsgebundene Spieleentwicklung. Die Studioleitung legt den Umfang je Auftrag fest und beaufsichtigt die Arbeit. Mandatsbezogene lesende Git-Zugriffe sind zulässig. Externe Schreibaktionen erfordern eine gesonderte Freigabe.

Unbeaufsichtigte autonome Arbeit bleibt gesperrt. Die offenen technischen Befunde betreffen Messung und Durchsetzung von Gesamtlimits, A0-Sperren, den sitzungsübergreifenden Stopp sowie die Wiederherstellung lokaler Stände und den Nachweis der Kontexttrennung. Der GitHub-Release dokumentiert den exakten Commit. Der nächste Auftrag ist GAME-001.
