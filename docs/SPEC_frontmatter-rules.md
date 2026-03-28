---
Type: SPEC
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: ../templates/TEMPLATE_frontmatter.md
---

# SPEC: Rule Frontmatter

> Zweck: Diese Spec definiert ein sinnvolles Frontmatter-Profil für Rules, Specs und Guides in einem repo-basierten KiloCode-Versioning-System.

## 1. Ziel

Diese Datei beantwortet zwei Fragen:

1. Wie sollte das Frontmatter für `RULE_`, `SPEC_` und `GUIDE_`-Dateien aussehen?
2. Welche unserer heutigen Angaben sind **1:1 übernehmbar** und welche sind eher **system- oder teamspezifisch**?

## 2. Kurzantwort zur Übernehmbarkeit

Nicht alles aus unserem aktuellen System ist 1:1 für andere Repos geeignet.

### 2.1 1:1 gut übernehmbar

Diese Felder sind aus meiner Sicht allgemein und repo-tauglich:

- `Type`
- `Category` (optional)
- `Domain`
- `Subdomain`
- `Date`
- `Version`
- `Status`
- `Author` (optional)
- `Reference` (optional)

### 2.2 Nur bedingt 1:1 übernehmbar

Diese Felder sind nützlich, aber nicht universell:

- `Maintainer`
- `Owner`
- `Project`
- `Created`
- `Editor`

Sie hängen davon ab, wie ein Team Verantwortlichkeit und Historie modelliert.

### 2.3 Nicht als generischer Default empfehlen

Diese Felder sind in unserem System sinnvoll, aber für Dritte nicht automatisch passend:

- `AppliesRepo`
- `AppliesPerformer`
- `AppliesTo`

Warum?

- Sie setzen ein bereits definiertes Scope-Modell voraus.
- Ohne dieses Modell wirken sie schnell wie interne Speziallogik.

Kurz:

- **für uns** können diese Felder valide sein
- **für ein drittverwendbares Starter-System** sollten sie eher als optionale Erweiterung dokumentiert werden, nicht als Pflichtkern

## 3. Empfohlenes portables Kernprofil

Für ein öffentliches oder drittverwendbares Repo empfehle ich für Rule-Dokumente dieses Kernprofil:

```yaml
---
Type: <RULE | SPEC | GUIDE>
Category: <optional, z. B. Frontmatter, Testing, Naming>
Domain: <z. B. OPS, IDE, Governance, Repository>
Subdomain: <z. B. Shared, KiloCode, Rules, Testing>
Date: <YYYY-MM-DD>
Version: <vX.Y>
Status: <DRAFT | ACTIVE | SSOT | DEPRECATED>
Author: <optional>
Reference: <optional>
---
```

Das ist der Kern, den andere aus meiner Sicht fast 1:1 übernehmen können.

## 4. Bedeutung der Kernfelder

### `Type`

Beschreibt die formale Dokumentart.

Typische Werte:

- `RULE`
- `SPEC`
- `GUIDE`

### `Category`

Optionales Themenfeld.

Hilfreich, wenn mehrere Dokumente aus demselben Bereich stammen, aber unterschiedliche fachliche Schwerpunkte haben.

Beispiele:

- `Frontmatter`
- `Naming`
- `Testing`
- `Governance`

### `Domain`

Beschreibt den größeren fachlichen oder organisatorischen Raum.

Beispiele:

- `OPS`
- `IDE`
- `Repository`
- `Agents`

### `Subdomain`

Feinere Einordnung innerhalb der Domain.

Beispiele:

- `Shared`
- `KiloCode`
- `Rules`
- `Testing`

### `Date`

Datum des aktuellen inhaltlichen Standes.

### `Version`

Version des Dokuments selbst.

### `Status`

Lebenszyklus oder normativer Status der Datei.

Typische Werte:

- `DRAFT`
- `ACTIVE`
- `SSOT`
- `DEPRECATED`

### `Author`

Optionaler Ersteller oder initialer Bearbeiter.

### `Reference`

Optionale Referenz auf:

- gekoppelte Dateien
- ersetzte Dateien
- übergeordnete Spezifikationen

## 5. Empfohlene Feldreihenfolge

Für Rules, Specs und Guides empfehle ich diese Reihenfolge:

1. `Type`
2. `Category` (wenn verwendet)
3. `Domain`
4. `Subdomain`
5. `Date`
6. `Version`
7. `Status`
8. `Author` (optional)
9. `Reference` (optional)

Diese Reihenfolge ist gut, weil sie von Identität über Lebenszyklus zu Verantwortung und Referenz führt.

## 6. Erweiterungen für Teams mit Scope-Modell

Wenn ein Team bereits ein klares Geltungsmodell hat, kann das Frontmatter um Scope-Felder erweitert werden:

```yaml
AppliesRepo: <optional>
AppliesPerformer: <optional>
AppliesTo: <optional>
```

Das ist aber nur dann sinnvoll, wenn:

- die Begriffe definiert sind
- ihre Semantik stabil ist
- das Repo diese Logik systemweit konsistent nutzt

Ohne diese Voraussetzungen sollten diese Felder nicht als Pflicht eingeführt werden.

## 7. Erweiterungen für teamspezifische Verantwortung

Optional möglich sind:

```yaml
Maintainer: <optional>
Owner: <optional>
Project: <optional>
Editor: <optional>
Created: <optional>
```

Diese Felder sind eher Organisationsentscheidungen als allgemeine Frontmatter-Basis.

## 8. Bewertung unseres aktuellen Systems

Unsere vorhandenen Rule-Frontmatter-Muster sind grundsätzlich gut, aber nicht vollständig generisch.

### 8.1 Stark

Gut übertragbar sind bei uns:

- klare Typen (`RULE`, `SPEC`, `GUIDE`)
- konsistente Lebenszyklusfelder
- optional `Author`
- optional `Reference`
- teils `Category`

### 8.2 Zu intern für 1:1-Default

Nicht ideal als allgemeiner Standard für Dritte:

- `AppliesRepo`
- `AppliesPerformer`
- `AppliesTo`

Diese Felder sind kein Problem, aber sie setzen schon ein internes Governance-System voraus.

### 8.3 Fazit

Unsere Angaben sind **nicht komplett 1:1 als Fremdstandard übernehmbar**.

Aber:

- der **Kern** ist sehr gut übernehmbar
- die **Scope-Felder** sollten als optionale Erweiterung behandelt werden

## 9. Empfohlenes Beispiel für eine portable Rule

```yaml
---
Type: RULE
Category: Testing
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: ACTIVE
Author: Clark
Reference: GUIDE_testing.md
---
```

## 10. Empfohlenes Beispiel für eine erweiterte interne Rule

```yaml
---
Type: RULE
Category: Naming
Domain: OPS
Subdomain: Shared
AppliesRepo: global
AppliesPerformer: all
AppliesTo: all
Date: 2026-03-28
Version: v1.0
Status: SSOT
Author: Cloey
Reference: SPEC_frontmatter-basics.md
---
```

## 11. Empfehlung für das Versioning-System

Für das `kilocode-versioning-system` selbst würde ich deshalb so vorgehen:

- nach außen das **portable Kernprofil** als Standard dokumentieren
- unsere **internen Scope-Felder** als optionale Zusatzschicht erklären

Das ist sauberer, weil Dritte dann nicht erst unser ganzes Governance-Modell übernehmen müssen.

## 12. Kurzfassung

> Ja, wir haben bereits brauchbare Frontmatter-Bausteine. Der generische Kern unserer Rule-Metadaten ist gut 1:1 übernehmbar. Unsere Scope-Felder (`AppliesRepo`, `AppliesPerformer`, `AppliesTo`) sind dagegen eher interne Erweiterungen und sollten für Dritte nicht als Pflicht-Default verkauft werden.
