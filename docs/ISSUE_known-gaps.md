---
Type: ISSUE
Domain: IDE
Subdomain: KiloCode
Date: 2026-03-28
Version: v1.0
Status: DRAFT
Reference: ../_communication/ISSUE_kilocode_builtin-modes-versioning-gap.md
---

# Known Gaps

> Zweck: Diese Datei dokumentiert offen die Grenzen des KiloCode-Versioning-Systems und die Stellen, an denen KiloCode selbst aktuell keine saubere, vollständig versionierbare Lösung anbietet.

## 1. Warum diese Datei wichtig ist

Ein sauberes System wirkt nur dann glaubwürdig, wenn es seine Grenzen offen benennt.

Diese Datei beantwortet deshalb nicht:

- was ideal wäre

sondern:

- was heute real funktioniert
- was nur mit Workarounds funktioniert
- was das Versioning-System selbst nicht lösen kann

## 2. Wichtigste Grundgrenze

Das KiloCode-Versioning-System kann:

- **Custom Modes**
- **repo-basierte Quellen**
- **Exports**
- **Tests**
- **Lifecycle**

sehr gut strukturieren.

Es kann aber nicht automatisch alle Grenzen von KiloCode selbst aufheben.

Die zentrale Trennlinie ist:

- **Unser System verwaltet die Quellen sauber**
- **KiloCode entscheidet trotzdem nicht überall frei über Built-ins, Routing und Runtime-Verhalten**

## 3. Gap: Built-in Modes sind nicht sauber versionierbar

Die größte bekannte Grenze ist:

- Built-in Modes wie `architect`, `code`, `debug`, `ask` oder `orchestrator` sind nicht in derselben Form repo-basiert versionierbar wie Custom Modes

Das bedeutet:

- sie leben nicht als normale, von uns gepflegte Markdown-Quellen im Repo
- sie sind nicht auf demselben Weg reviewbar wie unsere Custom Modes
- sie sind nicht gleichwertig Teil unseres Lifecycle-Systems

Folge:

- Ein Versioning-System kann die **Custom-Mode-Schicht** sauber beherrschen
- die **Built-in-Schicht** aber nur eingeschränkt

## 4. Gap: Built-in-Orchestrator-Routing

Ein weiterer harter Punkt ist das Routing durch den Built-in-Orchestrator.

Das Problem:

- auch wenn ein Team sehr gute spezialisierte Custom Modes baut
- heißt das nicht automatisch, dass der Built-in-Orchestrator diese sauber bevorzugt

Dadurch entsteht ein Widerspruch:

- das Repo kann spezialisierte Modes versionieren
- das Runtime-Verhalten kann trotzdem an generischen Built-ins hängen bleiben

Folge:

- ein Teil der Qualität des Systems bleibt von KiloCode-internen Routing-Entscheidungen abhängig

## 5. Gap: `whenToUse` ist nicht immer gleich mächtig

`whenToUse` ist für die semantische Aktivierungslogik wichtig.

Aber:

- ein sauber gepflegtes `whenToUse` im Repo garantiert nicht automatisch, dass KiloCode überall genauso damit arbeitet, wie man es aus Systemsicht erwarten würde

Das heißt:

- semantische Qualität im Repo
- und tatsächliches Routing im Produkt

sind nicht in jedem Fall deckungsgleich.

## 6. Gap: Export ist nicht dasselbe wie vollständige Kontrolle

Auch wenn `custom_modes.yaml` oder `.kilocodemodes` sauber erzeugt werden, bleibt eine Grenze bestehen:

- Export heißt nicht automatisch vollständige Kontrolle über das Laufzeitverhalten

Warum?

- weil Export nur die konfigurierbare Schicht sauber abbildet
- nicht aber jede interne Entscheidung des Produkts

## 7. Gap: Repo-System löst keine Produkt-UX-Probleme

Ein repo-basiertes Versioning-System kann Ordnung, Nachvollziehbarkeit und Reviewbarkeit bringen.

Es löst aber nicht automatisch:

- unklare Produkt-UX
- überraschende Auto-Wechsel
- hardcodierte Produktlogik
- fehlende UI-Unterstützung für bestimmte Workflows

Das ist wichtig, weil Nutzer sonst denken könnten:

- „Wenn das Repo sauber ist, ist auch das Produktverhalten automatisch sauber“

Das stimmt nicht immer.

## 8. Gap: Teamfähigkeit hängt nicht nur am Repo

Ein Repo kann teamfähig aufgebaut sein.

Aber echte Teamfähigkeit hängt zusätzlich ab von:

- KiloCode-Sync-Verhalten
- Geräte- und Settings-Abgleich
- Runtime-Pfadkonsistenz
- Bedienlogik im Produkt

Das heißt:

- das Repo kann teamfähige Quellen liefern
- der operative Team-Betrieb braucht trotzdem Produkt- und Umgebungsdisziplin

## 9. Was das System trotz dieser Gaps zuverlässig leisten kann

Trotz der Grenzen ist der Nutzen des Systems hoch.

Zuverlässig leistbar sind:

- klare Quellenbasis für Custom Modes
- Lifecycle für Entwurf, Entwicklung, aktiv und Archiv
- lesbare und reviewbare Historie in Git
- saubere Trennung von Quelle und Runtime
- systematisches Testen und Vergleichen
- dokumentierbare Exporte

Kurz:

- das System löst sehr gut die **Organisations- und Governance-Seite**
- aber nicht jede **Produktgrenze** von KiloCode

## 10. Welche Workarounds sind möglich?

Je nach Produktgrenze sind Workarounds möglich, aber sie bleiben Workarounds.

Typische Workaround-Klassen:

- spezialisierte Custom Modes statt Built-in-Nutzung
- eigene Orchestrator-Strategien
- klare Repo- und Naming-Konventionen
- dokumentierte Routing-Regeln
- Export-/Patch-Helfer

Wichtig:

- Ein Workaround ist kein echtes Produkt-Feature.
- Er sollte deshalb auch als Workaround benannt werden.

## 11. Was sollte ein öffentliches Repo hier ehrlich sagen?

Ein öffentliches oder drittverwendbares Repo sollte nicht behaupten:

- „Dieses System löst KiloCode vollständig“

Sondern ehrlich sagen:

- „Dieses System macht Custom Modes, Runtime-Dateien und Tests sauber versionierbar“
- „Built-in-Grenzen und internes Routing von KiloCode bleiben teilweise außerhalb unserer Kontrolle“

Das schafft Vertrauen statt Marketing-Scheinpräzision.

## 12. Empfohlene Kommunikationsform nach außen

Eine gute Außenformulierung wäre:

> Dieses Repo macht die repo-basierte Verwaltung von KiloCode-Custom-Modes, Exporten und Tests sauber handhabbar. Es ersetzt jedoch nicht die internen Built-in-Mechanismen von KiloCode und kann bekannte Produktgrenzen wie Built-in-Routing oder nicht vollständig versionierbare Default-Modes nur teilweise umgehen.

## 13. Kurzfassung

> Das KiloCode-Versioning-System löst die repo-basierte Verwaltung von Custom Modes sehr gut, aber nicht jede Grenze von KiloCode selbst. Besonders Built-in Modes, Built-in-Orchestrator-Routing und internes Laufzeitverhalten bleiben nur eingeschränkt kontrollierbar.
