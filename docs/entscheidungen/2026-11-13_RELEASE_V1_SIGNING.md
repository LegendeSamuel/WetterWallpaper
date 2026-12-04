# Release-Prozess v1.0.0: Signing, Keystore, Release-Entwurf

Stand: 13.11.2026

## Kontext

Nach den Portfolio- und Play-Store-Vorbereitungsphasen (siehe [docs/2026-11-13_ARBEITSLOG.md](../2026-11-13_ARBEITSLOG.md), Abschnitte „Phase 5/6") sollte ein erstes signiertes Release (v1.0.0) entstehen.

## Entscheidung

- **Signing über `keystore.properties`** (gitignored, Vorlage `keystore.properties.example`) oder Umgebungsvariablen `WW_KEYSTORE_FILE`/`WW_KEYSTORE_PASSWORD`/`WW_KEY_ALIAS`/`WW_KEY_PASSWORD`. Der Keystore selbst liegt außerhalb des Repos (`../_keys/wetterwallpaper-release.jks`, RSA 4096, Alias `wetterwallpaper`), angelegt vom User selbst (nur der User kennt das Passwort).
- **`play-prep` wurde vom User per PR #2 selbst in `main` gemergt** (13.11., 12:41 Uhr) — `main` steht seitdem auf compileSdk/targetSdk 36. Dadurch entstanden kurzzeitig zwei signierte Release-APKs für v1.0.0: eine für Ziel-API 34 (vor dem Merge gebaut, auf dem Handy getestet), eine für Ziel-API 36 (nach dem Merge, passend zum aktuellen `main`-Stand). Der GitHub-Release-Entwurf verwendet die zum jeweils aktuellen `main` passende Variante.
- **Release-Entwurf statt sofortiger Veröffentlichung:** `gh release create v1.0.0 --draft` mit der APK als Anhang und dem Changelog-Abschnitt als Notes. Veröffentlicht wird nur nach ausdrücklicher Freigabe des Users im Chat — das gilt als feste Regel für alle zukünftigen Releases.

## Folgen

- Ein Wechsel zwischen unterschiedlich signierten APKs (z. B. Debug mit Sofia Pro ↔ Release) auf demselben Gerät erfordert eine Deinstallation und damit Datenverlust der App, sofern die Daten nicht vorher gesichert und per `run-as`/Hilfs-Build zurückgespielt werden (siehe [runbooks/GERAETETEST_UND_RELEASE.md](../runbooks/GERAETETEST_UND_RELEASE.md)).
- Vor jedem echten Release: `CHANGELOG.md`-Datum auf das tatsächliche Veröffentlichungsdatum setzen (vorher steht dort „not yet released" bzw. das Datum des letzten Entwurfs).
- Play-Store-Einreichung ist davon unabhängig und weiterhin nicht gestartet (siehe `docs/play/checklist.md`).
