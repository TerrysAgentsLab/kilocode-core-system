# Tools

Dieser Ordner enthält die systemrelevanten Betriebswerkzeuge des Beispiel-Repos.

Er ist nicht Dekoration, sondern Teil der praktischen Nutzbarkeit des Systems.

Typische Aufgaben dieses Bereichs:

- Export von aktiven Modes in Runtime-Dateien
- Validierung der Struktur oder Inhalte
- Patch-/Deployment-Helfer für bekannte KiloCode-Gaps
- Symlink-Management für Live-Pfade

Empfohlene Unterbereiche:

- `exporter/`
- `validators/`
- `patchers/`
- `symlink-manager/`

Wichtig:

- Nicht jedes Starter-Repo braucht sofort lauffähige Tools.
- Aber die Struktur sollte sichtbar machen, dass diese Schicht Teil des Systems ist.
