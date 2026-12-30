# 22 dicembre 2026 — Oblivion: Ultimate Vita Edition — Diario di sviluppo (p1126 / p1143)

*Build di sviluppo interne p1126 / p1143 · Non è una release pubblica · Nessuna data di uscita annunciata*

[Torna al progetto](../languages/IT.md) · [Diario precedente](2026-12-21-p1067-development-update-it.md) · [Diario successivo](2026-12-25-p1300-native-renderer-it.md)

[English](2026-12-22-p1126-p1143-development-update.md) · [Deutsch](2026-12-22-p1126-p1143-development-update-de.md) · [Français](2026-12-22-p1126-p1143-development-update-fr.md) · [Italiano](2026-12-22-p1126-p1143-development-update-it.md) · [Español](2026-12-22-p1126-p1143-development-update-es.md)

## Cosa significa per i giocatori?

- **Cosa è migliorato:** In un test su una vera Vita, i dialoghi sono passati da circa 10 a 24 FPS, con un'immagine a risoluzione inferiore. Anche alcuni combattimenti sono diventati più fluidi, disegnando i personaggi lontani con meno dettagli.
- **Cosa resta da fare:** All'aperto e al mercato, in alcune zone il gioco si avvicina ai 30 FPS. Creazione del personaggio, interni affollati, grandi gruppi e alcuni scatti di caricamento richiedono ancora molto lavoro.
- **Disponibilità e test:** La OLED ha completato tutte le 23 sessioni di test senza crash. La correzione di un crash distinto al caricamento dei salvataggi era ancora in verifica sulla Slim. Sono build di sviluppo, non un nuovo download pubblico.

Oggi abbiamo eseguito due test hardware non presidiati sulla mia vera PS Vita OLED (PCH-1000): 23 sessioni in totale, nessun crash su quella console. Tutti e dieci gli screenshot qui sotto sono stati catturati automaticamente dal sistema di test con le build di sviluppo p1126 / p1143, non da un emulatore. Il contatore in alto a destra mostra gli FPS in tempo reale e il tempo medio per fotogramma del singolo scenario di test. Normalmente il gioco è limitato a 30 FPS; per queste misurazioni il limite è disattivato.

## Il collo di bottiglia dei personaggi

Finalmente sappiamo perché i personaggi sono così pesanti: la GPU della Vita accumula i comandi di disegno in un buffer che i personaggi riempiono, costringendola a renderizzare in più passaggi. Quasi tutti i nostri miglioramenti per i personaggi arrivano ora alleggerendo questo carico.

- **Dialoghi:** tempo medio per fotogramma da ~99 a 41 ms (~10 → 24 FPS) con risoluzione di rendering al 60%. Veloce quanto il 50% e più bello da vedere: il 60% diventa il nuovo valore predefinito in sviluppo.
- **LOD dei personaggi:** modelli semplificati a distanza. Nello stesso combattimento congelato contro la Guardia Imperiale, la media è scesa da 57,2 a 47,9 ms (-16%), e i fotogrammi peggiori da ~119 a 49 ms. Molto più fluido. Lo strumento di preparazione PC ora genera questi modelli in 17 secondi, identici byte per byte a quelli generati dalla Vita, risparmiando quel lavoro alla console.
- Una modifica separata allo shader ha portato il combattimento da 64,5 a 56,5 ms. Prossimo test: entrambe insieme.

Credito a [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita) per la tecnica LOD adattata.

Alcune idee promettenti in emulazione hanno peggiorato le prestazioni su hardware reale (un test in città di 22 ms), quindi le abbiamo scartate. Decide la vera Vita.

## Stabilità e prestazioni reali

Una Slim è andata in crash dopo 54 minuti: caricando un salvataggio si poteva eliminare accidentalmente un oggetto nascosto condiviso dai proiettili magici. La correzione ha superato i test in emulazione (3/3 crash senza, zero con). La conferma su Slim reale era ancora in corso al momento della scrittura.

All'aperto e al mercato siamo vicini ai 30 FPS (~26–30 ms per fotogramma). Gli interni con personaggi a piena risoluzione richiedono ancora ~64 ms, quindi il gioco abbassa automaticamente la risoluzione. La creazione del personaggio resta lentissima (~5–6 FPS); girarsi a Kvatch può causare scatti di caricamento e le folle sono ancora troppo pesanti. Lo screenshot con 37 PNG? ~1–2 FPS. È un test di tortura, non gameplay. 😅

## Prossimi passi

Combinare LOD e modifica allo shader, iniziare a disegnare i personaggi direttamente sulla GPU della Vita (stile OpenSK) mantenendo il motore di Oblivion per quest, script, IA e salvataggi, spostare più preparazione sul PC e misurare la distribuzione del lavoro sui core CPU della Vita.

## Screenshot — vera PS Vita OLED

*I valori mostrati provengono dai singoli scenari di test e possono differire dai risultati comparativi riassunti sopra.*

| | |
| --- | --- |
| [![01 — Primo piano di Rindir: piena risoluzione di rendering — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)<br>**01 — Primo piano di Rindir: piena risoluzione di rendering** | [![02 — Stesso dialogo: risoluzione di rendering al 60% — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)<br>**02 — Stesso dialogo: risoluzione di rendering al 60%** |

| | |
| --- | --- |
| [![03 — Combattimento congelato contro la Guardia Imperiale: LOD personaggi disattivato — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)<br>**03 — Combattimento congelato contro la Guardia Imperiale: LOD personaggi disattivato** | [![04 — Stesso combattimento congelato: LOD personaggi attivato — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)<br>**04 — Stesso combattimento congelato: LOD personaggi attivato** |

| | |
| --- | --- |
| [![05 — Negozio di Rindir con due PNG — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)<br>**05 — Negozio di Rindir con due PNG** | [![06 — Campo profughi di Kvatch (Hirtel) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)<br>**06 — Campo profughi di Kvatch (Hirtel)** |

| | |
| --- | --- |
| [![07 — All'aperto vicino alla Città Imperiale — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/07-outdoors.png)](../images/2026-12-22-p1126-p1143/07-outdoors.png)<br>**07 — All'aperto vicino alla Città Imperiale** | [![08 — Cheydinhal — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)<br>**08 — Cheydinhal** |

| | |
| --- | --- |
| [![09 — Creazione del personaggio (ancora ~5–6 FPS) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/09-character-creation.png)](../images/2026-12-22-p1126-p1143/09-character-creation.png)<br>**09 — Creazione del personaggio (ancora ~5–6 FPS)** | [![10 — Stress test volontario con 37 PNG (~1–2 FPS, non gameplay) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)<br>**10 — Stress test volontario con 37 PNG (~1–2 FPS, non gameplay)** |

Grazie per il supporto, i feedback e la pazienza. Si continua! 🐇
