---
Type: README
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: docs/BLUEPRINT_kilocode-versioning-system.md
---

# KiloCode Core System

> Zweck: Dieses Repo sammelt die erste extrahierte Kernschicht für ein repo-basiertes KiloCode-System. Der aktuelle Schwerpunkt liegt auf Versionierung, Runtime-Struktur, Inventar-Logik, Templates und einem übertragbaren Starter-Skelett.

> Status: Draft blueprint for repo-based KiloCode custom mode governance, runtime artifact management and supporting repo infrastructure.

## 1. Was ist das?

Das `KiloCode Core System` ist kein einzelnes Script und kein einzelnes Tool.

Es ist aktuell vor allem ein Struktur-, Governance- und Betriebsansatz für:

- kanonische Mode-Quellen
- Lifecycle von Entwurf bis aktivem Bestand
- Runtime-Artefakte wie `custom_modes.yaml` oder `.kilocodemodes`
- Tests, Reviews und Vergleichsläufe
- verständliche Doku für Dritte

Kurz:

- nicht nur „Modes irgendwo speichern“
- sondern KiloCode-Konfigurationen und angrenzende Betriebsartefakte als nachvollziehbares System betreiben

## 2. Wozu brauchen wir das?

Das System soll Probleme lösen wie:

- Custom Modes liegen nur lokal und nicht sauber in Git
- Änderungen sind schwer reviewbar
- aktive und unfertige Modes vermischen sich
- Teams oder Geräte driften auseinander
- Runtime-Dateien und eigentliche Quellen werden verwechselt

Das Ziel ist:

- klare Quellen
- klare Zustände
- klare Exporte
- klare Tests

## 3. Was gehört aktuell in diesen Bereich?

Aktuell ist dieses Repo vor allem ein **Dokumentations-, Template- und Starter-Kit-Ort**.

Der Schwerpunkt liegt auf:

- Struktur erklären
- Mindestbausteine definieren
- Lifecycle beschreiben
- Frontmatter und Templates konkretisieren
- ein übertragbares Beispiel-Repo zeigen
- bekannte KiloCode-Grenzen offen dokumentieren

## 4. Was ist bereits enthalten?

Der aktuelle Stand des Repos enthält bereits:

- Dachdokumente zu Struktur, Einstieg, Lifecycle und bekannten Grenzen
- Frontmatter- und Artefakt-Templates
- ein `example-repo` als sichtbares Starter-Skelett
- eine definierte Inventar-Logik rund um `SYMLINKS.md`
- Spezifikationen für einen später portablen `symlink-manager`

Der aktuelle Fokus liegt also nicht auf einem fertigen Tool-Bundle, sondern auf einer belastbaren, extrahierbaren Kernstruktur.

## 5. Was bekomme ich in 5 Minuten?

Wenn du das Repo nur kurz verstehen willst, bekommst du in wenigen Minuten bereits:

- ein Beispiel für die Trennung zwischen Quelle, Runtime und Live-Pfad
- ein sichtbares Lifecycle-Schema für Custom Modes
- Frontmatter-Templates für Modes und Rules
- ein `example-repo` als Starter-Skelett
- eine dokumentierte Inventar-Logik über `SYMLINKS.md`

Der schnellste Pfad ist:

1. `./example-repo/custom-modes/03_active/example-analyst.md`
2. `./example-repo/runtime/custom_modes.yaml`
3. `./example-repo/SYMLINKS.md`
4. `./docs/README_repo-structure.md`

## 6. Mini-Beispiel Ende-zu-Ende

Ein minimales Beispiel im Repo sieht so aus:

- Quelle:
  - `example-repo/custom-modes/03_active/example-analyst.md`
- Runtime-Artefakt:
  - `example-repo/runtime/custom_modes.yaml`
- Inventar:
  - `example-repo/SYMLINKS.md`

Die gedachte Logik dahinter ist:

1. Ein Mode wird als lesbare Markdown-Quelle gepflegt.
2. Nur freigegebene Modes aus `03_active` gehören in das Runtime-Artefakt.
3. `SYMLINKS.md` beschreibt, an welchen Live-Pfaden Quelle oder Runtime später technisch erwartet werden.
4. Ein `symlink-manager` oder ähnliches Tool setzt diese Inventar-Logik technisch um.

Damit wird sichtbar:

- was die fachliche Wahrheit ist
- was das operative Zielartefakt ist
- was nur die technische Live-Verknüpfung ist

## 7. Einstieg

Wenn du neu in diesen Bereich kommst, lies am besten in dieser Reihenfolge:

1. `./docs/BLUEPRINT_kilocode-versioning-system.md`
2. `./docs/README_getting-started.md`
3. `./docs/README_repo-structure.md`
4. `./docs/GUIDE_mode-lifecycle.md`
5. `./docs/ISSUE_known-gaps.md`

Damit bekommst du nacheinander:

- die Grundidee
- den Einstieg
- die Struktur
- den Ablauf
- die bekannten Grenzen

## Sprachstatus

Aktuell ist das Repo bewusst **German-first draft**. Eine spätere zweisprachige Struktur (`de` / `en`) ist vorgesehen, aber die aktuelle Priorität liegt zuerst auf fachlicher Konsistenz und sauberem Repo-Schnitt.

## 8. Was dieses System leisten soll

Das Repo soll Dritten ermöglichen:

- Custom Modes als Repo-Quellen zu pflegen
- aktive und unfertige Bestände zu trennen
- Exporte für KiloCode nachvollziehbar zu erzeugen
- Änderungen in Git zu reviewen
- Qualität über Tests und Reviews sichtbar zu machen

## 9. Was dieses System ausdrücklich nicht verspricht

Auch dieses Repo ersetzt nicht automatisch Produktgrenzen von KiloCode.

Es löst also nicht vollständig:

- Built-in-Mode-Grenzen
- internes Orchestrator-Routing
- jede Runtime-Eigenheit des Produkts

Es macht aber die **repo-basierte Custom-Mode-Schicht** deutlich sauberer und belastbarer.

## 10. Nächster Ausbau

Wenn aus dieser Blaupause später ein wirklich extern nutzbares Repo-Paket werden soll, sind die nächsten sinnvollen Bausteine:

- zweisprachige Doku (`*_de.md` / `*_en.md`)
- ein vollständigerer Beispiel-Exportprozess
- konkrete Validator-/Exporter-Beispiele statt nur Platzhalter
- klare Extraktionsregeln für ein späteres eigenes Repo
- optional Bootstrap- oder Install-Helfer

## 11. Kurzfassung

> Dieses Repo beschreibt, wie man KiloCode-Custom-Modes, Runtime-Dateien und die dazugehörige Betriebsstruktur nicht nur lokal verwaltet, sondern als versionierbares, testbares und für Dritte verständliches System aufbaut.
