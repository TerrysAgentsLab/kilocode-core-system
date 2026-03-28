# Guide: Mode Lifecycle

Standardfluss:

`01_draft -> 02_dev -> 03_active -> optional 99_inactive`

Kurzlogik:

- `01_draft` = Idee oder erster Kandidat
- `02_dev` = aktiv in Arbeit
- `03_active` = freigegeben und exportfähig
- `99_inactive` = bewusst stillgelegt

Nur Modes aus `03_active` dürfen nach `runtime/custom_modes.yaml` exportiert werden.
