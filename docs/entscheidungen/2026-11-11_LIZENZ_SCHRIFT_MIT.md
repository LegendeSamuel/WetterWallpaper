# Lizenz MIT, Schrift Lexend statt Sofia Pro, Git-Historie bereinigt

Stand: 11.11.2026

## Kontext

Das Repo sollte auf Portfolio-Stand gebracht und öffentlich nutzbar werden (`github.com/LegendeSamuel/WetterWallpaper`). Zwei Dinge standen dem entgegen:
1. Die UI nutzte Sofia Pro, eine lizenzierte Schrift des Users, die nicht öffentlich verteilt werden darf — auch nicht versteckt im Build oder in der Git-Historie.
2. Die Code-Lizenz war offen (Platzhalter „MIT | GPL-3.0 | keine").

## Entscheidung

- **Lizenz:** MIT (vom User am 11.11. per Auswahl bestätigt). `LICENSE` enthält nur den reinen MIT-Standardtext, damit GitHub ihn automatisch als „MIT" erkennt (ein ursprünglicher Zusatzhinweis auf Drittlizenzen wurde entfernt und in `THIRD_PARTY_NOTICES.md` verlagert).
- **UI-Schrift:** Lexend (SIL OFL 1.1) ersetzt Sofia Pro im Repo vollständig. Sofia Pro bleibt nur lokal für Debug-Builds nutzbar, über `local.properties`-Schlüssel `brandFonts.dir` (zeigt auf einen Ordner außerhalb des Repos); ein Gradle-Check (`mergeReleaseResources`) bricht den Release-Build ab, falls eine Datei mit „sofia" im Namen hineingerät.
- **Historie bereinigt:** Sofia-Pro-Dateien und eine HTML-Datei, die sie als Base64 einbettete (`marketing/wetter-reel.html`), wurden aus der gesamten Git-Historie entfernt (`git filter-branch`, danach Force-Push mit Lease auf `main`, `play-prep`, `docs/readme`). Freigabe dafür hat der User ausdrücklich im Chat erteilt.

## Folgen

- Alte Commit-Hashes vor dieser Bereinigung sind ungültig; wer einen alten Klon hatte, musste neu klonen.
- GitHub hielt den alten Stand zunächst noch über `refs/pull/1/head` (PR #1) und über Commit-Hashes per API erreichbar. Der User hat deshalb ein Support-Ticket bei GitHub gestellt (Entfernung sensibler Daten nach Historien-Rewrite); Ausgang war bei Redaktion dieser Zeilen offen.
- README-Abschnitte, die zuvor unbelegte Begründungen nannten („reines Java statt Shader", „warum Open-Meteo"), wurden auf im Code nachprüfbare Fakten gekürzt.
- Spätere Session (13.11.): Als auf dem Handy von der Release-APK (signiert mit dem Release-Schlüssel) auf den gewohnten Debug-Build mit Sofia Pro zurückgewechselt werden sollte, stellte sich heraus, dass unterschiedlich signierte Builds sich nicht gegenseitig überschreiben lassen (Deinstallation nötig, Datenverlust). Der User entschied daraufhin, keine eigene Debug-Version mit Sofia Pro mehr auf dem Handy zu brauchen — auf dem Gerät bleibt dauerhaft die Lexend-Version.
