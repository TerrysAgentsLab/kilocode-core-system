# Repo Structure

Dieses Beispiel trennt bewusst zwischen:

- `custom-modes/` für kanonische Quellen
- `runtime/` für KiloCode-Zielartefakte
- `templates/` für Startvorlagen
- `guides/` für Prozesslogik
- `lab/` für Tests und Reviews
- `tools/` für systemrelevante Betriebswerkzeuge
- `SYMLINKS.md` für das Inventar zwischen Repo-Quelle und Live-Pfad

Wichtig:

- Die Quelle ist nicht die Runtime-Datei.
- Exportiert wird nur aus `03_active/`.
- `SYMLINKS.md` beschreibt die gewollten Verbindungen, der `symlink-manager` prüft oder erzeugt sie technisch.
- Der `symlink-manager` gehört zur Betriebsinfrastruktur des Systems.
