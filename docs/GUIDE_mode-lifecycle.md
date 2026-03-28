---
Type: GUIDE
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: BLUEPRINT_kilocode-versioning-system.md
---

# Guide: Mode Lifecycle

> Zweck: Diese Datei erklärt, wie sich ein Custom Mode durch die versionierbare Schicht des KiloCode Core Systems bewegt – von der ersten Idee bis zur aktiven oder archivierten Version.

## 1. Warum ein Lifecycle?

Ein Lifecycle verhindert, dass alle Modes in einem einzigen Ordner landen und niemand mehr weiß:

- was nur eine Idee ist
- was in Arbeit ist
- was produktiv gilt
- was absichtlich stillgelegt wurde

Der Lifecycle ist deshalb nicht nur Ordnung, sondern Governance.

## 2. Die vier Zustände

Das System kennt diese vier Grundzustände:

- `01_draft`
- `02_dev`
- `03_active`
- `99_inactive`

Jeder Zustand hat eine klare Bedeutung.

## 3. Bedeutung von `01_draft`

`01_draft` ist für:

- neue Ideen
- unfertige Skizzen
- erste Kandidaten
- ungeprüfte Entwürfe

Ein Mode in `01_draft` ist noch **nicht** produktionsreif.

Typische Merkmale:

- Inhalt noch unvollständig
- Rolle oder Scope noch unscharf
- `whenToUse` noch nicht belastbar
- keine oder nur erste Tests

Faustregel:

> Alles, was noch nicht stabil genug für echte Nutzung ist, bleibt in `01_draft`.

## 4. Bedeutung von `02_dev`

`02_dev` ist für:

- aktiv bearbeitete Kandidaten
- Modes mit klarem Zielbild, aber noch laufender Schärfung
- Versionen, die bereits ernsthaft geprüft oder überarbeitet werden

Ein Mode in `02_dev` ist weiter als ein Entwurf, aber noch nicht freigegeben.

Typische Merkmale:

- Struktur ist weitgehend vollständig
- Hauptrolle ist klar
- Tests oder Reviews laufen
- Anpassungen sind noch wahrscheinlich

Faustregel:

> `02_dev` ist der Arbeitsbereich für ernsthafte Kandidaten vor Freigabe.

## 5. Bedeutung von `03_active`

`03_active` ist für:

- freigegebene, produktive Modes
- Versionen, die aktiv genutzt werden dürfen
- Quellen, die in Runtime-Artefakte exportiert werden können

Nur dieser Bereich ist der normale produktive Bestand.

Typische Merkmale:

- Rolle ist klar und belastbar
- Inhalt ist vollständig
- Tests oder Reviews haben keine harten Blocker offen gelassen
- der Mode ist für echte Nutzung vorgesehen

Faustregel:

> Nur was bewusst freigegeben wurde, gehört in `03_active`.

## 6. Bedeutung von `99_inactive`

`99_inactive` ist für:

- stillgelegte Modes
- archivierte Altversionen
- bewusst ersetzte oder aus dem Betrieb genommene Kandidaten

Wichtig:

- `99_inactive` ist kein Müllordner
- er ist ein bewusster Archiv- und Stilllegungsbereich

Faustregel:

> Was nicht mehr aktiv genutzt werden soll, aber nachvollziehbar im Repo bleiben darf, gehört nach `99_inactive`.

## 7. Standardweg eines neuen Modes

Der normale Weg ist:

```text
Idee
  -> 01_draft
  -> 02_dev
  -> 03_active
  -> optional später 99_inactive
```

Das ist der Regelfall.

## 8. Wann darf ein Mode direkt nach `03_active`?

Nur in seltenen Fällen.

Zum Beispiel wenn:

- es nur eine kleine, klar begrenzte Änderung an einem bereits stabilen Mode ist
- der Inhalt fachlich eindeutig ist
- keine echte Unsicherheit über Rolle, Scope oder Verhalten besteht

Faustregel:

> Neue Modes starten fast immer in `01_draft`, nicht direkt in `03_active`.

## 9. Wann wird verschoben?

### Von `01_draft` nach `02_dev`

Wenn:

- das Zielbild klar ist
- die Datei nicht mehr nur Skizze ist
- erste inhaltliche Konsolidierung stattgefunden hat

### Von `02_dev` nach `03_active`

Wenn:

- der Mode vollständig genug ist
- die Hauptfunktion verstanden und belastbar ist
- Tests oder Reviews keine harten Einwände mehr haben
- bewusste Freigabe erfolgt

### Nach `99_inactive`

Wenn:

- der Mode ersetzt wurde
- er bewusst stillgelegt werden soll
- er nicht mehr aktiv exportiert oder genutzt werden darf

## 10. Was bedeutet „aktiv“ konkret?

Aktiv bedeutet nicht nur:

- Datei liegt unter `03_active`

Aktiv bedeutet außerdem:

- der Mode darf in Runtime-Artefakte übernommen werden
- der Mode darf real in KiloCode genutzt werden
- der Mode ist Teil des aktuellen Bestands

## 11. Was darf nicht passieren?

Diese Dinge sollten im Lifecycle vermieden werden:

- Entwürfe direkt exportieren
- unfertige Modes in `03_active` liegen lassen
- stillgelegte Modes im aktiven Bestand behalten
- Tests zu spät oder gar nicht machen
- mehrere konkurrierende Fassungen in verschiedenen Zuständen ohne klare Entscheidung parallel offen halten

## 12. Testen im Lifecycle

Tests sind nicht etwas, das „irgendwann später“ kommt.

Der sinnvolle Platz ist:

- erste Checks bereits in `01_draft`
- ernsthafte Prüfung in `02_dev`
- nur freigegebene Ergebnisse gehen nach `03_active`

Das heißt:

- `01_draft` = erste Form
- `02_dev` = eigentliche Schärfung
- `03_active` = bewusste Freigabe nach ausreichender Prüfung

## 13. Export im Lifecycle

Export in Runtime-Dateien sollte nur aus:

- `03_active`

erfolgen.

Nicht exportieren aus:

- `01_draft`
- `02_dev`
- `99_inactive`

Denn sonst vermischt man:

- Entwurf
- Arbeit
- produktiven Bestand

## 14. Beziehung zwischen Version und Lifecycle

Version und Lifecycle sind nicht dasselbe.

Beispiele:

- ein `v1.0` kann noch in `02_dev` liegen
- ein `v3.2` kann bereits `03_active` sein
- ein `v2.4` kann in `99_inactive` archiviert sein

Lifecycle sagt:

- in welchem Betriebszustand sich die Datei befindet

Version sagt:

- welche inhaltliche Entwicklungsstufe sie hat

## 15. Wann lieber neue Version statt Überschreiben?

Eine neue Version ist sinnvoll, wenn:

- Rolle oder Verhalten sich deutlich ändern
- wichtige Instructions ersetzt werden
- sich Scope oder Einsatzlogik verschiebt
- Tests zeigen, dass ein echter Entwicklungsschritt stattgefunden hat

Kleine Korrekturen können in derselben Datei fortgeführt werden.

Aber:

> Wenn sich der Mode inhaltlich wirklich weiterentwickelt, sollte das auch versionell sichtbar sein.

## 16. Einfacher Entscheidungsfilter

Wenn du unsicher bist, frage dich:

1. Ist das nur eine Idee?
   - dann `01_draft`
2. Ist es ernsthaft in Arbeit, aber noch nicht freigegeben?
   - dann `02_dev`
3. Ist es bewusst freigegeben und produktiv nutzbar?
   - dann `03_active`
4. Soll es nicht mehr aktiv genutzt werden?
   - dann `99_inactive`

## 17. Kurzfassung

> Der Lifecycle trennt Idee, Entwicklung, aktiven Bestand und Archiv. Dadurch bleibt sichtbar, was nur Kandidat ist und was tatsächlich produktiv genutzt werden darf. Export in KiloCode-Runtime-Dateien sollte nur aus `03_active` erfolgen.
