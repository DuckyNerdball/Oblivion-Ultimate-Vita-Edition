# Installation — Oblivion Ultimate Vita Edition

[Startseite](DE.md) · [Installation](DE-INSTALLATION.md) · [FAQ](DE-FAQ.md) · [Bekannte Probleme](DE-KNOWN-ISSUES.md) · [Update / Rollback](DE-UPGRADE.md) · [Versionshinweise & Downloads](DE-RELEASE.md) · [Technik & Leistung](DE-TECHNICAL.md) · [Credits & Historie](DE-CREDITS.md)

[English](../../INSTALLATION.md) · [Deutsch](DE-INSTALLATION.md) · [Français](FR-INSTALLATION.md) · [Italiano](IT-INSTALLATION.md) · [Español](ES-INSTALLATION.md)

Dokumentation für v0.0.3 (p983). GitHub selbst, externe Videos und die historischen Originalberichte können Englisch bleiben.

**Voraussetzungen:** Homebrew-fähige Vita (HENkaku/taiHEN), VitaShell, eigene Original-PC-Dateien, etwa 6 GB Speicher plus Platz für Spielstände und Cache sowie der von deiner eigenen Konsole extrahierte Shader-Compiler unter `ur0:data/libshacccg.suprx`. Windows wird für das empfohlene Vorbereitungstool benötigt.

Getestete Referenz: Steam GOTY Deluxe, Originalversion 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY und Basisspiel ohne DLC sind vorgesehen, aber nicht separat vollständig auf Hardware geprüft. GOG GOTY funktioniert laut Community, wurde aber nicht unabhängig geprüft; DVD und PlayStation TV sind ungetestet.  Windows-DLL-/OBSE-Mods werden nicht unterstützt.

### Empfohlene Methode mit Windows

- [Vita-Anwendung (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Windows Preparation Tool 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Sichere Spielstände, Einstellungen, Erfolge und bei einem Sprachwechsel auch den Shader-Cache.
2. Installiere das Originalspiel auf dem PC. Wähle in Steam unter Eigenschaften die gewünschte Sprache und warte, bis alle Dateien geladen sind.
3. Entpacke das Tool. Lasse `Prepare Oblivion for PS Vita.cmd` und `prepare.ps1`, `known-files.txt` zusammen, starte die CMD-Datei und folge den Anweisungen. Bestätige die erkannte Sprache.
4. Kopiere den vorbereiteten Ordner `oblivion` per VitaShell (USB oder FTP) nach `ux0:data/`. Prüfe, dass `ux0:data/oblivion/Data/Oblivion.esm` vorhanden ist; vermeide zusätzliche verschachtelte Ordner. `env.txt`, `Oblivion_default.ini` und `pc-setup-manifest.json` liegen neben `Data`.
5. Prüfe den Shader-Compiler am oben genannten Pfad. Installiere die VPK in VitaShell und starte das Spiel. Im Hauptmenü sollte p983 stehen (LiveArea 09.83).
6. Drücke im Hauptmenü Quadrat, warte auf 132 vorbereitete Shader, schließe die Anwendung vollständig und starte erneut. Wähle dann Neues Spiel oder Fortsetzen. Der Neustart ist empfohlen, nicht als zwingend erwiesen. Shader-Vorbereitung ist optional.

Beim Update von v0.0.1 oder v0.0.2: Spielstände und Einstellungen sichern, die neue VPK über die alte installieren. Wurden mit Tool V3 Filme konvertiert, Tool 3.1 erneut im selben vorbereiteten Zielordner ausführen. Die Original-PC-Dateien bleiben unverändert. Das Update von v0.0.2 auf v0.0.3 wurde nur im Emulator geprüft. [Update / Rollback](DE-UPGRADE.md)

### Sprache wechseln

Eine VPK für Englisch, Deutsch, Französisch, Italienisch und Spanisch. Englisch, Französisch und Italienisch wurden auf echter Vita getestet; Deutsch und Spanisch nur in Vita3K. Die italienische Installation benötigte einen erneuten Shader-Vorbereitungsversuch. Sprachausgabe hängt von deinen Originaldateien ab. Beim Wechsel die alte `ux0:data/oblivion/` als Sicherung umbenennen, neue vorbereitete Dateien übertragen und keine Spracharchive mischen. Spielstandmigration zwischen Sprachen ist nicht separat validiert.


## Manuelle Installation (experimentell)

Die manuelle Methode ist experimentell und mit p513/p589/p983 nicht auf echter Vita verifiziert. Sichere Daten und benenne den alten Ordner um. Kopiere den vollständigen ursprünglichen PC-Ordner `Data` unverändert nach `ux0:data/oblivion/Data/` und `Oblivion_default.ini` daneben. BSA-Archive nicht entpacken. Prüfe `ur0:data/libshacccg.suprx`, installiere die VPK, bereite optional 132 Shader vor, starte neu und prüfe neues Spiel sowie Speichern/Laden. Ohne Windows-Tool fehlen möglicherweise `env.txt` und `pc-setup-manifest.json`; gleiche Leistung und Funktion sind nicht nachgewiesen. Keine Konfiguration erfinden oder inoffizielle Spieldateien laden. Windows bleibt empfohlen.

## Einstellungen & Hilfe

Optionen > Video: standardmäßig 30 FPS, adaptive 3D-Auflösung bis 50 %, scharfe Menüs; HDR, Wasserreflexionen, Gras, entferntes Gelände, Schatten und Kantenglättung aus. Qualitätsstufe im Erfolgsmenü gilt beim nächsten Start. `VITA_PROFILE=performance` empfohlen, `balanced` bietet mehr Details bei geringerer Leistung. Bei Startfehlern Pfade, Speicherplatz und Shader-Compiler prüfen. Bei Abstürzen neu starten und einen Spielstand laden. Shader-Cache nicht routinemäßig löschen; vorher sichern.

[Update / Rollback](DE-UPGRADE.md) · [Bekannte Probleme](DE-KNOWN-ISSUES.md)

[Community-Video](https://youtu.be/Qo_b254JDtw)

[Startseite](DE.md)
