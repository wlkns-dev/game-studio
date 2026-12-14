# work – Arbeitsorganisation

> Übernommene Detailansicht v0.17.1. Bei Widerspruch gilt der Pilotstandard; historische Gates sind keine zusätzlichen Freigaben.

Producer leitet aus Vision und Backlog ausführbare Aufträge ab; Project Manager ist delegierte Koordination ohne konkurrierende Budgethoheit. Technical Director entscheidet Architektur, Architect entwirft; DevOps verantwortet Umgebung, Build Engineer reproduzierbare Builds, Release Manager Veröffentlichungsvorbereitung. Game Director verantwortet Spielerlebnis, Designer Mechaniken, Content Designer Inhalte. QA Lead ist unabhängig vom Lieferverantwortlichen. Studioleiter besetzt nur strategische Entscheidungen und menschliche Validierung; andere Rollen nach nachgewiesener Kompetenz. Die separate Fachbibliothek enthält alle 41 bisherigen Profile als Kompetenzbibliothek.

| Kernfunktion         | Ergebnis / Kontext                                       | Grenze / Vertretung                                         |
|----------------------|----------------------------------------------------------|-------------------------------------------------------------|
| Studioleitung        | Mandat, Vision, Portfolio; Kosten- und Risikostand       | Nur ausdrücklich autorisierter Mensch                       |
| Producer             | Plan, Prioritäten, Scope, Ressourcen; Mandat und Backlog | Keine Mandatserweiterung; delegierter Koordinator           |
| Game Director        | Spielerlebnis; Vision, Playtests, Design                 | Keine strategische Visionsänderung; qualifizierter Designer |
| Technical Director   | Architektur, Integration; Anforderungen, ADR, Tests      | Keine irreversible Änderung außerhalb Mandat; Architect     |
| Art/Audio Lead       | Kreative Qualität; Stil, Assets, Budgets                 | Je Domäne qualifizierte Vertretung                          |
| QA Lead              | Unabhängige Bewertung; Kriterien, Build, Testdaten       | Kein Selbstreview; unabhängige qualifizierte Prüfung        |
| Release/Operations   | RC, Betrieb, Recovery; Manifest, Runbook                 | Externe Aktionen nur autorisiert; qualifizierter Ersatz     |
| Knowledge Management | Versionierte Wissensbasis, Wiederverwendung              | Rechte und Herkunft prüfen; delegierbar                     |

Pull ist Standard: Auftrag atomar reservieren, Abhängigkeiten und Kompetenz prüfen, WIP-Limit aus Integrationskapazität und menschlicher Prüfkapazität ableiten; bei ausgeschöpfter Prüfzeit oder Freigabewarteschlange keine neuen Aufträge starten (Startvorschlag ein aktiver Auftrag je ausführender Einheit). Producer darf zuweisen. Teams entstehen um Features oder Systeme, haben einen Integrationsverantwortlichen und definierte Schnittstellen. Konfliktträchtige Änderungen koordinieren; getrennte Arbeitsstände, Review und Integration vor Abnahme. Keine Parallelität ohne überprüfbaren Nutzen.

### Arbeitsauftrag – Mindestformat

ID, Ziel, verantwortliche Funktion, Mandatsreferenz, versionierter Kontext (Vision/Anforderungen/ADR/Assets), Eingaben, erwartetes Ergebnis, Abhängigkeiten, Budget/Frist, Akzeptanzkriterien, Prüfer. Kleine reversible Tasks dürfen auf Ziel, Referenz, Ergebnis und Abnahmekriterium reduziert werden, wenn der Rest geerbt wird. Status: Backlog → Ready → In Progress → Review → Done; Blocked als Flag. Ready bedeutet Kontext und Abhängigkeiten vorhanden; Done bedeutet Ergebnis, Nachweis, Review, Integration und Wissensstand aktualisiert. Unterbrechung: letzter Stand, offene Schritte, Tests, Ressourcenverbrauch und Wiederaufnahmehinweis sichern. Professionelles Logging und reproduzierbare Tests sind technische Standards; CI und modulare Entwicklung bevorzugen.
