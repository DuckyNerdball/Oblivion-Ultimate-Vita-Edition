<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Cyrodiil sulla tua PlayStation Vita.*

</div>

> [!WARNING]
> **È necessaria una copia del gioco PC originale del 2006 ottenuta legalmente.** Usa i tuoi file di gioco (ad esempio Steam, GOG o una copia fisica per PC). Il port non include dati del gioco originale. Consulta la [guida all’installazione e alla compatibilità](IT-INSTALLATION.md) per le edizioni testate.
>
> Non richiedere né condividere file del gioco originale, dati di gioco già convertiti o link di download non autorizzati. Le segnalazioni e i commenti di questo tipo verranno rimossi. I download ufficiali del port e i link a negozi di giochi legittimi sono benvenuti.

<div align="center">

<img src="../images/v0.0.1/vita%20menu%20screen%20with%20cover.png" width="720" alt="Foto originale della PS Vita fisica con p513">

**v0.0.3 · p983 · Pre-Alpha · 20.12.2026**

[Scarica la versione v0.0.3](IT-RELEASE.md)

[Home](IT.md) · [Installazione](IT-INSTALLATION.md) · [FAQ](IT-FAQ.md) · [Problemi noti](IT-KNOWN-ISSUES.md) · [Aggiornamento / rollback](IT-UPGRADE.md) · [Note di versione e download](IT-RELEASE.md) · [Tecnica e prestazioni](IT-TECHNICAL.md) · [Crediti e storia](IT-CREDITS.md)

[English](../../README.md) · [Deutsch](DE.md) · [Français](FR.md) · [Italiano](IT.md) · [Español](ES.md)

</div>

**📢 Ultimo aggiornamento di sviluppo — 25.12.2026**

[**Leggi il diario p1300: rendering nativo e screenshot da una vera OLED**](../devlogs/2026-12-25-p1300-native-renderer-it.md)

*Build di sviluppo p1300 · Stessa inquadratura interna a risoluzione nativa: ~24 → 58 FPS, senza personaggi visibili · Nessuna nuova release pubblica.*

[Diario precedente — p1126 / p1143](../devlogs/2026-12-22-p1126-p1143-development-update-it.md) · [p1067](../devlogs/2026-12-21-p1067-development-update-it.md)


**Aggiornamento di stabilità — 20.12.2026**

v0.0.3 (p983) è un aggiornamento di stabilità: corretti perdite di memoria, crash al cancello di Oblivion, difetti grafici, crash dovuto ai filmati e controlli. OLED: 56 minuti di gioco libero e due percorsi a Kvatch senza crash con p983. Slim: 60 minuti con RC2 e avvio verificato con p983. Nessun confronto FPS misurato con v0.0.2. Il tool 3.1 non converte filmati per impostazione predefinita; 132 shader, 2 semplificati.

[Nuove immagini da OLED e Slim reali](../devlogs/2026-12-20-v0.0.3-stability-release.md) · [Note complete e aggiornate (inglese)](../project/RELEASE-NOTES.md)

## Diario di sviluppo del 15 dicembre — STEP288

Test reali su Slim, tre cicli combattimento/uscita riusciti con p610, la prigione come test dei personaggi (30 → circa 13–15 FPS) e il nuovo progetto architetturale modulare. Sviluppo interno, nessuna nuova release.

[Diario di sviluppo del 15 dicembre — STEP288](../devlogs/2026-12-15-step288-character-architecture-it.md)

Documentazione v0.0.3 (p983). Interfaccia GitHub, video esterni e resoconti storici originali possono restare in inglese.

> [!IMPORTANT]
> Progetto amatoriale gratuito e non ufficiale in pre-alpha instabile. Devi fornire i tuoi file PC del gioco originale del 2006, ottenuti legalmente. Sono possibili crash, caricamenti lunghi e prestazioni variabili. Salva spesso in più slot.

## Il progetto

Oblivion gira nativamente su PS Vita (ARMv7), senza streaming, Remote Play o emulazione dell’eseguibile Windows. Remastered e il prototipo PSP cancellato non sono supportati. È il primo progetto di porting di Patrick, sviluppato mentre studia infermieristica, senza promesse di assistenza o date di rilascio. 🐇

### Il mio obiettivo a lungo termine

L’attuale pre-alpha è instabile e può presentare frame rate bassi, crash e lunghi caricamenti. Una prova di fattibilità è un traguardo importante per qualsiasi porting homebrew, ma non intendo fermarmi lì. **Il mio obiettivo a lungo termine è completare il porting e raggiungere almeno 30 FPS stabili durante il normale gameplay su una vera PS Vita, anche nelle scene impegnative con molti PNG e durante i combattimenti.**

Studio infermieristica parallelamente al progetto, quindi il tempo che posso dedicare allo sviluppo varia. L’avvertenza sull’assenza di garanzie di assistenza e aggiornamenti riflette il mio desiderio di essere onesto riguardo agli impegni che posso realisticamente mantenere, non una mancanza di ambizione nel completare il progetto. Non posso garantire una data di completamento, pubblicazioni regolari, assistenza continuativa o il raggiungimento dell’obiettivo prestazionale. Intendo continuare a lavorarci compatibilmente con il tempo a disposizione e la fattibilità tecnica.

## Novità

Il registro dei traguardi contiene 660 definizioni, 481 con trigger implementati, ancora da verificare individualmente. I trofei nativi Vita sono sperimentali e disattivati per impostazione predefinita.

Il tutorial originale è stato completato su una Slim fisica con p513. Sono stati dimostrati esplorazione, combattimento, dialoghi, viaggio rapido e caricamento di tutti e dieci i DLC ufficiali. Il gioco completo e tutte le missioni dei DLC non sono ancora validati.

<table><tr><td width="50%"><img src="../images/v0.0.1/entering%20cyrodill.png" width="100%" alt="Cyrodiil su una vera Vita (p513)"><br>Cyrodiil su una vera Vita (p513)</td><td width="50%"><img src="../images/v0.0.1/goblin%20fight.png" width="100%" alt="Combattimento su una vera Vita (p513)"><br>Combattimento su una vera Vita (p513)</td></tr></table>

## Installazione – guida rapida

Questa guida localizzata riassume i passaggi principali. La [guida dettagliata](IT-INSTALLATION.md) contiene dettagli di installazione e compatibilità.

**Requisiti:** Vita con homebrew (HENkaku/taiHEN), VitaShell, i tuoi file PC originali, circa 6 GB di spazio più quello per salvataggi e cache, e il compilatore shader estratto dalla tua console in `ur0:data/libshacccg.suprx`. Windows serve per il tool consigliato.

Riferimento testato: Steam GOTY Deluxe, versione originale 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY e gioco base senza DLC sono previsti ma non validati separatamente su console. GOG GOTY segnalato funzionante dai giocatori, non verificato indipendentemente; DVD e PS TV non testati.  Mod Windows DLL/OBSE non supportate.

### Metodo Windows consigliato

- [Applicazione Vita (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Windows Preparation Tool 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Esegui un backup di salvataggi, impostazioni e traguardi, e della cache shader se cambi lingua.
2. Installa il gioco originale sul PC. Seleziona la lingua nelle proprietà di Steam e attendi il download.
3. Estrai il tool. Mantieni insieme `Prepare Oblivion for PS Vita.cmd` e `prepare.ps1`, `known-files.txt`, avvia il file CMD e segui le istruzioni. Conferma la lingua rilevata.
4. Trasferisci la cartella preparata tramite VitaShell (USB o FTP) in `ux0:data/oblivion/`. Evita cartelle annidate in più: `Data/Oblivion.esm` deve essere direttamente sotto quel percorso, con `env.txt`, `Oblivion_default.ini` e `pc-setup-manifest.json` accanto a Data.
5. Controlla il compilatore shader nel percorso indicato. Installa il VPK tramite VitaShell e avvia il gioco. Il menu deve mostrare p983 (LiveArea 09.83).
6. Nel menu principale premi Quadrato per preparare i 132 shader, attendi il termine, chiudi completamente l’applicazione e riavviala. Scegli Nuova partita o Continua. Il riavvio è consigliato, non dimostrato obbligatorio. La preparazione è facoltativa.

Aggiornando da v0.0.1 o v0.0.2, esegui il backup e installa il nuovo VPK sopra quello precedente. Se hai convertito filmati con V3, esegui di nuovo il tool 3.1 nella stessa cartella di destinazione preparata. Non modifica i file PC originali. L’aggiornamento da v0.0.2 a v0.0.3 è stato verificato solo nell’emulatore. [Aggiornamento e rollback](IT-UPGRADE.md)

### Cambiare lingua

Un solo VPK per inglese, francese, tedesco, italiano e spagnolo. Inglese, francese e italiano sono stati testati su Vita fisica; tedesco e spagnolo solo su Vita3K. L’installazione italiana ha richiesto un secondo tentativo di preparazione shader. Le voci dipendono dai file PC originali. Se cambi lingua, rinomina la vecchia cartella `ux0:data/oblivion/` come backup, trasferisci i nuovi file e non mescolare archivi di lingue diverse. La migrazione dei salvataggi fra lingue non è stata validata separatamente.

### Senza Windows?

Il [metodo manuale sperimentale](IT-INSTALLATION.md) non è verificato su console con p513/p589/p983. Richiede i tuoi file originali e potrebbe non generare tutta la configurazione del tool Windows. Il metodo Windows resta consigliato.

[Tutorial indipendente di ALEX IS A DEAD MAN](https://youtu.be/Qo_b254JDtw) · [38 minuti di gameplay su console (p513)](https://youtu.be/78SwY0XnNrE)

## FAQ e problemi noti

| Domanda | Risposta |
| --- | --- |
| Funziona a 30 FPS? | Alcune scene raggiungono circa 30 FPS, altre sono più lente, soprattutto con folla, luci e combattimenti. 30 FPS stabili sono un obiettivo. |
| Cos’è GXM? | Accesso più diretto al chip grafico della Vita. |
| Risoluzione adattiva? | La risoluzione 3D può diminuire per migliorare le prestazioni; l’immagine viene ingrandita sul display. |
| Cache shader? | Riutilizza programmi grafici già preparati. |
| Preparazione ferma prima di 132? | Premi nuovamente Quadrato; i risultati precedenti restano. |
| Crash o blocco? | Riavvia e carica un salvataggio. Un test automatico con guardie si è bloccato su Slim; il gioco manuale non lo aveva riprodotto. Causa aperta. |
| Caricamenti lunghi? | Ottimizzazione in corso. Molti passaggi di zona possono causare problemi di memoria. |
| Grafica o audio mancanti? | Gli shader possono compilare durante il gioco. Sono possibili difetti grafici e audio; i filmati BIK originali non vengono riprodotti. |
| Dove sono i salvataggi? | In `ux0:data/oblivion/My Games/Oblivion/`; i traguardi sono separati nella cartella dati. |
| Servono tutti i DLC? | No; il gioco base è previsto, ma il riferimento testato include tutti e dieci. |

Le impostazioni grafiche sono modificabili nel gioco. Di default: risoluzione adattiva fino al 50%, limite 30 FPS ed effetti ridotti. Gli FPS dell’emulatore non misurano le prestazioni della Vita fisica.

[Tutti i problemi noti](IT-KNOWN-ISSUES.md) · [FAQ](IT-FAQ.md) · [Benchmark](IT-TECHNICAL.md)

## Feedback e crediti

[Segnala un bug](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml) indicando modello Vita, build, edizione PC, lingua e passaggi per riprodurlo. Controlla i log per dati privati e non caricare file originali del gioco. Risposte o correzioni non garantite.

Grazie agli sviluppatori upstream, ad ALEX IS A DEAD MAN e alla community! [Crediti e storia](IT-CREDITS.md) · [Storia dello sviluppo e foto](IT-CREDITS.md).

Progetto non ufficiale, non affiliato a Bethesda o PlayStation. Buon divertimento e salva spesso! ❤️🐇
