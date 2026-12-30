# Tecnica e prestazioni — Oblivion Ultimate Vita Edition

[Home](IT.md) · [Installazione](IT-INSTALLATION.md) · [FAQ](IT-FAQ.md) · [Problemi noti](IT-KNOWN-ISSUES.md) · [Aggiornamento / rollback](IT-UPGRADE.md) · [Note di versione e download](IT-RELEASE.md) · [Tecnica e prestazioni](IT-TECHNICAL.md) · [Crediti e storia](IT-CREDITS.md)

[English](../technical/TECHNICAL-GLOSSARY.md) · [Deutsch](DE-TECHNICAL.md) · [Français](FR-TECHNICAL.md) · [Italiano](IT-TECHNICAL.md) · [Español](ES-TECHNICAL.md)

**Per i giocatori:** vogliamo ridurre scatti, caricamenti e crash durante combattimenti ed esplorazione senza cambiare l’esperienza originale. Distribuiamo meglio il lavoro tra CPU e GPU, evitiamo operazioni grafiche ripetute e prepariamo le risorse. Non significa che tutto il gioco funzioni già a 30 FPS.

## Dettagli tecnici per gli sviluppatori

| Termine | Spiegazione semplice | Spiegazione tecnica |
| --- | --- | --- |
| ARMv7 / nativo | Funziona direttamente su Vita, senza streaming. | Adattamento compilato del motore TES4Decomp/Viblivion; non interpreta l’eseguibile Windows. |
| GXM / vitaGL | Accesso più diretto alla GPU. | Invio nativo SceGxm con fallback vitaGL; traduzione shader e cache persistente. |
| Draw call / passaggio luci | Evita di disegnare inutilmente le stesse superfici. | Invio comandi/stati lato CPU; unione di pass compatibili, limitazione delle aree luminose; verificare costo GPU ed equivalenza visiva. |
| Render thread / sovrapposizione CPU-GPU | Grafica e simulazione possono avanzare in parallelo. | Registrazione/riproduzione dei comandi, snapshot buffer, misurazione di sincronizzazione, affinità e backpressure GPU. |
| GPU skinning / FaceGen | Animare e visualizzare personaggi in modo efficiente. | Skinning GPU come obiettivo: trasformazioni pesate delle ossa nel percorso vertex; ottimizzare mesh, texture e cache morph FaceGen, preservando animazione e materiali. |
| NEON / SIMD | Più calcoli insieme. | Istruzioni vettoriali ARM per trasformazioni, memoria e percorsi critici; controllare allineamento ed equivalenza numerica. |
| Streaming / compilazione offline | Carica in background e prepara risorse su PC. | I/O asincrono, decompressione, letture plugin con buffer, pacchetti preparati, cache e durata delle risorse; compilazione offline come direzione. |
| LOD / visibilità | Riduce i dettagli inutili lontani. | Culling, geometria semplificata, budget di visibilità/risorse; non rimuovere inavvertitamente attori del gameplay. |
| Frame pacing / 1% lows | Meno scatti anche a FPS medi uguali. | Distribuzione tempi frame, p95/p99 e coda lenta; definizione 1% low nel rapporto. |
| Cache shader / risoluzione adattiva | Riutilizza shader, riduce la risoluzione se necessario. | Programmi persistenti; scala 3D interna distinta da display/UI. 50% lineare ≈ 25% dei pixel. |

## Benchmark fisici — condizioni

PS Vita OLED fisica (p530), ARM 444 MHz / GPU 222 MHz, bus 222 MHz, crossbar 166 MHz, heap motore 288 MB, display 960×544. Scala interna 50% o 100%; 160 frame di gioco per segmento statico dopo 2 s di riscaldamento, menu/caricamenti esclusi. Impostazioni sperimentali, ombre ed erba disattivate. Test sequenziali, non randomizzati. Distinguere p513/p530 e A/B interno a p530.

## Risultati selezionati

| Scena | Scala | Off / Prima | On / Dopo | Confronto |
| --- | --- | ---: | ---: | --- |
| Mercato | 100% | 29.4 FPS | 31.9 FPS | p530 ottimizzazioni combinate A/B |
| Rindir | 50% | 21.7 FPS | 30.3 FPS | p530 ottimizzazioni combinate A/B |
| Glenroy | 50% | 9.8 FPS | 12.2 FPS | p530 ottimizzazioni combinate A/B |
| Cyrodiil | 100% | 19.0 FPS | 21.6 FPS | p530 ottimizzazioni combinate A/B |
| Piccolo dungeon | 50% | 18.2 FPS | 20.5 FPS | p513 → p530 |
| Esterno | 50% | 26.6 FPS | 31.6 FPS | p513 → p530 |
| Mercato | 100% | 29.9 FPS | 31.8 FPS | p513 → p530 |
| Rindir piano superiore | 100% | 80.3 ms | 72.6 ms | p546 GXM off/on |
| Glenroy, Slim | 50% | 68.7 ms | 63.9 ms | p589 riflessi off/auto |
| Glenroy, OLED | 50% | 57.8 ms | 54.4 ms | p589 riflessi off/auto |
| Rindir, Slim | 50% | 64.1 ms | 58.1 ms | p589 riflessi off/auto |
| Rindir, OLED | 50% | 51.2 ms | 48.6 ms | p589 riflessi off/auto |

## Interpretazione e limiti

I guadagni A/B p530 sono combinati, non solo GXM. Rindir 50%: 46,1 → 33,0 ms/frame (+39,6% FPS). Su p530 (IA bloccata), l’attesa GPU a Rindir passando da 100% a 50% è scesa da 82,9 a 0,4 ms: attesa CPU nelle chiamate GXM, non tempo GPU diretto. Mercato 50%: IA bloccata/attiva 28,1 → 39,9 ms. Esterno 50%, IA attiva: 32,1 FPS medi ma 1% low 8,7 FPS. Glenroy escluso dal confronto fra build: p513 187 draw/62.832 triangoli, p530 1.059/404.606, carichi diversi. Verificare camera, attori, scala ed equivalenza visiva. 107/107 segmenti completati non validano tutto il gioco. FPS emulatore ≠ console. 30 FPS = 33,3 ms, 40 FPS = 25 ms, 60 FPS = 16,7 ms.

**Nuovo test — 25 dicembre (p1300):** gli ambienti interni sono disegnati direttamente dal chip grafico della Vita usando dati preparati sul PC. Stessa vista del negozio senza personaggi visibili: 42,0 → 17,3 ms per frame (circa 24 → 58 FPS) alla risoluzione nativa, senza limite FPS. Personaggi ed esterni usano ancora il sistema precedente. [Diario e immagini di confronto](../devlogs/2026-12-25-p1300-native-renderer-it.md). Nessuna nuova release pubblica.

**Sviluppo — 30 dicembre:** su OLED reale (CPU 444 MHz), circa 25–38 FPS negli interni, dialoghi e campagne testati, circa 11–20 FPS con folla e grandi combattimenti. Terreno urbano corretto e foreste più veloci; limite CPU nella folla. [Diario e sette screenshot](../devlogs/2026-12-30-end-of-december-it.md). Nessuna nuova release pubblica.

## Direzione dello sviluppo

Prima 30 FPS stabili; a lungo termine 60 FPS stabili alla risoluzione nativa, se l’hardware lo permette. Priorità: grafica corretta, costi personaggi/animazioni, draw ridondanti, visibilità, memoria, streaming, salvataggi, missioni, DLC e audio. Test statici controllati e dinamici si completano. Validazione fisica prima di dichiarare guadagni; nessuna data o garanzia.

[Rapporto originale inglese (facoltativo): BENCHMARK_RESULTS.md](../technical/BENCHMARK_RESULTS.md) · [Rapporto originale inglese (facoltativo): TECHNICAL-GLOSSARY.md](../technical/TECHNICAL-GLOSSARY.md) · [Note di versione e download](IT-RELEASE.md)

[Home](IT.md)
