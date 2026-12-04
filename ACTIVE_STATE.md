# ACTIVE_STATE

**Last Updated:** 2026-12-04
**Active Agent:** Claude Code (Sonnet 5)
**Current Goal:** Release-Entwurf v1.0.0 liegt auf GitHub (noch nicht veröffentlicht, wartet auf Freigabe des Users). Projektdoku ist jetzt strukturiert unter `docs/` (siehe [docs/INDEX.md](docs/INDEX.md)); frühere Arbeitslog-Einträge liegen archiviert in [docs/2026-11-13_ARBEITSLOG.md](docs/2026-11-13_ARBEITSLOG.md).

## Nächste Schritte
1. Marketing-Material fürs Motion-Design-Video sammeln: Screenshots mit den Fotos aus `tools/input/` (Tag/Nacht/Wetter/Editor-Funktionen), siehe `marketing/video-prompt.md` und `marketing/material/`. War in Arbeit (Emulator `WWCapture` eingerichtet, erste Quellbilder zugeschnitten), noch nicht abgeschlossen.
2. GitHub-Support-Ticket zur Entfernung der alten Sofia-Pro-Commits/`refs/pull/1/head` — Antwort abwarten.
3. Play-Store-Einreichung: weiterhin nicht gestartet, siehe `docs/play/checklist.md`.
4. Vor Veröffentlichung von v1.0.0: Datum in `CHANGELOG.md` aktualisieren, Freigabe des Users einholen.

## Blocker / Gotchas
- Projekt liegt jetzt unter `C:\dev\projekte\WetterWallpaper` (umgezogen aus `C:\Users\flapp\OneDrive\_Projekte\WetterWallpaper`).
- Keystore und Sofia-Pro-Ordner liegen weiterhin unter `C:\Users\flapp\OneDrive\_Projekte\_keys\` bzw. `_fonts\SofiaPro\` — `keystore.properties`/`local.properties` referenzieren sie per absolutem Pfad.
- Nie unterschiedlich signierte Builds direkt übereinander installieren, siehe [docs/runbooks/GERAETETEST_UND_RELEASE.md](docs/runbooks/GERAETETEST_UND_RELEASE.md).
