# Operative Arbeitsanweisungen

Grundlage sind AGENTS.md und das verbindliche Operating Model, insbesondere Kapitel 2, 4 und 5. Der Producer koordiniert, der ausführende Agent übernimmt je Auftrag die passende Fachrolle, der QA Lead prüft in einem eigenen Kontext. Die Studioleitung entscheidet über Mandat und Abnahme.

## Auftragsannahme und Mandat

Erfasse Auftrags-ID, Ziel, autorisierte Grenzen, Basiscommit, Ergebnis und Akzeptanzkriterien. Prüfe Rechte, Ressourcen, Stopp und Abhängigkeiten anhand des Mandats. Reserviere genau einen ausführbaren Auftrag. Melde fehlende zwingende Voraussetzungen dem Auftraggeber und setze die betroffene Arbeit auf Blocked.

Das Mandat kann lesende Git-Zugriffe auf die benötigten Repositorys autorisieren. Innerhalb dieses Umfangs sind etwa ls-remote, clone und fetch ohne erneute Einzelfreigabe zulässig. Prüfe Ziel und Umfang vor dem Zugriff. Push, Pull Request, Merge und andere externe Schreibaktionen benötigen jeweils ausdrückliche Freigabe. Ein menschlicher Stopp sperrt auch externe Lesezugriffe bis zur Wiederfreigabe.

## Rollen- und Fachreferenzauswahl

Wähle anhand des erwarteten Ergebnisses eine Kompetenz aus dem Rollenkatalog. Halte Rollen-ID, Auswahlgrund und die konkret geladenen Dateipfade fest. Nutze historische Detailansichten als Fachreferenz innerhalb der Quellenhierarchie.

Prüfe die Kernaufgabe im Profil und benenne die für das Ergebnis benötigte Informationsgruppe. Die Zuordnung zu einer Persona verleiht keine zusätzlichen Rechte.

## Arbeitsplanung und Delegation

Der Producer hält Arbeitsschritte, Zuständigkeit, Prüfpunkt und erwartete Übergabe fest. Übergib der ausführenden Instanz Auftrag, Basiscommit, erlaubten Umfang und Kriterien. Protokolliere tatsächliche Übergabe und Rückgabe sowie den Ergebniscommit.

Unterscheide Basis, tatsächlichen Übergabestand und Ergebniscommit. Vereinbare vorab den erlaubten Ausgabepfad und wer die Rückgabe integriert und committet. Halte den ausführenden Kontext und die tatsächliche Rückgabe fest.

## Unabhängige Qualitätsprüfung

Übergib dem QA Lead in einem getrennten Kontext die freigegebenen Kriterien, den Ergebniscommit und die Eingaben. Der QA Lead führt eigene Tests durch und dokumentiert Kontext, Nachweise, Befunde und Urteil. Fehlt der getrennte Kontext, eskaliere die Prüfung an die Studioleitung.

Prüfe die Abstammung der Commits, den vollständigen Diff ab Übergabestand und referenzierte Quellen im fixierten Ergebnis. Trenne eigene Beobachtungen von protokollierten Angaben zur Delegation. Ein wiederholter Liefercheck allein genügt nicht.

## Entscheidungsdokumentation

Erfasse Entscheidung, Zuständigkeit, Mandatsbezug, Grund, Nachweis und betroffene Folgearbeit beim Auftrag. Hole für Entscheidungen außerhalb des Mandats die Freigabe der Studioleitung ein.

Grenze die abgenommenen Fähigkeiten ein. Verweise bei Übernahme eines Nachweises auf Prüfstand, Kriterien und Einschränkungen. Halte technische Sperren und organisatorische Vereinbarungen getrennt fest.

## Checkpoint und Wiederaufnahme

Sichere Auftrags-ID, Branch, Commit, offene Änderungen, Teststand, belegten Verbrauch und nächsten Schritt. Nach einem Stopp prüft die neue Sitzung Git-Stand, Mandat und Freigabe anhand des Checkpoints. Setze bei Freigabe am dokumentierten Schritt fort.

Eine frische Codex-Sitzung kann ohne Arbeitskopie starten. Stelle bei autorisiertem Lesezugriff den benötigten Branch in einem freien Verzeichnis bereit. Vergleiche Branch, HEAD, Arbeitsbaum und Checkpoint mit der Übergabe. Ein Klon enthält keine ausschließlich lokal gesicherten Commits. Bei fehlendem Prüfstand oder unerwarteten Änderungen sichere den vorhandenen Stand und melde die Abweichung. Dokumentiere in STATE.md den aktuellen Schritt und wo der Stand verfügbar ist.
