# Projekt-Doku WetterWallpaper

Einstiegspunkt ist [AGENTS.md](../AGENTS.md) (Architektur, Build-/Testkommandos, Richtlinien für Agents). Diese Doku ergänzt den Verlauf und die Begründungen.

## Entscheidungen (`entscheidungen/`)

Warum etwas so gelöst ist, chronologisch:

| Datum | Thema |
|---|---|
| [2026-10-13](entscheidungen/2026-10-13_PROJEKTIDEE.md) | Projektidee und Zielsetzung (Ursprung statt Samsungs Wetterfilter) |
| [2026-10-17](entscheidungen/2026-10-17_WETTER_AUF_DER_SCHEIBE.md) | Richtungswechsel: Wetter auf der Scheibe (Frost/Regentropfen) statt Schnee/Nässe im Foto |
| [2026-11-11](entscheidungen/2026-11-11_LIZENZ_SCHRIFT_MIT.md) | Lizenz MIT, Schrift Lexend statt Sofia Pro, Git-Historie bereinigt |
| [2026-11-13](entscheidungen/2026-11-13_RELEASE_V1_SIGNING.md) | Release-Prozess v1.0.0: Signing, Keystore, Release-Entwurf |

## Runbooks (`runbooks/`)

| Dokument | Zweck |
|---|---|
| [GERAETETEST_UND_RELEASE.md](runbooks/GERAETETEST_UND_RELEASE.md) | adb-Gerätetest, signierte Builds tauschen, Release bauen und als GitHub-Entwurf anlegen, Emulator als Aufnahme-Gerät |

## Play Store (`play/`)

Vorbereitungsunterlagen für eine mögliche Play-Store-Einreichung (noch nicht eingereicht): `checklist.md`, `data-safety.md`, `privacy-policy.md`, `store-listing.md`.

## Vollständiges Arbeitslog

[2026-11-13_ARBEITSLOG.md](2026-11-13_ARBEITSLOG.md) ist das frühere `ACTIVE_STATE.md` (Stand bis 13.11.2026, chronologisch von unten nach oben, jede Session-Notiz einzeln). Dient als Archiv und Beleg für Details, die oben nicht wiederholt werden. Laufender Stand steht in [ACTIVE_STATE.md](../ACTIVE_STATE.md) im Projektwurzel.

## Herkunft dieser Doku (04.12.2026)

Diese Struktur wurde am 04.12.2026 angelegt, als der User die Projektdokumentation zentral über Git organisiert hat (siehe `agent-kit/docs` für die projektübergreifende Variante). Vorher lebte die gesamte Historie als ein einziges, sehr langes `ACTIVE_STATE.md` plus verstreute Claude-Code-Chat-Sitzungen (14.10. bis 13.11.2026, mehrere hundert MB an Transkripten unter `~/.claude/projects/`). Die wichtigsten Entscheidungen daraus sind oben verlinkt; Details zu einzelnen Features stehen weiter im Arbeitslog.
