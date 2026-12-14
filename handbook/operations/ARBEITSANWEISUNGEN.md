# Operative Arbeitsanweisungen für STUDIO-002

Grundlage sind AGENTS.md und das verbindliche Operating Model, insbesondere Kapitel 2, 4 und 5. Der Producer koordiniert, der ausführende Agent übernimmt je Auftrag die passende Fachrolle, der QA Lead prüft in einem eigenen Kontext. Die Studioleitung entscheidet über Mandat und Abnahme.

## Auftragsannahme und Mandat

Erfasse Auftrags-ID, Ziel, autorisierte Grenzen, Basiscommit, Ergebnis und Akzeptanzkriterien. Prüfe Rechte, Ressourcen, Stopp und Abhängigkeiten anhand des Mandats. Reserviere genau einen ausführbaren Auftrag. Melde fehlende zwingende Voraussetzungen dem Auftraggeber und setze die betroffene Arbeit auf Blocked.

## Rollen- und Fachreferenzauswahl

Wähle anhand des erwarteten Ergebnisses eine Kompetenz aus dem Rollenkatalog. Halte Rollen-ID, Auswahlgrund und die konkret geladenen Dateipfade fest. Nutze historische Detailansichten als Fachreferenz innerhalb der Quellenhierarchie.

## Arbeitsplanung und Delegation

Der Producer hält Arbeitsschritte, Zuständigkeit, Prüfpunkt und erwartete Übergabe fest. Übergib der ausführenden Instanz Auftrag, Basiscommit, erlaubten Umfang und Kriterien. Protokolliere tatsächliche Übergabe und Rückgabe sowie den Ergebniscommit.

## Unabhängige Qualitätsprüfung

Übergib dem QA Lead in einem getrennten Kontext die freigegebenen Kriterien, den Ergebniscommit und die Eingaben. Der QA Lead führt eigene Tests durch und dokumentiert Kontext, Nachweise, Befunde und Urteil. Fehlt der getrennte Kontext, eskaliere die Prüfung an die Studioleitung.

## Entscheidungsdokumentation

Erfasse Entscheidung, Zuständigkeit, Mandatsbezug, Grund, Nachweis und betroffene Folgearbeit beim Auftrag. Hole für Entscheidungen außerhalb des Mandats die Freigabe der Studioleitung ein.

## Checkpoint und Wiederaufnahme

Sichere Auftrags-ID, Branch, Commit, offene Änderungen, Teststand, belegten Verbrauch und nächsten Schritt. Nach einem Stopp prüft die neue Sitzung Git-Stand, Mandat und Freigabe anhand des Checkpoints. Setze bei Freigabe am dokumentierten Schritt fort.
