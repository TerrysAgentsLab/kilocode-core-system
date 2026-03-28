---
Type: BLUEPRINT
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: ../_communication/ISSUE_kilocode_builtin-modes-versioning-gap.md
---

# Blaupause: KiloCode Versioning System

> Zweck: Diese Datei beschreibt die Struktur und das Grundprinzip eines repo-tauglichen Systems, mit dem KiloCode-Konfigurationen, Custom Modes und angrenzende Artefakte versionierbar, reviewbar und für Dritte nutzbar gemacht werden können.

## 1. Was ist das?

Ein `KiloCode Versioning System` ist eine **Config-as-Code-Struktur** für KiloCode.

Die Grundidee:

- Alle fachlichen Quellen liegen lesbar und versioniert im Repo.
- Laufzeit-Dateien für KiloCode werden daraus kontrolliert abgeleitet oder exportiert.
- Änderungen sind diffbar, reviewbar und rollback-fähig.
- Das System trennt zwischen:
  - **kanonischer Quelle**
  - **exportiertem Runtime-Artefakt**
  - **lokaler Live-Nutzung**

Damit wird KiloCode nicht nur „lokal konfiguriert“, sondern wie ein echtes System betrieben.

## 2. Welches Problem löst das?

Ohne so ein System entstehen typischerweise diese Probleme:

- Modes leben nur in lokalen Settings und sind nicht sauber versioniert
- Änderungen sind schlecht nachvollziehbar
- mehrere Geräte oder Teammitglieder driften auseinander
- Tests, Reviews und Freigaben passieren ohne stabile Quellenbasis
- es gibt keine klare Trennung zwischen Entwurf, Entwicklung, aktivem Bestand und Archiv

Das Versioning System löst genau diese Lücken.

## 3. Kernprinzipien

### 3.1 SSOT vor Runtime

Die fachliche Wahrheit liegt im Repo, nicht in einer exportierten KiloCode-Datei.

Beispiele:

- Markdown-Dateien als kanonische Mode-Quellen
- Templates und Regeln als lesbare Repo-Dateien
- YAML-Exports nur als Runtime-Zielbild

### 3.2 Lifecycle statt Datei-Chaos

Modes und angrenzende Artefakte durchlaufen klare Zustände:

- `01_draft`
- `02_dev`
- `03_active`
- `99_inactive`

Damit wird sichtbar:

- was erst skizziert ist
- was in Arbeit ist
- was produktiv gilt
- was archiviert wurde

### 3.3 Trennung von Quelle, Export und Live-System

Wir unterscheiden immer zwischen:

- **Quelle**
  - z. B. `custom-modes/*.md`
- **Export**
  - z. B. `custom_modes.yaml` oder `.kilocodemodes`
- **Live-Ort**
  - der Pfad, an dem KiloCode die Datei tatsächlich lädt

### 3.4 Git als Versionierung, nicht Dateinamen-Tricks

Historie, Rollback und Vergleich gehören in Git.

Das heißt:

- keine wilden Dateikopien als „Versionen“
- keine `_final_final_v2_real.md`
- keine versteckten lokalen Wahrheiten außerhalb des Repos

## 4. Was braucht man mindestens?

Ein minimal brauchbares, drittverwendbares Repo braucht aus meiner Sicht diese Bausteine:

### 4.1 Einen klaren Quellbereich für Modes

Beispiel:

```text
custom-modes/
  01_draft/
  02_dev/
  03_active/
  99_inactive/
```

In diesem Bereich liegen die kanonischen Mode-Dateien als Markdown.

### 4.2 Ein verbindliches Mode-Template

Es braucht mindestens:

- Frontmatter-Regeln
- Pflichtsektionen
- Changelog-Standard
- Namenslogik

Sonst entsteht keine konsistente Mode-Basis.

### 4.3 Eine Runtime-SSOT für KiloCode

Beispiel:

- `custom_modes.yaml`
- oder projektlokal `.kilocodemodes`

Diese Datei ist die operative Exportform für KiloCode.

Wichtig:

- Sie ist nicht die primäre Autorenquelle.
- Sie wird aus den kanonischen Quellen gepflegt oder abgeleitet.

### 4.4 Eine Registry oder Exportlogik

Sobald mehr als wenige Modes existieren, braucht es eine definierte Stelle für:

- aktive Slugs
- Exportreihenfolge
- Update-Logik
- bestehende Einträge vs. neue Einträge

Das kann sein:

- eine Registry-Datei
- ein Export-Script
- oder ein bewusst dokumentierter manueller Prozess

### 4.5 Dokumentation der Systemlogik

Dritte brauchen mindestens diese Erklärungen:

- Was ist Quelle?
- Was ist Export?
- Was ist Live?
- Wie wird aktiviert?
- Wie wird archiviert?
- Wie wird getestet?

Ohne diese Ebene ist das System nur für Erbauer verständlich.

## 5. Was ist sehr sinnvoll, aber nicht absolut Pflicht?

### 5.1 Test-/Lab-Bereich

Ein Lab ist sehr sinnvoll für:

- neue Modes testen
- Ergebnisqualität vergleichen
- Regressionen erkennen
- Versionen gegeneinander prüfen

Beispiel:

```text
lab/
  00_tests/
  01_results/
  02_reviews/
```

### 5.2 Guides, Rules und Templates

Für größere Setups lohnt sich die Trennung in:

- `templates/`
- `guides/`
- `rules/`
- `references/`

So wird klar:

- Was ist verbindlich?
- Was ist nur Hilfestellung?
- Was ist nur Referenz?

### 5.3 Tools für Export, Prüfung und Runtime-Pflege

Je nach Reifegrad sind folgende Tools sinnvoll:

- Exporter für `custom_modes.yaml`
- Prüfskripte für Konsistenz
- Symlink-Management für Live-Pfade
- Patch-/Deployment-Skripte für KiloCode-Gaps

## 6. Empfohlene Blaupause für ein Repo

Die folgende Struktur ist aus meiner Sicht eine gute, übertragbare Zielstruktur:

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

## 7. Welche Artefakt-Typen braucht das System?

Damit das Ganze sauber funktioniert, brauchen wir diese Artefakt-Klassen:

### 7.1 Kanonische Mode-Dateien

Das sind die eigentlichen Autorenquellen.

Pflichtinhalte:

- Frontmatter
- Rolle
- Beschreibung
- `whenToUse`
- Instructions
- Changelog

### 7.2 Export-Artefakte

Das sind Dateien, die KiloCode direkt konsumiert.

Beispiele:

- `custom_modes.yaml`
- `.kilocodemodes`

### 7.3 Governance-Artefakte

Diese Dateien erklären die Regeln des Systems.

Beispiele:

- Template
- Lifecycle-Guide
- Naming-Regeln
- Aktivierungslogik

### 7.4 Test-Artefakte

Diese sorgen dafür, dass Mode-Qualität nicht nur behauptet wird.

Beispiele:

- Testbriefings
- Ergebnisdateien
- Reviews
- Vergleichsdokumente

### 7.5 Knowledge-/Gap-Artefakte

Damit externe Nutzer verstehen, warum das System so gebaut ist, braucht es auch Kontext.

Beispiele:

- bekannte Grenzen in KiloCode
- Built-in-Mode-Gaps
- Orchestrator-Routing-Probleme
- Import-/Export-Grenzen

## 8. Wie ist der Datenfluss?

Die Systemlogik lässt sich einfach so beschreiben:

```text
Mode-Idee
  -> Entwurf als Markdown-Datei
  -> Review / Entwicklung
  -> Freigabe in 03_active
  -> Export in custom_modes.yaml oder .kilocodemodes
  -> Nutzung in KiloCode
  -> Test / Beobachtung / Verbesserung
  -> neue Version der kanonischen Quelle
```

Wichtig:

- Änderungen starten an der Quelle
- nicht im exportierten Runtime-Artefakt

## 9. Was müssen Dritte verstehen, um das System zu nutzen?

Ein Dritter muss diese 5 Dinge sofort verstehen:

1. Wo schreibe ich einen neuen Mode?
2. Wann ist ein Mode nur Entwurf und wann aktiv?
3. Welche Datei nutzt KiloCode wirklich?
4. Wie kommt ein Mode von Markdown in die Runtime-Datei?
5. Wie teste ich, ob der Mode gut ist?

Wenn diese fünf Fragen im Repo nicht klar beantwortet sind, ist die Struktur noch nicht exportfähig.

## 10. Was ist für ein öffentlich nutzbares Repo zusätzlich nötig?

Wenn andere User das übernehmen sollen, brauchen wir zusätzlich:

- ein klares `README.md` im Root
- eine einfache `Getting Started`-Anleitung
- ein Minimalbeispiel für 1-2 Modes
- ein Beispiel-Export
- definierte Lizenz
- dokumentierte Grenzen und bekannte Gaps

Optional, aber stark:

- Install-/Bootstrap-Script
- Validierungs-Checks
- Demo-Projekt
- Beispiel für projektlokale Overrides

## 11. Bekannte harte Grenze: Built-in Modes

Ein zentrales Problem bleibt:

- Built-in Modes und Built-in-Orchestrator-Logik in KiloCode sind nicht vollständig sauber versionierbar oder überschreibbar.

Das heißt:

- Ein repo-basiertes Versioning System kann **Custom Modes sehr gut** verwalten.
- Es kann aber nicht alle harten Built-in-Grenzen von KiloCode alleine auflösen.

Deshalb sollte ein drittverwendbares Repo diesen Punkt offen dokumentieren, statt falsche Vollständigkeit zu versprechen.

## 12. Meine aktuelle Empfehlung für unseren nächsten Schritt

Wenn wir daraus ein wirklich nutzbares Repo-Paket machen wollen, sollten wir als Nächstes die bestehende Basis härten statt nur weitere Grunddokumente anzulegen:

- zweisprachige Doku vorbereiten
- das `example-repo` näher an ein echtes Starter-Kit bringen
- Export-, Prüf- und Symlink-Tooling konkreter ausformen
- klare Extraktionsregeln für ein später eigenes Repo dokumentieren

Dann hätten wir:

- eine belastbare Grunddokumentation
- ein sichtbares Starter-Skelett
- eine realistischere Betriebswerkzeug-Schicht
- bessere Voraussetzungen für die spätere Auslagerung

## 13. Kurzfassung für Dritte

> Das `KiloCode Versioning System` ist eine repo-basierte Struktur, mit der Custom Modes, Konfigurationen und angrenzende KiloCode-Artefakte sauber versioniert, getestet, exportiert und betrieben werden können. Die fachliche Wahrheit liegt in lesbaren Quellen im Repo; Runtime-Dateien wie `custom_modes.yaml` sind davon getrennte Zielartefakte. So werden Änderungen nachvollziehbar, teamfähig und wiederverwendbar.
