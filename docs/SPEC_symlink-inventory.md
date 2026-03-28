---
Type: SPEC
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: SPEC_portable-symlink-manager.md
---

# SPEC: Symlink Inventory

> Zweck: Diese Spec definiert das minimale Inventarformat, das ein portabler `symlink-manager` für ein repo-basiertes KiloCode-Versioning-System lesen und prüfen können soll.

## 1. Ziel

Ein Symlink-Manager braucht eine fachliche Inventar-SSOT.

Diese Datei legt fest:

- welche Felder ein Inventar-Eintrag mindestens braucht
- wie Pfade interpretiert werden
- welche Link-Typen zulässig sind
- welche Teile Pflicht und welche optional sind

Damit wird das Inventar nicht nur implizit über Parser-Code definiert, sondern als verständliche Repo-Spezifikation.

## 2. Grundprinzip

Das Inventar beschreibt Verbindungen zwischen:

- einer versionierten Repo-Quelle
- und einem Live-Pfad, den das System lokal erwartet

Wichtig:

- Das Inventar ist die fachliche Liste der gewollten Verbindungen.
- Der Symlink-Manager ist nur das technische Ausführungswerkzeug.
- Das Tool soll das Inventar lesen, prüfen und darauf basierend Links herstellen oder reparieren.

## 3. Empfohlenes Dateiformat

Für v1 empfehle ich bewusst ein einfaches Markdown-Format.

Warum?

- leicht lesbar
- leicht reviewbar
- gut diffbar in Git
- auch ohne Tool direkt verständlich

Empfohlener Dateiname:

- `SYMLINKS.md`

Empfohlener Speicherort:

- Repo-Root

Das sollte aber keine harte Pflicht für jedes Tooling bleiben, sondern nur der Standard-Default.

## 4. Minimalstruktur eines Eintrags

Jeder Eintrag soll mindestens diese Felder enthalten:

- `Name`
- `SSOT`
- `Live-Pfad`
- `Type`

Optional:

- `Kind`
- `Scope`
- Gruppierung über Überschriften

## 5. Pflichtfelder

### `Name`

Menschenlesbarer Anzeigename des Eintrags.

Beispiel:

- `Codex Bootstrap`
- `Active Custom Modes`
- `Shared Rules`

### `SSOT`

Pfad zur versionierten Quelle im Repo.

Regel:

- standardmäßig relativ zum Repo-Root

Beispiel:

- `AGENTS/bootstrap/AGENTS.md`
- `IDE/kilocode/custom-modes/03_active/`
- `OPS/rules/shared/`

### `Live-Pfad`

Der lokale Zielpfad, an dem ein Tool oder System den Inhalt tatsächlich erwartet.

Beispiel:

- `C:\Users\terry\.codex\AGENTS.md`
- `C:\Users\terry\.kilocode\custom-modes`

### `Type`

Der erwartete Link-Typ.

Zulässige Werte für v1:

- `Datei-Symlink`
- `Directory-Symlink`
- `Junction`

## 6. Optionale Felder

### `Kind`

Fachliche Einordnung des Eintrags.

Beispiele:

- `Bootstrap`
- `Mode`
- `Rule`
- `MCP`

Wichtig:

- `Kind` hilft für UI und Übersicht
- ist aber nicht zwingend erforderlich, wenn ein Tool im Notfall Heuristiken oder einen neutralen Fallback nutzt

### `Scope`

Optionale Beschreibung der Geltung oder Reichweite.

Beispiele:

- `global`
- `projektlokal`
- `agent-spezifisch`

Für v1 reicht auch eine Darstellung über Überschriften.

## 7. Pfadlogik

### 7.1 `SSOT`

`SSOT` soll standardmäßig als relativer Pfad zum Repo-Root interpretiert werden.

Das macht das Inventar portabler und repo-tauglicher.

### 7.2 `Live-Pfad`

`Live-Pfad` ist ein echter Zielpfad im lokalen System.

Er darf deshalb absolut sein.

Eine portable Spec sollte hier keine künstliche Einschränkung erzwingen.

## 8. Empfohlene Markdown-Struktur

Ein einfaches v1-Format kann so aussehen:

```md
## Bootstrap

### Codex AGENTS

Kind: Bootstrap
SSOT: `AGENTS/bootstrap/AGENTS.md`
Live-Pfad: `C:\Users\example\.codex\AGENTS.md`
Type: Datei-Symlink

## Custom Modes

### Active Modes

Kind: Mode
SSOT: `custom-modes/03_active/`
Live-Pfad: `C:\Users\example\.kilocode\custom-modes`
Type: Directory-Symlink
```

Das ist absichtlich einfach gehalten:

- Überschriften strukturieren den Bereich
- Feldnamen bleiben klar und explizit
- jede Verbindung ist einzeln reviewbar

## 9. Parser-Erwartungen für v1

Ein portabler `symlink-manager` sollte für v1 mindestens Folgendes sicher lesen können:

- `##` als Bereichsüberschrift
- `###` als Eintragsname
- `Kind: ...` optional
- `SSOT: \`...\``
- `Live-Pfad: \`...\``
- `Type: ...`

Nicht zwingend für v1:

- komplexe Metadatenblöcke
- YAML-Frontmatter
- JSON-Varianten
- verschachtelte Sonderfälle

## 10. Was v1 bewusst nicht lösen muss

Nicht Teil des Mindestformats sind:

- automatische Inventar-Generierung
- harte Validierung von `Kind`
- plattformübergreifende Pfad-Normalisierung für Nicht-Windows-Systeme
- freie Alias-Namen für `Type`
- bidirektionale Synchronisierung zwischen Tool und Inventar

Das kann später ergänzt werden, gehört aber nicht zum Minimalstandard.

## 11. Empfehlung für das Versioning-System

Für das `kilocode-versioning-system` würde ich diesen Standard setzen:

- Default-Datei: `SYMLINKS.md`
- Standard-Speicherort: Repo-Root
- `SSOT` relativ zum Repo-Root
- `Live-Pfad` absolut
- `Type` aus einer kleinen, festen Liste
- `Kind` optional, aber empfohlen

Das ist einfach genug für Starter-Repos und stark genug für reale Nutzung.

## 12. Kurzfassung

> Ein portables Symlink-Inventar braucht nur wenige, klare Felder: Name, SSOT, Live-Pfad und Type. Als v1-Standard eignet sich ein leicht lesbares Markdown-Inventar `SYMLINKS.md`, in dem `SSOT` relativ zum Repo und `Live-Pfad` als echter Zielpfad geführt wird.
