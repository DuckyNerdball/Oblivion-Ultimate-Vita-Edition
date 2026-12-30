# 22. Dezember 2026 — Oblivion: Ultimate Vita Edition — Entwicklungsupdate (p1126 / p1143)

*Interne Entwicklungsbuilds p1126 / p1143 · Keine öffentliche Version · Kein Veröffentlichungstermin angekündigt*

[Zurück zum Projekt](../languages/DE.md) · [Vorheriges Devlog](2026-12-21-p1067-development-update-de.md) · [Nächstes Devlog](2026-12-25-p1300-native-renderer-de.md)

[English](2026-12-22-p1126-p1143-development-update.md) · [Deutsch](2026-12-22-p1126-p1143-development-update-de.md) · [Français](2026-12-22-p1126-p1143-development-update-fr.md) · [Italiano](2026-12-22-p1126-p1143-development-update-it.md) · [Español](2026-12-22-p1126-p1143-development-update-es.md)

## Was bedeutet das für normale Spieler?

- **Was besser wurde:** Gespräche mit Charakteren liefen in einem Test auf einer echten Vita mit etwa 24 statt 10 FPS, bei geringerer Bildauflösung. Bestimmte Kämpfe wurden ebenfalls flüssiger, weil entfernte Charaktere mit weniger Details dargestellt werden.
- **Was noch Arbeit braucht:** Im Freien und im Marktbezirk kommt das Spiel stellenweise nahe an 30 FPS. Charaktererstellung, volle Innenräume, große Gruppen und einige Ladepausen benötigen noch viel Arbeit.
- **Verfügbarkeit und Tests:** Die OLED absolvierte alle 23 Testsitzungen ohne Absturz. Ein separater Fehler beim Laden von Spielständen wurde noch auf der Slim überprüft. Dies sind Entwicklungsbuilds, kein neuer öffentlicher Download.

Heute liefen zwei unbeaufsichtigte Hardwaretests auf meiner echten PS Vita OLED (PCH-1000): insgesamt 23 Testsitzungen, kein Absturz auf dieser Konsole. Alle zehn Screenshots unten wurden vom Testsystem automatisch mit den Entwicklungsbuilds p1126 / p1143 aufgenommen, nicht im Emulator. Die Anzeige oben rechts zeigt die aktuellen FPS und die durchschnittliche Framezeit der jeweiligen Testreihe. Im normalen Spiel gilt ein 30-FPS-Limit; für diese Messungen ist es aufgehoben.

## Der Flaschenhals bei Charakteren

Endlich wissen wir, warum Charaktere so teuer sind: Die Vita-GPU sammelt Zeichenaufträge zunächst in einem Puffer. Charaktere füllen ihn, sodass die GPU in mehreren Durchgängen rendern muss. Die meisten Beschleunigungen bei Charakteren kommen jetzt daher, dass wir diesen Puffer entlasten.

- **Dialog:** ~99 → 41 ms durchschnittliche Framezeit (~10 → 24 FPS) bei 60 % Renderauflösung. Das war genauso schnell wie 50 % und sah besser aus. Deshalb sind 60 % der neue Entwicklungsstandard.
- **Charakter-LOD:** vereinfachte Modelle in der Ferne. In derselben eingefrorenen Kampfszene mit der kaiserlichen Wache sank die durchschnittliche Framezeit von 57,2 auf 47,9 ms (-16 %), die schlechtesten Frames von ~119 auf 49 ms. Deutlich flüssiger. Das PC-Vorbereitungstool erstellt diese Modelle jetzt in 17 Sekunden, bytegenau identisch zum Ergebnis auf der Vita, sodass die Konsole diese zusätzliche Arbeit nicht mehr leisten muss.
- Eine separate Shader-Änderung verbesserte die Kampfszene von 64,5 auf 56,5 ms. Als Nächstes testen wir beide zusammen.

Die LOD-Technik wurde von [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita) übernommen und angepasst.

Einige vielversprechende Emulator-Ideen waren auf echter Hardware langsamer (ein Stadttest um 22 ms), also haben wir sie verworfen. Die echte Vita hat das letzte Wort.

## Stabilität und tatsächliche Leistung

Eine Slim stürzte nach 54 Minuten ab: Beim Laden eines Spielstands konnte versehentlich ein verstecktes Objekt gelöscht werden, das sich magische Projektile teilen. Die Korrektur bestand den Emulatortest (3/3 Abstürze ohne Fix, null mit Fix). Der Bestätigungstest auf der echten Slim lief zum Zeitpunkt des Schreibens noch.

Im Freien und im Marktbezirk liegen wir nahe bei 30 FPS (~26–30 ms pro Frame). Innenräume mit NPCs brauchen bei voller Auflösung noch ~64 ms; daher senkt das Spiel die Auflösung automatisch. Die Charaktererstellung bleibt sehr langsam (~5–6 FPS). Beim Umdrehen in Kvatch kann es Laderuckler geben, und große Menschenmengen sind zu teuer. Das Bild mit 37 NPCs? ~1–2 FPS. Ein Extremtest, kein normales Gameplay. 😅

## Was kommt als Nächstes?

LOD und Shader-Änderung kombinieren, Charaktere direkt auf der Vita-GPU rendern (wie bei OpenSK) und Oblivions Engine für Quests, Skripte, KI und Spielstände beibehalten, mehr Vorbereitung auf den PC verlagern und die Arbeitsverteilung auf den CPU-Kernen der Vita messen.

## Screenshots — echte OLED-Hardware

*Die Anzeigen stammen aus einzelnen Testreihen; ihre Werte können von den oben zusammengefassten Vergleichsmessungen abweichen.*

| | |
| --- | --- |
| [![01 — Rindir im Dialog: volle Renderauflösung — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)<br>**01 — Rindir im Dialog: volle Renderauflösung** | [![02 — Derselbe Dialog: 60 % Renderauflösung — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)<br>**02 — Derselbe Dialog: 60 % Renderauflösung** |

| | |
| --- | --- |
| [![03 — Eingefrorener Kampf gegen die kaiserliche Wache: Charakter-LOD aus — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)<br>**03 — Eingefrorener Kampf gegen die kaiserliche Wache: Charakter-LOD aus** | [![04 — Derselbe eingefrorene Kampf: Charakter-LOD an — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)<br>**04 — Derselbe eingefrorene Kampf: Charakter-LOD an** |

| | |
| --- | --- |
| [![05 — Rindirs Laden mit zwei NPCs — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)<br>**05 — Rindirs Laden mit zwei NPCs** | [![06 — Flüchtlingslager in Kvatch (Hirtel) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)<br>**06 — Flüchtlingslager in Kvatch (Hirtel)** |

| | |
| --- | --- |
| [![07 — Im Freien nahe der Kaiserstadt — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/07-outdoors.png)](../images/2026-12-22-p1126-p1143/07-outdoors.png)<br>**07 — Im Freien nahe der Kaiserstadt** | [![08 — Cheydinhal — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)<br>**08 — Cheydinhal** |

| | |
| --- | --- |
| [![09 — Charaktererstellung (noch ~5–6 FPS) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/09-character-creation.png)](../images/2026-12-22-p1126-p1143/09-character-creation.png)<br>**09 — Charaktererstellung (noch ~5–6 FPS)** | [![10 — Absichtlicher Extremtest mit 37 NPCs (~1–2 FPS, kein Gameplay) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)<br>**10 — Absichtlicher Extremtest mit 37 NPCs (~1–2 FPS, kein Gameplay)** |

Danke für eure Unterstützung, euer Feedback und eure Geduld. Es wird weiter gekocht! 🐇
