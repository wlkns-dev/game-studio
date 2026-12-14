# groups – Informationsmodell

> Übernommene Detailansicht v0.17.1. Bei Widerspruch gilt der Pilotstandard; historische Gates sind keine zusätzlichen Freigaben.

Eine Information hat genau eine führende Quelle; Sichten und Berichte werden daraus abgeleitet. IDs bleiben referenzierbar. Pflichtinformationen werden nach Phase und Risiko fällig, nicht alle bei Projektstart. Jede Gruppe hat einen Eigentümer und einen Abnehmer; konkrete Formate sind frei. Kontextpakete enthalten nur relevante, versionierte Informationen und offene Entscheidungen. Geheimnisse nicht in Aufträgen oder Logs ablegen.

| Profil   | Auslöser                                                     | Mindestumfang                                                                                                                                                         |
|----------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Lean     | Begrenzter Scope, wenige Abhängigkeiten, geringe Risiken     | Pflichtumfang gemäß Lean-Spalte in Kapitel 9; nur G4 und G5 dürfen in einer Prüfung kombiniert werden, beide Kriterienblöcke bleiben erhalten. G2 bleibt eigenständig |
| Standard | Mehrere Systeme, Assets und parallele Stränge                | Alle anwendbaren Kerngruppen, sechs Gates, definierte Schnittstellen, unabhängige Reviews                                                                             |
| Complex  | Hohe Integrations-, Betriebs-, Rechts- oder Plattformrisiken | Standard plus Team-/Schnittstellenplanung, detaillierte Nachweise und passende Fachmodule                                                                             |

Producer schlägt Profil vor, Studioleiter bestätigt im Mandat; bei wachsendem Risiko neu einstufen. Kein Profil garantiert Machbarkeit mit zwei Menschen. Kapazität wird anhand tatsächlich abgenommener Ergebnisse kalibriert.

<div class="cards">

<span class="small">I-01</span>

### [Vision & Mandat <span class="arrow">↗</span>](../information/I-01.md)

Core

Lean: Pflicht

Eigentümer: Studioleiter

<span class="small">I-02</span>

### [Entscheidungen <span class="arrow">↗</span>](../information/I-02.md)

Core

Lean: Notiz genügt

Eigentümer: Producer

<span class="small">I-03</span>

### [Spieldesign <span class="arrow">↗</span>](../information/I-03.md)

Core

Lean: Notiz genügt

Eigentümer: Game Director

<span class="small">I-04</span>

### [Backlog <span class="arrow">↗</span>](../information/I-04.md)

Core

Lean: Pflicht

Eigentümer: Producer

<span class="small">I-05</span>

### [Risiken <span class="arrow">↗</span>](../information/I-05.md)

Core

Lean: Notiz genügt

Eigentümer: Producer

<span class="small">I-06</span>

### [Machbarkeit <span class="arrow">↗</span>](../information/I-06.md)

Core

Lean: Notiz genügt

Eigentümer: Producer

<span class="small">I-07</span>

### [Technisches Design <span class="arrow">↗</span>](../information/I-07.md)

Core

Lean: Notiz genügt

Eigentümer: Technical Director

<span class="small">I-08</span>

### [Kreativleitfaden <span class="arrow">↗</span>](../information/I-08.md)

Core

Lean: Notiz genügt

Eigentümer: Art Director

<span class="small">I-09</span>

### [Asset-Liste <span class="arrow">↗</span>](../information/I-09.md)

Bedingt: Assets

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Art Director

<span class="small">I-10</span>

### [Plan & Budget <span class="arrow">↗</span>](../information/I-10.md)

Core

Lean: Pflicht

Eigentümer: Producer

<span class="small">I-11</span>

### [Dashboard <span class="arrow">↗</span>](../information/I-11.md)

Core

Lean: Notiz genügt

Eigentümer: Producer

<span class="small">I-12</span>

### [QA & Tests <span class="arrow">↗</span>](../information/I-12.md)

Core

Lean: Pflicht

Eigentümer: QA Lead

<span class="small">I-13</span>

### [Fehlerregister <span class="arrow">↗</span>](../information/I-13.md)

Core

Lean: Notiz genügt

Eigentümer: QA Lead

<span class="small">I-14</span>

### [Build-/Testdaten <span class="arrow">↗</span>](../information/I-14.md)

Core

Lean: Pflicht

Eigentümer: Build Engineer

<span class="small">I-15</span>

### [Experimente <span class="arrow">↗</span>](../information/I-15.md)

Core

Lean: Notiz genügt

Eigentümer: Game Director

<span class="small">I-16</span>

### [Prüfergebnisse <span class="arrow">↗</span>](../information/I-16.md)

Core

Lean: Notiz genügt

Eigentümer: QA Lead

<span class="small">I-17</span>

### [Rechte & Compliance <span class="arrow">↗</span>](../information/I-17.md)

Core

Lean: Pflicht

Eigentümer: Producer

<span class="small">I-18</span>

### [Release & Betrieb <span class="arrow">↗</span>](../information/I-18.md)

Bedingt: Veröffentlichung

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Release Manager

<span class="small">I-19</span>

### [Recherche <span class="arrow">↗</span>](../information/I-19.md)

Optional: Erkenntnisbedarf

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Research Analyst

<span class="small">I-20</span>

### [Narrative <span class="arrow">↗</span>](../information/I-20.md)

Bedingt: Story

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Narrative Designer

<span class="small">I-21</span>

### [Animation/VFX <span class="arrow">↗</span>](../information/I-21.md)

Bedingt: komplexe Assets

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Art Director

<span class="small">I-22</span>

### [Lokalisierung <span class="arrow">↗</span>](../information/I-22.md)

Bedingt: Sprachversionen

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Localization Specialist

<span class="small">I-23</span>

### [Security <span class="arrow">↗</span>](../information/I-23.md)

Bedingt: Risiko/Daten/Online

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Technical Director

<span class="small">I-24</span>

### [Kompatibilität/Accessibility <span class="arrow">↗</span>](../information/I-24.md)

Bedingt: Plattform/Anforderungen

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: QA Lead

<span class="small">I-25</span>

### [Performance <span class="arrow">↗</span>](../information/I-25.md)

Bedingt: Leistungsrisiko

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Technical Director

<span class="small">I-26</span>

### [Balancing <span class="arrow">↗</span>](../information/I-26.md)

Bedingt: Balancingbedarf

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Game Designer

<span class="small">I-27</span>

### [Traceability <span class="arrow">↗</span>](../information/I-27.md)

Bedingt: Nachweispflicht/Komplexität

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: QA Lead

<span class="small">I-28</span>

### [Marketing <span class="arrow">↗</span>](../information/I-28.md)

Bedingt: öffentliche Vermarktung

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Marketing Manager

<span class="small">I-29</span>

### [Wartung <span class="arrow">↗</span>](../information/I-29.md)

Bedingt: Support/Betrieb

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Operations Manager

<span class="small">I-30</span>

### [Produktende <span class="arrow">↗</span>](../information/I-30.md)

Bedingt: EOL

Lean: Nur bei Auslöser; sonst entfällt

Eigentümer: Producer

<span class="small">I-31</span>

### [Studiostandards & Wissen <span class="arrow">↗</span>](../information/I-31.md)

Studio

Lean: Studioquelle nutzen

Eigentümer: Knowledge Manager

<span class="small">I-32</span>

### [Projektcode <span class="arrow">↗</span>](../information/I-32.md)

Core: Repository, kein Dokument

Lean: Pflicht

Eigentümer: Technical Director

</div>
