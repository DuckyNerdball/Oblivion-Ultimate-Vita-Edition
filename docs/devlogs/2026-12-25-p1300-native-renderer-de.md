# 25. Dezember 2026 — Oblivion: Ultimate Vita Edition — Der native Renderer nimmt Form an (p1300)

*Interner Entwicklungsbuild p1300 · Keine neue öffentliche Version · Kein Veröffentlichungsdatum angekündigt*

[Zurück zum Projekt](../languages/DE.md) · [Vorheriges Devlog](2026-12-22-p1126-p1143-development-update-de.md) · [Nächstes Devlog](2026-12-30-end-of-december-de.md)

[English](2026-12-25-p1300-native-renderer.md) · [Deutsch](2026-12-25-p1300-native-renderer-de.md) · [Français](2026-12-25-p1300-native-renderer-fr.md) · [Italiano](2026-12-25-p1300-native-renderer-it.md) · [Español](2026-12-25-p1300-native-renderer-es.md)

## Was bedeutet das für normale Spieler?

- **Was besser wurde:** Derselbe Laden ohne sichtbare Personen lief auf einer echten Vita bei voller Auflösung mit etwa 58 statt 24 FPS. Manche Räume laufen jetzt deutlich flüssiger.
- **Was noch Arbeit braucht:** Charaktere bremsen das Spiel weiterhin, manche Ego-Perspektiven werden schwarz und Außenbereiche verwenden noch den alten Renderer.
- **Verfügbarkeit:** Dies ist ein Entwicklungstest, kein Download. Stabile 60 FPS sind das Ziel, nicht die aktuelle Spielgeschwindigkeit.

Frohe Weihnachten! 🎄 Heute bekommt die Vita ein schönes Geschenk: den ersten großen Schritt zu einer neuen Art, Oblivions Welt darzustellen.

Die Screenshots stammen aus einem unbeaufsichtigten Hardwaretest mit p1300 auf meiner echten PS Vita OLED (PCH-1000) am 25. Dezember. Sie stammen nicht aus einem Emulator. Oben rechts stehen die Live-FPS und die durchschnittliche Frame-Zeit der jeweiligen Testreihe. Gemessen wird ohne FPS-Limit in nativen 960×544; beim normalen Spielen gilt weiterhin das Limit von 30 FPS.

## Eine neue Art, die Welt darzustellen

Statt die Zeichenarbeit der PC-Engine durch eine Übersetzungsschicht zu schicken, stellen wir Räume direkt auf der Vita-GPU (GXM) dar. Ein PC-Werkzeug fasst die Geometrie im GPU-eigenen Format zusammen und berechnet die Beleuchtung vorab.

Bei Rindir's Staffs sank die durchschnittliche Frame-Zeit mit derselben festen Kamera und ohne sichtbare Personen von **42,0 auf 17,3 ms (etwa 24 → 58 FPS)**. Die GPU-Wartezeit sank von etwa 36 ms pro Frame auf unter eine halbe Millisekunde. Der CPU-Hauptthread mit etwa 17 ms begrenzt nun diesen Test.

Bei laufender Zeit und bewegter Ego-Kamera erreichte Rindir's Staffs durchschnittlich etwa 18 ms (~55 FPS), das Office of Imperial Commerce etwa 14 ms (~71 FPS).

Oblivions eigene Engine bleibt das Gehirn: Quests, Skripte, KI, Spielstände und Menüs bleiben unverändert. Wir ersetzen die Darstellung Stück für Stück. Das PC-Werkzeug hat alle 1.916 Innenbereiche und 91 Außenzellen vorbereitet; die Hardwareprüfung folgt. Vorab erstellte Köpfe verkürzten die Berechnungszeit im Emulator von etwa 6,5 auf 1,2 Sekunden (nur Funktionsprüfung; die Hardwaremessung läuft).

Dank an [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita): v1.1 zeigte den Weg zu einer nativ dargestellten Bethesda-Welt mit 60 FPS auf der Vita; Techniken zur Lichtauswahl und Charakterschattierung wurden hier angepasst.

## Der ehrliche Teil

In NPC-Nähe sind es noch etwa 19–26 FPS gegenüber 60–70 ohne NPC. Charaktere verwenden den alten Renderer; die native Charakterdarstellung ist in Arbeit. Bei bestimmten Ego-Blickwinkeln wird der Raum schwarz (nicht ganz die gewünschte Beleuchtung 😅). Wir konnten den Fehler mit einem Spielstand reproduzieren, fanden zwei Ursachen und testen den Fix. Draußen begrenzt weiterhin die CPU den alten Renderer. Screenshot-Aufnahmen verursachten einige gemessene Ruckler; diese Frames werden nun ausgeschlossen.

## Was kommt als Nächstes?

Den Schwarzbildfehler beheben, Charaktere direkt über GXM darstellen und danach die Außenbereiche angehen. Das Ziel sind **stabile 60 FPS bei voller Auflösung**, ohne große Schwankungen, nicht nur ein guter Durchschnitt.

## Screenshots — echte OLED-Hardware

*00 ist ein direkter Vergleich aus den echten Hardware-Screenshots. Die Overlay-Werte gehören zu einzelnen Testreihen und können von den zusammengefassten Durchschnittswerten abweichen.*

[![00 — Rindir's Staffs: identische feste Ansicht, alter und nativer Renderer (keine Personen sichtbar) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/00-before-after-rindir.png)](../images/2026-12-25-p1300/00-before-after-rindir.png)<br>**00 — Rindir's Staffs: identische feste Ansicht, alter und nativer Renderer (keine Personen sichtbar)**

| | |
| --- | --- |
| [![01 — Alter Renderer: ~24 FPS (42,0 ms) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/01-rindir-old-renderer.png)](../images/2026-12-25-p1300/01-rindir-old-renderer.png)<br>**01 — Alter Renderer: ~24 FPS (42,0 ms)** | [![02 — Nativer Renderer: ~58 FPS (17,3 ms), dieselbe Ansicht — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/02-rindir-native-renderer.png)](../images/2026-12-25-p1300/02-rindir-native-renderer.png)<br>**02 — Nativer Renderer: ~58 FPS (17,3 ms), dieselbe Ansicht** |

| | |
| --- | --- |
| [![03 — Rindir's Staffs, nativer Ego-Test mit freier Kamera und laufender Zeit — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/03-rindir-first-person-native.png)](../images/2026-12-25-p1300/03-rindir-first-person-native.png)<br>**03 — Rindir's Staffs, nativer Ego-Test mit freier Kamera und laufender Zeit** | [![04 — Dritte Person: Spielfigur und Rindir nutzen noch den alten Renderer — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/04-rindir-third-person-native.png)](../images/2026-12-25-p1300/04-rindir-third-person-native.png)<br>**04 — Dritte Person: Spielfigur und Rindir nutzen noch den alten Renderer** |

| | |
| --- | --- |
| [![05 — Office of Imperial Commerce, native Ego-Perspektive; freier Kameratest ~71 FPS im Mittel — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)<br>**05 — Office of Imperial Commerce, native Ego-Perspektive; freier Kameratest ~71 FPS im Mittel** | [![06 — Erzwungener vitaGL-Pfad: schwarzer Raum; direktes GXM ist erforderlich — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)<br>**06 — Erzwungener vitaGL-Pfad: schwarzer Raum; direktes GXM ist erforderlich** |

Danke für eure Unterstützung und schöne Feiertage! Es geht weiter. 🐇
