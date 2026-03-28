---
Type: README
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: BLUEPRINT_kilocode-versioning-system.md
---

# Repo Structure

> Zweck: Diese Datei erklärt Dritten die empfohlene Ordner- und Artefaktstruktur eines repo-basierten KiloCode-Versioning-Systems.

## 1. Grundidee

Die Struktur trennt bewusst zwischen:

- **kanonischen Quellen**
- **Runtime-Artefakten**
- **Tests und Reviews**
- **optionalen Betriebswerkzeugen**
- **Dokumentation und Governance**

Dadurch wird klar:

- wo Modes geschrieben werden
- wo KiloCode-konforme Exportdateien liegen
- wo getestet wird
- wo Regeln und Templates des Systems liegen

## 2. Empfohlene Zielstruktur

```text
repo-root/
  README.md
  LICENSE
  SYMLINKS.md

  docs/
    BLUEPRINT_kilocode-versioning-system.md
    README_getting-started.md
    README_repo-structure.md
    ISSUE_known-gaps.md

  custom-modes/
    01_draft/
    02_dev/
    03_active/
    99_inactive/

  runtime/
    custom_modes.yaml
    projects/
      example-project/.kilocodemodes

  templates/
    TEMPLATE_custom-mode.md
    TEMPLATE_frontmatter.md
    TEMPLATE_rule.md

  guides/
    GUIDE_mode-lifecycle.md
    GUIDE_export-process.md
    GUIDE_testing.md

  lab/
    00_tests/
    01_results/
    02_reviews/

  tools/
    exporter/
    validators/
    patchers/
    symlink-manager/

  references/
    KNOW_kilocode-gaps.md
    KNOW_kilocode-user-needs.md
```

## 3. Bedeutung der Hauptordner

### `docs/`

Hier liegen die erklärenden Dachdokumente für Dritte.

Typische Inhalte:

- Überblick über das System
- Repo-Struktur
- Einstieg
- bekannte Grenzen

Dieser Bereich beantwortet die Frage:

> Was ist dieses Repo und wie soll man es lesen?

### `custom-modes/`

Hier liegen die kanonischen Mode-Dateien als Markdown.

Das ist der wichtigste Autorenbereich des Systems.

Die Unterordner bilden den Lifecycle ab:

- `01_draft`
  - neue, ungeprüfte oder noch unfertige Kandidaten
- `02_dev`
  - aktiv bearbeitete Kandidaten
- `03_active`
  - freigegebene, produktive Modes
- `99_inactive`
  - bewusst stillgelegte oder archivierte Modes

Dieser Bereich beantwortet die Frage:

> Wo liegt die fachliche Wahrheit eines Modes?

### `runtime/`

Hier liegen die von KiloCode direkt nutzbaren Zielartefakte.

Typische Inhalte:

- `custom_modes.yaml`
- projektlokale `.kilocodemodes`

Wichtig:

- Dieser Bereich ist Runtime-orientiert.
- Er ist nicht die primäre Autorenquelle.

Dieser Bereich beantwortet die Frage:

> Welche Dateien konsumiert KiloCode tatsächlich?

### `templates/`

Hier liegen die verbindlichen oder empfohlenen Vorlagen für neue Artefakte.

Typische Inhalte:

- Frontmatter-Template
- komplettes Custom-Mode-Template
- Rule-/Spec-Template

Dieser Bereich beantwortet die Frage:

> Wie muss eine neue Datei strukturiert sein?

### `guides/`

Hier liegen prozessuale Anleitungen.

Typische Inhalte:

- Lifecycle-Guide
- Export-Guide
- Test-Guide

Wichtig:

- Guides erklären das Vorgehen
- sie sind nicht automatisch die fachliche SSOT einer Datei

Dieser Bereich beantwortet die Frage:

> Wie arbeiten wir mit dem System?

### `lab/`

Hier liegen Tests, Ergebnisse und Reviews.

Typische Inhalte:

- standardisierte Testbriefings
- Testresultate
- Vergleichs- und Review-Dateien

Das Lab ist der Qualitätsbereich des Systems.

Dieser Bereich beantwortet die Frage:

> Wie prüfen wir, ob ein Mode gut ist?

### `tools/`

Hier liegen technische Hilfswerkzeuge rund um Export, Prüfung und Runtime-Pflege.

Typische Inhalte:

- Symlink-Manager
- Exporter
- Validatoren
- Patch-/Deployment-Helfer

Dieser Bereich beantwortet die Frage:

> Welche technische Betriebsinfrastruktur unterstützt das System?

### `SYMLINKS.md`

Hier liegt das fachliche Inventar der gewollten Verbindungen zwischen Repo-Quelle und Live-Pfad.

Wichtig:

- diese Datei ist die Inventar-SSOT
- der `symlink-manager` ist das technische Werkzeug dazu

Dieser Bereich beantwortet die Frage:

> Welche Verbindungen zwischen SSOT und Live-System sollen überhaupt existieren?

### `references/`

Hier liegen Kontext- und Wissensdateien.

Typische Inhalte:

- bekannte Produktgrenzen
- User-Bedarf
- externe oder interne Erkenntnisse

Dieser Bereich beantwortet die Frage:

> Welcher Kontext erklärt, warum das System so aufgebaut ist?

## 4. Was gehört wohin?

### Neue Mode-Datei

Immer nach:

- `custom-modes/01_draft/`
- oder `custom-modes/02_dev/`
- oder `custom-modes/03_active/`

Je nach Lifecycle-Zustand.

### Exportierte KiloCode-Datei

Immer nach:

- `runtime/`

Beispiel:

- `runtime/custom_modes.yaml`

### Symlink-Inventar

Immer nach:

- Repo-Root als `SYMLINKS.md`

### Testbriefing

Immer nach:

- `lab/00_tests/`

### Testergebnis

Immer nach:

- `lab/01_results/`

### Review oder Bewertung

Immer nach:

- `lab/02_reviews/`

### Export-, Prüf- oder Patch-Script

Immer nach:

- `tools/`

### Struktur- oder Einstiegsdokument

Immer nach:

- `docs/`

## 5. Was sollte nicht vermischt werden?

Diese Trennungen sind wichtig:

- **keine** kanonischen Mode-Quellen direkt in `runtime/`
- **keine** Testergebnisse direkt in `custom-modes/`
- **keine** Betriebs-Tools direkt in `docs/`
- **keine** Templates zwischen aktive Modes mischen
- **keine** Knowledge-Dateien als operative Runtime-Dateien missbrauchen
- **keine** beliebigen Komfort-Tools automatisch als Teil des Versionierungssystems ausgeben

Wenn diese Grenzen unscharf werden, verliert das System schnell seine Lesbarkeit.

## 6. Minimalstruktur für kleine Repos

Für ein kleines, öffentliches Starter-Repo reicht notfalls auch diese reduzierte Form:

```text
repo-root/
  README.md
  docs/
  custom-modes/
  runtime/
  templates/
```

Sobald aber mehrere Modes, Tests oder Teamarbeit dazukommen, lohnt sich die größere Struktur fast immer.

## 7. Entscheidungsregel für neue Ordner

Wenn ein neuer Ordner vorgeschlagen wird, sollte zuerst geprüft werden:

1. Ist das ein neuer Artefakt-Typ oder nur ein Unterfall eines bestehenden Typs?
2. Gehört es zur Quelle, Runtime, Doku, Test, Tooling oder Referenz?
3. Wird der neue Ordner dauerhaft gebraucht oder ist es nur ein temporärer Arbeitsbereich?

Nur wenn die Antwort klar ist, sollte ein neuer Hauptordner entstehen.

## 8. Wichtigster Leseschlüssel für Dritte

Wenn ein Dritter das Repo öffnet, sollte er diese Lesereihenfolge haben:

1. `README.md`
2. `docs/README_getting-started.md`
3. `docs/README_repo-structure.md`
4. `custom-modes/03_active/`
5. `runtime/custom_modes.yaml`

Dann versteht er:

- Idee
- Aufbau
- aktive Quellen
- operative Zielartefakte

## 9. Kurzfassung

> Die Repo-Struktur trennt bewusst zwischen Autorenquellen, Runtime-Dateien, Tests, optionalen Betriebswerkzeugen und Erklärdokumenten. Dadurch bleiben KiloCode-Modes nicht nur nutzbar, sondern auch versionierbar, reviewbar und für Dritte verständlich.
