# 30. Dezember 2026 — Oblivion: Ultimate Vita Edition — Entwicklungsupdate zum Jahresende

*Interne Entwicklung · Keine neue öffentliche Version · Kein Veröffentlichungstermin*

[Zur Projektseite](../languages/DE.md) · [Vorheriges Devlog](2026-12-25-p1300-native-renderer-de.md)

[English](2026-12-30-end-of-december.md) · [Deutsch](2026-12-30-end-of-december-de.md) · [Français](2026-12-30-end-of-december-fr.md) · [Italiano](2026-12-30-end-of-december-it.md) · [Español](2026-12-30-end-of-december-es.md)

## Was bedeutet das für Spieler?

- Die Bodentexturen in Städten sind korrigiert; Wälder und Charakterdarstellung laufen schneller.
- In den getesteten Innenräumen, Dialogen und Landschaften etwa 25–38 FPS. Große Kämpfe und Menschenmengen im Marktbezirk weiterhin etwa 11–20 FPS.
- Diese Verbesserungen sind noch in Entwicklung und nicht Teil der öffentlichen Version v0.0.3 (p983).

Noch nicht überall mit stabiler Bildrate spielbar, aber diese Woche war eine der nützlichsten bisher. Die Städte sehen besser aus, in den Wäldern läuft es flüssiger. Menschenmengen und große Kämpfe bleiben die größte Hürde.

Alle Leistungswerte stammen von meiner echten PS Vita OLED (PCH-1000) mit 444 MHz CPU-Takt, nicht von einem Emulator. Die Hardware ist unverändert. Ziel bleiben native 960×544, volle Bildqualität und kein Übertakten. Die Messwerte gelten für die jeweiligen Szenen, nicht für das ganze Spiel.

## Was wurde verbessert?

- **Stadtboden:** Der flache, blasse Boden in der Kaiserstadt und anderen ummauerten Städten ist korrigiert. Die Bezirke zeigen wieder den texturierten Originalboden; für mich sieht er so gut aus wie im Original.
- **Wälder:** Die Bäume benötigen in den getesteten Ansichten rund 22 % weniger zu schattierende Blattfläche, ohne sichtbaren Unterschied. In manchen Waldansichten spart das bis zu 3–4 ms pro Bild; die Wälder erreichen dort ungefähr 30 FPS.
- **Charakterdarstellung:** Die GPU-Daten für Körperteile werden schneller aufgebaut, was in den getesteten Kämpfen etwa 1,5–2 ms pro Bild spart.
- **Stabilität:** Wird beim Start das Grafikspeicherbudget überschritten, wird dies jetzt sauber behandelt, statt abzustürzen.
- **Hardwaretests:** Die OLED dient für Leistungsmessungen, die Slim für mehrstündige Stabilitätstests mit Hunderten Türwechseln in einer Sitzung, um Speicherlecks und Abstürze zu finden.

## Aktueller Stand (ehrlich)

Die wichtigste Erkenntnis dieser Woche: In Menschenmengen limitiert die CPU, nicht die GPU. Günstigere Grafik hilft dort kaum. Als Nächstes geht es um die Kosten der NPC-KI, Physik und Übergabe von Zeichenbefehlen sowie darum, geeignete Arbeit vom CPU-Hauptkern auf andere Kerne zu verlagern.

Das Ziel bleibt **stabile 30 FPS oder mehr überall**, bei nativer Auflösung und voller Qualität, ohne Übertakten. Wenn die Vita es schafft, gerne noch mehr. Kein Veröffentlichungstermin; Updates kommen, wenn sie fertig sind. 🐇

## Screenshots — echte OLED-Hardware

*Sieben originale 960×544-Spielaufnahmen von der echten OLED. FPS und mittlere Bildzeiten sind die eingeblendeten Einzelmessungen, keine dauerhaft erreichte Leistung in der gesamten Umgebung.*

| | |
| --- | --- |
| [![01 — Nahaufnahme im Dialog mit Rindir — 38,2 FPS (26,17 ms)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)<br>**01 — Nahaufnahme im Dialog mit Rindir — 38,2 FPS (26,17 ms)** | [![02 — Innenraum von Rindirs Laden — 34,3 FPS (29,19 ms)](../images/2026-12-30-end-of-december/02-rindir-interior.png)](../images/2026-12-30-end-of-december/02-rindir-interior.png)<br>**02 — Innenraum von Rindirs Laden — 34,3 FPS (29,19 ms)** |

| | |
| --- | --- |
| [![03 — Waldansicht — 31,7 FPS (31,59 ms)](../images/2026-12-30-end-of-december/03-forest.png)](../images/2026-12-30-end-of-december/03-forest.png)<br>**03 — Waldansicht — 31,7 FPS (31,59 ms)** | [![04 — Landschaft — Dienstbotenquartier — 32,0 FPS (31,21 ms)](../images/2026-12-30-end-of-december/04-countryside-house.png)](../images/2026-12-30-end-of-december/04-countryside-house.png)<br>**04 — Landschaft — Dienstbotenquartier — 32,0 FPS (31,21 ms)** |

| | |
| --- | --- |
| [![05 — Offene Landschaft am See — 24,8 FPS (40,29 ms)](../images/2026-12-30-end-of-december/05-lake.png)](../images/2026-12-30-end-of-december/05-lake.png)<br>**05 — Offene Landschaft am See — 24,8 FPS (40,29 ms)** | [![06 — Kaiserstadt — korrigierter texturierter Boden — 36,3 FPS (27,58 ms)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)<br>**06 — Kaiserstadt — korrigierter texturierter Boden — 36,3 FPS (27,58 ms)** |

[![07 — Marktbezirk — Menschenmenge — 11,2 FPS (89,29 ms)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)<br>**07 — Marktbezirk — Menschenmenge — 11,2 FPS (89,29 ms)**

> [!WARNING]
> Eine rechtmäßig erworbene Kopie des PC-Originals von 2006 ist erforderlich. Originalspieldaten sind nicht enthalten. Bitte keine Spieldateien, vorkonvertierten Daten oder unerlaubten Downloadlinks anfragen oder teilen.
