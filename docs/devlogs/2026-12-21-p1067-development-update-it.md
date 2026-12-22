# 21 dicembre 2026 — Oblivion: Ultimate Vita Edition — Diario di sviluppo (p1067)

*Build di sviluppo interna p1067 · Non è una release pubblica · Nessuna data di uscita annunciata*

[Torna al progetto](../languages/IT.md) · [Diario precedente (inglese)](2026-12-20-v0.0.3-stability-release.md) · [Diario successivo](2026-12-22-p1126-p1143-development-update-it.md)

[English](2026-12-21-p1067-development-update.md) · [Deutsch](2026-12-21-p1067-development-update-de.md) · [Français](2026-12-21-p1067-development-update-fr.md) · [Italiano](2026-12-21-p1067-development-update-it.md) · [Español](2026-12-21-p1067-development-update-es.md)

## Cosa significa per i giocatori?

- **Cosa è migliorato:** In questa build di sviluppo, le porte si caricavano più velocemente in un test al mercato, gli scatti più forti camminando all'aperto si erano ridotti e un problema dei controlli sulla console reale è stato corretto.
- **Cosa resta da fare:** Una vera sessione di gioco su OLED era più fluida in alcune situazioni, ma la media era ancora di circa 24 fotogrammi al secondo. Negozi, dialoghi, combattimenti e cavalli potevano ancora rallentare il gioco.
- **Disponibilità e test:** I test automatici più lunghi erano incoraggianti, ma non dimostravano una stabilità completa. Era un'anteprima interna, non un nuovo download pubblico.

Oggi ho finalmente avuto modo di giocare davvero con la nuova build di sviluppo: circa 26 minuti al mercato, nei negozi, parlando con i PNG, combattendo contro la Guardia Imperiale, usando il viaggio rapido, visitando le scuderie e rubando un cavallo. Nessun crash, i caricamenti attraverso le porte sembrano molto veloci e i controlli rispondono bene.

Tutti e nove gli screenshot qui sotto provengono dalla mia vera PS Vita OLED (PCH-1000), con la build p1067. Nessuno screenshot da emulatore. Il piccolo contatore in alto a destra mostra gli FPS in tempo reale. Il gioco è limitato a 30 FPS per una cadenza regolare dei fotogrammi sullo schermo a 60 Hz della Vita.

## Cosa è migliorato

Curiosamente, i test automatizzati non avevano rilevato un bug piuttosto serio: nelle recenti build di sviluppo, pulsanti e stick fisici venivano ignorati. Gli input automatici seguono un percorso diverso, quindi me ne sono accorto solo prendendo in mano la Vita. Il bug è stato corretto e un nuovo controllo automatico del menu blocca la coda dei test se si ripresenta. Né v0.0.2 né v0.0.3 erano interessate.

Ecco le misurazioni di oggi, specifiche per ciascuna scena, verificate su OLED prima di attivare le nuove impostazioni di sviluppo predefinite:

- Negozio di Rindir (scena di test fissa): 115 → 96 ms per fotogramma (19 ms risparmiati).
- Mercato, da fermi: 33 → 27 ms per fotogramma (circa 30 → 37 FPS senza limite).
- Caricamento di una porta al mercato: 5,3 → 2,5 secondi, grazie alla preconversione delle texture su PC con lo strumento di preparazione.
- Fotogrammi più lenti camminando all'aperto: circa 107 → 36 ms, perché ora i suoni ambientali vengono caricati in background.

Una PS Vita Slim fisica ha inoltre superato uno stress test automatizzato di 2 ore e 57 minuti (caricamenti, porte e combattimenti), senza crash né aumento della memoria dopo la prima ora. Altre 23 sessioni automatiche su OLED si sono concluse senza crash.

Nell'emulatore, 184 dei 185 checkpoint delle missioni — missione principale, gilde, Shivering Isles e Knights of the Nine — sono raggiungibili e supportano salvataggio/caricamento. Sono stati raggiunti con comandi della console, non giocando le missioni.

## Come vanno davvero le prestazioni

La mia sessione ha avuto una media di circa 24 FPS, trascorrendo circa il 44% del tempo al limite di 30 FPS. La risoluzione dinamica è scesa spesso sotto la risoluzione piena per mantenere il frame rate.

Il rendering dei personaggi è ancora costoso: i primi piani durante i dialoghi possono scendere a circa 12 FPS, mentre gruppi di cavalli o combattimenti con guardie possono scendere a circa 8–13 FPS. Entrando in una nuova zona, il frame rate parte basso e risale verso i 30 FPS in 1–2 minuti.

Restano alcuni bug minori: i cavalli possono solo camminare (niente galoppo, per ora), il bordo di un tappeto in un negozio è troppo luminoso e il cursore della mappa lampeggia sui punti di viaggio rapido.

## Prossimi passi

Ridurre il costo del rendering dei personaggi — dialoghi, folle, cavalli e creazione del personaggio — e usare il tempo guadagnato per immagini più nitide anziché più sfocate. L'obiettivo è 30 FPS a risoluzione piena o quasi. Gli stress test notturni sull'hardware continuano.

## Screenshot — vera PS Vita OLED

[![Quartiere del mercato della Città Imperiale — dialogo con sottotitoli — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/01-market-dialogue.png)](../images/2026-12-21-p1067/01-market-dialogue.png)

*Quartiere del mercato della Città Imperiale — dialogo con sottotitoli*

| | |
| --- | --- |
| [![Primo piano di un Khajiit — una delle scene più pesanti — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)<br>**Primo piano di un Khajiit — una delle scene più pesanti** | [![Combattimento contro la Guardia Imperiale — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/03-market-fight-guards.png)](../images/2026-12-21-p1067/03-market-fight-guards.png)<br>**Combattimento contro la Guardia Imperiale** |

| | |
| --- | --- |
| [![Via del mercato di notte — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/04-market-street.png)](../images/2026-12-21-p1067/04-market-street.png)<br>**Via del mercato di notte** | [![Negozio di Rindir — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/05-rindir-shop.png)](../images/2026-12-21-p1067/05-rindir-shop.png)<br>**Negozio di Rindir** |

| | |
| --- | --- |
| [![Interno del negozio con candele — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/06-shop-candles.png)](../images/2026-12-21-p1067/06-shop-candles.png)<br>**Interno del negozio con candele** | [![Un cavallo rubato alla porta della Città Imperiale — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)<br>**Un cavallo rubato alla porta della Città Imperiale** |

| | |
| --- | --- |
| [![Una passeggiata a cavallo — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/08-horse-riding.png)](../images/2026-12-21-p1067/08-horse-riding.png)<br>**Una passeggiata a cavallo** | [![Ponte imperiale — PS Vita OLED fisica, p1067](../images/2026-12-21-p1067/09-imperial-bridge.png)](../images/2026-12-21-p1067/09-imperial-bridge.png)<br>**Ponte imperiale** |

Grazie a tutti per il supporto, i feedback e la pazienza. Si continua a lavorare! 🐇
