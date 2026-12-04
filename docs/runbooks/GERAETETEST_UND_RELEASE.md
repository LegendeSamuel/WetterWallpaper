# Gerätetest und Release bauen

Stand: 13.11.2026

## Build-Grundlagen

Siehe [AGENTS.md](../../AGENTS.md) (Abschnitt „Build & Test-Kommandos") für `JAVA_HOME`, Gradle-Wrapper, `outside-build.gradle` (OneDrive-Workaround), `adb`-Pfad und die Debuggable-Falle (etwa Faktor 2 langsamer, gemessen 11.11.2026).

## Per adb am Gerät testen (ohne Android Studio)

Reihenfolge, die sich in mehreren Sessions bewährt hat:
1. **Immer zuerst prüfen**, ob adb das Gerät sieht und entsperrt ist: `adb devices` (Status `device`, nicht `unauthorized`), danach `adb shell dumpsys window | grep -E 'mCurrentFocus|isKeyguardShowing'`.
2. **Vor jedem Test die App-Daten sichern** (`adb pull -a /sdcard/Android/data/<paket>/files ./sicherung`), falls ein Build mit anderer Signatur installiert werden soll — siehe unten.
3. UI-Elemente über `adb shell uiautomator dump` + einen kleinen Python-Parser auf `/sdcard/*.xml` finden, danach die Dump-Datei löschen. Koordinaten nie fest verdrahten, sondern aus dem Dump lesen.
4. Keine Gesten am Bildschirmrand (löst sonst System-Zurück-Gesten aus).

## Unterschiedlich signierte Builds auf demselben Gerät tauschen

Android verweigert die Installation einer anders signierten APK über eine bestehende App. Weg, der am 13.11. funktioniert hat, **ohne** die App-Daten zu verlieren:
1. App-Daten sichern (`adb pull`, siehe oben) plus die SharedPreferences separat (`run-as <paket> sh -c 'cat shared_prefs/*.xml'`, solange die *alte* App noch debuggable ist).
2. Einen **Hilfs-Build** erzeugen: gleicher Code, `debuggable true`, aber mit dem **Ziel-Schlüssel** signiert (z. B. dem Release-Keystore). Dafür reicht `app/build.gradle` temporär umzuschreiben (`debug { debuggable true; signingConfig signingConfigs.release }`) in einer Kopie außerhalb des Repos.
3. Alte App deinstallieren, Hilfs-Build installieren.
4. Über `run-as <paket>` die gesicherten Dateien in den neuen Datenordner kopieren (adb-gepushte Dateien gehören sonst `shell`, nicht der App).
5. Den eigentlichen Ziel-Build (z. B. die fertige Release-APK) per `adb install -r` **über** den Hilfs-Build installieren — das funktioniert, weil beide denselben Schlüssel tragen.
6. Hilfs-Build-Ordner und Kopie löschen.

## Release-APK bauen und prüfen

1. `./gradlew testDebugUnitTest assembleRelease` (mit gesetztem `keystore.properties` oder den `WW_*`-Umgebungsvariablen).
2. Signatur prüfen: `apksigner verify --print-certs app-release.apk` (SHA-256-Fingerabdruck mit dem erwarteten Zertifikat vergleichen).
3. Paketdaten prüfen: `aapt2 dump badging app-release.apk` (versionName, targetSdk, `native-code`, **kein** `application-debuggable`).
4. Prüfen, dass keine Sofia-Pro-Datei im APK steckt: `unzip -l app-release.apk | grep -i sofia` muss leer sein.

## Release-Entwurf auf GitHub

```
gh release create v1.0.0 <pfad-zur-apk> --draft --title "v1.0.0" --notes-file CHANGELOG.md
```

Vor dem Veröffentlichen: Datum in `CHANGELOG.md` auf das tatsächliche Veröffentlichungsdatum setzen. **Veröffentlicht wird ausschließlich nach expliziter Freigabe des Users im Chat**, nie automatisch.

## Emulator als Aufnahme-Gerät (Screenshots/Marketing)

Für saubere Screenshots ohne private Nutzerdaten wurde ein eigenes AVD (`WWCapture`, hohe Auflösung, `hw.gpu.enabled=yes`) angelegt und ein separater App-Build mit zusätzlicher `x86_64`-ABI gebaut (normale Release-Builds sind `arm64-v8a`-only). Fotos aus `tools/input/` lassen sich per `adb push` + `run-as`-Pipe in den App-Ordner kopieren, ohne den Umweg über Google Fotos/Content-Provider.
