# Projektidee und Zielsetzung

Stand: 13.10.2026

## Kontext

Samsungs One UI bot nach einem Update einen „Wetter"-Filter für den Sperrbildschirm an: Regen, Schnee und Lichtstimmung nach Tageszeit, als flacher Filter über dem Foto, laut Systemhinweis „mit KI erstellt".

## Entscheidung

Der User wollte das selbst und richtig bauen statt eines Filters: ein Foto wird in Ebenen zerlegt (Hintergrund, Motiv, Tiefe), die Uhr sitzt zwischen den Ebenen (wie bei Apples Sperrbildschirm, z. B. vom Berg angeschnitten), und Tageszeit sowie echtes Wetter verändern die Szene selbst statt nur einen Filter darüberzulegen.

Leitplanken von Anfang an:
- Volle Gestaltungsfreiheit pro Element (Hintergrund, Uhr, Schrift, Größe …), keine festen Presets.
- Alles läuft auf dem Gerät, keine Cloud-Bild-KI im laufenden Betrieb.
- Akku-Optimierung ist dem User wichtig.
- Zielgerät: Samsung Galaxy S24 Ultra.

## Folgen

- Technische Basis: Depth Anything V2 Small (ONNX) für die On-Device-Tiefenschätzung, siehe [architektur/UEBERBLICK.md](../architektur/UEBERBLICK.md).
- Der ursprüngliche Plan „Schnee/Nässe ins Foto malen" wurde später verworfen, siehe [2026-10-17_WETTER_AUF_DER_SCHEIBE.md](2026-10-17_WETTER_AUF_DER_SCHEIBE.md).
