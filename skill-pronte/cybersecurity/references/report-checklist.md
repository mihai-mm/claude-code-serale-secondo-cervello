# Consegna e checklist di cybersecurity

Riusa i file operativi del progetto; non creare una seconda checklist se ne esiste già una. Se occorre un nuovo report, rispetta il routing locale. Report e prove non devono diventare asset pubblici del sito, contenere segreti o includere dati degli utenti reali.

## Intestazione minima

Registra data, progetto/domini, repository e revisione, ambiente/deploy, modalità richiesta e perimetro. Indica esclusioni, decisioni dell'utente, accessi disponibili e ciò che non è leggibile. «Non verificato» non significa sicuro o vulnerabile.

## Tabella dei rilievi

Separa tre sezioni: problemi confermati, ipotesi da verificare e limiti di copertura. Non inserire un accesso mancante o una prova non svolta nella tabella delle vulnerabilità con gravità alta/media: indica invece quale conclusione non puoi raggiungere e cosa serve. Le misure preventive senza difetto dimostrato restano raccomandazioni.

Per ogni problema usa un identificativo stabile e questi campi, in tabella o scheda secondo la lunghezza:

- Priorità motivata da impatto, esposizione e prerequisiti; non assegnare un CVSS inventato.
- Evidenza ripetibile: file/riga o configurazione e revisione, prova, risultato atteso e osservato. Oscura valori sensibili.
- Stato dell'evidenza: dimostrato, ipotesi o preventivo.
- Rimedio minimo, compromesso e verifica necessaria.
- Stato operativo: aperto, in corso, preparato, verificato in locale, pubblicato, verificato online, bloccato, rinviato dall'utente o non applicabile.

Non fondere «implementato» e «attivo». Mantieni separati gravità del rischio e grado di certezza. Correlazioni nei log non dimostrano un attacco.

Ogni evidenza porta revisione e data e decade quando cambia il flusso: in una nuova revisione separa lo storico dalle letture correnti e aggiorna o marca le voci che descrivono codice superato (per esempio una cache o un timeout che non esistono più).

## Checklist adattabile

Usa solo le voci pertinenti e mantieni un'evidenza accanto a ogni completamento. Negli elenchi Obsidian lascia una riga vuota fra le checkbox. Per un audit soltanto, la proposta dei fix può essere completata; l'applicazione resta fuori dal mandato.

1. Perimetro e risorse identificati; repo ↔ commit ↔ deploy ↔ dominio confrontati; lavori concorrenti ed esclusioni registrati.
2. Audit del codice, configurazione e accessi; prove innocue e rilievi ordinati per impatto. Superfici non esaminate esplicite. Comprende pagine post-acquisto e bonus, script terzi e consenso, DNS dei domini mittenti, logica di prezzo e codici promozionali quando esistono.
3. Piano dei rimedi e dipendenze verificato; costi/accessi mancanti separati; autorizzazioni già presenti conservate.
4. Correzioni nel mandato, test positivi e negativi pertinenti, rollback e confronto del diff. Stato locale distinto dalla produzione.
5. Rilascio nel mandato, verifica della revisione distribuita e del comportamento; configurazione firewall attiva distinta dalle bozze.
6. Punto finale: monitoraggio e avvisi. Inventario, attivazione, destinatario e prova di recapito sono passaggi distinti.

Una voce si spunta solo per l'esito che dichiara. Per esempio «inventario Turnstile completato: chiavi mancanti» può essere conclusa, mentre «anti-bot attivo» resta aperta. Una scelta di rinvio resta tale, senza nuove richieste ripetute nella stessa sessione.

## Evidenze delle prove

Conserva ambiente, revisione, risultato e limiti. Per il codice: test eseguiti e servizi simulati. Per il live: richieste innocue e comportamento osservato, senza payload privati. Per una regola: snapshot sanificati prima/dopo, identificativo, ambito, stato attivo/bozza, blocco, recupero ed esclusioni.

In caso di fix, un test comportamentale deve provare la proprietà corretta e, quando praticabile, fallire sul difetto originale. Non introdurre test che si limitano a cercare una riga di configurazione. Per concurrency/cache misura chiamate o effetti, non solo status finali. Non ricontrollare l'intero sistema dopo una modifica alla sola documentazione.

## Chiusura

Indica separatamente patch/revisione distribuita, configurazioni effettivamente attive, ripristino, verifiche non svolte, rischi residui e requisiti mancanti. Un flusso simulato non certifica recapito email o pagamento reali. Non definire «completo» un piano che contiene ancora interventi bloccati; puoi dichiarare completato il perimetro realizzabile e nominare il resto.

Nel repository conserva documentazione tecnica e test; nella fonte operativa del progetto aggiorna stato e decisioni con un rimando. Evita di copiare report completi nella memoria o di trasformare una soglia temporanea in una policy universale.
