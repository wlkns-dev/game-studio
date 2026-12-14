# Studio Reference Library – v0.17.0

**Historische Fachreferenz v0.11.0 – nicht normativ. Nicht standardmäßig als Arbeitskontext laden.** Bei Widerspruch gilt ausschließlich der Pilotstandard v0.17.0.


**Nicht normativ:** Die nachfolgenden historischen Kapitel dienen ausschließlich als Fachreferenz. Alte Freigabeketten, Rollenbefugnisse und Pflichtannahmen sind durch Kapitel 1–9 ersetzt.

### Referenz: 4. P-001 – Game Vision

**Ziel:** Aus einer Idee oder einem Auftrag eine abgestimmte Vision entwickeln.

**Input:** Grobe Idee, Referenzspiel, konkreter Auftrag, Marktbeobachtung, kreativer Freiraum oder bestehendes Produkt. Input darf unstrukturiert sein.

**Prozessverantwortung:** R-002 Game Director. R-001 Product Owner liefert Auftrag und Rahmenbedingungen; R-003 Game Designer berät zu Spielprinzipien; R-004 Research Analyst recherchiert Markt, Genre und Referenzen; R-005 Producer schätzt Umfang und Ressourcen ein. Beteiligung nach Bedarf.

**Ablauf:** Auftrag analysieren und offene Fragen identifizieren → Game Brief erstellen → Recherche, Spielprinzip und Rahmenbedingungen parallel untersuchen → Ergebnisse konsolidieren → Vision erstellen → fachliches Review → QG-001. Bei Nacharbeit erneut prüfen; bei grundlegender Abweichung eskalieren.

**Output:** A-001 Game Brief, A-004 Game Vision Document, A-005 Decision Log (Pflicht); A-002 Reference Analysis und A-003 Market Analysis (optional).

### Vorlage A-004 – Game Vision Document v0.1

1. Elevator Pitch – Spiel in zwei bis drei Sätzen.
2. Genre und Subgenre.
3. Player Fantasy – angestrebtes Erlebnis.
4. Core Gameplay – grundlegende Aktivitäten.
5. Game Pillars – drei bis fünf tragende Säulen.
6. Unique Selling Points – Differenzierung.
7. Target Audience – Zielgruppe.
8. References – Inspiration und Begründung.
9. Scope – Umfang und Qualitätsniveau.
10. Constraints – Vorgaben und Einschränkungen.
11. Non-Goals – ausdrücklich ausgeschlossene Ziele.
12. Open Questions – offene Fragen.

Technische Vorgaben aufnehmen, aber noch keinen Techstack festlegen.

### QG-001 – Vision Review

- Grundidee eindeutig beschrieben.
- Spielerlebnis und Game Pillars definiert.
- Zielgruppe und Umfang beschrieben.
- Vorgaben und Einschränkungen dokumentiert.
- Offene Fragen identifiziert und bewertet.
- Fachliches Review durch Game Designer und Producer erfolgreich.

**Freigabe:** Game Director nach erfolgreichem Review; Studioleiter als Eskalationsinstanz. Dies ersetzt die ursprünglich vorgeschlagene obligatorische Auftraggeberfreigabe.

**Übergabe:** P-002; vorbereitende technische und kreative Recherche kann parallel beginnen.

### Referenz: 5. P-002 – Game Concept

**Ziel:** Beschreiben, was das Spiel können muss, ohne die technische Umsetzung vorwegzunehmen.

**Input:** A-001, A-004, A-005; A-002 und A-003 falls vorhanden.

**Prozessverantwortung:** R-003 Game Designer. Beteiligte: R-002 Game Director, R-004 Research Analyst, R-005 Producer, R-006 Technical Director, R-007 Art Director, R-008 UX Designer, R-009 QA Lead.

**Ablauf:** Vision analysieren → Arbeitspakete definieren → Gameplay, Systeme, Spielerlebnis, Inhalte, technische und kreative Anforderungen parallel bearbeiten → Ergebnisse konsolidieren und Widersprüche auflösen → interdisziplinäres Review → QG-002.

### Arbeitspakete

| Paket | Fragestellung |
|---|---|
| Core Gameplay | Was macht der Spieler regelmäßig? |
| Game Loop | Wie wiederholen und ergänzen sich Aktivitäten? |
| Game Mechanics | Welche Regeln und Mechaniken existieren? |
| Game Systems | Welche Systeme und Abhängigkeiten gibt es? |
| Progression | Wie entwickelt sich das Spielerlebnis? |
| Game World | In welcher Umgebung findet das Spiel statt? |
| Game Content | Welche Inhalte werden benötigt? |
| Game Modes | Welche Spielmodi existieren? |
| Player Interaction | Wie interagiert der Spieler mit dem Spiel? |
| User Experience | Wie wird der Spieler geführt? |
| Technical Requirements | Welche technischen Fähigkeiten sind erforderlich? |
| Creative Requirements | Welche visuellen und akustischen Fähigkeiten sind erforderlich? |

Nicht jedes Paket ist für jedes Spiel relevant.

**Output:** A-006 bis A-014; A-005 fortschreiben. Das GDD ist das zentrale Konzept; Mechanik-, System- und Inhaltskataloge liefern strukturierte Details. Daraus werden Features sowie technische und kreative Anforderungen abgeleitet.

### QG-002 – Concept Review

- Konzept entspricht der Vision.
- Zentrale Mechaniken und benötigte Systeme beschrieben.
- Systeme und Mechaniken widerspruchsfrei.
- Wesentliche Inhalte identifiziert.
- Technische und kreative Anforderungen ableitbar.
- Risiken und offene Fragen dokumentiert.
- Spielumfang nachvollziehbar.
- Interdisziplinäres Review erfolgreich.

**Freigabe:** Game Director nach Review durch Game Director, Technical Director, Producer und QA Lead. Grundlegende Visionsabweichungen eskalieren.

**Übergabe:** P-003, anschließend P-004 und P-005.

### Referenz: 6. P-003 – Feasibility Analysis

**Ziel:** Technische, kreative, organisatorische, wirtschaftliche und rechtliche Machbarkeit untersuchen; Optionen bewerten und Risiken identifizieren. Verbindliche Techstack-Auswahl erst in P-004.

**Input:** A-004 bis A-014 sowie Informationen über Personal, Kompetenzen, Kapazitäten, Ressourcen und Werkzeuge.

**Prozessverantwortung:** R-005 Producer. Beteiligte: R-002, R-003, R-004, R-006, R-007, R-009, R-010 Software Architect, R-011 Technical Artist, R-012 Software Engineer. Fachverantwortliche verantworten ihre Bewertungen.

### Untersuchungsbereiche

| Bereich | Prüfinhalte |
|---|---|
| Technisch | Engines, Frameworks, Bibliotheken, Performance, Plattformen, Einschränkungen |
| Kreativ | Grafik, Animation, Audio, Asset-Pipelines, erreichbare Qualität |
| Personell | Kompetenzen, verfügbares Personal, Kapazitäten, Lücken |
| Operativ | Werkzeuge, Rechenleistung, Builds, Tests, externe Abhängigkeiten |
| Wirtschaftlich | Entwicklungsaufwand, Lizenzen, Produktion, Betriebskosten |
| Rechtlich | Nutzungsrechte, Marken, Urheberrechte, Assets, Distribution |

**Ablauf:** Untersuchungsbedarf definieren → Fachbewertungen parallel durchführen → offene kritische Fragen durch Spikes untersuchen → Ergebnisse, Risiken und Empfehlungen konsolidieren → QG-003.

### Technologie-Evaluation (A-017)

| Kriterium | Vorgeschlagenes Gewicht |
|---|---:|
| Funktionale Eignung | 25 % |
| Performance | 15 % |
| Entwicklungsaufwand | 15 % |
| Vorhandene Kompetenzen | 15 % |
| Plattformunterstützung | 10 % |
| Werkzeuge und Ökosystem | 10 % |
| Wartbarkeit | 5 % |
| Lizenzierung und Kosten | 5 % |
| Summe | 100 % |

Projektbezogen anpassbar. Alle Optionen anhand derselben Kriterien bewerten. Zwingende Anforderungen sind Ausschlusskriterien und nicht durch andere Punkte kompensierbar. Konkrete Bewertungsskala noch offen.

### Spike (A-021 / A-022)

Zeitlich begrenzter Untersuchungsauftrag, keine reguläre Produktentwicklung. Pflichtinhalte: Fragestellung, Hypothese, Versuchsaufbau, Zeitbudget, messbare Erfolgskriterien, Ergebnisse und Empfehlung. Experimenteller Code wird nicht automatisch Produktcode.

**Output:** A-015 bis A-023; A-005 und A-013 aktualisieren.

### QG-003 – Feasibility Review

- Kritische Anforderungen untersucht.
- Geeignete Technologieoptionen identifiziert.
- Alternativen nachvollziehbar bewertet.
- Kritische technische Risiken untersucht.
- Kreative Produktion grundsätzlich realisierbar.
- Personal- und Kompetenzbedarf bekannt.
- Ressourcenbedarf und Kosten abgeschätzt.
- Rechtliche Einschränkungen berücksichtigt.
- Offene Risiken bewertet und Verantwortlichen zugeordnet.
- Begründete Handlungsempfehlung vorhanden.

**Freigabe:** Producer nach Zustimmung von Technical Director, Game Director und betroffenen Fachverantwortlichen.

| Ergebnis | Konsequenz |
|---|---|
| Go | Weiter zur Konzeption |
| Conditional Go | Weiter unter dokumentierten Auflagen |
| Rework | Konzept überarbeiten und erneut prüfen |
| No-Go | Projektentscheidung eskalieren |

**Übergabe:** P-004 Technical Design, P-005 Creative Design; P-006 Production Planning kann vorbereitend beginnen, muss beide Ergebnisse berücksichtigen.

### Referenz: 7. P-004 – Technical Design

**Ziel:** Verbindliche technische Grundlage schaffen: Techstack, Architektur, Standards und technische Vorbereitung. Noch keine eigentliche Produktimplementierung.

**Input:** A-004, A-006, A-008, A-011 bis A-018, A-022 falls vorhanden, A-023. QG-003 bestanden; etwaige Auflagen berücksichtigen.

**Prozessverantwortung:** R-006 Technical Director. R-010 Software Architect verantwortet Architektur und Techstack; R-005 Producer Ressourcen; R-007 Art Director kreative Anforderungen; R-009 QA Lead Testbarkeit; R-011 Technical Artist Asset-Pipeline; R-012 Software Engineer Umsetzungskonzepte; R-013 DevOps Engineer Entwicklungs-, Build- und Release-Umgebung; R-014 Security Engineer Sicherheit. Rollen können kombiniert werden.

**Ablauf:** Technische Ziele konsolidieren → bewertete Technologiealternativen vergleichen und entscheiden → Architektur, Entwicklungsumgebung, Asset-Pipeline, Qualität/Sicherheit, Build/Deployment und Systemspezifikationen ausarbeiten → TDD konsolidieren → unabhängiges Review → QG-004. Nacharbeit oder Eskalation bei Abweichungen.

### Techstack und Architektur

| Bereich | Entscheidung |
|---|---|
| Game Engine | Engine oder eigenes Framework |
| Programmiersprachen | Haupt- und Skriptsprachen |
| Rendering | Grafiktechnologie, Shader |
| Physik | Engine, Kollisionen |
| Audio | Engine, Formate |
| Networking | Multiplayer, Synchronisation |
| Persistenz | Spielstände, Konfiguration, Datenhaltung |
| Asset-Produktion | Werkzeuge, Austauschformate |
| UI | UI-Framework |
| Versionsverwaltung | Repository-Struktur, Branching |
| Qualitätssicherung | Testframeworks, Analysewerkzeuge |
| Build | Automatisierte Builds, Packaging |
| Diagnose | Logging, Profiling, Crash-Reporting |
| Distribution | Zielplattformen, Auslieferung |

Nicht relevante Bereiche kennzeichnen. Wesentliche Entscheidungen mit Alternativen und Begründung dokumentieren (ADR). Architektur beschreibt Module, Verantwortlichkeiten, Schnittstellen, Abhängigkeiten, Datenmodelle und -flüsse, Zustände und Lebenszyklen, Erweiterbarkeit, Konfiguration, Fehlerbehandlung, Logging, Performance, Testbarkeit und Wartbarkeit. Ausreichend konkret für parallele Arbeit, ohne jedes Implementierungsdetail vorwegzunehmen.

**Output:** A-024 bis A-034 (siehe Artefaktkatalog). Risk Register, License Register und Decision Log fortschreiben. GDD und Feasibility Report bilden die Grundlage des TDD; Techstack, ADR, Modulkatalog, Standards, Teststrategie und Backlog konkretisieren es.

### QG-004 – Technical Review

- Techstack erfüllt alle zwingenden Anforderungen.
- Technologieentscheidungen nachvollziehbar begründet.
- Architektur deckt benötigte Spielsysteme ab.
- Module und wesentliche Schnittstellen definiert.
- Entwicklungsstandards festgelegt.
- Asset-Pipeline mit kreativer Produktion abgestimmt.
- Test-, Logging- und Diagnosekonzepte vorhanden.
- Build- und Distributionsverfahren definiert.
- Sicherheits- und Lizenzrisiken berücksichtigt.
- Offene technische Aufgaben im Backlog erfasst.
- Technische Planung unabhängig geprüft.

**Freigabe:** Technical Director nach erfolgreichem Review durch Fachverantwortliche. Hat er selbst wesentliche Teile erstellt, prüft ein anderer qualifizierter Mitarbeiter unabhängig. Freigabe, Nacharbeit oder Eskalation nach allgemeinen Regeln.

**Übergabe:** P-005 Creative Design (Asset-Rahmenbedingungen), P-006 Production Planning (Arbeitspakete und Abhängigkeiten), P-007 Prototyping (Validierung). Technical und Creative Design können teilweise parallel laufen; Asset-Pipeline gemeinsam abstimmen.

**Status:** Arbeitsentwurf; neue Rollen, Artefakte und Freigaberegeln noch nicht abschließend abgestimmt.

### Referenz: 8. P-005 – Creative Design

**Ziel:** Visuelle und akustische Identität und verbindliche kreative Produktionsvorgaben entwickeln. Erste Entwürfe und Referenz-Assets, keine Serienproduktion.

**Input:** A-002 (falls vorhanden), A-004, A-006, A-009, A-010, A-012, A-013, A-020, A-023, A-024, A-025, A-030. Technical Design und Creative Design können parallel laufen; technische Artefakte dürfen zunächst Entwürfe sein, müssen zur Freigabe abgestimmt sein.

**Prozessverantwortung:** R-007 Art Director; R-002 Game Director kreative Gesamtverantwortung; R-003 Game Designer spielerische Anforderungen; R-005 Producer Aufwand und Ressourcen; R-006 Technical Director technische Rahmenbedingungen; R-008 UX Designer Bedienung; R-009 QA Lead Qualität; R-011 Technical Artist Asset-Anforderungen. R-015 bis R-023 liefern fachliche Entwürfe entsprechend ihrem Rollenprofil. Beteiligung nach Projektbedarf.

**Ablauf:** Kreative Leitlinien aus Vision und Konzept ableiten → visuelle Gestaltung, Animation/VFX, Audio, UI/UX, Narration und Technical Art parallel untersuchen → Varianten und Referenz-Assets erstellen → kreative Standards und Produktionsvorgaben konsolidieren → unabhängiges Review → QG-005. Nacharbeit oder Eskalation bei Abweichungen.

### Kreative Arbeitsbereiche

| Bereich | Festzulegende Inhalte |
|---|---|
| Visual Identity | Stil, Farbpalette, Formen, Atmosphäre |
| Character Design | Figuren, Proportionen, Kleidung |
| Environment Design | Landschaften, Gebäude, Gegenstände |
| Animation | Bewegungsstil, Animationsregeln |
| VFX | Partikel, Explosionen, Wetter, Magie |
| Lighting | Beleuchtung, Schatten, Stimmung |
| Audio Design | Klangwelt, Geräusche, Stimmen |
| Music Design | Musikstil, Themen, dynamische Musik |
| UI Design | Typografie, Farben, Komponenten |
| UX Design | Navigation, Interaktion, Barrierefreiheit |
| Narrative Design | Erzählstil, Dialoge, Weltbeschreibung |
| Technical Art | Formate, Auflösungen, Performance-Budgets |

### Artefakte und Übergaben

A-035 Art Bible definiert visuelle Identität; A-036 Audio Bible die akustische Identität; A-037 UI/UX Style Guide Layouts, Komponenten, Interaktionen und Zustände; A-038 Narrative Bible Welt, Figuren, Sprache und Erzählweise; A-044 Reference Asset Pack liefert freigegebene praktische Qualitätsreferenzen. Weitere Ergebnisse A-039 bis A-046 siehe Artefaktkatalog. A-005, A-013, A-023 und A-030 werden bei Bedarf aktualisiert.

Game Content Catalog (A-009) beschreibt Spielinhalte; Asset Catalog (A-042) beschreibt die dafür benötigten Assets. Ein Inhalt kann mehrere Assets benötigen; ein Asset kann mehrfach verwendet werden. Beispiel: Figur → Modell, Texturen, Animationen, Stimme; Waffe → Grafik, Projektil, Sound, Effekte; Gebäude → Modell, Texturen, Kollisionsdaten; Menü → Icons, Hintergrund, Schrift, Komponenten.

Fiktives Worms-Beispiel: Spielbarer Charakter im Content Catalog → Asset Specification mit Aussehen, Abmessungen, Zuständen und technischen Anforderungen → Concept Artist, Game Artist, Animator und Sound Designer erstellen Beiträge → Technical Artist prüft Integrationsfähigkeit → geprüftes Asset-Paket. Dieser Ablauf wird hier vorbereitet, Serienproduktion in P-008.

### QG-005 – Creative Review

- Kreative Ausrichtung entspricht der Spielvision.
- Visuelle Identität eindeutig definiert.
- Akustische Identität definiert, soweit relevant.
- UI und UX konsistent beschrieben.
- Freigegebene Qualitätsreferenzen liegen vor.
- Benötigte Asset-Typen identifiziert.
- Technische Anforderungen und Performance-Budgets abgestimmt.
- Asset-Pipeline unterstützt die geplante Produktion.
- Nutzungsrechte und Lizenzbedingungen berücksichtigt.
- Kreative Arbeitspakete im Backlog erfasst.
- Ergebnisse unabhängig geprüft.

**Freigabe:** Game Director nach erfolgreichem Review durch Art Director, Audio Director, Technical Director und QA Lead, soweit beteiligt. Unabhängigkeit gemäß Qualitätsmodell sicherstellen.

**Folgeprozesse:** P-006 Production Planning erhält kreative Vorgaben, Backlog und technische Abhängigkeiten; P-007 Prototyping erhält Referenzen; P-008 Production erhält Asset-Spezifikationen und Standards.

### Referenz: 9. P-006 – Production Planning

**Ziel:** Technische und kreative Konzeption in koordinierte, priorisierte und realistisch ausführbare Arbeitspakete überführen.

**Input:** A-004, A-006, A-013, A-014, A-018, A-019, A-025, A-027, A-030, A-031, A-034, A-035 bis A-038, A-042, A-046.

**Prozessverantwortung:** R-005 Producer verantwortet die Gesamtproduktion; R-024 Project Manager organisiert die operative Durchführung. Beide Rollen können durch eine Person besetzt werden.

### Beteiligte Rollen

| ID | Rolle | Verantwortung |
|---|---|---|
| R-001 | Product Owner | Strategische Rahmenbedingungen |
| R-002 | Game Director | Inhaltliche Prioritäten |
| R-003 | Game Designer | Funktionale Arbeitspakete |
| R-005 | Producer | Produktionsplanung und Koordination |
| R-006 | Technical Director | Technische Arbeitspakete |
| R-007 | Art Director | Kreative Arbeitspakete |
| R-009 | QA Lead | Qualitätssicherung und Abnahmeplanung |
| R-010 | Software Architect | Technische Abhängigkeiten |
| R-011 | Technical Artist | Asset-Abhängigkeiten |
| R-013 | DevOps Engineer | Infrastruktur und Builds |
| R-018 | Audio Director | Audioproduktion |
| R-024 | Project Manager | Operative Planung |
| R-025 | Release Manager | Release- und Integrationsplanung |

**Ablauf:** Technical Design und Creative Design → Gesamtumfang konsolidieren → Work Breakdown Structure → Personal-, Abhängigkeits-, Termin-, Qualitäts-, Ressourcen- und Risikoplanung parallel → Production Plan → QG-006 → Freigabe, Nacharbeit oder Eskalation.

### Arbeitshierarchie

Projekt → Epic → Feature → Work Package → Task. Infrastruktur und technische Grundlagen dürfen eigene Epics oder Arbeitspakete bilden. Releases und Meilensteine sind eine separate zeitliche Planungsdimension, keine Hierarchieebene.

### Standardisierter Arbeitsauftrag

| Eigenschaft | Bedeutung |
|---|---|
| ID | Eindeutige Identifikation |
| Ziel | Erwartetes Ergebnis |
| Kontext | Zweck der Arbeit |
| Referenzen | Anforderungen und Konzepte |
| Verantwortlichkeit | Rolle und zugewiesener Mitarbeiter |
| Inputs | Benötigte Vorarbeiten |
| Outputs | Lieferobjekte |
| Abhängigkeiten | Voraussetzungen und Folgearbeiten |
| Priorität | Bedeutung |
| Aufwand | Geschätzter Ressourcenbedarf |
| Akzeptanzkriterien | Messbare Erfolgskriterien |
| Reviewer | Prüfer |
| Status | Bearbeitungsstand |

Relevante Informationen direkt referenzieren, damit Mitarbeiter eigenständig beginnen können.

### Personal- und Teamplanung

Arbeitspakete → Kompetenzbedarf → Kapazitätsbedarf → dynamische Teamzusammenstellung. Rollenbesetzung verändert sich je nach Produktionsphase; Concept Art eher früh, QA zunehmend bei Integration und Release-Reife.

### Abhängigkeiten und Parallelisierung

Fiktives Beispiel: Spielbarer Charakter. Technik (Bewegungssystem, Kollision, Steuerung), Grafik (Modell, Texturen, Animationen) und Audio (Geräusche, Stimme, Effekte) können bei abgestimmten Schnittstellen parallel entstehen. Danach Integration und Feature-Abnahme. Innerhalb der Stränge bestehen weitere Abhängigkeiten. Project Manager identifiziert kritischen Pfad und weist blockierten Mitarbeitern möglichst andere freigegebene Aufgaben zu.

### Meilensteine und Releases

| Meilenstein | Ziel | Gate |
|---|---|---|
| Prototype | Nachweis zentraler Mechaniken und technischer Konzepte | QG-007 |
| Vertical Slice | Repräsentativer Ausschnitt in angestrebter Produktionsqualität | QG-008 |
| Alpha | Wesentliche Spielsysteme integriert und spielbar | QG-009 |
| Beta | Release-Umfang vollständig, Stabilisierung | QG-010 |
| Release Candidate | Potenziell veröffentlichungsfähiger Build | QG-011 |
| Release | Veröffentlichung und Übergang in Wartung | — |

Beliebig viele interne Builds und Zwischenreleases möglich.

### Definition of Ready und Definition of Done

| Definition of Ready (DoR) | Definition of Done (DoD) |
|---|---|
| Ziel eindeutig | Lieferobjekt vorhanden |
| Anforderungen vorhanden | Akzeptanzkriterien erfüllt |
| Inputs verfügbar | Tests bestanden, soweit relevant |
| Abhängigkeiten erfüllt | Review abgeschlossen |
| Akzeptanzkriterien definiert | Dokumentation aktualisiert |
| Ressourcen verfügbar | Ergebnis versioniert und übergeben |

Disziplinübergreifende Standards mit fachspezifischen Prüfungen.

### Operative Aufgabensteuerung

Backlog → Ready → In Progress → Review → Done. Blocked ist eine zusätzliche Kennzeichnung; Rework führt zurück in Bearbeitung. Keine bestimmte Software oder agile Methode vorgeschrieben.

### Adaptive Produktionsplanung

Unmittelbar bevorstehende Arbeiten: detaillierte Aufgaben und verbindliche Zuweisungen. Nächste Phase: Arbeitspakete, Abhängigkeiten und Aufwand. Spätere Phasen: Features, Meilensteine und grobe Schätzungen. Langfristig: strategische Ziele und Optionen. Neue Erkenntnisse führen zu kontrollierter Anpassung; keine verbindlichen Prozentvorgaben.

### Neue Artefakte

| ID | Artefakt | Verantwortlich |
|---|---|---|
| A-047 | Production Plan | Producer |
| A-048 | Work Breakdown Structure | Project Manager |
| A-049 | Project Backlog | Project Manager |
| A-050 | Work Package Specification | Fachverantwortlicher |
| A-051 | Task Specification | Fachverantwortlicher |
| A-052 | Dependency Map | Project Manager |
| A-053 | Competency Matrix | Producer |
| A-054 | Team & Role Assignment | Producer |
| A-055 | Capacity & Resource Plan | Producer |
| A-056 | Project Roadmap | Producer |
| A-057 | Milestone & Release Plan | Release Manager |
| A-058 | Definition of Ready | Project Manager |
| A-059 | Definition of Done | QA Lead |
| A-060 | Quality Assurance Plan | QA Lead |
| A-061 | Project Budget | Producer |

Technical Backlog und Creative Backlog sind fachliche Sichten auf das gemeinsame Project Backlog; keine doppelte Aufgabenpflege.

### QG-006 – Production Readiness

- Technical Design und Creative Design sind freigegeben.
- Projektumfang eindeutig abgegrenzt.
- Features und Arbeitspakete identifiziert.
- Aufgaben der nächsten Phase ausführbar.
- Abhängigkeiten und kritischer Pfad bekannt.
- Rollen und Kompetenzbedarf bestimmt.
- Personal und Ressourcen für die nächste Phase verfügbar.
- Aufwand und Budget abgestimmt.
- Meilensteine und Releases definiert.
- Definition of Ready und Definition of Done festgelegt.
- Qualitätssicherung und Reviews eingeplant.
- Kritische Risiken behandelt oder ausdrücklich akzeptiert.
- Produktionsplan interdisziplinär geprüft.

Freigabe durch Producer nach Review durch Game Director, Technical Director, Art Director und QA Lead. Eskalation an Studioleiter nur bei Überschreitung der Rahmenbedingungen oder strategischem Entscheidungsbedarf.

**Übergabe:** P-007 Prototyping; ausführbare Aufgaben, Ressourcen, Qualitätsplanung und abgestimmter Produktionsplan. Arbeitshierarchie, Workflow und neue Rollen bleiben projektabhängig anpassbare Entwürfe.

### Referenz: 10. P-007 – Prototyping

**Ziel:** Zentrale Spielmechaniken, Spielerlebnis, Architektur und Produktionsverfahren anhand spielbarer Ergebnisse validieren. Prototype ist ein funktionaler Nachweis; Vertical Slice ein repräsentativer Ausschnitt in angestrebter Produktionsqualität.

**Input:** A-004, A-006, A-007, A-008, A-010, A-013, A-025, A-028, A-029, A-030, A-031, A-032, A-035 bis A-038, A-044, A-047, A-049, A-054, A-057, A-058 bis A-060.

**Prozessverantwortung:** R-002 Game Director. Beteiligte: R-003 Gameplay; R-005 Ressourcen; R-006 Technik; R-007 visuelle Qualität; R-008 UX; R-009 Tests; R-010 Architektur; R-011 Asset-Integration; R-012 Implementierung; R-013 Build-Umgebung; R-016 Assets; R-017 Animation; R-018 bis R-023 kreative Spezialisten; R-024 Koordination; R-025 Builds; R-026 Level; R-027 Tests; R-028 Playtests. Interne oder externe Playtester liefern Erkenntnisse, keine verbindlichen Designentscheidungen.

### Prozessablauf

QG-006 → Project Bootstrap → parallele Gameplay-, Technical-, UX- und Creative-Prototypen → Integration & Playtesting → QG-007 → Vertical Slice → QG-008 → P-008. Bei Nacharbeit erneut testen; bei strategischen Abweichungen eskalieren.

### Project Bootstrap

Repository, Branching und Zugriffsrechte; Engine, SDKs und Werkzeuge; CI/CD mit Builds und Tests; Asset-Import, Konvertierung, Validierung und Versionierung; Logging, Profiling und Fehleranalyse; Project Skeleton mit Modulen; reproduzierbares Onboarding. Erstes Lieferobjekt ist ein reproduzierbarer ausführbarer Build.

### Prototyping als Lernprozess

Hypothese → kleinster sinnvoller Prototyp → Test und Messung → Auswertung → bestätigen, anpassen und erneut testen oder verwerfen. Ein widerlegter Ansatz ist ein gültiges Untersuchungsergebnis.

| Hypothese | Validierung |
|---|---|
| Intuitive Steuerung | Beobachtete Spieltests |
| Motivierende Kernmechanik | Wiederholte Spielsessions |
| Skalierbare Architektur | Last- und Integrationstests |
| Effiziente Asset-Pipeline | Beispiel-Assets vollständig produzieren |
| Verständliche UI | Aufgabenbasierte Usability-Tests |
| Erreichbare Performance | Messungen auf Zielhardware |

### Prototyp-Code

Throwaway Prototype: experimentell, anschließend archivieren oder verwerfen. Evolutionary Prototype: unter Entwicklungsstandards erstellt, nach technischem Review übernehmbar. Technical Director entscheidet; kein ungeprüfter experimenteller Code in Produktion.

### Playtesting und QA

| QA | Playtesting |
|---|---|
| Korrekte Funktion und Anforderungen | Spaß und Verständnis |
| Fehler, Abstürze, Performance | Motivation, Frust, Langeweile |
| Reproduzierbare Zustände | Gewünschtes Spielerlebnis |

Beides begleitet die gesamte Produktion. Playtest Coordinator dokumentiert Beobachtungen, Messwerte und Feedback; Game Designer bewertet Änderungen.

### Vertical Slice

Begrenzter repräsentativer Umfang über alle relevanten Disziplinen: Gameplay, Grafik, Audio, UI/UX, Level Design, integrierte Technik und Qualität. Der tatsächliche Aufwand kalibriert Produktionsschätzungen. Bei kleinen Spielen dürfen Prototype und Vertical Slice zusammenfallen, sofern beide Gates erfüllt sind.

### Neue Artefakte

| ID | Artefakt | Verantwortlich | Prozess |
|---|---|---|---|
| A-062 | Project Bootstrap Record | DevOps Engineer | P-007 |
| A-063 | Project Skeleton | Software Architect | P-007 |
| A-064 | Prototype Plan | Game Designer | P-007 |
| A-065 | Prototype Specification | Fachverantwortlicher | P-007 |
| A-066 | Prototype Build | Software Engineer | P-007 |
| A-067 | Prototype Evaluation Report | Game Designer | P-007 |
| A-068 | Playtest Plan | Playtest Coordinator | P-007 |
| A-069 | Playtest Report | Playtest Coordinator | P-007 |
| A-070 | Performance Benchmark Report | Technical Director | P-007 |
| A-071 | Vertical Slice Specification | Game Director | P-007 |
| A-072 | Vertical Slice Build | Release Manager | P-007 |
| A-073 | Vertical Slice Evaluation Report | Producer | P-007 |
| A-074 | Production Calibration Report | Producer | P-007 |

Der Production Calibration Report vergleicht tatsächlichen Aufwand und Schätzungen; Produktionsplanung aktualisieren.

### QG-007 – Prototype Review

- [ ] Die zentralen Spielmechaniken sind spielbar.
- [ ] Die wesentlichen Hypothesen wurden untersucht.
- [ ] Spieltests wurden durchgeführt und ausgewertet.
- [ ] Die technische Architektur wurde praktisch überprüft.
- [ ] Performance-Risiken wurden untersucht.
- [ ] Die Entwicklungs- und Build-Umgebung funktioniert.
- [ ] Die Asset-Pipeline wurde praktisch erprobt.
- [ ] Kritische Erkenntnisse sind dokumentiert.
- [ ] Übernahme oder Verwerfen von Prototyp-Code ist entschieden.
- [ ] Notwendige Konzeptänderungen wurden eingearbeitet.

Freigabe: Game Director nach Review durch Technical Director, Producer und QA Lead. Grundlegende Visionsänderungen eskalieren.

### QG-008 – Vertical Slice Review

- [ ] Der Vertical Slice repräsentiert die Spielvision.
- [ ] Das angestrebte Spielerlebnis ist erkennbar.
- [ ] Die visuelle und akustische Qualität ist repräsentativ.
- [ ] Die relevanten Spielsysteme sind integriert.
- [ ] Die Benutzeroberfläche ist funktional und konsistent.
- [ ] Die definierten Performance-Ziele werden erreicht.
- [ ] Die Produktions- und Asset-Pipelines funktionieren.
- [ ] Tests und Playtests wurden erfolgreich ausgewertet.
- [ ] Der Build ist reproduzierbar.
- [ ] Der tatsächliche Produktionsaufwand wurde ermittelt.
- [ ] Produktionsplan und Budget wurden bei Bedarf angepasst.
- [ ] Kritische Risiken sind behandelt oder ausdrücklich akzeptiert.

Freigabe: Producer und Game Director nach interdisziplinärem Review.

### Rückkopplung und Übergabe

P-002 Mechaniken anpassen; P-003 Machbarkeit neu bewerten; P-004 Architektur verbessern; P-005 kreative Vorgaben ändern; P-006 Aufwand und Planung korrigieren. Nur betroffene Artefakte und Entscheidungen aktualisieren und entsprechend ihrer Auswirkungen erneut prüfen. Übergabe an P-008 nach QG-008. Rollen, Artefakte und Freigaben bleiben vorläufige Studiostandards.

### Referenz: 11. P-008 – Production

**Ziel:** Das vollständige Spiel durch koordinierte, eigenverantwortliche und kontinuierlich geprüfte Produktion entwickeln. Voraussetzung ist der abgenommene Vertical Slice (QG-008).

**Input:** A-004, A-006, A-013, A-014, A-025, A-027, A-028, A-030, A-035–038, A-042, A-044, A-045, A-047–061, A-063, A-069, A-070, A-072–074.

### Organisation und Rollen

R-005 Producer verantwortet die Gesamtproduktion; R-024 Project Manager koordiniert das Tagesgeschäft. R-001 Studioleiter/Product Owner setzt strategische Grenzen und kann intervenieren. R-002 Game Director verantwortet Vision und Spielerlebnis. R-006 Technical Director, R-007 Art Director, R-018 Audio Director und R-003 Game Designer führen die fachlichen Produktionsstränge. R-009 QA Lead prüft disziplinübergreifend unabhängig; R-025 Release Manager verantwortet integrierte Builds. Mitarbeiter werden bedarfsgerecht zugeordnet; keine starre Personalhierarchie. Neue Rollen:

| ID | Rolle | Verantwortung |
|---|---|---|
| R-029 | Build Engineer | Build-Systeme und Integrationsprozesse |
| R-030 | Content Designer | Konkrete Spielinhalte |
| R-031 | Localization Specialist | Sprachversionen und kulturelle Anpassungen |
| R-032 | Technical Writer | Technische und produktbezogene Dokumentation |

### Kontinuierlicher Produktionskreislauf

Project Backlog → Arbeitsverteilung nach Kompetenz, Kapazität, Priorität und Abhängigkeiten → parallele Software-, Art-, Audio- und Content-Produktion → fachliches Review → Integration und Build → QA und Playtesting → Produktionsbewertung → nächste Iteration oder Meilensteinprüfung. Jede Iteration soll integrierbaren, überprüfbaren Fortschritt liefern.

### Eigenverantwortliche Arbeitssteuerung

Verfügbare Mitarbeiter prüfen Kompetenz, Readiness, Priorität, Kapazität und Konflikte. Freigegebene Aufgaben können selbstständig übernommen werden; Zuweisung eindeutig registrieren, Doppelarbeit vermeiden. Bei Klärungsbedarf alternative Aufgabe übernehmen oder koordinieren.

| Ebene | Befugnis | Beispiel |
|---|---|---|
| E1 | Mitarbeiter | Implementierungsdetails, lokale Optimierungen |
| E2 | Fachverantwortlicher | Schnittstellen, Standards, Designvarianten |
| E3 | Projektleitung | Prioritäten, Ressourcen, Produktionsplanung |
| E4 | Studioleiter | Vision, Budgetgrenzen, Projektfortführung |

Lokale Optimierung ist erlaubt, eigenmächtiges Entfernen zentraler Spielsysteme nicht.

### Parallele Produktionsstränge

| Bereich | Ablauf |
|---|---|
| Software | Implementierung → Tests → Code Review → Integration |
| Grafik | Spezifikation → Erstellung → Art Review → Asset-Validierung |
| Audio | Spezifikation → Erstellung/Aufnahme → Audio Review → Integration |
| Content | Design → Erstellung → Balancing → Content Review |
| QA | Testplanung → Prüfung → Fehlerbericht → Nachtest |
| Build | Zusammenführung → Build → Smoke Tests → Bereitstellung |

### Kontinuierliche Integration

Code, Assets und Spieldaten → Validierung von Standards, Formaten und Abhängigkeiten → automatisierte Tests → reproduzierbarer Build → Smoke Tests → spielbarer Entwicklungsbuild für Entwicklung, QA und Playtesting. Fehlerhafte Integrationen korrigieren, isolieren oder zurücknehmen; defekte Builds nicht unkontrolliert verbreiten.

### Kommunikation und Wissensaustausch

| Ereignis | Informationspflicht |
|---|---|
| Auftrag übernommen | Verantwortlichkeit und Status |
| Auftrag abgeschlossen | Ergebnis, Nachweise, Übergabe |
| Blockade | Ursache, Auswirkungen, benötigte Hilfe |
| Schnittstellenänderung | Betroffene Mitarbeiter und Artefakte |
| Entscheidung | Begründung und Geltungsbereich |
| Fehler | Reproduzierbarkeit und Auswirkungen |
| Neues Wissen | Dokumentation und Wiederverwendbarkeit |
| Risiko | Bewertung und Verantwortlicher |

Dokumentation laufend pflegen. Verlässlicher Informationsfluss statt verpflichtender Meeting-Kultur.

### Änderungen und Blockaden

Problem erkennen → Impact Analysis (Umfang, Kosten, Termine, Qualität, Abhängigkeiten) → Entscheidung auf E1/E2/E3/E4 entsprechend Auswirkungen → dokumentieren → betroffene Aufgaben, Artefakte und Prüfungen aktualisieren. Änderungen sind normal, unkontrollierte Änderungen nicht.

### Produktionsüberwachung

Producer verfolgt abgenommene Features und Arbeitspakete, Blockaden, kritische Fehler, Durchlaufzeiten, Fehlerentwicklung, Ressourcenverbrauch, Planabweichungen, Build-Stabilität und verbleibende Arbeit. Fortschritt anhand abgenommener Ergebnisse, nicht Codezeilen oder Stunden. Beispielwerte (rein illustrativ): 18/30 Features, 76/120 Arbeitspakete, 3 Blockaden, 2 kritische Fehler, 17/20 erfolgreiche Builds. Software 72 %, Grafik 58 %, Audio 84 %, Content 45 %, Integration 62 %, QA 48 %.

### Neue Artefakte

| ID | Artefakt | Verantwortlich | Ursprung |
|---|---|---|---|
| A-075 | Production Status Report | Project Manager | P-008 |
| A-076 | Work Package Delivery Record | Ausführender Mitarbeiter | P-008 |
| A-077 | Review Record | Reviewer | P-008 |
| A-078 | Integration Record | Build Engineer | P-008 |
| A-079 | Development Build | Release Manager | P-008 |
| A-080 | Build & Test Report | Build Engineer | P-008 |
| A-081 | Defect Register | QA Lead | P-008 |
| A-082 | Change Request | Antragsteller | P-008 |
| A-083 | Impact Analysis | Fachverantwortlicher | P-008 |
| A-084 | Blocker Register | Project Manager | P-008 |
| A-085 | Production Metrics | Producer | P-008 |
| A-086 | Knowledge & Lessons Learned | Fachverantwortlicher | P-008 |
| A-087 | Localization Catalog | Localization Specialist | P-008 |
| A-088 | Alpha Build | Release Manager | P-008 |

Artefakte entstehen fortlaufend; Review Records können direkt in Arbeitsaufträgen geführt werden.

### QG-009 – Alpha Review

- Die für Alpha vorgesehenen Kernmechaniken sind implementiert.
- Die wesentlichen Spielsysteme sind integriert.
- Der zentrale Gameplay Loop ist vollständig spielbar.
- Die geplanten Alpha-Features wurden abgenommen.
- Der Spielstand ist reproduzierbar erstellbar.
- Die kreativen Inhalte entsprechen dem vorgesehenen Alpha-Umfang.
- Platzhalter und fehlende Inhalte sind eindeutig dokumentiert.
- Kritische Fehler verhindern nicht die vorgesehenen Spielabläufe.
- Performance und Stabilität wurden überprüft.
- QA und Playtesting wurden kontinuierlich durchgeführt.
- Verbleibende Arbeiten und technische Schulden sind erfasst.
- Die Planung bis Beta wurde aktualisiert.
- Das interdisziplinäre Alpha-Review wurde erfolgreich abgeschlossen.

Freigabe gemeinsam durch Producer und Game Director nach Prüfung durch Fachverantwortliche und QA Lead. Alpha beendet die Produktion nicht: Inhalte vervollständigen, Fehler beheben, optimieren. Übergabe an P-009 Quality Assurance; QA begleitet weiterhin die Produktion.

### Produktionsprinzipien

Parallelisierung statt Wartezeiten; Eigenverantwortung statt Mikromanagement; kontinuierliche Qualität statt nachträglicher Reparatur; spielbare Zwischenstände statt isolierter Ergebnisse; laufende Dokumentation statt Wissensverlust; adaptive Planung statt starrer Pläne; abgenommene Ergebnisse statt bloßer Beschäftigung. Neue Rollen, Artefakte und operative Regeln sind vorläufige Studiostandards, keine Vorgabe konkreter Software oder Organisationsgröße.

### Referenz: 12. P-009 – Quality Assurance

**Ziel:** Funktionale, technische, kreative und spielerische Qualität systematisch prüfen und Beta-Reife herstellen. QA begleitet alle Phasen; Produktion und QA laufen parallel. Intensität steigt bis Release und bleibt in Maintenance relevant.

**Input:** A-004, A-006, A-013, A-014, A-025, A-028, A-031, A-035–038, A-049, A-057, A-059, A-060, A-069, A-070, A-077, A-080, A-081, A-085, A-087, A-088.

### Rollen

QA Lead (R-009) verantwortet unabhängige Prüfung und darf Builds zurückweisen. Game Director (R-002) verantwortet Spielerlebnis, Game Designer (R-003) Balancing, Producer (R-005) Ressourcen, Technical Director (R-006) Technik, Art Director (R-007) Grafik, UX Designer (R-008) Bedienbarkeit, Software Engineer (R-012) Korrekturen, Security Engineer (R-014) Sicherheit, Audio Director (R-018) Klang, Project Manager (R-024) Nacharbeiten, Release Manager (R-025) Builds, QA Tester (R-027) Tests, Playtest Coordinator (R-028) Feedback, Build Engineer (R-029) Testintegration, Localization Specialist (R-031) Sprachqualität. Neue Rollen:

| ID | Rolle | Aufgabe |
|---|---|---|
| R-033 | Test Automation Engineer | Automatisierung von Tests |
| R-034 | Performance Engineer | Performance-Analyse |
| R-035 | Accessibility Specialist | Barrierefreiheit |

### Gesamtprozess

Alpha Build → Prüfumfang und Umgebungen festlegen → parallele funktionale, technische, kreative, spielerische, Kompatibilitäts-, Sicherheits- und Barrierefreiheitsprüfungen → Defect Triage → Korrektur und Regression → Beta Build → QG-010 → Freigabe, Nacharbeit oder Eskalation.

### Qualitätsdimensionen und Teststrategie

| Dimension | Prüfung |
|---|---|
| Funktion | Mechaniken, Regeln, Zustände, Spielstände |
| Technik | Performance, Speicher, Stabilität, Ladezeiten |
| Grafik | Animation, Beleuchtung, Stilkonsistenz |
| Audio | Lautstärke, Übergänge, Synchronisation |
| Spielerlebnis | Spaß, Motivation, Herausforderung, Balancing |
| Usability | Navigation, Steuerung, Feedback |
| Barrierefreiheit | Lesbarkeit, Eingabealternativen, Hilfen |
| Kompatibilität | Plattformen, Hardware, Auflösungen, Eingabegeräte |
| Lokalisierung | Übersetzung, Darstellung, Konsistenz |
| Sicherheit | Manipulation, Datenschutz, Schnittstellen |

Testpyramide als Orientierung: viele Unit-/Komponententests, Integrationstests, gezielte E2E-Tests. Ergänzend manuelle und explorative Tests, Playtesting und Performance-Tests. Smoke Tests prüfen Startfähigkeit, Regressionstests unbeabsichtigte Änderungen, Stress Tests hohe Last, Soak Tests Langzeitstabilität, Compatibility Tests Zielumgebungen, Acceptance Tests Anforderungen. Automatisierung dort, wo wiederholbare zuverlässige Prüfungen möglich sind.

### Nachvollziehbarkeit

A-014 Feature Catalog → A-050 Work Package → A-089 Test Case → A-092 Test Execution Record → Abnahmenachweis oder A-081 Defect Register. Fehlende Nachweise müssen sichtbar sein.

### Fehlerklassifizierung

| Schweregrad | Auswirkung |
|---|---|
| S1 Blocker | Wesentlicher Ablauf nicht nutzbar, Datenverlust |
| S2 Critical | Zentrale Funktion erheblich beeinträchtigt |
| S3 Major | Relevante Einschränkung, grundsätzlich nutzbar |
| S4 Minor | Begrenzte Beeinträchtigung |
| S5 Trivial | Geringfügige kosmetische oder redaktionelle Abweichung |

Priorität separat: P1 sofort, P2 aktueller Zyklus, P3 geplanter Meilenstein, P4 verfügbare Kapazität, P5 zurückgestellt. Schweregrad ist nicht gleich Dringlichkeit.

### Fehlerbearbeitung

Reported → Triaged → Assigned → In Progress → Resolved → Retest → Closed oder Reopened. Duplicate, Not Reproducible, Not a Defect und Deferred benötigen Begründung. Relevante Fehler unabhängig nachprüfen.

Fehlerbericht: ID, Titel, Build-Version, Umgebung, Voraussetzungen, Reproduktionsschritte, Soll/Ist, Nachweise (Logs, Screenshots, Videos), Schweregrad, Priorität, Feature-/Testreferenzen, Verantwortlicher, Status und Nachtest.

### Balancing und Spielerlebnis

Playtesting und Spieldaten → Schwierigkeit, Ökonomie, Progression, Fairness, Tempo und Spielerführung bewerten → Änderungshypothese → Anpassung → erneuter Spieltest. Änderungen bestätigen oder zurücknehmen. Balancing-Parameter möglichst konfigurierbar gestalten.

### Performance und Kompatibilität

Projektspezifische Zielwerte auf Zielhardware prüfen: FPS, Frame Times, RAM, VRAM, Ladezeiten, Abstürze und Langzeitverhalten. Durchschnittswerte allein reichen nicht. Fiktives Beispiel: 72 FPS bei Ziel 60, RAM 3,2/4 GB, VRAM 4,1/6 GB, Ladezeit 8,4 s bei Ziel maximal 5 s; Ladezeit verfehlt das Ziel.

### Beta und Feature Freeze

Alpha: Kernsysteme integriert, Inhalte teilweise unvollständig, Platzhalter und größere Änderungen möglich. Beta: geplanter Release-Umfang vollständig, keine ungeplanten Platzhalter, Stabilisierung. Feature Freeze: neue Features nur nach dokumentierter Impact Analysis und Freigabe; Fehlerbehebung, Balancing und Optimierung bleiben möglich.

### Qualitätsdashboard

Fiktive Beispieldaten: 240 Testfälle, 218 bestanden, 12 fehlgeschlagen, 10 offen. Offene Fehler S1: 0, S2: 2, S3: 8, S4: 14, S5: 9. Fehlerentwicklung und Regressionen beobachten. Eine hohe Erfolgsquote ersetzt keine zwingenden Freigabekriterien.

### Neue Artefakte

| ID | Artefakt | Verantwortlich | Ursprung |
|---|---|---|---|
| A-089 | Test Case Specification | QA Tester | P-009 |
| A-090 | Test Suite | Test Automation Engineer | P-009 |
| A-091 | Requirements Traceability Matrix | QA Lead | P-009 |
| A-092 | Test Execution Record | QA Tester | P-009 |
| A-093 | Defect Report | Fehlerentdecker | P-009 |
| A-094 | Regression Test Report | QA Lead | P-009 |
| A-095 | Compatibility Test Matrix | QA Lead | P-009 |
| A-096 | Accessibility Report | Accessibility Specialist | P-009 |
| A-097 | Security Test Report | Security Engineer | P-009 |
| A-098 | Balancing Report | Game Designer | P-009 |
| A-099 | Performance Optimization Report | Performance Engineer | P-009 |
| A-100 | Localization QA Report | Localization Specialist | P-009 |
| A-101 | Quality Metrics | QA Lead | P-009 |
| A-102 | Beta Build | Release Manager | P-009 |
| A-103 | Beta Evaluation Report | QA Lead | P-009 |

Defect Register, Playtest Report, Risk Register und Project Backlog laufend aktualisieren.

### QG-010 – Beta Review

- [ ] Der geplante Release-Funktionsumfang ist vollständig.
- [ ] Alle vorgesehenen Spielinhalte sind integriert.
- [ ] Die zentralen Spielabläufe wurden erfolgreich getestet.
- [ ] Anforderungen und Testnachweise sind nachvollziehbar verknüpft.
- [ ] Es bestehen keine offenen Blocker.
- [ ] Kritische Fehler sind behoben oder begründet zur Entscheidung vorgelegt.
- [ ] Regressionstests wurden durchgeführt.
- [ ] Performance-Anforderungen wurden überprüft.
- [ ] Die vorgesehenen Zielplattformen wurden getestet.
- [ ] Grafik, Audio und Benutzeroberflächen wurden geprüft.
- [ ] Playtesting und Balancing wurden ausgewertet.
- [ ] Barrierefreiheit und Lokalisierung wurden entsprechend dem Projektumfang geprüft.
- [ ] Sicherheitsanforderungen wurden überprüft.
- [ ] Verbleibende Fehler und Risiken sind dokumentiert.
- [ ] Der Feature Freeze ist definiert.
- [ ] Der Beta Build ist reproduzierbar.
- [ ] Die weitere Stabilisierung und Release-Vorbereitung sind geplant.
- [ ] Das unabhängige QA-Review wurde abgeschlossen.

QA Lead erstellt unabhängige Bewertung; Producer und Game Director entscheiden gemeinsam. Nicht erfüllte zwingende Kriterien verhindern reguläre Freigabe. Strategische Risikoentscheidungen eskalieren und nicht als bestandene Tests ausgeben.

### Grundprinzipien und Übergabe

Qualität während Produktion, nachvollziehbare Nachweise, unabhängige Nachtests, Spielspaß und technische Funktion, messbare Ergebnisse, keine Freigabe allein wegen Termindruck. Beta Build und Bewertung gehen an P-010 Release; Stabilisierung läuft weiter. Rollen, Klassifizierung und Freeze sind vorgeschlagene Standards; Grenzwerte projektspezifisch.

### Referenz: 13. P-010 – Release

**Ziel:** Kontrollierte, reproduzierbare Veröffentlichung in vereinbarter Qualität und geordneter Übergang in den Betrieb. Voraussetzung: QG-010 bestanden.

**Input:** A-004, A-005, A-013, A-014, A-023, A-024, A-032, A-035–038, A-047, A-057, A-060, A-081, A-087, A-091, A-094–103.

### Rollen

Producer (R-005) Gesamtverantwortung; Release Manager (R-025) operative Prozessverantwortung. Product Owner (R-001) Strategie, Game Director (R-002) Inhalt, Technical Director (R-006) Technik, Art Director (R-007) Präsentation, QA Lead (R-009) unabhängige Prüfung, DevOps Engineer (R-013) Deployment, Security Engineer (R-014) Sicherheit und Datenschutz, Project Manager (R-024) Koordination, QA Tester (R-027) Produkttests, Build Engineer (R-029) Builds, Localization Specialist (R-031) Sprachversionen, Technical Writer (R-032) Dokumentation.

| ID | Neue Rolle | Aufgabe |
|---|---|---|
| R-036 | Marketing Manager | Vermarktung und Produktauftritt |
| R-037 | Community Manager | Spielerkommunikation |
| R-038 | Legal & Compliance Specialist | Rechtliche Anforderungen |
| R-039 | Support Specialist | Kundensupport |

### Gesamtprozess

Beta Build → Release-Plan konsolidieren → parallele technische Vorbereitung, Final QA, Marketing, Compliance, Support und Operations → Release Candidate → QG-011 → Go / Nacharbeit / No-Go → nur bei Go Veröffentlichung → Launch Monitoring → P-011.

### Release Candidate und technische Vorbereitung

Beta → Stabilisierung → RC1 → bei Korrekturen RC2 … n → Final Release. Nur den geprüften Build unverändert veröffentlichen; Änderungen erzeugen eine neue identifizierbare Version mit angemessener erneuter Prüfung.

| Bereich | Aufgaben |
|---|---|
| Packaging | Installationspakete, Plattformformate, Abhängigkeiten |
| Versionierung | Release-Version, Repository-Tag, Build-ID, Prüfsummen |
| Installation | Neuinstallation, Update, Deinstallation |
| Datenmigration | Spielstände, Einstellungen, Datenbanken |
| Infrastruktur | Server, Netzwerk, Kapazität, Backups, soweit relevant |
| Monitoring | Abstürze, Fehler, Verfügbarkeit, Performance |
| Recovery | Rollback, Hotfix und Wiederherstellung |
| Archivierung | Quellcode, Assets, Werkzeuge, Nachweise |

### Distribution, Vermarktung und Compliance

Store-Auftritt: Beschreibung, Screenshots, Systemanforderungen, Kategorien. Marketingmaterial: Trailer, Key Art, Logos. Distribution: Kanäle, Plattformen, Regionen. Geschäftsmodell: Preise, Editionen, Zusatzinhalte. Kommunikation: Ankündigungen, Release Notes. Support: FAQ, bekannte Probleme, Kontakt. Marketing und rechtliche Vorarbeiten bereits in P-006 einplanen und in P-008 durchführen.

Rechtliche Prüfung: Software- und Asset-Lizenzen, Urheber- und Markenrechte, Datenschutz und Telemetrie, Altersfreigaben, Plattformvorgaben, Verträge und Verbraucherrecht entsprechend Zielmärkten. Legal & Compliance Specialist koordiniert und zieht bei Bedarf qualifizierte Rechtsberatung hinzu.

| Strategie | Bedeutung |
|---|---|
| Full Release | Vollständige Veröffentlichung |
| Early Access | Explizit noch in Entwicklung, definierter geprüfter Umfang |
| Limited Release | Begrenzte Zielgruppen oder Regionen |
| Staged Rollout | Schrittweise Auslieferung |
| Closed Release | Autorisierte Teilnehmer |

Intern: Freigabestatus, technische Änderungen, Risiken, Verantwortlichkeiten, Deployment und Notfallmaßnahmen. Extern: Ankündigung, Release Notes, bekannte relevante Probleme, Support, Systemanforderungen und Updates. Community Manager koordiniert Spielerkommunikation.

### QG-011 – Release Readiness

- [ ] Der Release-Umfang entspricht der freigegebenen Planung.
- [ ] Der Release Candidate ist eindeutig versioniert.
- [ ] Alle zwingenden Akzeptanzkriterien sind erfüllt.
- [ ] Es bestehen keine offenen releaseblockierenden Fehler.
- [ ] Abschließende Regressionstests wurden bestanden.
- [ ] Performance und Stabilität erfüllen die Release-Anforderungen.
- [ ] Die unterstützten Zielplattformen wurden erfolgreich geprüft.
- [ ] Installation und Updates wurden getestet.
- [ ] Spielstandkompatibilität und Datenmigration wurden geprüft, soweit relevant.
- [ ] Lizenz- und Nutzungsrechte sind geklärt.
- [ ] Rechtliche und plattformspezifische Anforderungen sind erfüllt.
- [ ] Store-Auftritt und Marketingmaterialien sind freigegeben.
- [ ] Produktdokumentation und Release Notes liegen vor.
- [ ] Support und Kommunikationswege sind vorbereitet.
- [ ] Deployment und Infrastruktur sind einsatzbereit.
- [ ] Monitoring und Notfallverfahren sind vorbereitet.
- [ ] Der Release Candidate und seine Nachweise sind archiviert.
- [ ] Die unabhängige Qualitätsbewertung liegt vor.
- [ ] Die Veröffentlichungsentscheidung wurde dokumentiert.

QA Lead bewertet Produktqualität, Technical Director Einsatzfähigkeit, Game Director Inhalt, Legal & Compliance Specialist rechtliche Voraussetzungen, Release Manager operative Bereitschaft. Producer erteilt Gesamtfreigabe innerhalb des Mandats; strategische oder vorbehaltene Entscheidungen an Studioleiter. Zwingende rechtliche und sicherheitskritische Anforderungen sind nicht durch Managementfreigabe aufhebbar.

### Launch Day und Notfallprozess

Pre-Launch Check → Deployment → Production Smoke Tests → Release Communication → Launch Monitoring → Launch Evaluation → Operational Handover.

Beispieldashboard (fiktiv): Version 1.0.0, crashfreie Sessions 99,4 %, aktive Spieler 1.284, Blocker 0, Supportanfragen 23, Verfügbarkeit 99,98 %. Status: Build, Store, Installation, Online-Dienste, Support, Launch Evaluation. Spielerentwicklung über sechs Stunden: 42, 180, 420, 610, 920, 1100, 1284. Kennzahlen projektspezifisch; Telemetrie nur datenschutzkonform.

Kritisches Problem → Incident Assessment (Auswirkung, Dringlichkeit, Optionen) → Monitoring / Hotfix / Rollback / Suspend → Maßnahme prüfen → Spieler informieren → Incident Review. Rollback kann durch Migration oder Plattform eingeschränkt sein. Notfallbefugnisse vorab definieren; autorisierte Verantwortliche dürfen bei akuten Schäden sofort handeln.

### Neue Artefakte

| ID | Artefakt | Verantwortlich | Prozess |
|---|---|---|---|
| A-104 | Release Plan | Release Manager | P-010 |
| A-105 | Release Candidate Build | Build Engineer | P-010 |
| A-106 | Release Validation Report | QA Lead | P-010 |
| A-107 | Distribution Package | Release Manager | P-010 |
| A-108 | Release Manifest | Build Engineer | P-010 |
| A-109 | Store Listing | Marketing Manager | P-010 |
| A-110 | Marketing Asset Pack | Marketing Manager | P-010 |
| A-111 | Marketing & Communication Plan | Marketing Manager | P-010 |
| A-112 | Legal & Compliance Report | Legal & Compliance Specialist | P-010 |
| A-113 | Release Notes | Technical Writer | P-010 |
| A-114 | Support Knowledge Base | Support Specialist | P-010 |
| A-115 | Deployment Runbook | DevOps Engineer | P-010 |
| A-116 | Rollback & Recovery Plan | Technical Director | P-010 |
| A-117 | Launch Monitoring Report | DevOps Engineer | P-010 |
| A-118 | Release Decision Record | Producer | P-010 |
| A-119 | Incident Report | Zuständiger Fachverantwortlicher | P-010 |
| A-120 | Release Archive | Release Manager | P-010 |
| A-121 | Operational Handover Record | Producer | P-010 |

A-057 ist die übergeordnete Release-Planung; A-104 konkretisiert eine Veröffentlichung.

### Übergabe und Grundprinzipien

An P-011: Quellcode, Builds, Infrastruktur, bekannte Fehler und technische Schulden, FAQ und Kommunikation, Roadmap, Monitoring, Betriebsverfahren, Verantwortlichkeiten und Befugnisse. Qualitätsfreigabe vor Veröffentlichung, eindeutige Versionen, unveränderte geprüfte Builds, rechtliche Voraussetzungen, vorbereitete Notfallmaßnahmen, transparente Kommunikation, aktive Überwachung und vollständige Übergabe. Neue Rollen und Freigaben sind vorläufige Standards; Plattformen und Geschäftsmodelle projektabhängig.

### Referenz: 14. P-011 – Maintenance

**Ziel:** Qualität und Funktionsfähigkeit erhalten, bedarfsgerecht weiterentwickeln und Wissen studioübergreifend nutzbar machen. Operations, Support, Maintenance, Evolution und Knowledge Management sind die fünf Verantwortungsbereiche. Umfang und Dauer sind projektspezifisch; auch Offline-Spiele benötigen eine definierte Wartungsstrategie.

**Input:** A-005, A-013, A-023, A-025, A-049, A-056, A-081, A-086, A-101, A-108, A-113, A-114, A-115, A-116, A-117, A-119, A-120, A-121.

### Rollen

| ID | Rolle | Verantwortung |
|---|---|---|
| R-001 | Product Owner | Produktstrategie und Lebenszyklus |
| R-002 | Game Director | Inhaltliche Weiterentwicklung |
| R-005 | Producer | Wirtschaftliche und organisatorische Gesamtsteuerung |
| R-006 | Technical Director | Technische Nachhaltigkeit |
| R-009 | QA Lead | Qualität von Updates |
| R-012 | Software Engineer | Wartung und Weiterentwicklung |
| R-013 | DevOps Engineer | Infrastruktur und Deployment |
| R-014 | Security Engineer | Sicherheitsupdates |
| R-024 | Project Manager | Koordination |
| R-025 | Release Manager | Patches und Veröffentlichungen |
| R-027 | QA Tester | Nachtests und Regression |
| R-032 | Technical Writer | Dokumentation |
| R-037 | Community Manager | Spielerfeedback |
| R-038 | Legal & Compliance Specialist | Fortlaufende Compliance |
| R-039 | Support Specialist | Spielerunterstützung |
| R-040 | Operations Manager | Operative Betriebsverantwortung |
| R-041 | Knowledge Manager | Studioübergreifender Wissenstransfer |

### Gesamtprozess

Operational Handover → Monitoring, Spielerfeedback, Security und Produktanalyse parallel → Maintenance Triage → Hotfix, Patch, Update oder Expansion → Produktion und QA → Release → Ergebnisbewertung → erneute Triage. Bestehende Prozesse werden risikogerecht wiederverwendet.

### Produktlebenszyklus

| Phase | Schwerpunkt |
|---|---|
| Launch & Hypercare | Erhöhte Aufmerksamkeit und schnelle Reaktion |
| Active Development | Regelmäßige Updates und neue Inhalte |
| Active Maintenance | Stabilität, Fehlerbehebung, Kompatibilität |
| Limited Support | Ausgewählte Korrekturen und notwendige Sicherheitsupdates |
| End of Life | Geplantes Supportende und gegebenenfalls Dienstabschaltung |
| Archived | Nachvollziehbare Archivierung |

Nicht jedes Produkt durchläuft jede Phase.

### Änderungstypen und Prozessumfang

| Typ | Zweck / Beispiel |
|---|---|
| Hotfix | Dringende Korrektur, etwa Startabsturz |
| Patch | Reguläre Fehlerbehebung, etwa fehlerhafte Quest |
| Maintenance Update | Technische Pflege, etwa Bibliotheksupdate |
| Feature Update | Funktionale Erweiterung, etwa neuer Spielmodus |
| Content Update | Zusätzliche Inhalte, etwa Karten |
| DLC | Separat bereitgestellte Zusatzinhalte |
| Expansion | Umfangreiche Erweiterung, etwa neue Spielwelt |
| Major Release | Grundlegende Weiterentwicklung |

Typische Prozessauswahl: Hotfix P-008, P-009, P-010; Patch zusätzlich P-006; Feature Update P-002, P-004, P-005, P-006, P-008, P-009, P-010; Expansion gegebenenfalls P-001 bis P-010. Die Auswirkungsanalyse entscheidet, nicht die Tabelle.

### Support und Feedback

Support, Community, Rezensionen und zulässige Telemetrie → konsolidieren und Duplikate erkennen → Fehler ins Defect Register, Feature-Wünsche in den Feature Catalog, Bedienprobleme ins UX Review, Supportprobleme in die Knowledge Base → fachliche Bewertung nach Relevanz, Aufwand, Auswirkungen und Vision → priorisierte Maßnahmen. Feedback ist kein automatischer Entwicklungsauftrag; der Game Director schützt die Vision.

### Hotfix

Incident erfassen → Impact Analysis → gezielte Korrektur → Focused QA mit Nachtest und relevanter Regression → beschleunigte Freigabe → Deployment des geprüften Builds → Monitoring → Incident Review. Unbeteiligte Verbesserungen separat planen. Beschleunigung bedeutet keine ungeprüfte Freigabe; Notfallbefugnisse gemäß P-010.

### Technische Schulden

Architektur (Kopplung), Code (Duplikate), Tests (Abdeckung), Infrastruktur (Build-Systeme), Abhängigkeiten (Supportende), Dokumentation, Assets (Formate) und Performance erfassen. Nach Auswirkungen, Risiken und Behebungskosten bewerten; Technical Director und Producer bestimmen den Aufwand ohne pauschale Kapazitätsquote.

### Product Health – fiktives Dashboard

Version 1.4.2; crashfreie Sessions 99,8 %; offene Fehler 24; kritische Fehler 0; Supportanfragen 12; technische Schulden 18. Beispielverlauf M1–M6: Fehler 68/54/42/31/28/24; Support 95/62/39/28/19/12. Roadmap: 1.4.3 Maintenance Patch in Arbeit, 1.5.0 Content Update geplant, 2.0.0 Expansion in Prüfung. Wirtschaftlichkeit ebenfalls bewerten; Kennzahlen sind projektspezifisch.

### Studioübergreifender Wissenstransfer

Alle Projekte liefern Wissen an die Studio Knowledge Base und beziehen es daraus. Software Library (Module), Asset Library (Grafik, Audio, Modelle), Knowledge Library (Erfahrungen), Process Library (Workflows), Template Library (Vorlagen), Research Library (Untersuchungen, Benchmarks). Wiederverwendbar sind etwa Inventar- und Dialogsysteme, Logging, Shader, Animationen, Geräusche, Build-Pipelines, Tests, Design Patterns, Architekturentscheidungen, Fehlerursachen und Aufwandsschätzungen. Komponenten benötigen Verantwortliche, dokumentierte Schnittstellen, Versionen und geklärte Nutzungsrechte; keine ungeprüfte Übernahme.

### Kontinuierliche Verbesserung

Projekt durchführen → Retrospektive → konkrete Verbesserungsmaßnahmen → versionierte Studiostandards aktualisieren → im nächsten Projekt anwenden. Retrospektiven auch nach Meilensteinen und Vorfällen; Auswirkungen auf laufende Projekte prüfen.

### End-of-Life-Checkliste

- Vertragliche und rechtliche Verpflichtungen prüfen.
- Spieler rechtzeitig informieren.
- Auswirkungen auf erworbene Inhalte berücksichtigen.
- Offline-Nutzung nach Möglichkeit erhalten.
- Serverabschaltung und Datenhaltung planen.
- Personenbezogene Daten regelkonform behandeln.
- Quellcode, Assets und Builds archivieren.
- Abhängigkeiten und Nutzungsrechte dokumentieren.
- Wiederverwendbare Komponenten identifizieren.
- Abschließende Produktretrospektive durchführen.
- Verbleibende Verantwortlichkeiten festlegen.

Strategische Freigabe durch den Studioleiter; operative Vorbereitung und Durchführung durch das Studio.

### Neue Artefakte

| ID | Artefakt | Verantwortlich | Prozess |
|---|---|---|---|
| A-122 | Maintenance Plan | Operations Manager | P-011 |
| A-123 | Product Health Report | Operations Manager | P-011 |
| A-124 | Support Register | Support Specialist | P-011 |
| A-125 | Player Feedback Register | Community Manager | P-011 |
| A-126 | Technical Debt Register | Technical Director | P-011 |
| A-127 | Product Lifecycle Plan | Producer | P-011 |
| A-128 | Reusable Component Catalog | Knowledge Manager | P-011 |
| A-129 | Component Specification | Fachverantwortlicher | P-011 |
| A-130 | Project Retrospective | Producer | P-011 |
| A-131 | Studio Improvement Backlog | Knowledge Manager | P-011 |
| A-132 | End-of-Life Plan | Producer | P-011 |
| A-133 | Product Closure Record | Producer | P-011 |

### Quality Gates und Übergabe

Kein neues allgemeines Wartungsgate. Hotfix: risikogerecht verkürzte QG-011-Prüfung; Patch: QG-011 und Regression; Feature Update und Expansion: betroffene Gates erneut prüfen. Zwingende Kriterien bleiben verbindlich. End of Life nutzt die separate Abschlusscheckliste und strategische Freigabe, kein QG-012. Artefakte sind Informationstypen, keine Pflicht zu separaten Dateien. Neue Rollen und Verfahren bleiben Arbeitsentwürfe.

### Referenz: 15. Rollenkatalog

| ID | Rolle | Kernaufgabe |
|---|---|---|
| R-001 | Product Owner | Auftrag, Anforderungen, Rahmenbedingungen |
| R-002 | Game Director | Kreative Gesamtverantwortung, Vision, Konzeptfreigabe |
| R-003 | Game Designer | Spielkonzept, Mechaniken, Systeme, Inhalte |
| R-004 | Research Analyst | Markt-, Referenz- und Technologierecherche |
| R-005 | Producer | Planung, Koordination, Ressourcen, Aufwand, Machbarkeit |
| R-006 | Technical Director | Technische Gesamtverantwortung, Anforderungen, Machbarkeit und Freigabe |
| R-007 | Art Director | Kreative Anforderungen und Machbarkeit |
| R-008 | UX Designer | Bedienbarkeit und Spielerführung |
| R-009 | QA Lead | Konsistenz, Prüfbarkeit, Qualitätsrisiken |
| R-010 | Software Architect | Architektur, Technologieauswahl und ADR |
| R-011 | Technical Artist | Asset-Pipelines und Grafiktechnologien |
| R-012 | Software Engineer | Technische Machbarkeitsnachweise und Entwicklung |
| R-013 | DevOps Engineer | Entwicklungs-, Build- und Release-Umgebung |
| R-014 | Security Engineer | Sicherheit und technische Risiken |
| R-015 | Concept Artist | Visuelle Entwürfe |
| R-016 | Game Artist | Grafiken, Modelle und Texturen |
| R-017 | Animator | Bewegungen und Animationen |
| R-018 | Audio Director | Akustische Gesamtidentität |
| R-019 | Sound Designer | Geräusche und Soundeffekte |
| R-020 | Composer | Musik und musikalisches Konzept |
| R-021 | UI Designer | Visuelle Benutzeroberfläche |
| R-022 | Narrative Designer | Erzählung, Dialoge und Atmosphäre |
| R-023 | VFX Artist | Visuelle Effekte |
| R-024 | Project Manager | Operative Projektplanung und Koordination |
| R-025 | Release Manager | Release- und Integrationsplanung |
| R-026 | Level Designer | Spielräume und Levelgestaltung |
| R-027 | QA Tester | Funktionale und technische Tests |
| R-028 | Playtest Coordinator | Organisation und Auswertung von Spieltests |
| R-029 | Build Engineer | Build-Systeme und Integrationsprozesse |
| R-030 | Content Designer | Konkrete Spielinhalte |
| R-031 | Localization Specialist | Sprachversionen und kulturelle Anpassungen |
| R-032 | Technical Writer | Technische und produktbezogene Dokumentation |
| R-033 | Test Automation Engineer | Automatisierung von Tests |
| R-034 | Performance Engineer | Performance-Analyse |
| R-035 | Accessibility Specialist | Barrierefreiheit |
| R-036 | Marketing Manager | Vermarktung und Produktauftritt |
| R-037 | Community Manager | Spielerkommunikation |
| R-038 | Legal & Compliance Specialist | Rechtliche Anforderungen |
| R-039 | Support Specialist | Kundensupport |
| R-040 | Operations Manager | Operative Betriebsverantwortung |
| R-041 | Knowledge Manager | Studioübergreifender Wissenstransfer |

### Referenz: 16. Artefaktkatalog

| ID | Artefakt | Verantwortlich | Ursprung |
|---|---|---|---|
| A-001 | Game Brief | Game Director | P-001 |
| A-002 | Reference Analysis | Research Analyst | P-001 |
| A-003 | Market Analysis | Research Analyst | P-001 |
| A-004 | Game Vision Document | Game Director | P-001 |
| A-005 | Decision Log | Game Director | P-001, fortlaufend |
| A-006 | Game Design Document | Game Designer | P-002 |
| A-007 | Game Mechanics Catalog | Game Designer | P-002 |
| A-008 | Game Systems Catalog | Game Designer | P-002 |
| A-009 | Game Content Catalog | Game Designer | P-002 |
| A-010 | Player Experience Concept | UX Designer | P-002 |
| A-011 | Technical Requirements | Technical Director | P-002 |
| A-012 | Creative Requirements | Art Director | P-002 |
| A-013 | Risk Register | Producer | P-002, fortlaufend |
| A-014 | Feature Catalog | Game Designer | P-002 |
| A-015 | Feasibility Report | Producer | P-003 |
| A-016 | Technology Assessment | Technical Director | P-003 |
| A-017 | Technology Evaluation Matrix | Software Architect | P-003 |
| A-018 | Resource Assessment | Producer | P-003 |
| A-019 | Cost & Effort Estimate | Producer | P-003 |
| A-020 | Creative Feasibility Report | Art Director | P-003 |
| A-021 | Spike Specification | Fachverantwortlicher | P-003 |
| A-022 | Spike Result | Ausführender Mitarbeiter | P-003 |
| A-023 | License Register | Producer | P-003 |
| A-024 | Techstack Specification | Software Architect | P-004 |
| A-025 | Technical Design Document (TDD) | Software Architect | P-004 |
| A-026 | Architecture Decision Records (ADR) | Software Architect | P-004 |
| A-027 | Module & Interface Catalog | Software Architect | P-004 |
| A-028 | Development Standards | Technical Director | P-004 |
| A-029 | Development Environment Specification | DevOps Engineer | P-004 |
| A-030 | Asset Pipeline Specification | Technical Artist | P-004 |
| A-031 | Technical Test Strategy | QA Lead | P-004 |
| A-032 | Build & Deployment Concept | DevOps Engineer | P-004 |
| A-033 | Security Concept | Security Engineer | P-004 |
| A-034 | Technical Backlog | Technical Director | P-004 |
| A-035 | Art Bible | Art Director | P-005 |
| A-036 | Audio Bible | Audio Director | P-005 |
| A-037 | UI/UX Style Guide | UI Designer | P-005 |
| A-038 | Narrative Bible | Narrative Designer | P-005 |
| A-039 | Concept Art Collection | Concept Artist | P-005 |
| A-040 | Animation Specification | Animator | P-005 |
| A-041 | VFX Specification | VFX Artist | P-005 |
| A-042 | Asset Catalog | Art Director | P-005 |
| A-043 | Asset Specification | Fachverantwortlicher | P-005 |
| A-044 | Reference Asset Pack | Art Director | P-005 |
| A-045 | Creative Production Standards | Art Director | P-005 |
| A-046 | Creative Backlog | Art Director | P-005 |
| A-047 | Production Plan | Producer | P-006 |
| A-048 | Work Breakdown Structure | Project Manager | P-006 |
| A-049 | Project Backlog | Project Manager | P-006 |
| A-050 | Work Package Specification | Fachverantwortlicher | P-006 |
| A-051 | Task Specification | Fachverantwortlicher | P-006 |
| A-052 | Dependency Map | Project Manager | P-006 |
| A-053 | Competency Matrix | Producer | P-006 |
| A-054 | Team & Role Assignment | Producer | P-006 |
| A-055 | Capacity & Resource Plan | Producer | P-006 |
| A-056 | Project Roadmap | Producer | P-006 |
| A-057 | Milestone & Release Plan | Release Manager | P-006 |
| A-058 | Definition of Ready | Project Manager | P-006 |
| A-059 | Definition of Done | QA Lead | P-006 |
| A-060 | Quality Assurance Plan | QA Lead | P-006 |
| A-061 | Project Budget | Producer | P-006 |
| A-062 | Project Bootstrap Record | DevOps Engineer | P-007 |
| A-063 | Project Skeleton | Software Architect | P-007 |
| A-064 | Prototype Plan | Game Designer | P-007 |
| A-065 | Prototype Specification | Fachverantwortlicher | P-007 |
| A-066 | Prototype Build | Software Engineer | P-007 |
| A-067 | Prototype Evaluation Report | Game Designer | P-007 |
| A-068 | Playtest Plan | Playtest Coordinator | P-007 |
| A-069 | Playtest Report | Playtest Coordinator | P-007 |
| A-070 | Performance Benchmark Report | Technical Director | P-007 |
| A-071 | Vertical Slice Specification | Game Director | P-007 |
| A-072 | Vertical Slice Build | Release Manager | P-007 |
| A-073 | Vertical Slice Evaluation Report | Producer | P-007 |
| A-074 | Production Calibration Report | Producer | P-007 |
| A-075 | Production Status Report | Project Manager | P-008 |
| A-076 | Work Package Delivery Record | Ausführender Mitarbeiter | P-008 |
| A-077 | Review Record | Reviewer | P-008 |
| A-078 | Integration Record | Build Engineer | P-008 |
| A-079 | Development Build | Release Manager | P-008 |
| A-080 | Build & Test Report | Build Engineer | P-008 |
| A-081 | Defect Register | QA Lead | P-008 |
| A-082 | Change Request | Antragsteller | P-008 |
| A-083 | Impact Analysis | Fachverantwortlicher | P-008 |
| A-084 | Blocker Register | Project Manager | P-008 |
| A-085 | Production Metrics | Producer | P-008 |
| A-086 | Knowledge & Lessons Learned | Fachverantwortlicher | P-008 |
| A-087 | Localization Catalog | Localization Specialist | P-008 |
| A-088 | Alpha Build | Release Manager | P-008 |
| A-089 | Test Case Specification | QA Tester | P-009 |
| A-090 | Test Suite | Test Automation Engineer | P-009 |
| A-091 | Requirements Traceability Matrix | QA Lead | P-009 |
| A-092 | Test Execution Record | QA Tester | P-009 |
| A-093 | Defect Report | Fehlerentdecker | P-009 |
| A-094 | Regression Test Report | QA Lead | P-009 |
| A-095 | Compatibility Test Matrix | QA Lead | P-009 |
| A-096 | Accessibility Report | Accessibility Specialist | P-009 |
| A-097 | Security Test Report | Security Engineer | P-009 |
| A-098 | Balancing Report | Game Designer | P-009 |
| A-099 | Performance Optimization Report | Performance Engineer | P-009 |
| A-100 | Localization QA Report | Localization Specialist | P-009 |
| A-101 | Quality Metrics | QA Lead | P-009 |
| A-102 | Beta Build | Release Manager | P-009 |
| A-103 | Beta Evaluation Report | QA Lead | P-009 |

Pflichtstatus außerhalb P-001 noch nicht abschließend festgelegt; Spikes nur bei Bedarf. Vollständige Vorlagen folgen schrittweise.

| A-104 | Release Plan | Release Manager | P-010 |
| A-105 | Release Candidate Build | Build Engineer | P-010 |
| A-106 | Release Validation Report | QA Lead | P-010 |
| A-107 | Distribution Package | Release Manager | P-010 |
| A-108 | Release Manifest | Build Engineer | P-010 |
| A-109 | Store Listing | Marketing Manager | P-010 |
| A-110 | Marketing Asset Pack | Marketing Manager | P-010 |
| A-111 | Marketing & Communication Plan | Marketing Manager | P-010 |
| A-112 | Legal & Compliance Report | Legal & Compliance Specialist | P-010 |
| A-113 | Release Notes | Technical Writer | P-010 |
| A-114 | Support Knowledge Base | Support Specialist | P-010 |
| A-115 | Deployment Runbook | DevOps Engineer | P-010 |
| A-116 | Rollback & Recovery Plan | Technical Director | P-010 |
| A-117 | Launch Monitoring Report | DevOps Engineer | P-010 |
| A-118 | Release Decision Record | Producer | P-010 |
| A-119 | Incident Report | Zuständiger Fachverantwortlicher | P-010 |
| A-120 | Release Archive | Release Manager | P-010 |
| A-121 | Operational Handover Record | Producer | P-010 |
| A-122 | Maintenance Plan | Operations Manager | P-011 |
| A-123 | Product Health Report | Operations Manager | P-011 |
| A-124 | Support Register | Support Specialist | P-011 |
| A-125 | Player Feedback Register | Community Manager | P-011 |
| A-126 | Technical Debt Register | Technical Director | P-011 |
| A-127 | Product Lifecycle Plan | Producer | P-011 |
| A-128 | Reusable Component Catalog | Knowledge Manager | P-011 |
| A-129 | Component Specification | Fachverantwortlicher | P-011 |
| A-130 | Project Retrospective | Producer | P-011 |
| A-131 | Studio Improvement Backlog | Knowledge Manager | P-011 |
| A-132 | End-of-Life Plan | Producer | P-011 |
| A-133 | Product Closure Record | Producer | P-011 |

### Referenz: 17. Quality-Gate-Katalog

| ID | Gate | Prüft | Stand |
|---|---|---|---|
| QG-001 | Vision Review | Klarheit und Konsistenz | Ausgearbeitet |
| QG-002 | Concept Review | Schlüssigkeit des Konzepts | Ausgearbeitet |
| QG-003 | Feasibility Review | Realisierbarkeit | Ausgearbeitet |
| QG-004 | Technical Review | Techstack und Architektur | Ausgearbeitet |
| QG-005 | Creative Review | Visuelles und akustisches Konzept | Ausgearbeitet |
| QG-006 | Production Readiness | Entwicklungsbereitschaft | Ausgearbeitet |
| QG-007 | Prototype Review | Technische und spielerische Machbarkeit | Ausgearbeitet |
| QG-008 | Vertical Slice Review | Zusammenspiel aller Disziplinen | Ausgearbeitet |
| QG-009 | Alpha Review | Funktionsvollständigkeit | Ausgearbeitet |
| QG-010 | Beta Review | Stabilität und Qualität | Ausgearbeitet |
| QG-011 | Release Readiness | Veröffentlichungsreife | Ausgearbeitet |

### Referenz: 18. Fiktives Validierungsbeispiel: Worms

Spiritueller Nachfolger von Worms Armageddon als hypothetischer Auftrag, nicht als aktives Projekt. Eigenständige Marke, Figuren und Assets wären bei einer Veröffentlichung vorgesehen.

| Artefakt | Beispiel |
|---|---|
| Vision | Taktisches 2D-Artilleriespiel |
| Mechanik | Wind beeinflusst Projektile |
| System | Projektilphysik |
| Feature | Zerstörbares Gelände |
| Content | Waffen, Figuren, Karten |
| Technische Anforderung | Dynamisch veränderbare Kollisionsgeometrie |
| Kreative Anforderung | Darstellung dynamisch zerstörter Landschaften |
| Risiko | Performance bei Geländezerstörung |
| Spike | Nachweis ausreichender Performance dynamischer Geländezerstörung |

