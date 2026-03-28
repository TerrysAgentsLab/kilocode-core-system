---
Type: SPEC
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: ../templates/TEMPLATE_frontmatter.md
---

# SPEC: Mode Frontmatter

> Zweck: Diese Spec definiert ein sinnvolles Frontmatter-Profil für versionierte Mode-Dateien in einem repo-basierten KiloCode-Versioning-System.

## 1. Ziel

Diese Datei soll klären:

- wie das Frontmatter eines Modes sinnvoll aussieht
- welche Felder allgemein portabel sind
- welche Felder eher zu unserem internen System gehören
- wie `Platform` behandelt werden sollte, wenn jemand mit mehreren Zielplattformen arbeitet

## 2. Kurzantwort zur Übernehmbarkeit

Für Mode-Dateien ist unser bestehendes Muster bereits relativ gut.

Aber auch hier gilt:

- ein Teil ist allgemein gut übernehmbar
- ein Teil ist organisations- oder systemabhängig

## 3. Portables Kernprofil für Modes

Für ein drittverwendbares Repo empfehle ich dieses Kernprofil:

```yaml
---
Type: CUSTOM-MODE
Domain: <bereich>
Subdomain: <optional>
Mode: <mode-name>
Version: <vX.Y>
Status: <DRAFT | ACTIVE | DEPRECATED>
Date: <YYYY-MM-DD>
Creator: <wer hat den Mode erstellt>
Platform: <optional>
---
```

Dieses Profil ist klein, aber bereits gut nutzbar.

## 4. Empfohlenes erweitertes Profil

Wenn ein Team zusätzlich Erzeuger-Traceability und Modellbezug sauber pflegen will, empfehle ich dieses erweiterte Profil:

```yaml
---
Type: CUSTOM-MODE
Domain: <bereich>
Subdomain: <optional>
Mode: <mode-name>
Performer: <ausführbarer System-Performer>
Model: <konkret genutztes Modell>
Version: <vX.Y>
Status: <DRAFT | ACTIVE | DEPRECATED>
Platform: <optional>
Created: <optional, YYYY-MM-DD>
Date: <YYYY-MM-DD>
Creator: <wer hat den Mode erstellt>
Editor: <optional>
---
```

Das liegt sehr nah an unserem aktuellen Stand und ist für ambitionierte Repos gut geeignet.

## 5. Bedeutung der Kernfelder

### `Type`

Für Mode-Dateien:

- `CUSTOM-MODE`

### `Domain`

Fachlicher oder funktionaler Bereich des Modes.

Beispiele:

- `engineering`
- `governance`
- `creative`
- `special-ops`

### `Subdomain`

Optionale Feingliederung.

Beispiele:

- `analysis`
- `testing`
- `music`
- `book`

### `Mode`

Eindeutiger Name des Modes selbst.

Das ist die fachliche Identität der Datei.

### `Version`

Version der Mode-Datei.

### `Status`

Inhaltlicher Status des Modes.

Typische Werte:

- `DRAFT`
- `ACTIVE`
- `DEPRECATED`

### `Date`

Datum des aktuellen inhaltlichen Standes.

### `Creator`

Menschenlesbare Angabe, wer den Mode erstellt oder maßgeblich aufgebaut hat.

## 6. Erweiterungsfelder

### `Performer`

Technischer Erzeuger auf Systemebene.

Wichtig:

- hier gehört nur ein tatsächlich ausführbarer System-Performer hinein
- nicht eine lose Personen- oder Teamangabe

### `Model`

Konkretes Modell, mit dem der Mode erzeugt oder überarbeitet wurde.

### `Created`

Optionales Erstellungsdatum, wenn ein Team das zusätzlich zu Git festhalten möchte.

### `Editor`

Optionaler letzter Bearbeiter.

## 7. Wie mit `Platform` umgehen?

`Platform` ist aus meiner Sicht **optional**, aber sehr sinnvoll, wenn ein Repo mit mehr als einer Zielplattform arbeitet.

### 7.1 Wann `Platform` sinnvoll ist

Wenn Modes für unterschiedliche Umgebungen gedacht sind, zum Beispiel:

- nur KiloCode
- nur ChatGPT
- beide

Dann hilft `Platform`, weil es sofort klärt:

- wo der Mode gedacht ist
- welche Runtime oder welches Zielsystem gemeint ist

### 7.2 Wann `Platform` weggelassen werden kann

Wenn ein Repo ausschließlich für eine einzige Plattform gebaut ist, kann `Platform` auch weggelassen werden.

Beispiel:

- reines KiloCode-Repo

Dann ist das Feld fachlich oft redundant.

### 7.3 Empfehlung

Meine Empfehlung:

- **optional im Kernprofil**
- **empfohlen**, sobald mehrere Plattformen im Spiel sind

Gute Werte wären zum Beispiel:

- `KiloCode`
- `ChatGPT`
- `beide`

## 8. Was ist gut 1:1 übernehmbar?

Aus unserem Mode-Frontmatter sind aus meiner Sicht gut übernehmbar:

- `Type`
- `Domain`
- `Subdomain`
- `Mode`
- `Version`
- `Status`
- `Date`
- `Creator`
- `Platform` optional

## 9. Was ist nur bedingt 1:1 übernehmbar?

Nur bedingt allgemein sind:

- `Performer`
- `Model`
- `Created`
- `Editor`

Diese Felder sind stark, wenn man gezielte Traceability will.

Aber:

- nicht jedes Dritt-Repo braucht diese Tiefe

## 10. Was ich für Dritte empfehlen würde

Für ein Starter-Repo würde ich:

- das **kleine Kernprofil** als Mindeststandard nehmen
- `Platform` optional halten
- `Performer` + `Model` als empfohlenes Upgrade dokumentieren

So bleibt das System:

- einfach genug für kleine Repos
- stark genug für anspruchsvollere Teams

## 11. Portables Beispiel

```yaml
---
Type: CUSTOM-MODE
Domain: engineering
Subdomain: analysis
Mode: architect-archie
Version: v1.0
Status: ACTIVE
Date: 2026-03-28
Creator: Terry & Clark
Platform: KiloCode
---
```

## 12. Erweitertes Beispiel

```yaml
---
Type: CUSTOM-MODE
Domain: engineering
Subdomain: analysis
Mode: architect-archie
Performer: clark
Model: gpt-5.4
Version: v1.0
Status: ACTIVE
Platform: KiloCode
Created: 2026-03-20
Date: 2026-03-28
Creator: Terry & Clark
Editor: Clark
---
```

## 13. Kurzfassung

> Ja, auch für Modes haben wir bereits ein brauchbares Muster. Der portable Kern ist gut übernehmbar. `Platform` sollte optional bleiben, ist aber sehr sinnvoll, sobald ein Repo mit mehreren Zielplattformen arbeitet. `Performer` und `Model` sind ein starkes, aber nicht zwingendes Upgrade für Teams, die technische Traceability mitführen wollen.
