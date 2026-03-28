---
Type: TEMPLATE
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: ../docs/SPEC_frontmatter-modes.md, ../docs/SPEC_frontmatter-rules.md
---

# TEMPLATE: Frontmatter

> Zweck: Kompakter Frontmatter-Einstieg für das `kilocode-core-system`. Diese Datei ersetzt nicht die spezifischen Specs, sondern fasst den portablen Kern zusammen.

## 1. Mode-Minimum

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

Optionales Upgrade:

```yaml
Performer: <nur zusammen mit Model>
Model: <nur zusammen mit Performer>
Created: <optional>
Editor: <optional>
```

## 2. Rule-/Spec-/Guide-Minimum

```yaml
---
Type: <RULE | SPEC | GUIDE>
Category: <optional>
Domain: <bereich>
Subdomain: <unterbereich>
Date: <YYYY-MM-DD>
Version: <vX.Y>
Status: <DRAFT | ACTIVE | SSOT | DEPRECATED>
Author: <optional>
Reference: <optional>
---
```

## 3. Wichtige Logik

- `Mode` beschreibt die fachliche Identität eines Modes
- `Performer` beschreibt den technischen Erzeuger
- `Model` beschreibt das konkret genutzte Modell
- `Platform` ist optional, aber sinnvoll bei mehreren Zielplattformen

## 4. Vertiefung

- `../docs/SPEC_frontmatter-modes.md`
- `../docs/SPEC_frontmatter-rules.md`
