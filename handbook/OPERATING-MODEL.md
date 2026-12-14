# Game Studio – Operating Model

**Version 0.17.0 · 14.12.2026 · Verbindlicher Pilotstandard, nicht praktisch validiert**

## 1. Auftrag und Geltung

Ein bis zwei Menschen führen ein Studio mit dynamisch eingesetzten KI-Kompetenzen. Ziel sind abgenommene, spielbare Produkte bei geringem menschlichem Betreuungsaufwand. Dieses Modell ist technologie- und personalneutral in der Ausführung; es legt weder Engine noch Agentenplattform fest. Die folgenden Kapitel sind die maßgeblichen Betriebsregeln. Die separate Datei [studio-reference-library-v0.17.0.md](../reference/studio-reference-library-v0.17.0.md) ist eine Referenzbibliothek, keine zusätzliche Pflichtprozesskette. Bei Widerspruch gilt der Kernstandard. Keine Freigabe allein aufgrund eines KI-Selbstberichts.

## 2. Governance und Projektmandat

Studioleiter (E4) ist Auftraggeber und einziger strategischer Letztentscheider; der optionale Kollege erhält ausdrücklich delegierte Rechte. R-001 bezeichnet die Auftraggeberfunktion, nicht eine zusätzliche operative Instanz. Producer (E3) verantwortet Projektbudget, Prioritäten und fachübergreifende Konflikte. Fachleads (E2) entscheiden in ihrer Domäne, Ausführende (E1) über reversible lokale Umsetzung. Studio Management ist eine Funktion, keine zusätzliche Genehmigungsebene.

| Entscheidung | Letztentscheidung | Autonomie |
|---|---|---|
| Projektstart, Vision, externe Verpflichtungen, Abbruch | Studioleiter | A1 |
| Produktionsinvestition | Studioleiter oder ausdrücklich erteiltes Produktionsmandat | A1/A3 |
| Priorität, Scope-Cut, Ressourcen innerhalb Mandat | Producer | A4 |
| Spielmechanik und Spielerlebnis | Game Director | A3 |
| Architektur, technische Standards | Technical Director | A3 |
| Grafik / Audio | Art Director / Audio Director je Domäne | A3 |
| QA-Bewertung und Blocker | QA Lead | A3, unabhängiger Einspruch |
| Umsetzung, Tests, lokale Fehlerbehebung | Ausführende Rolle | A4 |
| Weitere Veröffentlichungen, zusätzliche Ausgaben, irreversible externe Aktionen | Studioleiter, sofern nicht ausdrücklich autorisiert | A1 |

A0 verboten; A1 vorherige Genehmigung; A2 entscheiden und zeitnah informieren; A3 entscheiden und protokollieren; A4 zusätzlich selbst planen, delegieren und optimieren. Keine Stufe erweitert das Mandat. Sicherheits-, Rechts- und zwingende Qualitätsgrenzen sind nicht überstimmbar.

### Projektmandat – ausfüllbare Vorlage

| Feld | Pflichtinhalt |
|---|---|
| Mission | Produktziel, Zielgruppe, Nicht-Ziele, Erfolgshypothesen |
| Phase | Autorisierte Phase und nächster Entscheidungspunkt |
| Ressourcen | Harte Geld-, Token-, Rechenzeit- und Zeitgrenzen; Einheit und Messquelle |
| Toleranz | Delegierter Spielraum für Termin, Scope und Ressourcen; ohne Angabe keine Erweiterung |
| Scope | Muss/Soll/Kann; vorab benannte Streichkandidaten |
| Rechte | Abweichungen von Standardautonomie, externe Aktionen, Datenzugriffe |
| Qualität | Muss-Kriterien, Nachweise, Zielplattform, Prüfer |
| Stopps | Abbruchschwellen, maximale Versuche, Frist, Notfallbefugnis |
| Vertretung | Autorisierte Ersatzfunktion und menschlicher Ansprechpartner |
| Bericht | Rhythmus, Eskalationskanal, Antwortfrist |
| Menschliche Kapazität | Maximale Prüfzeit pro Woche und Anzahl offener menschlicher Freigaben; bei Erreichen keine neuen Aufträge starten |
| Durchsetzung | Rechte, Kontingente, Sperren, Stoppmechanismus und überprüfbare Messquellen |

Harte Budgetgrenzen, A0-Verbote und menschlicher Stopp müssen durch technische Rechte, Kontingente und Sperren erzwungen und vor Arbeitsbeginn getestet werden. Fehlt diese Durchsetzung, bleibt die betroffene autonome Arbeit gesperrt.

Ohne autorisiertes Mandat keine kostenpflichtige oder irreversible Arbeit. Standardvorschlag: maximal zwei Nacharbeitsversuche je unveränderter Hypothese, tägliche Zusammenfassung bei aktiver Arbeit, Konfliktentscheidung innerhalb eines Arbeitszyklus; projektspezifisch überschreibbar. Fehlende Antwort ist keine Zustimmung. Producer prognostiziert Restaufwand plus Verbrauch; bei drohender Grenze zuerst Soll/Kann reduzieren, dann Optionen eskalieren. Harte Grenze stoppt betroffene Arbeit. Notfallmaßnahmen nur zur Schadensbegrenzung im erlaubten Rahmen.

### Konflikt, Eskalation und Wiederaufnahme

Fachkonflikt → betroffene Leads liefern Optionen, Auswirkungen und Empfehlung → Producer entscheidet innerhalb Mandat, ohne fachliche Muss-Kriterien zu übergehen → andernfalls E4. Eskalation enthält Entscheidung, Frist, Optionen, Kosten/Risiko, Empfehlung und sichere Zwischenmaßnahme. Nicht betroffene Arbeit läuft weiter. QA/Compliance darf direkt E4 anrufen. Bei Ausfall: letzten geprüften Stand sichern, offene Änderungen und Rechte feststellen, Auftrag neu zuweisen, Kontext und Tests wiederherstellen. Keine Übertragung menschlich vorbehaltener Rechte ohne ausdrückliche Autorisierung. Menschlicher Stopp sperrt neue Arbeit und externe Aktionen; laufende Arbeit sicher anhalten, Zustand dokumentieren, erst nach Freigabe fortsetzen.

## 3. Produktlebenszyklus

| Phase | Ergebnis | Entscheidung |
|---|---|---|
| Discovery | Schlanke Vision, Mandat, erste Risiken und Geschäftsmodell | G1 |
| Validation | Kernprototyp, technische Spikes, kreative und wirtschaftliche Experimente parallel | G2 |
| Preproduction | Vertical Slice, iteratives Detaildesign, belastbare Planung und Pipeline | G3 |
| Production | Integrierte spielbare Builds, Alpha, vollständiger Release-Scope | G4 / G5 |
| Release | Geprüfter unveränderter Release Candidate | G6 |
| Lifecycle | Betrieb, Feedback, Updates, Produktende | G6 je Veröffentlichung; E4 für EOL |

P-001 bis P-011 bleiben Fachdisziplinen mit stabilen IDs, nicht sequenzielle Freigabephasen. P-007 beginnt unmittelbar nach G1; P-002 bis P-006 werden zunächst nur so weit ausgearbeitet, wie Experimente es erfordern. Technisches und kreatives Design werden gemeinsam am Slice validiert. Planung, QA, Publishing, Compliance und Wissen laufen phasenübergreifend. Bei Änderungen: betroffene Anforderungen, Schnittstellen, Tests, Assets und Mandatsgrenzen identifizieren; nur betroffene Nachweise erneuern. Vision oder Investitionsrahmen geändert → G1 bzw. G3 erneut entscheiden. Keine automatische vollständige Gate-Kaskade.

## 4. Quality Gates

| Gate | Pflichtnachweis | Entscheidung |
|---|---|---|
| G1 Concept & Mandate | Verständliche Vision, autorisierte Grenzen, priorisierte Hypothesen und Risiken | Studioleiter |
| G2 Core Validation | Spielbarer Kern, vorher definierte Erfolgsschwellen erreicht, menschliche Spieltests, kritische Machbarkeit untersucht | Game Director nach unabhängiger Bewertung und menschlichen Playtest-Nachweisen; nur innerhalb des vorab autorisierten Validierungsmandats |
| G3 Production Greenlight | Repräsentativer Slice, gemeinsame Tech/Art-Pipeline, Restkostenprognose, Scope und Ressourcen, Risiken und Qualitätsplan | Studioleiter oder ausdrücklich vorab erteiltes Produktionsmandat |
| G4 Alpha | Wesentliche Systeme integriert, Kernloop spielbar, Alpha-Scope abgenommen, reproduzierbarer Build | Producer nach QA- und Fachreview |
| G5 Beta | Release-Scope vollständig, Content Complete, Feature Freeze, Restfehler und Stabilisierung geplant | Producer nach QA-Review |
| G6 Release | Unveränderter RC, Regression, Zielplattform, Performance, Rechte, Datenschutz, Altersfreigaben, Plattformanforderungen (jeweils soweit zutreffend), Distribution, Support und Recovery nach Bedarf | Mensch bei öffentlicher Erstveröffentlichung; weitere Releases nur nach ausdrücklichem Release-Mandat und QA-Freigabe |

G1 ersetzt QG-001 und frühe Teile QG-002/003; G2 QG-007 und verbleibende Machbarkeitsnachweise; G3 QG-004/005/006/008 und Detailkonzept; G4 QG-009; G5 QG-010 (Eintritt); G6 QG-011 und abschließende Beta-Nachweise. Historische Kriterien bleiben als fachliche Prüfbibliothek erhalten, nicht als zusätzliche Freigaben.

Jedes Gate hat vorab definierte Muss/Soll-Kriterien, Messmethode, Schwelle oder beobachtbaren Nachweis, Verantwortlichen und Prüfer. Beispiel G2: mindestens 6 von 8 freiwilligen Testern starten eine weitere Runde; nur ein illustrativer projektspezifischer Schwellenwert, keine allgemeine Norm. KI kann Tests vorbereiten, menschliches Spielerlebnis nicht ersetzen. Ergebnis: Go, Conditional Go (nur nicht zwingende Kriterien mit Eigentümer und Frist), Rework (befristet), Pivot (neues Ziel/Mandat soweit betroffen), Hold, Stop. Verfehlte Muss-Hypothese ist kein Go. Task Stop und Workstream Stop sind innerhalb des Mandats zulässig; Project Hold ist vorübergehend zulässig. Projekt-Pivot mit grundlegender Visionsänderung und endgültiger Projektabbruch sind E4 vorbehalten; andere Gates empfehlen diese lediglich. Bei autorisiertem Projekt-Stop Stand archivieren, Verpflichtungen klären, Rechte sichern, Wiederverwendbares übernehmen. Wesentliche Ergebnisse dürfen nicht allein durch ihren Ersteller freigegeben werden. Unabhängiger Prüfer arbeitet in eigenem Kontext ohne Selbstbewertung des Erstellers, nutzt die Anforderungen und das Ergebnis und führt eigene Tests durch. Bei kritischen Ergebnissen zusätzlich unabhängiger Prüfer oder Mensch; Modellwechsel allein genügt nicht. Bei niedrigem Risiko kann eine dokumentierte Einschränkung durch den zuständigen Entscheider akzeptiert werden; zwingende Nachweise bleiben zwingend. Kriterien werden mit Mandat oder Vorgängergate eingefroren. Änderungen gelten ausschließlich für zukünftige Experimente, werden begründet und versioniert; ursprüngliche Ergebnisse bleiben erhalten. Änderungen außerhalb delegierter Grenzen erfordern E4.

### Release-Pfade

| Typ | Mindestprüfung |
|---|---|
| Erstrelease | G1–G6 gemäß Profil, vollständiger autorisierter Scope |
| Demo / Early Access | G6 für ausdrücklich begrenzten Scope, klare Kommunikation, Rechte und Plattformprüfung |
| Patch | Impact-Analyse, betroffene Tests, Regression, neuer RC, G6 |
| Hotfix | Eng begrenzte Änderung, fokussierte unabhängige Prüfung, neuer RC, G6 verkürzt, Monitoring |
| Expansion | Betroffene G1–G5 erneut, G6 |

S1 blockiert immer; S2 nur bei dokumentierter, autorisierter Ausnahme ohne Verletzung zwingender Kriterien. S3–S5 risikobasiert. Severity und Priority getrennt. String-/Code-Freeze nach Plattform und Lokalisierungsbedarf vor RC; Änderungen nach Freeze nur kontrolliert. Kein ungeprüfter Build wird veröffentlicht.

## 5. Arbeitsorganisation und Rollen

Producer leitet aus Vision und Backlog ausführbare Aufträge ab; Project Manager ist delegierte Koordination ohne konkurrierende Budgethoheit. Technical Director entscheidet Architektur, Architect entwirft; DevOps verantwortet Umgebung, Build Engineer reproduzierbare Builds, Release Manager Veröffentlichungsvorbereitung. Game Director verantwortet Spielerlebnis, Designer Mechaniken, Content Designer Inhalte. QA Lead ist unabhängig vom Lieferverantwortlichen. Studioleiter besetzt nur strategische Entscheidungen und menschliche Validierung; andere Rollen nach nachgewiesener Kompetenz. Die separate Fachbibliothek enthält alle 41 bisherigen Profile als Kompetenzbibliothek.

| Kernfunktion | Ergebnis / Kontext | Grenze / Vertretung |
|---|---|---|
| Studioleitung | Mandat, Vision, Portfolio; Kosten- und Risikostand | Nur ausdrücklich autorisierter Mensch |
| Producer | Plan, Prioritäten, Scope, Ressourcen; Mandat und Backlog | Keine Mandatserweiterung; delegierter Koordinator |
| Game Director | Spielerlebnis; Vision, Playtests, Design | Keine strategische Visionsänderung; qualifizierter Designer |
| Technical Director | Architektur, Integration; Anforderungen, ADR, Tests | Keine irreversible Änderung außerhalb Mandat; Architect |
| Art/Audio Lead | Kreative Qualität; Stil, Assets, Budgets | Je Domäne qualifizierte Vertretung |
| QA Lead | Unabhängige Bewertung; Kriterien, Build, Testdaten | Kein Selbstreview; unabhängige qualifizierte Prüfung |
| Release/Operations | RC, Betrieb, Recovery; Manifest, Runbook | Externe Aktionen nur autorisiert; qualifizierter Ersatz |
| Knowledge Management | Versionierte Wissensbasis, Wiederverwendung | Rechte und Herkunft prüfen; delegierbar |

Pull ist Standard: Auftrag atomar reservieren, Abhängigkeiten und Kompetenz prüfen, WIP-Limit aus Integrationskapazität und menschlicher Prüfkapazität ableiten; bei ausgeschöpfter Prüfzeit oder Freigabewarteschlange keine neuen Aufträge starten (Startvorschlag ein aktiver Auftrag je ausführender Einheit). Producer darf zuweisen. Teams entstehen um Features oder Systeme, haben einen Integrationsverantwortlichen und definierte Schnittstellen. Konfliktträchtige Änderungen koordinieren; getrennte Arbeitsstände, Review und Integration vor Abnahme. Keine Parallelität ohne überprüfbaren Nutzen.

### Arbeitsauftrag – Mindestformat

ID, Ziel, verantwortliche Funktion, Mandatsreferenz, versionierter Kontext (Vision/Anforderungen/ADR/Assets), Eingaben, erwartetes Ergebnis, Abhängigkeiten, Budget/Frist, Akzeptanzkriterien, Prüfer. Kleine reversible Tasks dürfen auf Ziel, Referenz, Ergebnis und Abnahmekriterium reduziert werden, wenn der Rest geerbt wird. Status: Backlog → Ready → In Progress → Review → Done; Blocked als Flag. Ready bedeutet Kontext und Abhängigkeiten vorhanden; Done bedeutet Ergebnis, Nachweis, Review, Integration und Wissensstand aktualisiert. Unterbrechung: letzter Stand, offene Schritte, Tests, Ressourcenverbrauch und Wiederaufnahmehinweis sichern. Professionelles Logging und reproduzierbare Tests sind technische Standards; CI und modulare Entwicklung bevorzugen.

## 6. Informationsmodell und Skalierung

Eine Information hat genau eine führende Quelle; Sichten und Berichte werden daraus abgeleitet. IDs bleiben referenzierbar. Pflichtinformationen werden nach Phase und Risiko fällig, nicht alle bei Projektstart. Jede Gruppe hat einen Eigentümer und einen Abnehmer; konkrete Formate sind frei. Kontextpakete enthalten nur relevante, versionierte Informationen und offene Entscheidungen. Geheimnisse nicht in Aufträgen oder Logs ablegen.

| Profil | Auslöser | Mindestumfang |
|---|---|---|
| Lean | Begrenzter Scope, wenige Abhängigkeiten, geringe Risiken | Pflichtumfang gemäß Lean-Spalte in Kapitel 9; nur G4 und G5 dürfen in einer Prüfung kombiniert werden, beide Kriterienblöcke bleiben erhalten. G2 bleibt eigenständig |
| Standard | Mehrere Systeme, Assets und parallele Stränge | Alle anwendbaren Kerngruppen, sechs Gates, definierte Schnittstellen, unabhängige Reviews |
| Complex | Hohe Integrations-, Betriebs-, Rechts- oder Plattformrisiken | Standard plus Team-/Schnittstellenplanung, detaillierte Nachweise und passende Fachmodule |

Producer schlägt Profil vor, Studioleiter bestätigt im Mandat; bei wachsendem Risiko neu einstufen. Kein Profil garantiert Machbarkeit mit zwei Menschen. Kapazität wird anhand tatsächlich abgenommener Ergebnisse kalibriert.

## 7. Studio Management und Fachmodule

Portfolio: Studioleiter priorisiert Projekte und genehmigt Gesamtbudget; Producer melden Restkosten, Risiken und Integrationsbedarf. Gemeinsame Kapazitäten nach Priorität vergeben; keine neuen Projekte bei fehlender Kapazität ohne explizite Umpriorisierung. Finanzierung umfasst Geld, Infrastruktur, externe Leistungen und menschliche Zeit; Token/Rechenzeit sind zusätzliche Verbrauchsgrößen. Geschäftsmodell, Zielgruppe, Vertrieb und Rechte ab Discovery; Publishing plant Marktvalidierung, Store-Auftritt, Community und Demo frühzeitig, nicht erst vor Launch. Externe Verpflichtungen bleiben autorisierungspflichtig. Studio Services pflegen Standards, Zugriff, Backups, Onboarding, Übergaben, Lizenzen und wiederverwendbare Komponenten.

| Modul | Auslöser | Zusätzliche Arbeit und Nachweis |
|---|---|---|
| Online / Multiplayer | Netzwerkspiel | Netzcode, Backend, Lasttests, Missbrauchsschutz, Datenschutz, Recovery |
| Live Ops | Laufender Service | Events, Saisons, Telemetrie, Moderation, Betriebskosten, Rollout/Recovery |
| Narrative | Wesentliche Story | Quest-/Dialogpipeline, Kontinuität, Sprachaufnahme, Lokalisierung |
| Mobile / Monetization | Mobile oder F2P | Geschäftsmodell, Economy, Plattformregeln, faire Monetarisierung, Soft Launch |
| Console / VR | Zielplattform | Zertifizierung, Hardware, Einreichfristen, Komfort und Kompatibilität |
| External Production | Fremdleistungen | Vertrag, Rechte, Übergabe, Abnahme, Kosten und Zugriff |

Module ergänzen bestehende Fachdisziplinen und Gates, keine parallele Bürokratie. Technisches Audio, Economy, Backend und Analytics sind Kompetenzprofile. Rechtliche Prüfung bei Bedarf durch qualifizierte Menschen. Betrieb nach Release: Monitoring, Support, Triage, priorisierte Änderungen, QA, G6, Retrospektive. EOL durch Studioleiter mit Spielerkommunikation, Daten-/Rechteprüfung, Archivierung und verbleibenden Verantwortlichkeiten.

## 8. Steuerung und praktische Validierung

Dashboard aus führenden Daten: abgenommene Ergebnisse, menschliche Minuten, autonome Abschlussquote, Erstabnahmequote, Wiedereröffnungsquote, Eskalationen, Blocker, Build-Stabilität, Ressourcenverbrauch und Restkosten. Autonome Quote = ohne menschliche Einzelentscheidung abgenommene Aufträge / alle abgenommenen Aufträge; Erstabnahme = ohne Nacharbeit abgenommene / erstmals geprüfte Aufträge. Wiedereröffnungsquote = nach Abnahme wiedereröffnete Aufträge / abgenommene Aufträge derselben Beobachtungskohorte. Keine Zielwerte ohne Messbasis. Keine Belohnung bloßer Aktivität.

| Belastungstest (Planspiel) | Erwartete Entscheidung | Status |
|---|---|---|
| Kernprototyp verfehlt Schwelle | G2 Rework innerhalb Budget, danach Pivot/Stop durch E4 | Regel definiert, nicht ausgeführt |
| Budgetprognose +25 % | Producer streicht Kann/Soll, E4 bei verbleibender Überschreitung | Regel definiert, nicht ausgeführt |
| Technical Director fällt aus | Stand sichern, qualifizierte Vertretung, betroffene Arbeit pausieren | Regel definiert, nicht ausgeführt |
| Design/Technik-Konflikt | Producer entscheidet innerhalb Mandat; Muss-Grenzen geschützt | Regel definiert, nicht ausgeführt |
| S1 vor Release | G6 blockiert, neuer RC nach Fix und Retest | Regel definiert, nicht ausgeführt |
| Zwei Projekte konkurrieren | Portfolio-Priorität, Kapazitätsentscheidung E4 | Regel definiert, nicht ausgeführt |
| Mensch stoppt Arbeit | Keine neuen Aktionen, sicherer Checkpoint, explizite Wiederfreigabe | Regel definiert, nicht ausgeführt |

Praktische Erprobung: zunächst kleines Offline-Spiel mit Lean-Profil; danach komplexeres Online-Szenario als Planspiel. Vor Start Mandat mit realen Grenzen ausfüllen. Ergebnisse, menschliche Zeit, Kosten, Fehlversuche, unabhängige Reviews und Wiederaufnahme protokollieren. v1.0 erst nach tatsächlichem Kleinstspiel, dokumentiertem Review und behobenen kritischen Befunden. Worms bleibt ein fiktives Beispiel, kein Entwicklungsauftrag.

## 9. Migration und Referenzbibliothek

Die folgenden Zuordnungen konsolidieren alle historischen Artefakt-IDs. Historische Detailbeschreibungen bleiben in der separaten Fachbibliothek erhalten; sie sind nicht normativ. Die Gruppen sind logische Informationsbereiche, keine Pflichtdateien.

| Gruppe | Pflichtstatus / Auslöser | Eigentümer | Abnehmer | Alt-IDs | Lean |
|---|---|---|---|---|---|
| Vision & Mandat | Core | Studioleiter | Producer | A-001, A-004 | Pflicht |
| Entscheidungen | Core | Producer | Leads | A-005, A-026, A-082, A-083, A-118 | Notiz genügt |
| Spieldesign | Core | Game Director | Engineering/Creative | A-006, A-007, A-008, A-009, A-010, A-012 | Notiz genügt |
| Backlog | Core | Producer | Ausführende | A-014, A-034, A-046, A-048, A-049, A-050, A-051, A-052, A-076, A-084 | Pflicht |
| Risiken | Core | Producer | Studioleiter | A-013 | Notiz genügt |
| Machbarkeit | Core | Producer | Gate-Prüfer | A-015, A-016, A-017, A-018, A-019, A-020, A-021, A-022 | Notiz genügt |
| Technisches Design | Core | Technical Director | Engineering | A-011, A-024, A-025, A-027, A-029, A-030, A-032 | Notiz genügt |
| Kreativleitfaden | Core | Art Director | Creative | A-035, A-036, A-037, A-039, A-044, A-045 | Notiz genügt |
| Asset-Liste | Bedingt: Assets | Art Director | Integration | A-042, A-043 | Nur bei Auslöser; sonst entfällt |
| Plan & Budget | Core | Producer | Studioleiter | A-047, A-053, A-054, A-055, A-056, A-057, A-061 | Pflicht |
| Dashboard | Core | Producer | Studioleiter | A-075, A-085, A-101, A-123 | Notiz genügt |
| QA & Tests | Core | QA Lead | Gate-Prüfer | A-031, A-060, A-089, A-090 | Pflicht |
| Fehlerregister | Core | QA Lead | Engineering | A-081, A-093 | Notiz genügt |
| Build-/Testdaten | Core | Build Engineer | QA/Release | A-062, A-066, A-072, A-078, A-079, A-080, A-088, A-092, A-102, A-105, A-107, A-108, A-120 | Pflicht |
| Experimente | Core | Game Director | Producer | A-064, A-065, A-068, A-071 | Notiz genügt |
| Prüfergebnisse | Core | QA Lead | Gate-Prüfer | A-067, A-069, A-073, A-074, A-077, A-094, A-103, A-106 | Notiz genügt |
| Rechte & Compliance | Core | Producer | Release | A-023, A-112 | Pflicht |
| Release & Betrieb | Bedingt: Veröffentlichung | Release Manager | Operations | A-104, A-113, A-115, A-116, A-117, A-119, A-121 | Nur bei Auslöser; sonst entfällt |
| Recherche | Optional: Erkenntnisbedarf | Research Analyst | Leads | A-002, A-003 | Nur bei Auslöser; sonst entfällt |
| Narrative | Bedingt: Story | Narrative Designer | Creative | A-038 | Nur bei Auslöser; sonst entfällt |
| Animation/VFX | Bedingt: komplexe Assets | Art Director | Creative | A-040, A-041 | Nur bei Auslöser; sonst entfällt |
| Lokalisierung | Bedingt: Sprachversionen | Localization Specialist | QA | A-087, A-100 | Nur bei Auslöser; sonst entfällt |
| Security | Bedingt: Risiko/Daten/Online | Technical Director | QA | A-033, A-097 | Nur bei Auslöser; sonst entfällt |
| Kompatibilität/Accessibility | Bedingt: Plattform/Anforderungen | QA Lead | Release | A-095, A-096 | Nur bei Auslöser; sonst entfällt |
| Performance | Bedingt: Leistungsrisiko | Technical Director | QA | A-070, A-099 | Nur bei Auslöser; sonst entfällt |
| Balancing | Bedingt: Balancingbedarf | Game Designer | QA | A-098 | Nur bei Auslöser; sonst entfällt |
| Traceability | Bedingt: Nachweispflicht/Komplexität | QA Lead | Reviewer | A-091 | Nur bei Auslöser; sonst entfällt |
| Marketing | Bedingt: öffentliche Vermarktung | Marketing Manager | Producer | A-109, A-110, A-111 | Nur bei Auslöser; sonst entfällt |
| Wartung | Bedingt: Support/Betrieb | Operations Manager | Producer | A-114, A-122, A-124, A-125, A-126, A-127 | Nur bei Auslöser; sonst entfällt |
| Produktende | Bedingt: EOL | Producer | Studioleiter | A-132, A-133 | Nur bei Auslöser; sonst entfällt |
| Studiostandards & Wissen | Studio | Knowledge Manager | Alle Projekte | A-028, A-058, A-059, A-086, A-128, A-129, A-130, A-131 | Studioquelle nutzen |
| Projektcode | Core: Repository, kein Dokument | Technical Director | Engineering | A-063 | Pflicht |


Lean: Pflicht bedeutet nachweisbare Information, nicht separate Datei. Notiz genügt bedeutet ebenfalls verpflichtend, kompakt im Backlog, Mandat oder Review; Risiken, Entscheidungen und Rechte dürfen nicht fehlen. Bedingte Nachweise werden bei zutreffendem Auslöser verpflichtend.

## 10. Versionshistorie

| Version | Änderung |
|---|---|
| 0.1–0.11 | Fachdisziplinen P-001 bis P-011 aufgebaut |
| 0.16 | Claude/Gemini-Audits konsolidiert, sechs Gates, 32 Informationsgruppen, AI-native Ausrichtung |
| 0.17 | Folgeaudit N-01–N-12 eingearbeitet, Referenz getrennt, Pilotstandard |

Praktische Validierung und unabhängige Abnahme stehen aus.
