---
Type: README
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: BLUEPRINT_kilocode-versioning-system.md
---

# Getting Started

> Zweck: Diese Datei zeigt Dritten den einfachsten Einstieg in ein repo-basiertes KiloCode-Versioning-System.

## 1. Für wen ist das?

Diese Anleitung ist für Menschen oder Teams gedacht, die:

- KiloCode nicht nur lokal „irgendwie“ konfigurieren wollen
- Custom Modes versionieren möchten
- Änderungen nachvollziehbar und reviewbar halten wollen
- eine Struktur suchen, die auch auf mehreren Geräten oder im Team funktioniert

## 2. Was ist das Ziel?

Am Ende dieses Einstiegs sollst du:

- eine saubere Repo-Struktur haben
- einen ersten Custom Mode als kanonische Quelle anlegen
- einen aktiven Mode-Bestand kennen
- verstehen, wie daraus eine KiloCode-Runtime-Datei wird

## 3. Was du mindestens brauchst

Für den Einstieg genügen:

- ein Git-Repo
- ein Editor
- KiloCode
- eine klare Stelle für deine Mode-Quellen
- eine Runtime-Datei für KiloCode

Optional, aber sinnvoll:

- Templates
- Testbereich
- Export- oder Prüfskripte

## 4. Minimaler Startaufbau

Wenn du neu anfängst, reicht zuerst diese Struktur:

```text
repo-root/
  docs/
  custom-modes/
    01_draft/
    02_dev/
    03_active/
    99_inactive/
  runtime/
  templates/
```

## 5. Erster sinnvoller Schritt

Lege zuerst die Grundstruktur an.

Du brauchst mindestens:

- `custom-modes/`
- `runtime/`
- `templates/`
- `docs/`

Wenn du mit mehreren Versionen oder Qualitätssicherung arbeiten willst, ergänze zusätzlich:

- `lab/`
- `guides/`
- `references/`

## 6. Lege ein Template fest

Bevor du den ersten produktiven Mode schreibst, definiere ein Standard-Template.

Ein brauchbarer Custom Mode braucht mindestens:

- Frontmatter
- Titel
- Role
- Description
- When to Use
- Instructions
- Changelog

Ohne Template wirst du sehr schnell uneinheitliche Dateien haben.

## 7. Erstelle deinen ersten Mode

Lege den ersten Mode als Markdown-Datei an, zunächst in:

- `custom-modes/01_draft/`

Warum dort?

- weil neue Modes fast nie sofort produktiv sind
- weil der Lifecycle sichtbar bleiben soll

Typischer Ablauf:

1. Mode-Idee definieren
2. Datei in `01_draft/` anlegen
3. Inhalt gegen Template aufbauen
4. intern prüfen
5. bei Reife nach `02_dev/` oder `03_active/` verschieben

## 8. Halte die Quelle von der Runtime getrennt

Das ist der wichtigste Punkt des ganzen Systems.

Dein Mode lebt zuerst als:

- lesbare, versionierbare Markdown-Datei

KiloCode braucht später aber eine operative Datei wie:

- `custom_modes.yaml`
- oder `.kilocodemodes`

Deshalb gilt:

- **schreibe nicht direkt in die Runtime-Datei**
- pflege zuerst die kanonische Quelle

## 9. Erzeuge eine Runtime-Datei

Sobald du einen oder mehrere aktive Modes hast, brauchst du eine Runtime-Datei für KiloCode.

Typische Zielorte:

- `runtime/custom_modes.yaml`
- `runtime/projects/<projekt>/.kilocodemodes`

Dabei gilt:

- nur freigegebene Modes aus `03_active/` sollten dort landen
- `01_draft/` und `02_dev/` sind keine produktiven Runtime-Quellen

## 10. Teste nicht nur die Datei, sondern den Mode

Ein Mode ist nicht gut, nur weil die Datei formal korrekt ist.

Du solltest mindestens prüfen:

- versteht man seine Rolle?
- aktiviert ihn `whenToUse` sinnvoll?
- ist der Output konsistent?
- ist der Scope klar?
- driftet er bei ähnlichen Aufgaben?

Wenn du das systematisch machen willst, richte ein kleines Lab ein:

```text
lab/
  00_tests/
  01_results/
  02_reviews/
```

## 11. Typischer Minimal-Workflow

Der kleinste sinnvolle Arbeitsablauf sieht so aus:

1. Mode-Idee formulieren
2. Mode-Datei in `custom-modes/01_draft/` anlegen
3. Datei gegen Template ausarbeiten
4. Testbriefing schreiben
5. Ergebnisse prüfen
6. Datei bei Reife nach `02_dev/` oder `03_active/` verschieben
7. aktive Modes in `runtime/custom_modes.yaml` oder `.kilocodemodes` exportieren

## 12. Was du am Anfang noch nicht brauchst

Viele Systeme werden zu früh zu kompliziert.

Am Anfang brauchst du meistens noch nicht:

- komplexe Automations-Skripte
- Registry-Logik
- spezielle Patch-Tools
- Marketplace-Integrationen
- Team-Workflows für viele Personen

Wichtiger ist zuerst:

- saubere Quellen
- klare Lifecycle-Zustände
- verständliche Runtime-Trennung

## 13. Häufige Anfangsfehler

Diese Fehler passieren am Anfang fast immer:

- Modes direkt in `custom_modes.yaml` pflegen
- Entwürfe und aktive Modes vermischen
- kein Template festlegen
- Testen überspringen
- Dateistruktur zu früh zu kompliziert machen
- Runtime und Quelle nicht sauber trennen

## 14. Der wichtigste mentale Schalter

Wenn du dieses System nutzen willst, denke so:

> Der Mode ist nicht die Runtime-Datei.  
> Der Mode ist die versionierte Quelle.  
> Die Runtime-Datei ist nur das operative Zielartefakt.

Sobald dieser Punkt klar ist, wird der Rest des Systems deutlich einfacher.

## 15. Nächste sinnvolle Dateien

Nach diesem Einstieg solltest du als Nächstes diese Dokumente ergänzen oder lesen:

- `README_repo-structure.md`
- `GUIDE_mode-lifecycle.md`
- `ISSUE_known-gaps.md`

Damit klärst du:

- wie das Repo aufgebaut ist
- wie sich ein Mode durch das System bewegt
- welche Grenzen KiloCode selbst aktuell noch hat

## 16. Kurzfassung

> Starte klein: Lege eine saubere Repo-Struktur an, schreibe Modes zuerst als Markdown-Quellen, trenne diese strikt von KiloCode-Runtime-Dateien und teste aktive Modes bewusst. Alles Weitere kann später ergänzt werden.
