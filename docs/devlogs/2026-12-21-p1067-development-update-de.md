# 21. Dezember 2026 — Oblivion: Ultimate Vita Edition — Entwicklungsupdate (p1067)

*Interner Entwicklungsbuild p1067 · Keine öffentliche Version · Kein Veröffentlichungstermin angekündigt*

[Zurück zum Projekt](../languages/DE.md) · [Vorheriges Devlog (Englisch)](2026-12-20-v0.0.3-stability-release.md) · [Nächstes Devlog](2026-12-22-p1126-p1143-development-update-de.md)

[English](2026-12-21-p1067-development-update.md) · [Deutsch](2026-12-21-p1067-development-update-de.md) · [Français](2026-12-21-p1067-development-update-fr.md) · [Italiano](2026-12-21-p1067-development-update-it.md) · [Español](2026-12-21-p1067-development-update-es.md)

## Was bedeutet das für normale Spieler?

- **Was besser wurde:** In diesem Entwicklungsbuild verkürzten sich die Ladezeiten beim Betreten von Gebäuden in einem Markttest, starke Ruckler beim Laufen im Freien nahmen ab, und ein Fehler bei den Bedienelementen der echten Vita wurde behoben.
- **Was noch Arbeit braucht:** Eine echte OLED-Spielsitzung lief stellenweise flüssiger, lag im Durchschnitt aber noch bei etwa 24 Bildern pro Sekunde. Läden, Dialoge, Kämpfe und Pferde konnten das Spiel weiterhin verlangsamen.
- **Verfügbarkeit und Tests:** Längere automatische Tests waren ermutigend, aber kein Beweis für vollständige Stabilität. Dies war eine interne Vorschau, kein neuer öffentlicher Download.

Heute konnte ich den neuen Entwicklungsbuild endlich richtig selbst spielen: etwa 26 Minuten im Marktbezirk, in Läden, im Gespräch mit NPCs, im Kampf gegen die kaiserliche Wache, per Schnellreise und bei den Stallungen. Ein Pferd habe ich auch gestohlen. Kein Absturz, die Ladezeiten beim Betreten von Gebäuden fühlen sich sehr schnell an und die Steuerung läuft sauber.

Alle neun Screenshots unten stammen von meiner echten PS Vita OLED (PCH-1000) mit p1067. Keine Emulator-Screenshots. Die kleine Anzeige oben rechts zeigt die aktuellen FPS. Das Spiel ist auf 30 FPS begrenzt, damit die Bilder auf dem 60-Hz-Display der Vita gleichmäßig ausgegeben werden.

## Was verbessert wurde

Interessanterweise haben die automatisierten Tests einen ziemlich ernsten Eingabefehler übersehen: In neueren Entwicklungsbuilds wurden die physischen Tasten und Analogsticks ignoriert. Automatisierte Eingaben laufen über einen anderen Pfad – erst beim Spielen auf der Vita fiel es auf. Der Fehler ist behoben; eine neue automatische Menüprüfung stoppt künftig die Testwarteschlange, falls er wieder auftritt. Weder v0.0.2 noch v0.0.3 waren betroffen.

Die heutigen szenenspezifischen Messungen wurden auf der OLED bestätigt, bevor die neuen Entwicklungseinstellungen standardmäßig aktiviert wurden:

- Rindirs Laden (feste Testszene): 115 → 96 ms pro Frame (19 ms eingespart).
- Marktbezirk, im Stehen: 33 → 27 ms pro Frame (ohne Begrenzung etwa 30 → 37 FPS).
- Ladezeit an einer Tür im Marktbezirk: 5,3 → 2,5 Sekunden, dank auf dem PC vorkonvertierter Texturen durch das Vorbereitungstool.
- Langsamste Frames beim Gehen im Freien: etwa 107 → 36 ms, da Umgebungsgeräusche jetzt im Hintergrund geladen werden.

Eine echte PS Vita Slim absolvierte außerdem einen automatisierten Stresstest von 2 Stunden und 57 Minuten (Ladevorgänge, Türen und Kämpfe), ohne Absturz und ohne weiteren Speicheranstieg nach der ersten Stunde. Weitere 23 automatisierte OLED-Tests liefen ohne Absturz.

Im Emulator sind 184 von 185 Quest-Kontrollpunkten der Hauptquest, Gilden, Shivering Isles und Knights of the Nine erreichbar und lassen sich speichern/laden. Sie wurden per Konsolenbefehl erreicht, nicht regulär durchgespielt.

## Wo die Leistung tatsächlich steht

Meine Spielsitzung lag im Schnitt bei etwa 24 FPS und rund 44 % der Zeit am 30-FPS-Limit. Um die Bildrate zu halten, senkte die dynamische Auflösung häufig die Renderauflösung unter die volle Auflösung.

Figuren sind weiterhin aufwendig zu rendern: Dialog-Nahaufnahmen können auf etwa 12 FPS fallen, Pferdegruppen oder Kämpfe mit Wachen auf etwa 8–13 FPS. Nach dem Betreten eines neuen Gebiets ist die Bildrate zunächst niedrig und steigt innerhalb von 1–2 Minuten in Richtung 30 FPS.

Kleinere Fehler bleiben: Pferde gehen nur (noch kein Galopp), eine Teppichkante in einem Laden leuchtet zu stark und der Kartenzeiger blinkt über Schnellreisemarkierungen.

## Was kommt als Nächstes?

Das Rendern von Figuren günstiger machen – Dialoge, NPC-Mengen, Pferde und Charaktererstellung – und die gewonnene Leistung für schärfere Bilder statt mehr Unschärfe nutzen. Ziel sind 30 FPS bei voller oder annähernd voller Auflösung. Die nächtlichen Hardware-Stresstests gehen weiter.

## Screenshots — echte OLED-Hardware

[![Marktbezirk der Kaiserstadt — NPC-Dialog mit Untertiteln — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/01-market-dialogue.png)](../images/2026-12-21-p1067/01-market-dialogue.png)

*Marktbezirk der Kaiserstadt — NPC-Dialog mit Untertiteln*

| | |
| --- | --- |
| [![Khajiit im Dialog — eine der anspruchsvolleren Szenen — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)<br>**Khajiit im Dialog — eine der anspruchsvolleren Szenen** | [![Kampf gegen die kaiserliche Wache — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/03-market-fight-guards.png)](../images/2026-12-21-p1067/03-market-fight-guards.png)<br>**Kampf gegen die kaiserliche Wache** |

| | |
| --- | --- |
| [![Marktstraße bei Nacht — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/04-market-street.png)](../images/2026-12-21-p1067/04-market-street.png)<br>**Marktstraße bei Nacht** | [![Rindirs Laden — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/05-rindir-shop.png)](../images/2026-12-21-p1067/05-rindir-shop.png)<br>**Rindirs Laden** |

| | |
| --- | --- |
| [![Ladeninneres mit Kerzen — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/06-shop-candles.png)](../images/2026-12-21-p1067/06-shop-candles.png)<br>**Ladeninneres mit Kerzen** | [![Ein gestohlenes Pferd am Tor der Kaiserstadt — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)<br>**Ein gestohlenes Pferd am Tor der Kaiserstadt** |

| | |
| --- | --- |
| [![Ein Ausritt auf dem Pferd — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/08-horse-riding.png)](../images/2026-12-21-p1067/08-horse-riding.png)<br>**Ein Ausritt auf dem Pferd** | [![Kaiserliche Brücke — physische PS Vita OLED, p1067](../images/2026-12-21-p1067/09-imperial-bridge.png)](../images/2026-12-21-p1067/09-imperial-bridge.png)<br>**Kaiserliche Brücke** |

Danke für eure Unterstützung, euer Feedback und eure Geduld. Es wird weitergetüftelt! 🐇
