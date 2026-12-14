# governance – Governance & Organisation

> Übernommene Detailansicht v0.17.1. Bei Widerspruch gilt der Pilotstandard; historische Gates sind keine zusätzlichen Freigaben.

<div class="org">

<div>

<span class="small">E4</span>**Studioleitung**Strategie und Mandat

</div>

<div>

<span class="small">E3</span>**Producer**Projektsteuerung

</div>

<div>

<span class="small">E2</span>**Fachleads**Domänenentscheidungen

</div>

<div>

<span class="small">E1</span>**Ausführende**Operative Arbeit

</div>

</div>

Studioleiter (E4) ist Auftraggeber und einziger strategischer Letztentscheider; der optionale Kollege erhält ausdrücklich delegierte Rechte. R-001 bezeichnet die Auftraggeberfunktion, nicht eine zusätzliche operative Instanz. Producer (E3) verantwortet Projektbudget, Prioritäten und fachübergreifende Konflikte. Fachleads (E2) entscheiden in ihrer Domäne, Ausführende (E1) über reversible lokale Umsetzung. Studio Management ist eine Funktion, keine zusätzliche Genehmigungsebene.

| Entscheidung                                                                    | Letztentscheidung                                          | Autonomie                  |
|---------------------------------------------------------------------------------|------------------------------------------------------------|----------------------------|
| Projektstart, Vision, externe Verpflichtungen, Abbruch                          | Studioleiter                                               | A1                         |
| Produktionsinvestition                                                          | Studioleiter oder ausdrücklich erteiltes Produktionsmandat | A1/A3                      |
| Priorität, Scope-Cut, Ressourcen innerhalb Mandat                               | Producer                                                   | A4                         |
| Spielmechanik und Spielerlebnis                                                 | Game Director                                              | A3                         |
| Architektur, technische Standards                                               | Technical Director                                         | A3                         |
| Grafik / Audio                                                                  | Art Director / Audio Director je Domäne                    | A3                         |
| QA-Bewertung und Blocker                                                        | QA Lead                                                    | A3, unabhängiger Einspruch |
| Umsetzung, Tests, lokale Fehlerbehebung                                         | Ausführende Rolle                                          | A4                         |
| Weitere Veröffentlichungen, zusätzliche Ausgaben, irreversible externe Aktionen | Studioleiter, sofern nicht ausdrücklich autorisiert        | A1                         |

A0 verboten; A1 vorherige Genehmigung; A2 entscheiden und zeitnah informieren; A3 entscheiden und protokollieren; A4 zusätzlich selbst planen, delegieren und optimieren. Keine Stufe erweitert das Mandat. Sicherheits-, Rechts- und zwingende Qualitätsgrenzen sind nicht überstimmbar.

### Projektmandat – ausfüllbare Vorlage

| Feld                  | Pflichtinhalt                                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------------------------------------|
| Mission               | Produktziel, Zielgruppe, Nicht-Ziele, Erfolgshypothesen                                                           |
| Phase                 | Autorisierte Phase und nächster Entscheidungspunkt                                                                |
| Ressourcen            | Harte Geld-, Token-, Rechenzeit- und Zeitgrenzen; Einheit und Messquelle                                          |
| Toleranz              | Delegierter Spielraum für Termin, Scope und Ressourcen; ohne Angabe keine Erweiterung                             |
| Scope                 | Muss/Soll/Kann; vorab benannte Streichkandidaten                                                                  |
| Rechte                | Abweichungen von Standardautonomie, externe Aktionen, Datenzugriffe                                               |
| Qualität              | Muss-Kriterien, Nachweise, Zielplattform, Prüfer                                                                  |
| Stopps                | Abbruchschwellen, maximale Versuche, Frist, Notfallbefugnis                                                       |
| Vertretung            | Autorisierte Ersatzfunktion und menschlicher Ansprechpartner                                                      |
| Bericht               | Rhythmus, Eskalationskanal, Antwortfrist                                                                          |
| Menschliche Kapazität | Maximale Prüfzeit pro Woche und Anzahl offener menschlicher Freigaben; bei Erreichen keine neuen Aufträge starten |
| Durchsetzung          | Rechte, Kontingente, Sperren, Stoppmechanismus und überprüfbare Messquellen                                       |

Harte Budgetgrenzen, A0-Verbote und menschlicher Stopp müssen durch technische Rechte, Kontingente und Sperren erzwungen und vor Arbeitsbeginn getestet werden. Fehlt diese Durchsetzung, bleibt die betroffene autonome Arbeit gesperrt.

Ohne autorisiertes Mandat keine kostenpflichtige oder irreversible Arbeit. Standardvorschlag: maximal zwei Nacharbeitsversuche je unveränderter Hypothese, tägliche Zusammenfassung bei aktiver Arbeit, Konfliktentscheidung innerhalb eines Arbeitszyklus; projektspezifisch überschreibbar. Fehlende Antwort ist keine Zustimmung. Producer prognostiziert Restaufwand plus Verbrauch; bei drohender Grenze zuerst Soll/Kann reduzieren, dann Optionen eskalieren. Harte Grenze stoppt betroffene Arbeit. Notfallmaßnahmen nur zur Schadensbegrenzung im erlaubten Rahmen.

### Konflikt, Eskalation und Wiederaufnahme

Fachkonflikt → betroffene Leads liefern Optionen, Auswirkungen und Empfehlung → Producer entscheidet innerhalb Mandat, ohne fachliche Muss-Kriterien zu übergehen → andernfalls E4. Eskalation enthält Entscheidung, Frist, Optionen, Kosten/Risiko, Empfehlung und sichere Zwischenmaßnahme. Nicht betroffene Arbeit läuft weiter. QA/Compliance darf direkt E4 anrufen. Bei Ausfall: letzten geprüften Stand sichern, offene Änderungen und Rechte feststellen, Auftrag neu zuweisen, Kontext und Tests wiederherstellen. Keine Übertragung menschlich vorbehaltener Rechte ohne ausdrückliche Autorisierung. Menschlicher Stopp sperrt neue Arbeit und externe Aktionen; laufende Arbeit sicher anhalten, Zustand dokumentieren, erst nach Freigabe fortsetzen.
