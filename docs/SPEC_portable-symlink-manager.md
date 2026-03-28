---
Type: SPEC
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: README_repo-structure.md
---

# SPEC: Portable Symlink Manager

> Zweck: Diese Spec beschreibt, wie der bestehende `symlink-manager` aus `IDE/tools/symlink-manager` in eine portable, drittverwendbare Version für das `kilocode-versioning-system` überführt werden kann.

## 1. Ausgangspunkt

Der bestehende `symlink-manager` ist fachlich bereits der richtige Systembaustein:

- er prüft definierte Verbindungen zwischen SSOT und Live-Pfad
- er kann fehlende oder falsche Links herstellen oder reparieren
- er trennt Inventar-SSOT und technische Ausführung sauber

Die aktuelle Version ist aber noch auf unser eigenes Setup zugeschnitten.

## 2. Was heute schon gut genug ist

Diese Teile sind bereits relativ portabel:

- Windows-GUI auf PowerShell/WPF-Basis
- Startskripte im Tool-Root
- Link-Typen `Datei-Symlink`, `Directory-Symlink`, `Junction`
- Statuslogik `OK`, `Fehlt`, `Falscher Typ`, `Falsches Ziel`, `Unklar`
- Trennung zwischen Inventar, Prüfung und Erstellung

Wichtig:

- der Code ist nicht fest auf `P:/core` verdrahtet
- der Repo-Root wird relativ zur Script-Lage aufgelöst

Das ist eine gute Basis für eine portable Ableitung.

## 3. Was aktuell noch zu stark an unser Setup gebunden ist

### 3.1 Fester Inventarpfad

Aktuell erwartet das Tool:

- `SYMLINKS.md` im Repo-Root

Das ist für unser `core`-Setup okay, aber für Dritte zu eng.

### 3.2 Core-/KiloCode-Heuristiken

Im aktuellen Tool stecken fachliche Heuristiken für:

- `custom-modes`
- `.kilocodemodes`
- `.kilocode/rules`
- `mcp`

Diese Logik ist für unser System nützlich, aber nicht in jedem Fremdrepo passend.

### 3.3 Doku mit internen Pfaden

Die aktuelle Tool-Doku referenziert unser internes Setup, zum Beispiel:

- zentrale Pfade im `core`-Repo
- `SYMLINKS.md`
- Anbindung an `vscode-core-tools`

Das ist als internes Betriebsdokument richtig, aber nicht als öffentliches Starter-Paket.

## 4. Minimum Viable Portability

Für eine portable Version reichen aus meiner Sicht diese 6 Änderungen:

### 4.1 Inventarpfad konfigurierbar machen

Das Tool soll nicht nur `SYMLINKS.md` im Repo-Root lesen können, sondern einen konfigurierbaren Inventarpfad.

Empfehlung:

- Default: `SYMLINKS.md` im Repo-Root
- optional über Parameter oder Konfigurationsdatei überschreibbar

Beispiel:

- `tools/symlink-manager/app/app.ps1 -InventoryPath ./SYMLINKS.md`

### 4.2 Repo-Root explizit überschreibbar machen

Die heutige Auto-Erkennung ist gut, sollte aber ergänzbar sein.

Empfehlung:

- Default: Auto-Erkennung relativ zum Script
- optional: expliziter `RepoRoot`

Das hilft bei:

- verschobenen Tool-Ordnern
- Tests
- späterer Auslagerung in ein eigenes Repo

### 4.3 Inventarformat sauber spezifizieren

Ein Dritt-Repo muss klar wissen:

- welche Felder Pflicht sind
- wie Link-Typen heißen
- wie relative SSOT-Pfade interpretiert werden

Dafür braucht das Paket eine kleine Inventar-Spec, nicht nur implizites Parser-Wissen.

Mindestens zu definieren:

- `Name`
- `SSOT`
- `Live-Pfad`
- `Type`
- optional `Kind`

### 4.4 KiloCode-Heuristiken entkoppeln

Die automatische Ableitung von `Kind` sollte nicht hart als allgemeine Systemlogik gelten.

Empfehlung:

- Heuristiken als optionales KiloCode-Profil behandeln
- oder komplett auf dokumentierte, explizite `Kind`-Felder umstellen

Pragmatischer Start:

- Heuristiken beibehalten
- aber als KiloCode-spezifische Komfortschicht markieren

### 4.5 Doku neutralisieren

Die portable Version braucht Doku ohne interne Pfade und ohne Abhängigkeit auf lokale Zusatztools.

Zu ersetzen sind vor allem:

- `P:/core`
- feste Verweise auf unser internes `SYMLINKS.md`
- direkte Darstellung von `vscode-core-tools` als Voraussetzung

### 4.6 Beispiel-Inventar mitliefern

Das Paket sollte ein kleines Beispiel enthalten, damit Dritte sofort sehen:

- wie ein Inventar aussieht
- welche Link-Typen gemeint sind
- wie Repo-Quelle und Live-Pfad zusammenhängen

Empfehlung:

- `example-repo/SYMLINKS.md`

## 5. Nicht Teil des Minimums

Diese Punkte wären nützlich, sind aber nicht Voraussetzung für v1 einer portablen Version:

- Mehrplattform-Unterstützung
- automatisches Schreiben in die Inventar-Datei
- tiefere Validierungsregeln je Artefakt-Typ
- direkte Integration in VS Code
- Installations-Assistent

Das sind sinnvolle Ausbaustufen, aber keine Pflicht für einen ersten extern nutzbaren Stand.

## 6. Empfohlener Zielzustand im Paket

Für das `kilocode-versioning-system` würde ich mittelfristig diese Form anstreben:

```text
tools/
  symlink-manager/
    README_symlink-manager.md
    start-symlink-manager.cmd
    start-symlink-manager-hidden.vbs
    app/
      app.ps1
      symlink-manager.ps1
      VERSION.json
```

Ergänzend dazu:

```text
docs/
  SPEC_symlink-inventory.md

example-repo/
  SYMLINKS.md
  tools/
    symlink-manager/
```

Dann wäre sichtbar:

- das Tool selbst
- das erwartete Inventarformat
- ein funktionales Beispiel

## 7. Konkrete Reihenfolge für die Überführung

Meine Empfehlung für die Umsetzung:

1. Inventarpfad und Repo-Root parametrisierbar machen
2. neutrale Tool-Doku schreiben
3. Inventar-Spec ergänzen
4. Beispiel-`SYMLINKS.md` im `example-repo` anlegen
5. erst danach entscheiden, ob eine echte Tool-Kopie ins Paket gehört oder nur ein extrahierter Ableger

## 8. Fazit

> Der bestehende `symlink-manager` ist fachlich bereits passend und technisch nah an einer portablen Version. Für ein drittverwendbares Paket braucht er vor allem Konfigurierbarkeit beim Inventarpfad, neutralisierte Doku und eine explizite Inventar-Spezifikation.
