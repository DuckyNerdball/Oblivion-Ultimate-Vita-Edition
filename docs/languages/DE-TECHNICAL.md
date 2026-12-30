# Technik & Leistung — Oblivion Ultimate Vita Edition

[Startseite](DE.md) · [Installation](DE-INSTALLATION.md) · [FAQ](DE-FAQ.md) · [Bekannte Probleme](DE-KNOWN-ISSUES.md) · [Update / Rollback](DE-UPGRADE.md) · [Versionshinweise & Downloads](DE-RELEASE.md) · [Technik & Leistung](DE-TECHNICAL.md) · [Credits & Historie](DE-CREDITS.md)

[English](../technical/TECHNICAL-GLOSSARY.md) · [Deutsch](DE-TECHNICAL.md) · [Français](FR-TECHNICAL.md) · [Italiano](IT-TECHNICAL.md) · [Español](ES-TECHNICAL.md)

**Für Spieler:** Wir möchten weniger Ruckler, kürzere Ladezeiten und stabilere Kämpfe und Reisen, ohne das ursprüngliche Spiel zu verändern. Dazu verteilen wir die Arbeit effizienter zwischen CPU und GPU, vermeiden doppelte Grafikarbeit und bereiten Ressourcen vor. Das bedeutet nicht, dass die gesamte Welt schon mit 30 FPS läuft.

## Technische Details für Entwickler

| Begriff | Einfach erklärt | Technische Erklärung |
| --- | --- | --- |
| ARMv7 / native Ausführung | Läuft direkt auf der Vita, nicht als Stream. | Kompilierte Engine-Anpassung von TES4Decomp/Viblivion; kein Windows-EXE-Interpreter. |
| GXM / vitaGL | Direktere Nutzung des Grafikchips. | Native SceGxm-Draw-Submission mit vitaGL-Fallback; Shader-Übersetzung und persistenter Programmcache. |
| Draw Call / Lighting Pass | Weniger wiederholtes Zeichnen derselben Fläche. | CPU-seitige State-/Command-Submission; kompatible Lichtpässe zusammenfassen, Lichtbereiche begrenzen; GPU-Mehrkosten und Bildgleichheit prüfen. |
| Render-Thread / CPU-GPU-Overlap | Grafik und Spielsimulation können parallel arbeiten. | Aufzeichnung und Wiedergabe von Render-Commands; Buffer-Snapshots, Synchronisationskosten, Thread-Affinität und GPU-Backpressure messen. |
| GPU-Skinning / FaceGen | Charaktere effizienter animieren und darstellen. | GPU-Skinning als Entwicklungsziel: gewichtete Bone-Transforms im Vertexpfad; FaceGen-Meshes, Texturen und Morph-Caches optimieren; Animation, Material und Lebensdauer prüfen. |
| NEON / SIMD | Mehrere Berechnungen gleichzeitig. | ARM-Vektoroperationen für Transformationen, Speicheroperationen und geeignete Hotpaths; Alignment und numerische Gleichheit prüfen. |
| Streaming / Offline-Asset-Compiler | Daten im Hintergrund laden, auf dem PC vorbereiten. | Asynchrones I/O, Dekompression, gepufferte Plugin-Reads, vorbereitete Ressourcenpakete, Caches und explizite Ressourcenlebensdauer; Offline-Compiler als Entwicklungsrichtung. |
| LOD / Sichtbarkeit | Unnötige Details in der Ferne vermeiden. | Culling, einfachere Geometrie, Sichtbarkeits- und Ressourcenbudgets; keine Gameplay-Akteure unbemerkt entfernen. |
| Frame-Pacing / 1%-Lows | Weniger kurze Ruckler trotz gleicher Durchschnitts-FPS. | Framezeitverteilung, p95/p99 und langsamer Rand der Messreihe; genaue 1%-Low-Definition im Messbericht. |
| Shader-Cache / adaptive Auflösung | Vorbereitete Grafikprogramme wiederverwenden; Auflösung bei Bedarf senken. | Persistente Shader-Programme; dynamische interne 3D-Skalierung getrennt von Display/UI. 50% linear = ca. 25% Pixel. |

## Physische Benchmarks — Messbedingungen

Reale PS Vita OLED (p530), ARM 444 MHz / GPU 222 MHz, Bus 222 MHz, Crossbar 166 MHz, Engine-Heap 288 MB, Display 960×544. Interne Skala 50% oder 100%; 160 Gameplay-Frames pro stationärem Abschnitt nach 2 s Aufwärmzeit, Menü/Laden ausgeschlossen. Experimentelle Einstellungen, u. a. Schatten und Gras aus. Die Messungen sind sequenziell, nicht randomisiert. Vergleich p513/p530 und A/B innerhalb p530 getrennt betrachten.

## Ausgewählte Messergebnisse

| Szene | Skala | Aus / Vorher | An / Nachher | Vergleich |
| --- | --- | ---: | ---: | --- |
| Markt | 100% | 29.4 FPS | 31.9 FPS | p530 kombinierte A/B-Optimierungen |
| Rindir | 50% | 21.7 FPS | 30.3 FPS | p530 kombinierte A/B-Optimierungen |
| Glenroy | 50% | 9.8 FPS | 12.2 FPS | p530 kombinierte A/B-Optimierungen |
| Cyrodiil | 100% | 19.0 FPS | 21.6 FPS | p530 kombinierte A/B-Optimierungen |
| Kleiner Dungeon | 50% | 18.2 FPS | 20.5 FPS | p513 → p530 |
| Draußen | 50% | 26.6 FPS | 31.6 FPS | p513 → p530 |
| Markt | 100% | 29.9 FPS | 31.8 FPS | p513 → p530 |
| Rindir oben | 100% | 80.3 ms | 72.6 ms | p546 GXM aus/an |
| Glenroy, Slim | 50% | 68.7 ms | 63.9 ms | p589 Reflexe aus/auto |
| Glenroy, OLED | 50% | 57.8 ms | 54.4 ms | p589 Reflexe aus/auto |
| Rindir, Slim | 50% | 64.1 ms | 58.1 ms | p589 Reflexe aus/auto |
| Rindir, OLED | 50% | 51.2 ms | 48.6 ms | p589 Reflexe aus/auto |

## Interpretation und Grenzen

Die p530-A/B-Gewinne sind kombiniert, nicht nur GXM. Rindir bei 50%: 46,1 → 33,0 ms/Frame (+39,6% FPS). Bei p530 (AI eingefroren) sank die GPU-Wartezeit in Rindir beim Wechsel von 100% auf 50% von 82,9 auf 0,4 ms; das ist CPU-Wartezeit in GXM, keine direkte GPU-Ausführungszeit. Markt bei 50%: AI aus/an 28,1 → 39,9 ms. Draußen bei 50% mit aktiver AI: 32,1 FPS im Mittel, aber 1%-Low 8,7 FPS. Glenroy ist aus dem Cross-Build-Vergleich ausgeschlossen: p513 187 Draws/62.832 Dreiecke, p530 1.059/404.606, also nicht vergleichbar. Unterschiedliche Kamera-/Akteurzustände, Render-Skalen und Bildqualität beachten. 107/107 gemeldete Benchmarksegmente bedeuten keine ganze Spielvalidierung. Emulator-FPS sind keine Hardware-FPS. 30 FPS = 33,3 ms, 40 FPS = 25 ms, 60 FPS = 16,7 ms.

**Neuer Test — 25. Dezember (p1300):** Räume werden mit auf dem PC vorbereiteten Daten direkt vom Grafikchip der Vita gezeichnet. Dieselbe Ladenansicht ohne sichtbare Figuren: 42,0 → 17,3 ms pro Bild (ca. 24 → 58 FPS) bei voller Auflösung, ohne FPS-Limit. Figuren und Außenbereiche nutzen noch den alten Renderer. [Entwicklungsupdate und Vergleichsbilder](../devlogs/2026-12-25-p1300-native-renderer-de.md). Kein öffentliches Release.

**Entwicklungsupdate — 30. Dezember:** Auf der echten OLED (CPU 444 MHz) etwa 25–38 FPS in getesteten Innenräumen, Dialogen und Landschaften, etwa 11–20 FPS bei Menschenmengen und großen Kämpfen. Stadtboden und Wald verbessert; CPU-Limit in Menschenmengen. [Devlog und sieben Screenshots](../devlogs/2026-12-30-end-of-december-de.md). Keine neue öffentliche Version.

## Entwicklungsrichtung

Zuerst stabile 30 FPS, langfristig stabile 60 FPS bei voller Auflösung, wenn die Hardware es zulässt. Prioritäten: korrekte Grafik, NPC-/Animationskosten, redundante Draws, Sichtbarkeit, Speicher und Streaming, Save/Load, Quests, DLCs und Audio. Kontrollierte stationäre und dynamische Tests ergänzen sich. Neue Experimente brauchen physische Validierung; keine Garantie oder Termine.

[Englischer Originalbericht (optional): BENCHMARK_RESULTS.md](../technical/BENCHMARK_RESULTS.md) · [Englischer Originalbericht (optional): TECHNICAL-GLOSSARY.md](../technical/TECHNICAL-GLOSSARY.md) · [Versionshinweise & Downloads](DE-RELEASE.md)

[Startseite](DE.md)
