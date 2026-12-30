# 15. Dezember 2026 — STEP288: Die nächste Grenze ist das Charakter-Rendering

**Vom spielbaren nativen Port zu einer schrittweise spezialisierten Vita-Engine.**

*Entwicklungsstand am Abend. Öffentlich: v0.0.2 (p589). Hardwaretest: p610 auf PS Vita Slim. Letzter bestätigter interner Build: p620. Kein neues Release.*

[English](2026-12-15-step288-character-architecture.md) · [Deutsch](2026-12-15-step288-character-architecture-de.md) · [Français](2026-12-15-step288-character-architecture-fr.md) · [Italiano](2026-12-15-step288-character-architecture-it.md) · [Español](2026-12-15-step288-character-architecture-es.md)

[Zur Startseite](../languages/DE.md) · [Technik und Leistung](../languages/DE-TECHNICAL.md) · [Versionshinweise](../languages/DE-RELEASE.md) · [Vorheriges Devlog (Englisch)](2026-12-14-step286-engine-progress.md) · [Nächstes Devlog (Englisch)](2026-12-16-step288-hardware-progress.md)

## Was bedeutet das für normale Spieler?

- **Was besser wurde:** Version v0.0.2 brachte Unterstützung für fünf Spielsprachen und ein neues PC-Vorbereitungstool. Manche Bereiche liefen auf einer echten Vita bereits flüssig.
- **Was noch Arbeit braucht:** Kämpfe gegen Wachen oder Begegnungen mit mehreren Charakteren konnten das Spiel noch deutlich verlangsamen. Die internen Kampftests waren ermutigend, doch frühere Abstürze und Hänger waren noch nicht nachweislich behoben.
- **Verfügbarkeit und Tests:** Die Arbeit an einer schnelleren Darstellung der Charaktere begann, ohne die originalen Quests, Kämpfe oder die Spielwelt zu verändern. Diese neue Arbeit war noch kein öffentliches Update.

Heute erschien v0.0.2 mit Vorbereitungstool V3, fünf Sprachen und zuvor getesteten Verbesserungen. Vielen Dank für eure Unterstützung! Eine unfreiwillige Reise ins Gefängnis wurde heute zu einem besonders aufschlussreichen Leistungstest. 🐇

## Was wurde auf echter Hardware gezeigt?

Teile von Cyrodiil erreichen beim Spielen und Bewegen bereits ungefähr 30 FPS. Charaktere und Kämpfe bleiben eine große Herausforderung: In derselben Gefängniszelle sank die Bildrate von 30 auf etwa 13–15 FPS, als zwei Wachen den Spieler angriffen.

<div align="center">
<img src="../images/v0.0.1/goblin%20fight.png" width="650" alt="Früheres Kampffoto auf echter Vita">
<p><em>Historisches Foto von p513, keine Aufnahme des heutigen Gefängnistests.</em></p>
</div>

| Slim-Test (p610) | Ergebnis |
| --- | --- |
| Sitzung 7, natürliche Verhaftung | Richtiger Laden und Ausgang; kein Absturz. Kein Kopfgeld und kein Kampf: kein gültiger Reproduktionstest nach einem Kampf. |
| Sitzung 8, erzwungene Verhaftung | Drei Kämpfe und Ausgänge, 87 Angriffe, vier getötete Gegner, kein Absturz; manuelle Eingabe im Außendialog nötig. |
| Sitzung 9, alte Speicherbereinigung | 42 Angriffe, zwei getötete Gegner, ein Ausgang ohne Absturz. Unerwartete Inhaftierung unterbrach die Vergleichsmessung. |

p610 verhindert die Aktivierung einer Tür in einer anderen Zelle und behält bei der neuen Speicherbereinigung den gerade verlassenen Innenraum. Sitzung 7 bestätigte 162 → 155 MB Heap, kein gepufferter Innenraum freigegeben. Mit alter Bereinigung in Sitzung 9: 177 → 160 MB, ein Innenraum freigegeben. Die Ursache des früheren Absturzes ist nicht bewiesen; der ursprüngliche Freeze und der spätere Crash bleiben offen.

| Kampfrunde (Sitzung 8) | FPS | Draw Calls/Frame | Dreiecke/Frame |
| --- | ---: | ---: | ---: |
| 1 | 22,3 | 236 | 235.420 |
| 2 | 18,9 | 368 | 352.010 |
| 3 | 16,0 | 418 | 496.109 |

Adaptive interne Auflösung etwa 50–70%, ARM 444 MHz / GPU 222 MHz, 30-FPS-Limit. Kamerawinkel, Kampf und zurückbleibende Körper änderten sich. Kein kontrollierter A/B-Vergleich.

## Gefängnis: warum Charaktere so wichtig sind

Das Skript wählte versehentlich die Inhaftierung. Die Zellprüfung stoppte es korrekt in The Bastion (0002C17C). Nach einem manuellen, gescheiterten Dietrichversuch griffen zwei Wachen an. Das Spiel wurde manuell beendet.

Bei beobachteten 70% Render-Skalierung zeigte ein RHI-Messfenster im Kampf 72,7 ms/Frame (13,8 FPS), 62,7 ms Beschäftigung des Renderthreads, 503 Draw Calls und laut Entwickleranalyse 471 native GXM-Draws pro Frame. Etwa 79 Bone-Palette-Uploads pro Frame wurden im Kampf beobachtet. Auch KI kostet mehr Zeit. Renderthread-Zeit ist keine reine GPU-Laufzeit; überlappende Zeiten dürfen nicht einfach addiert werden.

Einfach gesagt: Nicht weniger Wachen oder schlechtere Grafik, sondern weniger redundante Arbeit für dieselben Charaktere.

## Technik und nächste Schritte

p615/p616 prüft Bewegung, Kameradrehung, Zellwechsel und Angriffe. In Vita3K wurde Stillstand korrekt abgelehnt; Laufen, Drehen und Türwechsel bestanden. Der lange p617-Test hat noch einen Fehler bei Schleife 15. p620 ist mit expliziten Verhaftungsregeln und Zellprüfungen kompiliert, die Validierung (auch in anderen Sprachen) steht aus.

Ein naher Wachmann verursachte im kontrollierten Vita3K-Dungeon rund 44 zusätzliche Draw Calls und 57–78 Tausend zusätzliche Dreiecke. Die experimentelle Zusammenlegung von AD3- und Texturpasses ist implementiert, Farbabweichungen bleiben offen; standardmäßig deaktiviert. Keine gemessene Hardware-Beschleunigung daraus.

<details>
<summary><strong>Architektur für Entwickler</strong></summary>

Ein separater, optionaler Vita-nativer Charakterrenderer soll neben dem bestehenden Renderer entwickelt werden. Ziele: persistente GXM-Geometrie und Renderpakete, GPU-Skinning, Wiederverwendung von Bone Palettes, weniger Beleuchtungspasses, Material-/Shader-Caches, Offline-Asset-Verarbeitung am PC, FaceGen und Ausrüstung, frühe Sichtbarkeitsprüfung, Ragdolls, NEON und sichere Multicore-Verarbeitung. Relevante OpenSK-Vita-Implementierungen werden mit Attribution untersucht und angepasst; eine fertige Integration wird noch nicht behauptet. Tests mit 0, 1, 2, 4 und 8 Charakteren sollen bei gleicher Kamera, Beleuchtung und gleichem Zustand vergleichen. Vita3K prüft Korrektheit, echte Vita entscheidet Leistung.

</details>

Wenn die modulare Strategie funktioniert, können weitere gemessene Engpässe (Welt, Beleuchtung, Streaming, Speicher) schrittweise ersetzt werden. Originale Quests, KI, Kampf, Physik, Dialoge, Speicherstände, Audio, zehn DLCs und fünf Sprachen bleiben Anforderungen. Bestehende Implementierung bleibt als Fallback. Ziel zuerst stabile 30 FPS, danach 40–60 soweit möglich; native 960×544 und Bildqualität sind Ziele, keine Garantie.

**Öffentlich bleibt v0.0.2 (p589). Kein neuer VPK und kein Veröffentlichungstermin.** ❤️🐇

*Basis: interne STEP288-Berichte bis p620 und physische Slim-Sitzungen 7–9 vom 15.12.2026.*
