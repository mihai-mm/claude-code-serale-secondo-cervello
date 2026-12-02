# Controlli per applicazioni web, API e cloud

Seleziona le sezioni pertinenti; questa lista non è una certificazione né un invito a provare ogni attacco sul live. Per il metodo generale di verifica consulta [OWASP WSTG](https://owasp.org/projects/web-security-testing-guide) e per i requisiti [OWASP ASVS](https://github.com/OWASP/ASVS), indicando nel report la versione effettivamente usata. Per disponibilità e costo delle API: [OWASP API4:2023](https://api-security.owasp.org/editions/2023/en/0xa4-unrestricted-resource-consumption/).

## Superfici e controlli di accesso

- Inventaria endpoint effettivamente serviti, metodi, alias, domini di anteprima, route amministrative e versioni obsolete. Distingui codice presente da funzione configurata e raggiungibile.
- Con Supabase (o un'altra API dati esposta al browser) chi ha una sessione può chiamare il database senza passare dall'app: confronta permessi di colonna, policy e trigger con le regole che l'app applica solo nel codice (proprietario, stati riservati, campi di servizio). Prova con una transazione annullata nel ruolo `authenticated` e i claims di un utente di test o reale, senza scritture che restano.
- Dove esistono login/ruoli/tenant, verifica autenticazione e autorizzazione server su oggetti e azioni. Prova con identità sintetiche autorizzate; un ID non indovinabile non è un controllo di accesso. Non cercare dati di altri utenti per dimostrarlo.
- Valuta cookie/sessioni, scadenza e revoca, recupero accesso, CSRF per azioni basate su cookie, CORS con credenziali e informazioni rivelate dagli errori. Origin e CORS non autenticano un client automatico.
- Cerca percorsi concreti di injection, XSS, SSRF, path traversal, upload eseguibili e mass assignment nel codice interessato. Verifica validazione, autorizzazione ed encoding nel punto d'uso; non dedurre vulnerabilità dalla sola assenza di una libreria.
- Per SSRF e download server controlla destinazioni, redirect, limiti e accesso alla rete interna senza interrogare metadata cloud o servizi interni live. Per upload verifica tipo reale, dimensione, destinazione e isolamento.
- Pagine di conferma, «grazie», download e bonus: il contenuto riservato (link a gruppi, file, codici, calendari) deve arrivare dal server dopo la verifica dello stato (pagamento, iscrizione) o via email; un link nel sorgente nascosto con `display:none` o mostrato solo su esito positivo è pubblico. Verifica anche cosa mostra la pagina quando la verifica fallisce o va in errore.
- Risposte delle API pubbliche: un campo come «già iscritto» o un errore diverso per email esistente rivela chi è registrato; valuta se l'enumerazione conta per il progetto prima di segnalarla.

## Consumo di risorse e abusi applicativi

- Ricostruisci per richiesta numero di chiamate esterne, paginazione, retry, timeout, eventuali email/SMS e costi. Il collo di bottiglia può essere il CRM, non il server web.
- Valuta limiti di corpo, campi, numero di elementi, pagine e durata del lavoro. Considera cosa viene allocato prima del controllo applicativo: il limite del parser o del provider può essere diverso.
- Definisci la risposta quando una dipendenza fallisce. Evita nuove scritture dopo un controllo duplicati fallito senza motivarne il compromesso. Retry limitati e coerenti con idempotenza e rate limit; nessun ciclo infinito di ritentativi.
- Verifica invii duplicati, reinvii, operazioni costose e logica di business. Un «leggi poi crea» su database o Airtable non è atomico; cooldown per email e bottone disabilitato non garantiscono unicità tra istanze.
- Un limitatore in memoria deve limitare davvero chiavi, timestamp e costo di pulizia anche quando rifiuta richieste. Provare solo la risposta 429 non dimostra che la memoria resti limitata. Non fidarti di header IP senza verificare il proxy che li imposta.
- Una cache deve avere chiave corretta, durata, isolamento dei dati e comportamento su errore; nessuna cache condivisa di dati personali o autorizzazioni. Per conteggi pubblici costosi verifica anche l'accorpamento delle richieste simultanee a cache fredda. Una cache per istanza non è distribuita; acquisto e verifica pagamento richiedono lo stato appropriato al momento dell'operazione.

## Firewall, anti-bot e disponibilità

- Leggi configurazione attiva e bozza, piano, limiti e semantica del provider. Non riusare automaticamente la soglia di un altro progetto: considera frequenza del client, callback, reti NAT e traffico atteso.
- Proteggi le rotte che consumano risorse, inclusi eventuali GET costosi. Verifica varianti realmente equivalenti per router e WAF: slash, estensione, case, codifica. Un percorso inesistente bloccato non prova la protezione della funzione reale.
- Una prova di blocco deve mostrare la risposta di mitigazione sul percorso protetto; arrivare all'applicazione con un percorso codificato non dimostra che sia soggetto alla soglia. Verifica anche recupero e falsi positivi, senza produrre scritture a valle.
- Escludi dai challenge interattivi le callback macchina che non possono risolverli. Per webhook e job autenticati valuta controlli dedicati coerenti con retry legittimi; esclusione dal limite del form non equivale a fiducia automatica.
- Distingui rate limit per IP, controllo bot e mitigazione volumetrica della piattaforma. Reti condivise, contatori regionali e attacchi distribuiti sono limiti da riportare quando applicabili.
- Per una verifica anti-bot controlla token server-side, hostname/azione quando previsti, errori e replay secondo il provider. Un widget o honeypot solo nel browser non basta. Prova anche browser legittimi e mobile/in-app browser pertinenti.
- Verifica quote, policy di sospensione/spesa e notifiche nell'account reale. Non confondere upgrade di piano con una protezione automatica e non creare spese senza mandato.

## Browser, terze parti e consenso

- Inventaria gli script terzi effettivamente caricati (pixel, analytics, font, widget) e da quale evento partono. La CSP deve corrispondere a quell'inventario: `script-src`, `connect-src`, `img-src`, `font-src`; prima in `Report-Only`, poi prova nel browser di banner, pixel, analytics e pagamento.
- Con un banner di consenso verifica che governi anche gli eventi mandati dal server (per esempio API di conversione) e i cookie posati prima della scelta; confronta banner, informativa pubblicata e codice: tre versioni diverse sono un rilievo di coerenza, non tre vulnerabilità.
- Matrice del consenso da provare: primo accesso, rifiuto, scelta parziale, revoca, scadenza, più schede aperte, pagine diverse dello stesso sito e webhook che arrivano dopo la scelta (una sessione di pagamento aperta col consenso e conclusa dopo la revoca). Un solo flag non può rappresentare informativa, comunicazioni necessarie e marketing. Identificatori hashati, IP e cookie restano dati personali.
- Sulle pagine di conferma l'identificatore di sessione nell'URL è visibile agli script terzi caricati dopo il consenso: valuta cosa rivela e se toglierlo dall'indirizzo prima di avviarli. SRI vale per asset immutabili, non per loader dinamici; non presentarlo come protezione completa.
- Elenca dove finiscono i dati personali oltre al database principale: chat interne di avviso, metadata del fornitore di pagamento, log, fogli. Serve per limitare al necessario e per l'informativa; non è un difetto di sicurezza in sé.

## Dominio, DNS ed email del mittente

- Per ogni dominio usato come mittente (controlla i mittenti configurati nel servizio email, non solo il dominio del sito) leggi SPF, DKIM, DMARC, MX e CAA. SPF assente o DMARC `p=none` lasciano il dominio imitabile verso i clienti; i requisiti dei grandi provider per i mittenti richiedono SPF o DKIM allineati e DMARC pubblicato.
- Leggi i record con un resolver affidabile (DNS over HTTPS di un resolver pubblico se quello locale o della sandbox dà risposte incoerenti). Un SPF sbagliato blocca le email vere: proponi `~all` e DMARC `p=none` con report prima di stringere; non inviare email di prova a terzi.
- Controlla chi gestisce la zona DNS (registrar o piattaforma) e i suoi accessi: è il punto che spegne sito ed email insieme.

## Webhook, automazioni e pagamenti

- Verifica segreto/firma prima degli effetti; quando il provider lo richiede usa il corpo raw e un confronto sicuro. Controlla formati, timestamp, limiti di corpo/lettura, eventi duplicati e retry. Una firma malformata deve produrre un errore gestito.
- Idempotenza per effetto, non per webhook: riscrivere attributi è ripetibile, inviare messaggi, concedere accessi o incassare no. Controlla il confine della conferma al provider: un 200 prima dell'elaborazione, un timeout dopo la scrittura o una destinazione non configurata che risponde comunque 200 perdono l'effetto senza retry.
- Per pagamenti controlla prezzo e oggetto acquistato lato server, corrispondenza ordine/sessione, idempotenza e verifica dello stato con il provider. Il redirect del browser non certifica un pagamento.
- Logica commerciale: scadenze e fasce di prezzo con fuso orario esplicito, comportamento dopo la chiusura prevista, coerenza con le condizioni di vendita pubblicate. Con codici promozionali abilitati, elenca i codici attivi nell'account: con un prezzo creato al volo (`price_data`) le restrizioni «solo certi prodotti» non si applicano e vale qualunque codice attivo; servono scadenza e usi massimi, oppure un prezzo fisso. Verifica formato e lunghezza di ciò che il client manda al provider (per esempio `client_reference_id`).
- Costruisci URL sensibili da una configurazione fidata, non da Host o header inoltrati controllabili dal client. Non assumere che l'header sia controllabile attraverso il proxy senza provarne il percorso.
- Per n8n e integrazioni simili verifica autenticazione degli ingressi, credenziali con ambito minimo, salvataggio delle esecuzioni e dati nei log, retry, idempotenza e errori catturati. Elencare un workflow non prova di poter leggerlo o modificarlo.
- Prepara gli avvisi errori separatamente dal workflow operativo. Prova con un flusso sintetico e un destinatario autorizzato prima del collegamento alla produzione; non far fallire un pagamento/iscrizione reale per generare un'email. Le condizioni di attivazione del trigger vanno lette nella documentazione corrente.
- Dove è previsto il double opt-in, verifica che i percorsi di import/reinvio/automazione rispettino lo stato di conferma. Non imporlo come requisito universale né trattarlo come sostituto dell'anti-abuso: anche la richiesta di conferma può essere abusata. La scelta di introdurlo appartiene al progetto.

### Lettura di un workflow n8n JSON

Usa un export o una risposta autorizzata, non un elenco di nomi. Poi verifica la versione del nodo e i campi effettivi:

- `nodes`, `connections` e impostazioni: percorri dall'ingresso agli effetti, includendo rami di errore, nodi disabilitati e sottoworkflow. Una connessione assente o un nodo ignoto limita la conclusione.
- Webhook/trigger: autenticazione dichiarata, eventuale verifica di firma o autorizzazione in un nodo successivo **prima** di scritture/invii, gestione del fallimento e possibilità di saltare quel controllo. `authentication: none` da sola non dimostra una vulnerabilità.
- HTTP Request, Code, Set, espressioni e dati fissati (`pinData`): cerca valori sensibili incorporati, header di autenticazione, URL riservati e dati personali, senza stamparli o eseguire il codice. Non confondere placeholder con segreti reali.
- `credentials` contiene riferimenti: nome/ID non dimostrano una credenziale in chiaro. Gli export possono però includere header importati da cURL; controlla il parametro effettivo. [Formato e cautela sugli export n8n](https://docs.n8n.io/build/manage-workflows/export-and-import).
- Segreti nei parametri: un URL con `key=`, `token=` o `signature=` nella query (webhook in ingresso di chat, API con chiave in URL) è un segreto nel nodo, non nel credential store, anche se il nodo dichiara nessuna autenticazione. MCP, export, backup e cronologia versioni lo restituiscono in chiaro, quindi vanno trattati come segreti. Rimedio: rigenerare e spostare in una credenziale Query/Header Auth.
- Scopes e privilegi delle API key richiedono metadata del credential store o del provider, se accessibili nel mandato. Dal solo JSON di workflow spesso non sono deducibili: dichiarali non verificati, senza scaricare/esportare credenziali decifrate per comodità.
- Se l'export è storico, sanificato o non associabile alla revisione pubblicata, separa la verifica sul file da quella sulla produzione. Non importarlo per «vedere se funziona».

## Sistemi con LLM e azioni esterne, solo se presenti

Non promettere un rilevatore universale di prompt injection. Esamina invece un percorso concreto: contenuto non fidato → prompt/modello → chiamata a strumenti → effetto. Documenta ciò che puoi effettivamente tracciare e cosa resta ignoto, anche nei workflow con nodi eterogenei.

Verifica permessi degli strumenti, validazione indipendente degli argomenti, destinazioni consentite, separazione dei dati e autorizzazioni per operazioni sensibili. Una frase nel prompt non equivale a un controllo applicativo. Se autorizzati, usa test sintetici isolati con effetti simulati: una violazione osservata è una prova; una stringa «sospetta» o il solo uso di un modello non sono finding. [OWASP LLM01: limiti e mitigazioni](https://genai.owasp.org/llmrisk/llm01-prompt-injection/).

## Repository, segreti, account e infrastruttura

- Controlla dipendenze effettive e lockfile, runtime supportato, advisory pertinenti e percorsi esposti. Un alert transitivo o solo di sviluppo richiede valutazione della raggiungibilità; niente aggiornamenti maggiori indiscriminati o `audit fix --force`. La versione da installare si legge nel `first_patched_version` di ogni advisory (per esempio `gh api /advisories/<GHSA>`), non dall'intervallo raggruppato di `bun audit`/`npm audit`: dopo l'aggiornamento rilancia l'audit e conferma che il pacchetto sia sparito.
- Cerca segreti in file e cronologia nel perimetro del repository, con strumenti che oscurino i valori. Un esito negativo vale per i pattern e le revisioni controllati; non prova assenza assoluta di segreti.
- **Controlla anche ciò che riceve il browser:** bundle JavaScript/CSS, HTML e dati serializzati, source map pubbliche e configurazioni runtime. Identifica gli artefatti della build/deploy in esame; non fermarti al sorgente o ai nomi delle env. Per una build locale usa un ambiente isolato con valori sintetici, verificando gli script prima di eseguirli; non cambiare né pubblicare la build di produzione per la prova.
- In Next.js i riferimenti statici a `NEXT_PUBLIC_*` vengono sostituiti con valori di build nei bundle client; cambiare una env senza ricostruire non cambia il bundle già prodotto. Il prefisso non è una vulnerabilità: verifica se il valore è un segreto privilegiato o un identificatore/chiave intenzionalmente pubblici. Cerca anche esposizioni tramite props, configurazioni di bundling o serializzazione senza quel prefisso. Per altri framework verifica le loro regole. [Variabili client Next.js](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser).
- Se il bundle non è disponibile, segnala il limite. Una build con marker sintetici può dimostrare un percorso di esposizione, senza provare che una chiave reale sia stata pubblicata. Se rilevi un segreto reale nel client, non provarlo contro il provider né copiarlo nel report: identifica file/revisione e tipo di privilegio, poi prepara contenimento, nuova build e rotazione nel mandato.
- Controlla visibilità, collaboratori/ruoli, regole del branch, permessi CI, contributi non fidati, deploy automatici e hook. URL di hook e token sono segreti; un export completo del progetto cloud può contenerli anche in campi apparentemente informativi.
- Verifica MFA e recupero con metadati/UI disponibili, evitando valori dei codici. Un campo assente non prova MFA disattiva. Registra decisioni dell'utente e account condivisi come rischio residuo, senza modificarli implicitamente.
- Esamina scope e scadenza dei token quando leggibili, ambienti delle variabili, protezione delle anteprime, accessi DNS/registrar, backup e possibilità reale di ripristino. Non allargare scope per completare una checklist.
- Controlla HTTPS e header nel contesto: HSTS, framing, MIME sniffing, referrer, CSP e risposte sensibili non memorizzabili. Una CSP minima non è una difesa completa da XSS; una policy più rigida deve rispettare gli script e le integrazioni necessarie.

## Invarianti di rilascio emerse su progetti serverless

- Verifica insieme repository, commit, progetto, team/account e dominio. Più integrazioni Git possono distribuire lo stesso repository a progetti diversi.
- Non trasferire segreti produzione in preview per comodità. Una preview con placeholder prova soltanto i percorsi compatibili con quei placeholder; non promuoverla come produzione configurata. Controlla anche gli script di installazione che replicano webhook e segreti su più ambienti: una preview con le credenziali reali scrive sul CRM reale.
- Per redirect host-specific verifica prima quale deploy serve l'alias; poi status e `Location` senza follow automatico. Distingui normalizzazione dello slash dal cambio dominio. Controlla percorso, query, metodo e dominio canonico senza loop. Il test statico del JSON non sostituisce la prova HTTP.
- Se il comportamento smentisce la configurazione, cambia una variabile alla volta quando praticabile. Una variante che funziona non dimostra da sola la causa interna del difetto precedente: limita la conclusione alle prove.
- Per rate limit gestito verifica attivo/bozza, validazione, pubblicazione ed esito, conservando snapshot sanificati. Non applicare o scartare modifiche concorrenti in blocco.
- Conserva report, prove e configurazioni interne fuori dagli asset pubblicati. Versionare un documento privato non deve esporlo attraverso il sito.

Per stack pertinenti consulta le fonti ufficiali al momento dell'uso: [Vercel rate limiting](https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting), [Vercel redirect](https://vercel.com/docs/routing/redirects), [Turnstile lato server](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/), [n8n Error Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.errortrigger/), [Stripe firme webhook](https://docs.stripe.com/webhooks/signature), [Airtable API limits](https://support.airtable.com/docs/managing-api-call-limits-in-airtable). Non fissare nella skill prezzi, quote, soglie o stato degli account.
