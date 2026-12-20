# Installazione — Oblivion Ultimate Vita Edition

[Home](IT.md) · [Installazione](IT-INSTALLATION.md) · [FAQ](IT-FAQ.md) · [Problemi noti](IT-KNOWN-ISSUES.md) · [Aggiornamento / rollback](IT-UPGRADE.md) · [Note di versione e download](IT-RELEASE.md) · [Tecnica e prestazioni](IT-TECHNICAL.md) · [Crediti e storia](IT-CREDITS.md)

[English](../../INSTALLATION.md) · [Deutsch](DE-INSTALLATION.md) · [Français](FR-INSTALLATION.md) · [Italiano](IT-INSTALLATION.md) · [Español](ES-INSTALLATION.md)

Documentazione v0.0.3 (p983). Interfaccia GitHub, video esterni e resoconti storici originali possono restare in inglese.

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


## Installazione manuale (sperimentale)

Il metodo manuale è sperimentale, non verificato su console con p513/p589/p983. Esegui un backup e rinomina la vecchia cartella. Copia l’intera cartella PC originale `Data` in `ux0:data/oblivion/Data/` e `Oblivion_default.ini` accanto a Data. Non estrarre gli archivi BSA. Verifica `ur0:data/libshacccg.suprx`, installa il VPK, prepara facoltativamente 132 shader, riavvia e prova nuova partita, salvataggio e caricamento. Senza il tool Windows potrebbero mancare `env.txt` e `pc-setup-manifest.json`; l’equivalenza non è dimostrata. Non inventare configurazioni né scaricare file non ufficiali. Windows resta consigliato.

## Impostazioni e assistenza

Options > Video: limite 30 FPS, risoluzione 3D adattativa fino al 50%, menu nitidi; HDR, riflessi dell’acqua, erba, terreno distante, ombre e antialiasing disattivati. La qualità scelta nel menu traguardi si applica al prossimo avvio. `VITA_PROFILE=performance` consigliato; `balanced` offre più dettagli ma è più lento. Se il gioco non parte, controlla percorsi, spazio e compilatore. Dopo un crash riavvia e carica un salvataggio. Non eliminare abitualmente la cache; esegui un backup prima di ricostruirla.

[Aggiornamento / rollback](IT-UPGRADE.md) · [Problemi noti](IT-KNOWN-ISSUES.md)

[Video della community](https://youtu.be/Qo_b254JDtw)

[Home](IT.md)
