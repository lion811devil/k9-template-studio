# K9 Template Studio 5.5.0 — Realistiche adattive

Aggiornamento cumulativo per GitHub Pages dalla 5.3.0 Compact Photo o dalla 5.4.0. Sostituire in un unico commit i sette file nello ZIP rispettando i percorsi. Non modificare `js/realistic-backgrounds.js`, manifest o icone. Nessuna eliminazione. Prima esportare il backup dei progetti; non cancellare i dati del sito.

## Collezioni
Per ogni disciplina (Mantrailing, Detection, HRDD, Dogsitter):
- Realistiche: 20 modelli (5 a sorgente grafica unica, 15 composizioni di sorgenti condivise). Le 8 originali della 5.4.0 rimangono identiche; 12 grafiche aggiuntive già generate sono riproporzionate agli angoli; 60 composizioni aggiuntive combinano dettagli tematici. Non sono 80 immagini originali indipendenti, né 80 cani diversi: le sorgenti sono 20 complessive, i soggetti possono ricorrere.
- Fotografiche composite 5.3.0: 20.
- Artistiche 5.2.0: 20.
- Classiche: 5 visibili (283 complessive nascoste ma recuperabili dai progetti esistenti).

260 cornici visibili, 543 identificativi complessivi. 80 realistiche selezionabili in Cornice e stile > Design e stile > Disciplina > Realistiche. La dicitura “sorgente unica” indica i nuovi modelli basati su una sola immagine sorgente; “composizione” indica quelli che utilizzano più sorgenti. 72 modelli aggiunti rispetto alla 5.4.0, 80 rispetto alla 5.3.0.

## Grafica e risoluzione
Bordi sottili, dettagli concentrati agli angoli. Per le 72 aggiunte, quattro riquadri fotografici indipendenti sono renderizzati senza deformazione, in scala uniforme nei due orientamenti A4, con bordo vettoriale fisso (spessore strutturale 1,15 mm). I dettagli hanno dimensione massima di 34 mm e vengono dimensionati a non meno di 300 PPI nominali rispetto ai pixel nativi. Non equivale a 300 DPI di dettaglio fotografico effettivo su un'immagine nativa A4. Le 8 originali 5.4.0 mantengono il loro renderer a nove zone a 240 PPI nominali. Restano invariati gli sfondi adattivi e la loro risoluzione nativa. Le immagini sono incorporate in WebP, decodificate a richiesta. I fondali fotografici precedenti conservano la risoluzione sorgente.

## Verifiche
- Sintassi JavaScript; confronto del catalogo 5.4.0 per preservare gli identificativi, 543 identificativi univoci.
- 160 renderizzazioni (80 modelli × due orientamenti), tutte distinte; area centrale trasparente nel riquadro di controllo.
- 20 voci realistiche in ciascuna disciplina nell'interfaccia, selezione conservata al cambio formato.
- PDF e PNG 300 DPI prodotti tramite interfaccia in Chromium isolato, con download intercettato. PNG orizzontale 3508 × 2481 px (arrotondamento del renderer esistente).
- Navigazione HTTP locale e file locale bloccate dall'ambiente: test eseguiti in DOM isolato con script caricati direttamente. Non collaudati service worker, persistenza IndexedDB, ripristino backup, registro reale, download sul telefono, stampa fisica. Da verificare dopo pubblicazione.
