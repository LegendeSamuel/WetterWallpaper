# Richtungswechsel: Wetter auf der Scheibe statt im Foto

Stand: 17.10.2026

## Kontext

Der ursprüngliche Ansatz malte Schnee, Nässe und Pfützen direkt ins Foto (`SnowCover.java`, `WetGround.java`), aus Tiefe, Helligkeit und Neigung geschätzt. Bei einem Test mit einem Bokeh-Foto (Frosch, stark unscharfer Hintergrund) versagte das sichtbar:
- Schnee war eine flache, blaugraue Fläche ohne Struktur, teils scharf begrenzt auf unscharfen Bildbereichen (ein rechteckiger Fleck landete auf dem Froschkopf).
- Der Nachthimmel-Austausch ließ ausgefranste Kanten an Wolkenresten stehen.
- Grundproblem: Die Heuristiken (Tiefe, Farbe, Neigung) erraten Bildphysik aus einem flachen 2D-Foto — das bricht bei unscharfen Bereichen zusammen, wo Tiefe und Struktur fehlen.

Zur Entscheidung wurden sechs Richtungen durchgespielt (A: Heuristik verfeinern, B: Himmel nur umfärben statt ersetzen, C: Cloud-KI erzeugt fertige Wettervarianten pro Foto, D: KI-Variante als regelbare Ebene, E: On-Device-Bildgenerierung, F: Wetter auf einer Glasscheibe vor dem Foto). Ein Kostentest mit Cloud-Bildmodellen (GPT Image 2.5, Nano Banana 2.1, FLUX 3) wurde durchgeführt, um Variante C/D zu bewerten.

## Entscheidung

Richtungswechsel zu **Variante F**: Nur noch Farbfilter auf dem Foto (Licht, Sättigung), kein Schnee/keine Nässe mehr im Bild selbst. Stattdessen „Wetter auf der Scheibe" — ein Fenster-Effekt vor der Szene:
- Frost wächst vom Rand ein (ab ~1 °C, voll bei −7 °C).
- Regentropfen laufen über die Scheibe, zeigen das Foto als Linse, trocknen nach Ende des Regens.
- Fallender Schnee und fallende Blätter bleiben als Partikel.

Begründung des Users: Das funktioniert mit jedem Foto unabhängig von Tiefe/Schärfe, sieht nie physikalisch falsch aus, und spart die Cloud-Kosten und den Datenschutz-Nachteil von Variante C/D.

## Folgen

- Entfernt: `SnowCover.java`, `WetGround.java`, `tools/pc_harness/SnowHarness.java`, `Scene.upness`, die Ebenen `wet`/`snow`/`puddles`. Die Szenenberechnung wurde dadurch ca. 4 s schneller.
- Neu: `Frost.java`, `RainOnGlass.java`, `WindowGlass.java` (reines Java, eigene Selbsttests, PC-Vorschau über `tools/pc_harness/GlassHarness.java`).
- Der Himmelsübergang („Himmel nach Tageszeit") blieb bestehen und wurde am 17.10. abends zusätzlich weich überblendbar gemacht (Regler `scene.skySoftness`).
