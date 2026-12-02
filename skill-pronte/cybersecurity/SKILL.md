---
name: cybersecurity
description: "Audit di cybersecurity e successive correzioni per siti, applicazioni web, API e integrazioni cloud. Usa quando la persona chiede un controllo di sicurezza approfondito del suo sito o della sua app, hardening, protezione da abusi o indisponibilità, oppure di correggere i rilievi di un audit. Produce una checklist con evidenze, priorità, fix verificati e rischi residui. Non si attiva per normali modifiche grafiche o funzionali prive di un obiettivo di sicurezza."
---

# Cybersecurity

Chi usa questa skill di solito non è un programmatore: ha costruito un sito o un'app parlando con Claude. Parla in italiano semplice, spiega ogni termine tecnico in mezza riga, una domanda alla volta, e prima di ogni modifica di' cosa cambi e aspetta il sì. Se `/controlla-sicurezza` non è ancora stata fatta, proponi di partire da quella.

Riduci rischi verificabili su riservatezza, integrità e disponibilità, senza interrompere i flussi legittimi. La consegna è una checklist aggiornata e, quando richiesto, una patch verificata con procedura di ripristino. Un audit senza vulnerabilità dimostrate è un risultato valido; non promettere invulnerabilità o certificazioni.

## Modalità e mandato

Ricava dalla richiesta e dalla conversazione la modalità, senza chiedere di nuovo ciò che è già autorizzato:

| Richiesta | Lavoro |
|---|---|
| «Fai un controllo/audit» | Inventario, letture e prove innocue, rilievi documentati, piano dei rimedi. Non modifica codice applicativo o configurazioni remote. |
| «Correggi», «metti in sicurezza», «procedi con ciò che abbiamo» | Prima verifica il piano, poi proponi i rimedi uno alla volta e implementa ciascuno solo dopo il sì della persona. |
| «Verifica la patch/il rilascio» | Confronta revisione, configurazione e comportamento effettivo; prova i rilievi interessati e le regressioni pertinenti. |

La modalità fix non autorizza da sola ogni deploy, acquisto o modifica degli accessi: verifica quali azioni comprende il mandato. Per l'eventuale autorizzazione mancante prepara prima diff, prova e rollback, così l'utente decide su una modifica concreta.

Registra esclusioni e rinvii dell'utente, senza marcarli come risolti. Una scelta su un account/progetto non diventa una regola per tutti gli altri. Esistenza di un token o possibilità tecnica di una chiamata non ampliano il perimetro autorizzato.

La skill conserva il metodo e i controlli ripetibili. Valori, configurazioni iniziali, soglie, account e stato attivo restano nella checklist del progetto. Verificare che una protezione sia ancora adeguata è un controllo ricorrente, anche se la sua prima configurazione è avvenuta una sola volta.

## 1. Individua cosa stai proteggendo

- Leggi le istruzioni locali, README, audit e checklist già esistenti. Se parti da un URL, cerca il repository negli account disponibili e prova la corrispondenza fra dominio, progetto cloud, commit e deploy: non usare il primo clone omonimo.
- Registra branch, modifiche locali, lavori concorrenti, trigger di deploy e punto di ripristino. Isola la patch quando necessario; confronta altri branch senza importarli o sovrascriverli implicitamente.
- Delimita domini, API, dati, ruoli e integrazioni. Mappa il percorso dalla richiesta ai servizi esterni, includendo costi e quote: una pagina statica può reggere mentre il form satura un servizio a valle.
- Se ci sono pagamenti reali in corso, tratta separatamente incasso, consegna dell'accesso, rimborso/revoca e attribuzione pubblicitaria: ognuno ha un proprio percorso e un proprio controllo. Con vendite già attive gli avvisi si verificano subito, non solo alla fine.
- Verifica gli accessi già disponibili con letture minime. Raccogli presenza e scope delle variabili, non valori segreti. «Non accessibile», «assente» e «non verificato» sono esiti diversi.
- Dichiara cosa significa concluso e crea o aggiorna la checklist usando [references/report-checklist.md](references/report-checklist.md). Ordina gli interventi per dipendenze, impatto e reversibilità.

Se manca un dato necessario, continua le parti indipendenti e chiedi solo quel dato. Non trasformare l'audit di una landing in una scansione dell'intera organizzazione.

## 2. Controlla e raccogli evidenze

Per applicazioni web, API e cloud leggi [references/web-api-cloud.md](references/web-api-cloud.md), selezionando i controlli pertinenti allo stack. Includi controlli di accesso e dati, oltre alla disponibilità. Segna le superfici escluse e il motivo.

Parti da codice, artefatti buildati/pubblicati, configurazione e documentazione ufficiale corrente. Applica il metodo strumenti/conferma in [references/verifica-e-falsi-positivi.md](references/verifica-e-falsi-positivi.md): controlli meccanici con strumenti ripetibili, analisi del contesto e conferma prima di dichiarare una vulnerabilità. Non installare o inviare sorgenti a nuovi servizi esterni implicitamente. Registra la versione delle fonti quando rilevante.

Per ogni finding conserva: condizione necessaria, prova ripetibile, impatto concreto, ambiente/revisione, confidenza e rimedio minimo. Distingui un problema dimostrato, un'ipotesi da verificare e una misura preventiva. Non contare test falliti come vulnerabilità distinte.

Tieni i limiti di copertura separati dai rilievi: «non posso leggere questo workflow» o «manca una prova sul dominio» non sono vulnerabilità a cui assegnare gravità, finché non emerge un difetto concreto. Vale anche al contrario: un tool MCP o CLI che risponde «non trovato» su una protezione documentata non prova che sia sparita; conferma con una seconda via (API REST, console) prima di dichiararla assente.

Includi nel perimetro ciò che sta dopo il pagamento o l'iscrizione: pagine di conferma, bonus, link di gruppi o download, email di accesso e il DNS dei domini mittenti. Un contenuto riservato nascosto dal browser ma presente nel sorgente è pubblico.

**Seconda verifica indipendente, su richiesta:** salva le evidenze live in un file sanificato, scrivi un mandato con header di output fissi e affida a un altro modello in sola lettura codice, evidenze e skill, con l'istruzione di refutare. I suoi rilievi entrano nel report solo dopo la tua verifica; i suoi limiti restano dichiarati.

Per n8n puoi analizzare un export JSON senza accesso live, leggendolo e oscurando i valori sensibili, poi segui i controlli del riferimento web/API. Non eseguire espressioni o nodi per leggere il JSON.

**Limite delle prove:** input ostili, concorrenza e guasti dei servizi si provano prima in locale o staging con dati sintetici. Sul live usa poche richieste delimitate che non creino iscritti, email, acquisti o modifiche ai dati. Una GET può avere effetti collaterali: verifica il percorso eseguito. Stress test, scansioni invasive e prove reali con effetti richiedono un mandato specifico con ambiente, limiti e arresto definiti. Interrompi le prove live al primo effetto inatteso o deterioramento; conserva le evidenze senza ripetere il danno.

Non stampare credenziali, cookie, payload personali, URL di webhook riservati o chiavi nei log/report. Se trovi un segreto esposto, identifica esposizione e dipendenze senza ricopiarlo; prepara contenimento e rotazione nel mandato, senza invalidare alla cieca l'integrazione. Se emergono indizi di compromissione, preserva le evidenze e separa la risposta all'incidente dall'hardening ordinario.

## 3. Correggi dopo la verifica del piano

In modalità audit fermati alla consegna dei rilievi. In modalità fix:

- Correggi la causa con il cambiamento più piccolo adeguato. Evita riscritture, nuovi servizi e dipendenze non necessari. Esplicita i compromessi che cambiano il flusso utente, come chiedere di riprovare quando una dipendenza non risponde.
- Aggiungi test comportamentali mirati: il caso vulnerabile o di errore deve cambiare, il flusso legittimo continuare a funzionare. Copri confini e concorrenza dove contano. Un test che confronta solo il testo della configurazione non prova il comportamento distribuito.
- Verifica separatamente codice, configurazione cloud e accessi. Cache, cooldown, honeypot e controllo Origin non sostituiscono rate limit, autenticazione o idempotenza atomica.
- Prima di una modifica remota rileggi lo stato, controlla i lavori concorrenti e prepara il ripristino limitato alla tua modifica. Una bozza firewall non è attiva; non pubblicare insieme bozze altrui.
- Se la delega è già autorizzata, affida parti indipendenti agli agenti disponibili con i modelli richiesti, senza farli scrivere sugli stessi file. Chi coordina verifica i risultati e mantiene una checklist unica. Se un modello scelto non è disponibile, segnala il limite senza sostituirlo implicitamente.

Se un rimedio richiede accessi, costi o una decisione mancanti, documenta il blocco esatto e completa gli altri. Un divieto del connettore non si risolve ampliando permessi o esponendo workflow automaticamente.

## 4. Collauda e verifica il rilascio

Prima del deploy confronta ancora il branch di destinazione/produzione e la revisione verificata. Usa ambienti e credenziali di test; non promuovere in produzione un'anteprima con placeholder o variabili sbagliate. Esegui solo il rilascio compreso nel mandato, con cronologia e diff consultabili.

Controlla progetto, commit, ambiente, stato del deploy e dominio servito. Un check fallito di un'integrazione estranea non prova il fallimento del progetto corretto; un check verde non prova che il dominio punti a quel deploy.

Prova il comportamento al livello della dichiarazione: pagina nel browser, header effettivi, rifiuti delle API, redirect senza seguirli automaticamente, percorso/query e assenza di loop. Per il firewall usa una prova breve e innocua del blocco, delle esclusioni e dello sblocco, senza saturare servizi a valle. Se la soglia non consente un test live sicuro, collaudala altrove e dichiara il limite.

Non dichiarare provato un flusso end-to-end usando solo mock. Dopo la verifica aggiorna checklist, evidenze e stato del progetto; proteggi i documenti interni dalla pubblicazione come asset del sito. Riesegui test solo per cambiamenti, errori o dubbi ancora aperti.

## 5. Punto finale: monitoraggio e avvisi

Verifica prima funzioni native e canali già esistenti. Distingui disponibilità della pagina, errori applicativi/workflow, code ferme, consumo quote e attacchi. Un monitor nello stesso sistema che deve controllare non dimostra disponibilità indipendente.

Prepara o attiva gli avvisi nel mandato, con destinatario, soglia motivata, deduplicazione, recupero e prova di recapito. Un monitor collegato si considera provato solo correlando un'esecuzione in errore reale con l'esecuzione del monitor (id e orario), non per la sola presenza del collegamento. Dove c'è un incasso, aggiungi la riconciliazione pagamento → CRM → accesso consegnato: un workflow verde può aver saltato l'effetto. Per n8n verifica accessibilità del singolo workflow, gestione degli errori e impostazioni effettive: un Error Trigger non copre necessariamente errori catturati o flussi rimasti in attesa. Un connettore email funzionante non è già un monitor. Non dichiarare attive notifiche senza verifica.

Chiudi con una sintesi breve: cosa è online, cosa è soltanto locale, prove eseguite, controlli non eseguiti, rischi residui e requisiti mancanti. La checklist resta la fonte operativa, senza segreti o promesse assolute.
