# Symlink Manager

Dieser Ordner steht im Starter-Skelett für das Symlink-Management des Systems.

Warum das wichtig ist:

- Die kanonischen Quellen liegen im Repo.
- Bestimmte Live-Pfade können trotzdem an anderen Orten erwartet werden.
- Dafür braucht das System eine kontrollierte Brücke zwischen SSOT und Live-Nutzung.

Die Aufgabe des `symlink-manager` ist deshalb:

- definierte Verbindungen zwischen Repo-Quelle und Live-Pfad prüfen
- fehlende oder falsche Verbindungen reparierbar machen
- Drift zwischen dokumentierter Struktur und realem Zustand reduzieren

Wichtig:

- Der konkrete technische Aufbau kann je nach System variieren.
- Für das Starter-Repo reicht hier zunächst ein sichtbarer Platzhalter mit klarer Funktion.

> **Hinweis:** Eine konkrete Implementierung des Symlink Managers kann als separates Tool auf Basis von **PowerShell + WPF** bereitgestellt werden. Diese Variante ist dann zunächst **Windows-only**; eine plattformübergreifende Ausführung ist nicht Teil des Minimalstandards dieses Starter-Repos.
