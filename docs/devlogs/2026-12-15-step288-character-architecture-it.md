# 15 dicembre 2026 — STEP288: la prossima sfida è il rendering dei personaggi

**Da porting nativo giocabile a motore progressivamente specializzato per Vita.**

*Aggiornamento serale. Versione pubblica: v0.0.2 (p589). Test su console: p610, PS Vita Slim. Ultima build interna confermata: p620. Nessuna nuova release.*

[English](2026-12-15-step288-character-architecture.md) · [Deutsch](2026-12-15-step288-character-architecture-de.md) · [Français](2026-12-15-step288-character-architecture-fr.md) · [Italiano](2026-12-15-step288-character-architecture-it.md) · [Español](2026-12-15-step288-character-architecture-es.md)

[Home](../languages/IT.md) · [Tecnica e prestazioni](../languages/IT-TECHNICAL.md) · [Note di versione](../languages/IT-RELEASE.md) · [Diario precedente (inglese)](2026-12-14-step286-engine-progress.md) · [Diario successivo (inglese)](2026-12-16-step288-hardware-progress.md)

## Cosa significa per i giocatori?

- **Cosa è migliorato:** La v0.0.2 ha introdotto cinque lingue di gioco e un nuovo strumento di preparazione per PC. Alcune zone erano già fluide su una vera Vita.
- **Cosa resta da fare:** Combattere contro le guardie o incontrare più personaggi poteva ancora rallentare molto il gioco. I test interni di combattimento erano incoraggianti, ma i precedenti crash e blocchi non erano ancora definitivamente risolti.
- **Disponibilità e test:** È iniziato il lavoro per disegnare i personaggi più velocemente, senza cambiare missioni, combattimenti o mondo originali. Queste novità non erano ancora una release pubblica.

Oggi è uscita v0.0.2 con tool V3, cinque lingue e miglioramenti già testati. Grazie alla community! Un viaggio imprevisto in prigione è diventato un test particolarmente utile. 🐇

## Cosa mostrano i test su console

Alcune zone raggiungono circa 30 FPS anche muovendosi e giocando. Personaggi e combattimento sono un ostacolo importante: nella stessa cella della prigione si è passati da 30 a circa 13–15 FPS quando due guardie hanno attaccato.

<div align="center">
<img src="../images/v0.0.1/goblin%20fight.png" width="650" alt="Foto precedente di combattimento su Vita reale">
<p><em>Foto storica p513, non una cattura del test in prigione di oggi.</em></p>
</div>

| Sessione Slim (p610) | Risultato |
| --- | --- |
| 7, arresto naturale | Negozio e uscita corretti, nessun crash; nessuna taglia né combattimento. Riproduzione post-combattimento non valida. |
| 8, arresti forzati | Tre scontri e uscite, 87 attacchi, quattro avversari uccisi, nessun crash; intervento manuale nel dialogo esterno. |
| 9, vecchia pulizia memoria | 42 attacchi, due avversari uccisi, un’uscita senza crash. Incarcerazione imprevista, confronto incompleto. |

p610 rifiuta porte in celle diverse e conserva l’interno appena lasciato durante la nuova pulizia memoria. Sessione 7: heap 162 → 155 MB, zero interni liberati. Sessione 9 con vecchia pulizia: 177 → 160 MB, un interno liberato. La causa del crash precedente non è dimostrata; il blocco originale e il crash successivo restano aperti.

| Scontro (sessione 8) | FPS | Draw call/frame | Triangoli/frame |
| --- | ---: | ---: | ---: |
| 1 | 22,3 | 236 | 235.420 |
| 2 | 18,9 | 368 | 352.010 |
| 3 | 16,0 | 418 | 496.109 |

Scala interna adattiva circa 50–70%, ARM 444 MHz / GPU 222 MHz, limite 30 FPS. Telecamera, combattimento e corpi presenti sono cambiati: non è un confronto A/B controllato.

## La prigione rivela il costo dei personaggi

Lo script ha scelto per errore la prigione. Il controllo della cella ha fermato correttamente il test a The Bastion (0002C17C). Dopo un tentativo manuale di scassinamento fallito, due guardie hanno attaccato. Il gioco è stato chiuso manualmente.

Con scala osservata del 70%, una finestra RHI in combattimento ha registrato 72,7 ms/frame (13,8 FPS), 62,7 ms di attività del thread di rendering, 503 draw call e, secondo l’analisi interna, 471 draw GXM nativi per frame. Circa 79 upload delle palette ossee per frame in combattimento. Anche l’IA costa di più. Il tempo del thread non è puro tempo GPU; i tempi sovrapposti non vanno sommati direttamente.

In parole semplici: rendere meno costose le stesse guardie, senza rimuoverle o peggiorare la grafica.

## Sviluppo tecnico e prossimi passi

p615/p616 verifica distanza, rotazione telecamera, cambio cella e attacchi. Vita3K ha rifiutato correttamente l’immobilità e validato camminata, rotazione e passaggio porta. Il test lungo p617 ha ancora un problema al ciclo 15. p620 compila con politiche di arresto e controlli cella espliciti; validazione, anche nelle altre lingue, ancora necessaria.

Una guardia vicina aggiunge circa 44 draw call e 57–78 mila triangoli in un dungeon controllato in Vita3K. La fusione sperimentale AD3 + texture è implementata, ma restano differenze cromatiche; disattivata per default. Nessun guadagno FPS su console dimostrato.

<details>
<summary><strong>Obiettivi architetturali per sviluppatori</strong></summary>

Un renderer nativo opzionale dei personaggi verrà sviluppato accanto a quello esistente: geometria GXM persistente, pacchetti di rendering riutilizzabili, skinning GPU, riuso delle palette ossee, fusione dell’illuminazione, cache materiali/shader, preparazione asset su PC, FaceGen ed equipaggiamento, visibilità anticipata, ragdoll, NEON e multicore sicuro. Studio e adattamento di implementazioni pertinenti OpenSK-Vita con attribuzione; nessuna integrazione completa dichiarata. Confronti con 0, 1, 2, 4 e 8 personaggi a telecamera, luci e stato equivalenti. Vita3K per correttezza, console fisica per prestazioni.

</details>

Se la strategia modulare funziona, potrà estendersi ad altri colli di bottiglia misurati: mondo, luci, streaming, memoria. Quest, IA, combattimento, fisica, dialoghi, salvataggi, audio, dieci DLC e cinque lingue devono restare fedeli. Il renderer attuale resta un fallback. Obiettivo iniziale 30 FPS stabili, poi 40–60 ove possibile; 960×544 nativo e qualità visiva sono obiettivi, non promesse.

**La versione pubblica resta v0.0.2 (p589). Nessun nuovo VPK o data annunciati.** ❤️🐇

*Base tecnica: report STEP288 fino a p620 e sessioni Slim fisiche 7–9 del 15/12/2026.*
