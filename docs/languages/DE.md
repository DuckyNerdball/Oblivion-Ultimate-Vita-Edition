<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Cyrodiil auf deiner PlayStation Vita.*

</div>

> [!WARNING]
> **Eine rechtmäßig erworbene Kopie des PC-Originalspiels von 2006 ist erforderlich.** Verwende deine eigenen Spieldateien (z. B. Steam, GOG oder eine physische PC-Version). Der Port enthält keine Originalspieldaten. Getestete Versionen findest du in der [Installations- und Kompatibilitätsanleitung](DE-INSTALLATION.md).
>
> Bitte keine Originalspieldateien, bereits konvertierten Spieldaten oder nicht autorisierten Downloadlinks anfragen oder teilen. Solche Issues und Kommentare werden entfernt. Offizielle Port-Downloads und Links zu legitimen Spiele-Shops sind willkommen.

<div align="center">

<img src="../images/v0.0.1/vita%20menu%20screen%20with%20cover.png" width="720" alt="Originalfoto der physischen PS Vita mit p513">

**v0.0.3 · p983 · Pre-Alpha · 20.12.2026**

[Version v0.0.3 herunterladen](DE-RELEASE.md)

[Startseite](DE.md) · [Installation](DE-INSTALLATION.md) · [FAQ](DE-FAQ.md) · [Bekannte Probleme](DE-KNOWN-ISSUES.md) · [Update / Rollback](DE-UPGRADE.md) · [Versionshinweise & Downloads](DE-RELEASE.md) · [Technik & Leistung](DE-TECHNICAL.md) · [Credits & Historie](DE-CREDITS.md)

[English](../../README.md) · [Deutsch](DE.md) · [Français](FR.md) · [Italiano](IT.md) · [Español](ES.md)

</div>

**📢 Aktuelles Entwicklungsupdate — 25.12.2026**

[**Zum Entwicklungsupdate p1300: nativer Renderer und echte OLED-Screenshots**](../devlogs/2026-12-25-p1300-native-renderer-de.md)

*Entwicklungsbuild p1300 · Derselbe Innenraumtest bei nativer Auflösung: ~24 → 58 FPS, keine sichtbaren Charaktere · Keine neue öffentliche Version.*

[Vorheriges Devlog — p1126 / p1143](../devlogs/2026-12-22-p1126-p1143-development-update-de.md) · [p1067](../devlogs/2026-12-21-p1067-development-update-de.md)


**Stabilitätsupdate — 20.12.2026**

v0.0.3 (p983) ist ein Stabilitätsupdate: Speicherlecks, Abstürze am Oblivion-Tor, Grafikfehler, Filmabsturz und Steuerung wurden korrigiert. Auf der OLED lief der finale Build 56 Minuten im freien Spiel und zweimal die Kvatch-Route ohne Absturz. Auf der Slim: 60 Minuten mit RC2, Startprüfung mit p983. Kein gemessener FPS-Vergleich mit v0.0.2. Tool 3.1 konvertiert standardmäßig keine Filme; 132 Shader, zwei vereinfacht.

[Neue Hardware-Screenshots (OLED und Slim)](../devlogs/2026-12-20-v0.0.3-stability-release.md) · [Vollständige aktuelle Versionshinweise (Englisch)](../project/RELEASE-NOTES.md)

## Entwicklungsupdate vom 15. Dezember — STEP288

Reale Slim-Tests, drei erfolgreiche Kampf-/Türzyklen mit p610, das Gefängnis als NPC-Performance-Test (30 → etwa 13–15 FPS) und die neue modulare Charakterrenderer-Initiative. Interne Entwicklung, kein neues Release.

[Entwicklungsupdate vom 15. Dezember — STEP288](../devlogs/2026-12-15-step288-character-architecture-de.md)

Dokumentation für v0.0.3 (p983). GitHub selbst, externe Videos und die historischen Originalberichte können Englisch bleiben.

> [!IMPORTANT]
> Kostenloses, inoffizielles Fanprojekt in einer instabilen Pre-Alpha. Du benötigst deine eigenen rechtmäßig erworbenen PC-Spieldateien des Originals von 2006. Abstürze, lange Ladezeiten und schwankende Leistung sind möglich. Speichere häufig in mehreren Spielständen.

## Über das Projekt

Oblivion läuft nativ auf der PS Vita (ARMv7), nicht per Streaming, Remote Play oder Windows-Emulation. Die Remastered-Version und der eingestellte PSP-Prototyp werden nicht unterstützt. Dies ist Patricks erstes Portierungsprojekt neben seinem Pflegestudium; es gibt keinen zugesagten Support oder Veröffentlichungstermin. 🐇

### Mein langfristiges Ziel

Die aktuelle Pre-Alpha ist instabil; niedrige Bildraten, Abstürze und lange Ladezeiten sind möglich. Ein Machbarkeitsnachweis ist für jede Homebrew-Portierung ein wertvoller Meilenstein, aber dort möchte ich nicht aufhören. **Mein langfristiges Ziel ist es, die Portierung fertigzustellen und im normalen Spielbetrieb mindestens stabile 30 FPS auf echter PS-Vita-Hardware zu erreichen, auch in anspruchsvollen Szenen mit vielen NPCs und in Kämpfen.**

Ich studiere neben dem Projekt Pflege, daher schwankt meine verfügbare Entwicklungszeit. Der Hinweis auf fehlende Support- und Updatezusagen soll ehrlich vermitteln, was ich realistisch leisten kann, und bedeutet nicht, dass es mir an Ehrgeiz fehlt, das Projekt fertigzustellen. Ich kann weder einen Fertigstellungstermin noch regelmäßige Releases, dauerhaften Support oder die Erreichbarkeit des Leistungsziels garantieren. Ich möchte weiter daran arbeiten, soweit es meine Zeit und die technische Machbarkeit erlauben.

## Was ist neu?

Das eigene Erfolgsjournal enthält 660 Definitionen, davon 481 mit implementierten Auslösern; nicht alle sind einzeln geprüft. Native Vita-Trophäen sind experimentell und standardmäßig deaktiviert.

Das ursprüngliche Tutorial wurde auf einer echten Slim mit p513 abgeschlossen. Erkundung, Kampf, Dialoge, Schnellreisen und das Laden aller zehn offiziellen Erweiterungen wurden demonstriert. Das gesamte Spiel und alle DLC-Quests sind noch nicht vollständig getestet.

<table><tr><td width="50%"><img src="../images/v0.0.1/entering%20cyrodill.png" width="100%" alt="Cyrodiil auf echter Vita (p513)"><br>Cyrodiil auf echter Vita (p513)</td><td width="50%"><img src="../images/v0.0.1/goblin%20fight.png" width="100%" alt="Kampf auf echter Vita (p513)"><br>Kampf auf echter Vita (p513)</td></tr></table>

## Installation – Kurzleitfaden

Diese lokalisierte Anleitung fasst die wichtigsten Schritte zusammen. Die [ausführliche Anleitung](DE-INSTALLATION.md) enthält weitere Details zur Installation und Kompatibilität.

**Voraussetzungen:** Homebrew-fähige Vita (HENkaku/taiHEN), VitaShell, eigene Original-PC-Dateien, etwa 6 GB Speicher plus Platz für Spielstände und Cache sowie der von deiner eigenen Konsole extrahierte Shader-Compiler unter `ur0:data/libshacccg.suprx`. Windows wird für das empfohlene Vorbereitungstool benötigt.

Getestete Referenz: Steam GOTY Deluxe, Originalversion 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY und Basisspiel ohne DLC sind vorgesehen, aber nicht separat vollständig auf Hardware geprüft. GOG GOTY funktioniert laut Community, wurde aber nicht unabhängig geprüft; DVD und PlayStation TV sind ungetestet.  Windows-DLL-/OBSE-Mods werden nicht unterstützt.

### Empfohlene Methode mit Windows

- [Vita-Anwendung (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Windows Preparation Tool 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Sichere Spielstände, Einstellungen, Erfolge und bei einem Sprachwechsel auch den Shader-Cache.
2. Installiere das Originalspiel auf dem PC. Wähle in Steam unter Eigenschaften die gewünschte Sprache und warte, bis alle Dateien geladen sind.
3. Entpacke das Tool. Lasse `Prepare Oblivion for PS Vita.cmd` und `prepare.ps1`, `known-files.txt` zusammen, starte die CMD-Datei und folge den Anweisungen. Bestätige die erkannte Sprache.
4. Übertrage den vorbereiteten Ordner per VitaShell (USB oder FTP) nach `ux0:data/oblivion/`. Vermeide zusätzliche verschachtelte Ordner; `Data/Oblivion.esm` muss direkt unter diesem Pfad liegen, daneben `env.txt`, `Oblivion_default.ini` und `pc-setup-manifest.json`.
5. Prüfe den Shader-Compiler am oben genannten Pfad. Installiere die VPK in VitaShell und starte das Spiel. Im Hauptmenü sollte p983 stehen (LiveArea 09.83).
6. Drücke im Hauptmenü Quadrat, warte auf 132 vorbereitete Shader, schließe die Anwendung vollständig und starte erneut. Wähle dann Neues Spiel oder Fortsetzen. Der Neustart ist empfohlen, nicht als zwingend erwiesen. Shader-Vorbereitung ist optional.

Beim Update von v0.0.1 oder v0.0.2: Spielstände und Einstellungen sichern, die neue VPK über die alte installieren. Wurden mit Tool V3 Filme konvertiert, Tool 3.1 erneut im selben vorbereiteten Zielordner ausführen. Die Original-PC-Dateien bleiben unverändert. Das Update von v0.0.2 auf v0.0.3 wurde nur im Emulator geprüft. [Update / Rollback](DE-UPGRADE.md)

### Sprache wechseln

Eine VPK für Englisch, Deutsch, Französisch, Italienisch und Spanisch. Englisch, Französisch und Italienisch wurden auf echter Vita getestet; Deutsch und Spanisch nur in Vita3K. Die italienische Installation benötigte einen erneuten Shader-Vorbereitungsversuch. Sprachausgabe hängt von deinen Originaldateien ab. Beim Wechsel die alte `ux0:data/oblivion/` als Sicherung umbenennen, neue vorbereitete Dateien übertragen und keine Spracharchive mischen. Spielstandmigration zwischen Sprachen ist nicht separat validiert.

### Ohne Windows?

Die [experimentelle manuelle Methode](DE-INSTALLATION.md) ist auf echter Hardware mit p513/p589/p983 nicht verifiziert. Sie setzt eigene Originaldateien voraus und erzeugt möglicherweise nicht alle Konfigurationsdateien des Windows-Tools. Die Windows-Methode bleibt empfohlen.

[Unabhängiges Installationsvideo von ALEX IS A DEAD MAN](https://youtu.be/Qo_b254JDtw) · [38 Minuten Gameplay auf echter Vita (p513)](https://youtu.be/78SwY0XnNrE)

## FAQ und bekannte Probleme

| Frage | Antwort |
| --- | --- |
| Läuft es mit 30 FPS? | In manchen Szenen ja, aber nicht durchgehend. Menschenmengen, Beleuchtung und Kämpfe können deutlich langsamer sein. Stabile 30 FPS sind ein Ziel. |
| Was ist GXM? | Direktere Nutzung des Grafikchips der Vita. |
| Was ist adaptive Auflösung? | Die 3D-Auflösung kann sinken, um die Leistung zu verbessern; das Bild wird auf das Display hochskaliert. |
| Was ist ein Shader-Cache? | Bereits vorbereitete Grafikprogramme werden wiederverwendet. |
| Shader bleiben vor 132 stehen? | Drücke erneut Quadrat; bisherige Ergebnisse bleiben erhalten. |
| Absturz oder Freeze? | Starte das Spiel neu und lade einen Spielstand. Ein automatisierter Wachen-Test auf Slim fror ein; manuelles Spielen reproduzierte dies damals nicht. Ursache offen. |
| Lange Ladezeiten? | Noch in Optimierung. Häufige Ortswechsel können Speicherprobleme verursachen. |
| Fehlende Grafik oder Ton? | Shader werden teilweise erst im Spiel kompiliert. Grafik- und Audiofehler sind möglich; originale BIK-Filme werden nicht abgespielt. |
| Wo sind Spielstände? | Unter `ux0:data/oblivion/My Games/Oblivion/`; Erfolge liegen separat im Datenordner. |
| Muss ich alle DLCs besitzen? | Nein; das Basisspiel ist vorgesehen, aber die getestete Referenz enthält alle zehn. |

Grafikeinstellungen können im Spiel geändert werden. Standardmäßig sind adaptive Auflösung bis 50 %, 30-FPS-Limit und reduzierte Effekte aktiv. Technische Details findest du unter Technik & Leistung. Emulator-FPS sind keine Messungen auf echter Vita.

[Alle bekannten Probleme](DE-KNOWN-ISSUES.md) · [FAQ](DE-FAQ.md) · [Benchmarks](DE-TECHNICAL.md)

## Feedback und Credits

[Fehler melden](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml). Nenne Vita-Modell, Build, PC-Edition, Sprache und Schritte zur Reproduktion. Prüfe Logs auf private Daten; lade keine Originalspieldateien hoch. Antworten oder Fehlerbehebungen sind nicht garantiert.

Vielen Dank an alle Upstream-Entwickler, ALEX IS A DEAD MAN und die Community! [Credits-Übersicht](DE-CREDITS.md) · [Entwicklungshistorie und Fotos](DE-CREDITS.md).

Inoffiziell, nicht mit Bethesda oder PlayStation verbunden. Viel Spaß und speichere häufig! ❤️🐇
