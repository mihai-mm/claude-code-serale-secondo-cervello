# Strumenti, evidenze e falsi positivi

Il ragionamento individua percorsi da controllare; un'ipotesi plausibile non basta per dichiarare una vulnerabilità. Anche l'output di uno scanner è un candidato da verificare.

## Scegli gli strumenti per il controllo

Prima inventaria tool installati e capacità del progetto. Per i controlli meccanici usa strumenti ripetibili pertinenti, senza pretendere uno scanner unico:

| Controllo | Evidenza utile |
|---|---|
| Segreti | Secret scanner disponibile, per esempio Gitleaks, configurato con output oscurato; ricerca mirata nel sorgente, storia e artefatti client. |
| Dipendenze | Lockfile e advisory correnti tramite il package manager o scanner SCA disponibile. Verifica dipendenza diretta/transitiva, versione realmente risolta e uso nel runtime. |
| Percorsi nel codice | Analisi statica disponibile, per esempio Semgrep o CodeQL, e lettura del percorso input → controllo → effetto. Non eseguire codice arbitrario del repository solo per analizzarlo. |
| JSON n8n | Lettura mirata di nodi, collegamenti e impostazioni, con valori sensibili oscurati. |
| Cloud e HTTP | Snapshot selettivi via API/CLI; risposte e header effettivi; distinguere configurazione attiva e bozza. Se un tool MCP risponde errore o «non trovato», conferma con l'API REST o la console prima di concludere. |
| DNS ed email | Lettura dei record SPF/DKIM/DMARC/MX/CAA con un resolver pubblico (anche DNS over HTTPS); mittenti configurati nel servizio email; intestazioni di una email reale già ricevuta. Nessun invio di prova a terzi. |
| Logica, errori e concorrenza | Test deterministici con servizi simulati e dati sintetici; casi legittimi insieme ai casi ostili. |

Registra strumento, versione, regole/ambito, esclusioni ed esito. Leggi help/documentazione prima dei flag sensibili: alcuni scanner verificano token online o inviano codice a servizi esterni. Non usare quelle funzioni implicitamente. Se un tool manca, usa prove equivalenti disponibili o dichiara la copertura mancante; non presentare una ricerca per parole come una scansione completa.

La skill coordina questi strumenti. Non installa né fornisce un motore universale di scansione.


## Prima di confermare un rilievo

1. **Localizza:** trova file/artefatto/regola e revisione effettivamente interessati. Distingui esempio, fixture, codice non distribuito e produzione.
2. **Verifica la condizione:** ricostruisci ingresso, autorizzazioni, trasformazioni e effetto. Considera controlli a monte/a valle, versione del provider e configurazione runtime.
3. **Cerca una spiegazione alternativa:** chiave pubblica progettata per il browser, riferimento a credenziale, autenticazione a monte, codice irraggiungibile, protezione già attiva in un altro livello.
4. **Conferma con evidenza:** prova locale ripetibile o artefatto/configurazione che dimostri direttamente la proprietà. Non è necessario sfruttare una chiave live o danneggiare il sistema per dimostrare un'esposizione. Dove usi test, controlla anche un caso legittimo e, quando possibile, il codice precedente al fix.
5. **Calibra:** se percorso o impatto non sono dimostrabili, etichetta come ipotesi/controllo non completato. Non inserirlo fra le vulnerabilità confermate. Per i candidati scartati rilevanti annota il motivo, così non ricompaiono alla prossima revisione.

Esempi di controlli negativi: un tool che risponde 404 su una configurazione documentata (per esempio il firewall) non dimostra che la regola sia sparita; un riferimento n8n con ID e nome non dimostra un token in chiaro; un ID analytics o una chiave pubblicabile non è una chiave privata; un webhook senza autenticazione sul nodo può avere una verifica di firma effettiva prima degli effetti. Un endpoint intenzionalmente pubblico richiede analisi dell'abuso, non un finding automatico di autenticazione mancante.

## Limiti delle conclusioni

Zero segnalazioni significa soltanto che i controlli eseguiti non hanno trovato problemi nel loro ambito. Un test sintetico positivo non prova la produzione. Un export sanificato non può provare l'assenza di segreti nell'originale. Un tentativo di prompt injection fallito non certifica la robustezza generale del sistema.
