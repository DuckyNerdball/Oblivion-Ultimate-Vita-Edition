# 30 dicembre 2026 — Oblivion: Ultimate Vita Edition — Diario di fine dicembre

*Sviluppo interno · Nessuna nuova release pubblica · Nessuna data annunciata*

[Torna al progetto](../languages/IT.md) · [Diario precedente](2026-12-25-p1300-native-renderer-it.md)

[English](2026-12-30-end-of-december.md) · [Deutsch](2026-12-30-end-of-december-de.md) · [Français](2026-12-30-end-of-december-fr.md) · [Italiano](2026-12-30-end-of-december-it.md) · [Español](2026-12-30-end-of-december-es.md)

## Cosa significa per il giocatore?

- Il terreno delle città è corretto; foreste e rendering dei personaggi sono più veloci.
- Circa 25–38 FPS negli interni, nei dialoghi e nelle campagne testati. Grandi scontri e folla del quartiere del mercato ancora intorno a 11–20 FPS.
- Queste modifiche sono in sviluppo, non nella release pubblica v0.0.3 (p983).

Non è ancora giocabile ovunque con un frame rate stabile, ma è stata una delle settimane più utili finora. Le città sono più belle e le foreste più fluide. La folla e i grandi combattimenti restano il problema principale.

Tutte le misure di prestazione provengono dalla mia vera PS Vita OLED (PCH-1000), con CPU a 444 MHz, non da un emulatore. L’hardware non è modificato. L’obiettivo resta 960×544 nativi, qualità visiva piena e nessun overclock. I risultati si riferiscono alle singole scene, non a medie dell’intero gioco.

## Cosa è migliorato

- **Terreno urbano:** corretto il terreno piatto e pallido della Città Imperiale e delle altre città fortificate. I quartieri mostrano di nuovo il terreno con le texture originali; a mio parere è bello quanto l’originale.
- **Foreste:** gli alberi richiedono circa il 22% di superficie fogliare in meno da ombreggiare, senza differenze visibili nelle viste testate. Alcune scene risparmiano fino a 3–4 ms per frame; nei test le foreste girano intorno a 30 FPS.
- **Rendering dei personaggi:** la costruzione dei dati GPU delle parti del corpo è più veloce, con un risparmio di circa 1,5–2 ms per frame nei combattimenti testati.
- **Stabilità:** se all’avvio viene superato il budget di memoria grafica, il gioco ora gestisce la situazione senza andare in crash.
- **Test hardware:** uso la OLED per misurare le prestazioni e la Slim per test di stabilità di più ore, con centinaia di passaggi attraverso porte in una sessione, per individuare perdite di memoria e crash.

## Situazione attuale (onestamente)

La lezione importante della settimana è che nelle scene affollate il limite è la CPU, non la GPU. Alleggerire la grafica aiuta ben poco. Ora il lavoro riguarderà l’IA dei PNG, la fisica, l’invio dei comandi di disegno e lo spostamento delle operazioni adatte fuori dal core CPU principale.

L’obiettivo resta **30 FPS stabili o più ovunque**, a risoluzione nativa e qualità piena, senza overclock. Se la Vita lo permetterà, vorrei andare oltre. Nessuna data di uscita: gli aggiornamenti arriveranno quando saranno pronti. 🐇

## Screenshot — vera OLED

*Sette screenshot originali di gioco a 960×544 dalla vera OLED. FPS e tempi medi per frame sono i valori visibili nelle singole immagini, non prestazioni sostenute in tutta la zona.*

| | |
| --- | --- |
| [![01 — Primo piano del dialogo con Rindir — 38,2 FPS (26,17 ms)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)<br>**01 — Primo piano del dialogo con Rindir — 38,2 FPS (26,17 ms)** | [![02 — Interno del negozio di Rindir — 34,3 FPS (29,19 ms)](../images/2026-12-30-end-of-december/02-rindir-interior.png)](../images/2026-12-30-end-of-december/02-rindir-interior.png)<br>**02 — Interno del negozio di Rindir — 34,3 FPS (29,19 ms)** |

| | |
| --- | --- |
| [![03 — Vista della foresta — 31,7 FPS (31,59 ms)](../images/2026-12-30-end-of-december/03-forest.png)](../images/2026-12-30-end-of-december/03-forest.png)<br>**03 — Vista della foresta — 31,7 FPS (31,59 ms)** | [![04 — Campagna — alloggi della servitù — 32,0 FPS (31,21 ms)](../images/2026-12-30-end-of-december/04-countryside-house.png)](../images/2026-12-30-end-of-december/04-countryside-house.png)<br>**04 — Campagna — alloggi della servitù — 32,0 FPS (31,21 ms)** |

| | |
| --- | --- |
| [![05 — Campagna aperta vicino al lago — 24,8 FPS (40,29 ms)](../images/2026-12-30-end-of-december/05-lake.png)](../images/2026-12-30-end-of-december/05-lake.png)<br>**05 — Campagna aperta vicino al lago — 24,8 FPS (40,29 ms)** | [![06 — Città Imperiale — terreno con texture corrette — 36,3 FPS (27,58 ms)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)<br>**06 — Città Imperiale — terreno con texture corrette — 36,3 FPS (27,58 ms)** |

[![07 — Quartiere del mercato — folla di PNG — 11,2 FPS (89,29 ms)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)<br>**07 — Quartiere del mercato — folla di PNG — 11,2 FPS (89,29 ms)**

> [!WARNING]
> È necessaria una copia legale del gioco PC originale del 2006. Non sono inclusi i dati originali del gioco. Non chiedete o condividete file di gioco, dati preconvertiti o link di download non autorizzati.
