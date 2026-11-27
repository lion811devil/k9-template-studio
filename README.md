# K9 Template Studio 5.0.0 — Essential

Aggiornamento della repository 4.9.20. Applicazione statica per GitHub Pages. Nessuna modifica allo schema IndexedDB, ai nomi degli archivi, agli identificativi delle cornici, ai formati dei progetti o dei backup. I progetti che usavano una cornice di catalogo ne mostreranno il nuovo disegno; per mantenere l'aspetto grafico originale conservare la repository precedente e i PDF già esportati.

## Installazione
1. Dall'app precedente esportare il backup completo dei progetti. Conservare anche una copia della repository originale e gli eventuali font personalizzati.
2. Estrarre lo ZIP dell'aggiornamento e sostituire insieme i sette file (mantenere i percorsi):
   - `index.html`
   - `css/style.css`
   - `js/app.js`
   - `js/premium-frames.js`
   - `js/pdf-vector.js`
   - `sw.js`
   - `README.md`
3. Non modificare `js/realistic-backgrounds.js`, `manifest.webmanifest`, `icon-192.png` o `icon-512.png`.
4. Pubblicare, chiudere e riaprire l'app online. Verificare la versione `5.0.0-essential` nel pannello Cornice e stile. Controllare il ripristino di un progetto, le firme, le esportazioni e l'uso offline. Non cancellare IndexedDB, localStorage o i dati del sito.
5. Solo dopo aver verificato la nuova versione, si possono eliminare i nove file obsoleti elencati sotto. Non sono più richiesti da codice, HTML o service worker. Non eliminare prima della pubblicazione della nuova versione.

## File non più necessari
- `frames-detection-a4-01.js`
- `frames-detection-a4-02.js`
- `frames-detection-a4-03.js`
- `frames-detection-a4-04.js`
- `frames-hrdd-a4-01.js`
- `frames-hrdd-a4-02.js`
- `frames-mantrailing-a4-01.js`
- `frames-mantrailing-a4-02.js`
- `frames-mantrailing-a4-03.js`

## Cornici
Tutti i 303 disegni sono sostituiti: Mantrailing 93, Detection 80, HRDD 70, Dogsitter 60. Sono disegni geometrici originali generati da 16 strutture con varianti di palette, spaziatura e piccoli emblemi disciplinari. Non sono fotografie né ingrandimenti delle vecchie immagini. Coordinate espresse in millimetri; centro libero oltre 9 mm da ciascun bordo; tratto tra circa 0,17 e 0,54 mm. La cornice viene disegnata direttamente sulla superficie di esportazione, a 150/300/600 DPI. Il PDF continua a contenere un livello grafico raster alla risoluzione selezionata e il testo vettoriale supportato dal motore precedente. L'esportazione a 600 DPI non migliora la risoluzione delle foto di sfondo o dei file personali. La galleria mostra 12 miniature per pagina, per disciplina e collezione. Orientamento automatico A4 orizzontale o verticale per ogni ID. Restano disponibili opacità, blocco, rimozione, precedente/successiva e cornice personale.

Il codice del catalogo passa da circa 5,4 MB a circa 52 KB. I nove blocchi di immagini obsoleti (circa 25 MB) non vengono più scaricati. Le foto e i fondali esistenti non sono rigenerati in questo intervento.

## Interfaccia
- Modalità Essenziali: disciplina, corso, nominativo, data, formato, codice e modello; collegamenti diretti a cornici, testi/firme, loghi e progetti.
- Personalizza: pannelli chiusi all'avvio, navigazione diretta che apre il pannello richiesto. Il formato e i campi essenziali rimangono accessibili.
- PDF, PNG e griglia nell'anteprima fissa. Qualità, annulla/ripristina, trascinamento e precisione numerica dei 13 cursori dentro Strumenti e qualità. Il valore del cursore rimane sempre visibile.
- Galleria sfondi e cornice personale raccolte in sezioni a scomparsa. Non sono eliminati gli ID dei comandi originari.
- Corretto il collegamento di download obsoleto durante una nuova preparazione multipagina/ZIP; PNG incluso nei blocchi durante operazioni concorrenti.
- Archivio, backup, modelli, loghi, firme, codici automatici, esportazioni e controlli originari conservati. Non è una riscrittura dello storage.

## Collaudo effettuato
- Sintassi JavaScript, riferimenti HTML e conservazione degli ID originali.
- 303 cornici × 2 orientamenti = 606 renderizzazioni a 2 pixel/mm in Chromium: 606 impronte grafiche distinte, tutte non vuote, nessun pixel della cornice rilevato oltre la fascia esterna di 9 mm (escluso il bordo di antialiasing di 1 px).
- Apertura della modalità di personalizzazione, galleria, paginazione, scelta, navigazione, blocco cornice, cambio orientamento, sincronizzazione nominativo e codice con tutte le iniziali.
- PDF 150 DPI verticale A4 con testo estraibile; PDF 600 DPI orizzontale A4 con grafica 7016 × 4961 px; PNG 150 DPI verticale 1240 × 1754 con metadati DPI; PDF multipagina di due corsisti; ZIP con due PDF individuali e controllo CRC riuscito. Nessuna eccezione JavaScript non gestita nei test interattivi.
- Limiti: ambiente Chromium con navigazione normale, IndexedDB/localStorage e service worker bloccati; test eseguiti con asset iniettati e acquisizione dei Blob in memoria. La persistenza reale, il recupero dei backup, l'aggiornamento PWA, le firme e i loghi personali e il comportamento sul telefono reale non sono stati collaudati end-to-end. Verificare dopo la pubblicazione. Le funzioni di salvataggio/backup non sono state riscritte. Non è possibile garantire assenza assoluta di difetti.
