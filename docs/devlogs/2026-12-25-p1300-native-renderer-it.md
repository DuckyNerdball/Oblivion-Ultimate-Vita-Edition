# 25 dicembre 2026 — Oblivion: Ultimate Vita Edition — Inizia il rendering nativo (p1300)

*Build di sviluppo interna p1300 · Nessuna nuova release pubblica · Nessuna data annunciata*

[Torna al progetto](../languages/IT.md) · [Diario precedente](2026-12-22-p1126-p1143-development-update-it.md) · [Diario successivo](2026-12-30-end-of-december-it.md)

[English](2026-12-25-p1300-native-renderer.md) · [Deutsch](2026-12-25-p1300-native-renderer-de.md) · [Français](2026-12-25-p1300-native-renderer-fr.md) · [Italiano](2026-12-25-p1300-native-renderer-it.md) · [Español](2026-12-25-p1300-native-renderer-es.md)

## Cosa significa per i giocatori?

- **Cosa è migliorato:** Lo stesso negozio senza personaggi visibili è passato da circa 24 a 58 FPS a risoluzione piena su una vera Vita. Alcuni ambienti sono molto più fluidi.
- **Cosa resta da fare:** I personaggi rallentano ancora il gioco, alcune inquadrature in prima persona diventano nere e gli esterni usano ancora il vecchio renderer.
- **Disponibilità:** È un test di sviluppo, non un download. I 60 FPS stabili sono l'obiettivo, non le prestazioni attuali in gioco.

Buon Natale! 🎄 Oggi la Vita riceve un bel regalo: il primo grande passo verso un nuovo modo di disegnare il mondo di Oblivion.

Questi screenshot provengono da un test hardware automatico della build p1300 sulla mia vera PS Vita OLED (PCH-1000), il 25 dicembre. Non sono di un emulatore. Il contatore in alto a destra mostra gli FPS in tempo reale e il tempo medio per fotogramma di ogni test. Le misurazioni sono senza limite FPS a 960×544 nativi; il gioco normale resta limitato a 30 FPS.

## Un nuovo modo di disegnare il mondo

Invece di far passare il lavoro grafico del motore PC attraverso uno strato di traduzione, disegniamo gli ambienti direttamente sulla GPU della Vita (GXM). Uno strumento su PC unisce la geometria nel formato della GPU e precalcola l'illuminazione.

Da Rindir's Staffs, con la stessa telecamera fissa e senza personaggi visibili, il tempo medio per fotogramma è sceso da **42,0 a 17,3 ms (circa 24 → 58 FPS)**. L'attesa della GPU è scesa da circa 36 ms per fotogramma a meno di mezzo millisecondo; ora il limite di quel test è il thread principale della CPU, circa 17 ms.

Con il tempo attivo e una telecamera in prima persona in movimento, Rindir's Staffs ha registrato circa 18 ms di media (~55 FPS) e l'Office of Imperial Commerce circa 14 ms (~71 FPS).

Il motore originale di Oblivion resta il cervello: missioni, script, IA, salvataggi e menu non cambiano. Sostituiamo il rendering un pezzo alla volta. Lo strumento PC ha preparato tutti i 1.916 interni e 91 celle esterne; ora serve la verifica su console. Le teste precalcolate hanno ridotto il tempo di creazione da circa 6,5 a 1,2 secondi nell'emulatore (solo verifica funzionale; misurazione hardware in corso).

Crediti a [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita): la v1.1 ha mostrato la strada disegnando nativamente un mondo Bethesda a 60 FPS sulla Vita; le sue tecniche di selezione delle luci e ombreggiatura dei personaggi sono adattate qui.

## La parte onesta

Vicino a un PNG siamo ancora a circa 19–26 FPS rispetto a 60–70 senza PNG. I personaggi usano il vecchio renderer; il rendering nativo dei personaggi è iniziato. Da certe angolazioni in prima persona, la stanza diventa nera (non proprio l'illuminazione che volevo 😅). Il bug è riproducibile da un salvataggio, abbiamo trovato due cause e stiamo testando la correzione. Gli esterni usano ancora il vecchio renderer, limitato dalla CPU. Gli screenshot causavano alcuni scatti misurati; quei fotogrammi sono ora esclusi.

## Prossimi passi

Correggere lo schermo nero, disegnare i personaggi direttamente tramite GXM e poi passare agli esterni. L'obiettivo è **60 FPS stabili a risoluzione piena**, senza grandi oscillazioni, non solo una buona media.

## Screenshot — vera PS Vita OLED

*00 è un confronto affiancato realizzato con gli screenshot della console. I valori nell'overlay provengono dai singoli test e possono differire dalle medie riepilogate.*

[![00 — Rindir's Staffs: stessa inquadratura fissa, vecchio renderer e renderer nativo (senza personaggi visibili) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/00-before-after-rindir.png)](../images/2026-12-25-p1300/00-before-after-rindir.png)<br>**00 — Rindir's Staffs: stessa inquadratura fissa, vecchio renderer e renderer nativo (senza personaggi visibili)**

| | |
| --- | --- |
| [![01 — Vecchio renderer: ~24 FPS (42,0 ms) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/01-rindir-old-renderer.png)](../images/2026-12-25-p1300/01-rindir-old-renderer.png)<br>**01 — Vecchio renderer: ~24 FPS (42,0 ms)** | [![02 — Renderer nativo: ~58 FPS (17,3 ms), stessa inquadratura — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/02-rindir-native-renderer.png)](../images/2026-12-25-p1300/02-rindir-native-renderer.png)<br>**02 — Renderer nativo: ~58 FPS (17,3 ms), stessa inquadratura** |

| | |
| --- | --- |
| [![03 — Rindir's Staffs, test nativo in prima persona con telecamera libera e tempo attivo — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/03-rindir-first-person-native.png)](../images/2026-12-25-p1300/03-rindir-first-person-native.png)<br>**03 — Rindir's Staffs, test nativo in prima persona con telecamera libera e tempo attivo** | [![04 — Terza persona: giocatore e Rindir usano ancora il vecchio renderer — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/04-rindir-third-person-native.png)](../images/2026-12-25-p1300/04-rindir-third-person-native.png)<br>**04 — Terza persona: giocatore e Rindir usano ancora il vecchio renderer** |

| | |
| --- | --- |
| [![05 — Office of Imperial Commerce, prima persona nativa; media ~71 FPS con telecamera libera — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)<br>**05 — Office of Imperial Commerce, prima persona nativa; media ~71 FPS con telecamera libera** | [![06 — Percorso vitaGL forzato: stanza nera, conferma la necessità del GXM diretto — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)<br>**06 — Percorso vitaGL forzato: stanza nera, conferma la necessità del GXM diretto** |

Grazie per il supporto e buone feste a tutti! Si continua. 🐇
