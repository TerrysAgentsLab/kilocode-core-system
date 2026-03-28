# Example Symlink Inventory

Dieses Beispiel zeigt, wie ein kleines `SYMLINKS.md` in einem repo-basierten KiloCode-Versioning-System aussehen kann.

Wichtig:

- `SSOT` ist relativ zum Repo-Root gedacht
- `Live-Pfad` ist ein lokaler Zielpfad
- die Pfade sind hier bewusst beispielhaft

## Custom Modes

### Active Custom Modes

Kind: Mode
SSOT: `custom-modes/03_active/`
Live-Pfad: `C:\Users\example\.kilocode\custom-modes`
Type: Directory-Symlink

## Runtime

### Custom Modes Registry

Kind: Runtime
SSOT: `runtime/custom_modes.yaml`
Live-Pfad: `C:\Users\example\AppData\Roaming\KiloCode\custom_modes.yaml`
Type: Datei-Symlink

## Tools

### Symlink Manager

Kind: Tool
SSOT: `tools/symlink-manager/`
Live-Pfad: `C:\Tools\kilocode-core-system\symlink-manager`
Type: Junction
