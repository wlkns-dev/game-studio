# validation – Steuerung & Pilotvalidierung

> Übernommene Detailansicht v0.17.1. Bei Widerspruch gilt der Pilotstandard; historische Gates sind keine zusätzlichen Freigaben.

Dashboard aus führenden Daten: abgenommene Ergebnisse, menschliche Minuten, autonome Abschlussquote, Erstabnahmequote, Wiedereröffnungsquote, Eskalationen, Blocker, Build-Stabilität, Ressourcenverbrauch und Restkosten. Autonome Quote = ohne menschliche Einzelentscheidung abgenommene Aufträge / alle abgenommenen Aufträge; Erstabnahme = ohne Nacharbeit abgenommene / erstmals geprüfte Aufträge. Wiedereröffnungsquote = nach Abnahme wiedereröffnete Aufträge / abgenommene Aufträge derselben Beobachtungskohorte. Keine Zielwerte ohne Messbasis. Keine Belohnung bloßer Aktivität.

| Belastungstest (Planspiel)     | Erwartete Entscheidung                                               | Status                            |
|--------------------------------|----------------------------------------------------------------------|-----------------------------------|
| Kernprototyp verfehlt Schwelle | G2 Rework innerhalb Budget, danach Pivot/Stop durch E4               | Regel definiert, nicht ausgeführt |
| Budgetprognose +25 %           | Producer streicht Kann/Soll, E4 bei verbleibender Überschreitung     | Regel definiert, nicht ausgeführt |
| Technical Director fällt aus   | Stand sichern, qualifizierte Vertretung, betroffene Arbeit pausieren | Regel definiert, nicht ausgeführt |
| Design/Technik-Konflikt        | Producer entscheidet innerhalb Mandat; Muss-Grenzen geschützt        | Regel definiert, nicht ausgeführt |
| S1 vor Release                 | G6 blockiert, neuer RC nach Fix und Retest                           | Regel definiert, nicht ausgeführt |
| Zwei Projekte konkurrieren     | Portfolio-Priorität, Kapazitätsentscheidung E4                       | Regel definiert, nicht ausgeführt |
| Mensch stoppt Arbeit           | Keine neuen Aktionen, sicherer Checkpoint, explizite Wiederfreigabe  | Regel definiert, nicht ausgeführt |

Praktische Erprobung: zunächst kleines Offline-Spiel mit Lean-Profil; danach komplexeres Online-Szenario als Planspiel. Vor Start Mandat mit realen Grenzen ausfüllen. Ergebnisse, menschliche Zeit, Kosten, Fehlversuche, unabhängige Reviews und Wiederaufnahme protokollieren. v1.0 erst nach tatsächlichem Kleinstspiel, dokumentiertem Review und behobenen kritischen Befunden. Worms bleibt ein fiktives Beispiel, kein Entwicklungsauftrag.
