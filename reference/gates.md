# gates – Quality Gates

> Übernommene Detailansicht v0.17.1. Bei Widerspruch gilt der Pilotstandard; historische Gates sind keine zusätzlichen Freigaben.

<div class="cards">

<span class="small">G1</span>

### [Concept & Mandate <span class="arrow">↗</span>](../quality-gates/G1.md)

Verständliche Vision, autorisierte Grenzen, priorisierte Hypothesen und Risiken

Entscheidung: Studioleiter

<span class="small">G2</span>

### [Core Validation <span class="arrow">↗</span>](../quality-gates/G2.md)

Spielbarer Kern, vorher definierte Erfolgsschwellen erreicht, menschliche Spieltests, kritische Machbarkeit untersucht

Entscheidung: Game Director nach unabhängiger Bewertung und menschlichen Playtest-Nachweisen; nur innerhalb des vorab autorisierten Validierungsmandats

<span class="small">G3</span>

### [Production Greenlight <span class="arrow">↗</span>](../quality-gates/G3.md)

Repräsentativer Slice, gemeinsame Tech/Art-Pipeline, Restkostenprognose, Scope und Ressourcen, Risiken und Qualitätsplan

Entscheidung: Studioleiter oder ausdrücklich vorab erteiltes Produktionsmandat

<span class="small">G4</span>

### [Alpha <span class="arrow">↗</span>](../quality-gates/G4.md)

Wesentliche Systeme integriert, Kernloop spielbar, Alpha-Scope abgenommen, reproduzierbarer Build

Entscheidung: Producer nach QA- und Fachreview

<span class="small">G5</span>

### [Beta <span class="arrow">↗</span>](../quality-gates/G5.md)

Release-Scope vollständig, Content Complete, Feature Freeze, Restfehler und Stabilisierung geplant

Entscheidung: Producer nach QA-Review

<span class="small">G6</span>

### [Release <span class="arrow">↗</span>](../quality-gates/G6.md)

Unveränderter RC, Regression, Zielplattform, Performance, Rechte, Datenschutz, Altersfreigaben, Plattformanforderungen (jeweils soweit zutreffend), Distribution, Support und Recovery nach Bedarf

Entscheidung: Mensch bei öffentlicher Erstveröffentlichung; weitere Releases nur nach ausdrücklichem Release-Mandat und QA-Freigabe

</div>

Verbindliche Gate-Regeln und Release-Pfade

| Gate                     | Pflichtnachweis                                                                                                                                                                                    | Entscheidung                                                                                                                              |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| G1 Concept & Mandate     | Verständliche Vision, autorisierte Grenzen, priorisierte Hypothesen und Risiken                                                                                                                    | Studioleiter                                                                                                                              |
| G2 Core Validation       | Spielbarer Kern, vorher definierte Erfolgsschwellen erreicht, menschliche Spieltests, kritische Machbarkeit untersucht                                                                             | Game Director nach unabhängiger Bewertung und menschlichen Playtest-Nachweisen; nur innerhalb des vorab autorisierten Validierungsmandats |
| G3 Production Greenlight | Repräsentativer Slice, gemeinsame Tech/Art-Pipeline, Restkostenprognose, Scope und Ressourcen, Risiken und Qualitätsplan                                                                           | Studioleiter oder ausdrücklich vorab erteiltes Produktionsmandat                                                                          |
| G4 Alpha                 | Wesentliche Systeme integriert, Kernloop spielbar, Alpha-Scope abgenommen, reproduzierbarer Build                                                                                                  | Producer nach QA- und Fachreview                                                                                                          |
| G5 Beta                  | Release-Scope vollständig, Content Complete, Feature Freeze, Restfehler und Stabilisierung geplant                                                                                                 | Producer nach QA-Review                                                                                                                   |
| G6 Release               | Unveränderter RC, Regression, Zielplattform, Performance, Rechte, Datenschutz, Altersfreigaben, Plattformanforderungen (jeweils soweit zutreffend), Distribution, Support und Recovery nach Bedarf | Mensch bei öffentlicher Erstveröffentlichung; weitere Releases nur nach ausdrücklichem Release-Mandat und QA-Freigabe                     |

G1 ersetzt QG-001 und frühe Teile QG-002/003; G2 QG-007 und verbleibende Machbarkeitsnachweise; G3 QG-004/005/006/008 und Detailkonzept; G4 QG-009; G5 QG-010 (Eintritt); G6 QG-011 und abschließende Beta-Nachweise. Historische Kriterien bleiben als fachliche Prüfbibliothek erhalten, nicht als zusätzliche Freigaben.

Jedes Gate hat vorab definierte Muss/Soll-Kriterien, Messmethode, Schwelle oder beobachtbaren Nachweis, Verantwortlichen und Prüfer. Beispiel G2: mindestens 6 von 8 freiwilligen Testern starten eine weitere Runde; nur ein illustrativer projektspezifischer Schwellenwert, keine allgemeine Norm. KI kann Tests vorbereiten, menschliches Spielerlebnis nicht ersetzen. Ergebnis: Go, Conditional Go (nur nicht zwingende Kriterien mit Eigentümer und Frist), Rework (befristet), Pivot (neues Ziel/Mandat soweit betroffen), Hold, Stop. Verfehlte Muss-Hypothese ist kein Go. Task Stop und Workstream Stop sind innerhalb des Mandats zulässig; Project Hold ist vorübergehend zulässig. Projekt-Pivot mit grundlegender Visionsänderung und endgültiger Projektabbruch sind E4 vorbehalten; andere Gates empfehlen diese lediglich. Bei autorisiertem Projekt-Stop Stand archivieren, Verpflichtungen klären, Rechte sichern, Wiederverwendbares übernehmen. Wesentliche Ergebnisse dürfen nicht allein durch ihren Ersteller freigegeben werden. Unabhängiger Prüfer arbeitet in eigenem Kontext ohne Selbstbewertung des Erstellers, nutzt die Anforderungen und das Ergebnis und führt eigene Tests durch. Bei kritischen Ergebnissen zusätzlich unabhängiger Prüfer oder Mensch; Modellwechsel allein genügt nicht. Bei niedrigem Risiko kann eine dokumentierte Einschränkung durch den zuständigen Entscheider akzeptiert werden; zwingende Nachweise bleiben zwingend. Kriterien werden mit Mandat oder Vorgängergate eingefroren. Änderungen gelten ausschließlich für zukünftige Experimente, werden begründet und versioniert; ursprüngliche Ergebnisse bleiben erhalten. Änderungen außerhalb delegierter Grenzen erfordern E4.

### Release-Pfade

| Typ                 | Mindestprüfung                                                                             |
|---------------------|--------------------------------------------------------------------------------------------|
| Erstrelease         | G1–G6 gemäß Profil, vollständiger autorisierter Scope                                      |
| Demo / Early Access | G6 für ausdrücklich begrenzten Scope, klare Kommunikation, Rechte und Plattformprüfung     |
| Patch               | Impact-Analyse, betroffene Tests, Regression, neuer RC, G6                                 |
| Hotfix              | Eng begrenzte Änderung, fokussierte unabhängige Prüfung, neuer RC, G6 verkürzt, Monitoring |
| Expansion           | Betroffene G1–G5 erneut, G6                                                                |

S1 blockiert immer; S2 nur bei dokumentierter, autorisierter Ausnahme ohne Verletzung zwingender Kriterien. S3–S5 risikobasiert. Severity und Priority getrennt. String-/Code-Freeze nach Plattform und Lokalisierungsbedarf vor RC; Änderungen nach Freeze nur kontrolliert. Kein ungeprüfter Build wird veröffentlicht.
