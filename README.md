# K9 Template Studio 5.3.0 — Compact Photo

Aggiornamento cumulativo dalla 5.0.0 Essential o dalla 5.2.0 Artistic. Non richiede il caricamento di alcuna versione intermedia.

## Installazione

1. Esportare il backup dei progetti; conservare una copia della repository e dei PDF originali.
2. Estrarre lo ZIP e sostituire i sette file mantenendo esattamente i percorsi. Pubblicarli insieme nello stesso commit.
3. Non eliminare altri file. Mantenere `js/realistic-backgrounds.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`. Le nove librerie obsolete già eliminate dopo 5.0.0 non sono richieste.
4. Riaprire online e verificare `5.3.0-compact`. Non cancellare i dati del sito, IndexedDB o localStorage per forzare l'aggiornamento.
5. Controllare progetti, backup, registro, firme, PDF, PNG e utilizzo offline nell'ambiente pubblicato.

## Collezioni

- Cornice e stile → Design e stile → Cornice indipendente → Disciplina → Collezione. La scelta iniziale su nuova sessione senza impostazioni preesistenti è Fotorealistiche.
- 80 composizioni fotografiche adattive (20 per disciplina); ottenute da 20 atlanti di ritagli, quattro dei quali derivati dai modelli verticali approvati. Gli altri sono ricavati dalle tavole di prova e, per HRDD, dal riferimento utente. Non sono 80 immagini fotografiche generate indipendentemente. Le combinazioni, le dimensioni e i tracciati dei bordi differiscono.
- Le 80 cornici artistiche 5.2.0 rimangono inalterate.
- Classiche: soltanto cinque per disciplina visibili nel catalogo principale (20 invece di 303); i 283 ID rimanenti sono mantenuti e ripristinabili tramite i vecchi progetti. La selezione attiva di un modello storico viene conservata anche se non presente nella galleria ridotta. I cataloghi artistico e classico sono identici a quelli di 5.2.0.
- 180 modelli nella galleria ordinaria; 463 identificativi complessivi disponibili al renderer.
- Bordo strutturale entro 5 mm dal bordo del foglio. Dettagli fotografici localizzati agli angoli, fino a circa 40 mm in altezza e 32 mm in larghezza, adattati senza deformazioni. Dimensione dei ritagli limitata a 300 ppi effettivi o superiore; il bordo è vettoriale. Non si tratta di immagini A4 native a 300 o 600 ppi. Le immagini sorgenti fotografiche non sono state ingrandite artificialmente.
- Adattamento automatico nei due orientamenti per le cornici e per i 120 fondali già presenti (stesso codice della versione 5.2.0; risoluzione originale dei fondali invariata).
- Esportazione 150/300/600 DPI già disponibile. Nessuna modifica allo schema IndexedDB, formato dei backup, firme, loghi e codici documento.

## Collaudo svolto

- Sintassi JS verificata (app, renderer, PDF, service worker); 463 ID univoci; riferimenti di versione coerenti.
- Chromium: 160 renderizzazioni fotografiche distinte (80 × 2 orientamenti). Nessun pixel decorativo oltre le aree perimetrali e degli angoli controllate, con tolleranza di 1 pixel.
- Viewport 390 × 844: 20 modelli fotografici per disciplina, galleria 12 + 8; 5 classici per disciplina; mantenimento dell'ID attivo al cambio di orientamento.
- PDF A4 verticale (raster 2481 × 3508), PNG A4 orizzontale 3508 × 2481, entrambi a 300 DPI; nessun errore JS durante questi test. Registro non aggiornato nell'ambiente senza origine di pubblicazione. Tentativo via HTTP locale bloccato da ERR_BLOCKED_BY_ADMINISTRATOR.
- Persistenza reale, ripristino dei progetti, service worker, offline, smartphone Android e stampa fisica non verificati. Non è una certificazione di tutti i flussi.
