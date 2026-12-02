# Skill pronte

Cinque skill già scritte. Ognuna è una cartella con dentro `SKILL.md`: le istruzioni che Claude segue. Non installano programmi e non mandano i tuoi file a nessun servizio.

| Skill | Cosa fa | Dove si installa |
|---|---|---|
| `stato-vault` | il check-up della struttura: collegamenti rotti, mappe da aggiornare, file fuori posto, progetti fermi | nel vault |
| `stato-memory` | il check-up della memoria: quanto sono pieni istruzioni, appunti di Claude e MEMORY dei progetti, e cosa c'è scritto dentro | nel vault |
| `controlla-sicurezza` | il controllo del tuo sito o della tua app prima di dare il link a qualcuno | nelle skill personali |
| `cybersecurity` | il controllo di sicurezza approfondito, con le correzioni solo dopo il tuo sì: per un'app con dati veri | nelle skill personali |
| `taste-skill` | un sito o una pagina con un aspetto curato, non da modello già visto (in menu si chiama `design-taste-frontend`) | nelle skill personali |

## Le due skill del vault

Lavorano sul tuo secondo cervello, quindi vanno nel vault, in `.claude/skills/`, accanto alle procedure che hai già.

Il modo più semplice è chiederlo a Claude, aperto nel vault: «installa nel vault le skill stato-vault e stato-memory da skill-pronte del modulo 9, e aggiungile alla tabella delle procedure nel CLAUDE.md». Claude ti dice cosa copia e dove, e aspetta il tuo sì. L'app chiede il permesso di scrivere in `.claude/`: va consentito.

A mano: copia le due cartelle dentro `.claude/skills/` del vault (la cartella `.claude` è nascosta: nel Finder la vedi con Cmd + Maiusc + punto; su Windows, in Esplora file, «Visualizza», «Mostra», «Elementi nascosti»).

Per provarle apri una conversazione nuova nel vault e scrivi `/`: nel menu devono comparire. Se non compaiono, scrivi `/reload-skills`.

## `controlla-sicurezza`

Si usa nella cartella del progetto del sito o dell'app (`~/Desktop/_Progetti Sviluppo/nome-del-progetto/`), che sta fuori dal vault. Per questo **non va nel vault** ma nella cartella delle skill personali, che Claude vede da qualsiasi cartella:

- Mac: `~/.claude/skills/controlla-sicurezza/` (cioè la cartella `.claude` dentro la tua cartella utente)
- Windows: `C:\Users\<il-tuo-nome>\.claude\skills\controlla-sicurezza\`

1. Apri la cartella `.claude` nella tua cartella utente. Se non la vedi, è normale: è nascosta, come sopra.
2. Se dentro non c'è una cartella `skills`, creala.
3. Copia dentro la cartella `controlla-sicurezza` (tutta). Il risultato deve essere `.claude/skills/controlla-sicurezza/SKILL.md`.
4. Apri una conversazione nuova nella cartella del progetto e scrivi `/`: nel menu deve comparire `controlla-sicurezza`. Se non compare, scrivi `/reload-skills`.

Se preferisci, chiedilo a Claude: «installa la skill controlla-sicurezza da skill-pronte nelle mie skill personali, in ~/.claude/skills: spiegamela prima». Claude ti dice cosa copia e dove, e aspetta il tuo sì. L'app può chiederti un permesso, perché `.claude` è una cartella speciale: va consentito.

## `cybersecurity` e `taste-skill`

Si installano come `controlla-sicurezza`, nella cartella delle skill personali, non nel vault: `~/.claude/skills/cybersecurity/` e `~/.claude/skills/taste-skill/` (su Windows `C:\Users\<il-tuo-nome>\.claude\skills\...`). Oppure chiedilo a Claude: «installa la skill [nome] da skill-pronte nelle mie skill personali, in ~/.claude/skills: spiegamela prima».

- **`cybersecurity`** è la versione completa del controllo: guarda codice, configurazione e servizi online, raccoglie le prove e propone le correzioni. Usala dopo `/controlla-sicurezza`, quando l'app tiene dati veri di clienti. Prima fa l'audit; corregge solo se glielo chiedi.
- **`taste-skill`** è di Leonxlnx, con licenza MIT (il testo è in `taste-skill/LICENSE`): l'originale sta su https://github.com/leonxlnx/taste-skill. È scritta in inglese e serve per siti e pagine, non per tabelle e gestionali. Nel menu `/` compare come `design-taste-frontend`.

**Quando usare `controlla-sicurezza`.** Prima di dare a qualcuno il link del tuo sito o della tua app, e ogni volta che aggiungi una funzione che tocca i dati (un modulo, un accesso con password, una tabella nuova). Per capire gli strumenti che controlla (GitHub, Vercel, Supabase e le chiavi) leggi la scheda «Gli strumenti per mettere online».
