# job-searcher

Cerca offerte di lavoro su più portali in una volta sola, filtrandole per **parole chiave** e **area geografica** (oppure **full remote**). Mostra i risultati nel terminale, crea un report HTML e ricorda le offerte già viste, così a ogni esecuzione trovi le nuove evidenziate.

È una CLI in Node.js (JavaScript, senza build). Ogni portale è un piccolo modulo, quindi aggiungerne altri è semplice.

## Installazione

Serve Node.js 20.12 o successivo.

```bash
npm install
cp .env.example .env   # opzionale: chiavi API gratuite per Adzuna e Jooble
```

## Uso rapido

### 1. Crea un profilo di ricerca

Il profilo dice cosa cercare (ruoli, parole da escludere, lingue) e dove (città con raggio e/o full remote). Il modo più semplice per crearlo è partire dal CV:

```bash
node src/cli.js profile new --cv ~/Documenti/cv.pdf
```

Il programma legge il CV e ne ricava:
- aree professionali;
- anni di esperienza (stage e tirocini esclusi);
- titoli di studio;
- lingue e livello;
- competenze (InDesign, Excel, …);
- città.

Poi propone le parole chiave e fa qualche domanda per confermarle o correggerle.

- **Senza CV** basta `node src/cli.js profile new`: le domande sono le stesse, senza proposte ricavate dal CV.
- **Per modificare una lista proposta:** invio conferma, `+parola` aggiunge, `-parola` toglie, oppure scrivi una lista nuova separata da virgole.
- **Per accettare tutto senza domande:** `--yes` (solo con `--cv`).

I profili sono salvati in `profiles/<nome>.json`, che puoi anche modificare a mano (vedi [Il profilo di ricerca](#il-profilo-di-ricerca)).

```bash
node src/cli.js profiles                         # elenca i profili salvati
node src/cli.js profile show redattore-padova    # mostra un profilo
```

L'analisi del CV funziona a regole, senza inviare il CV a servizi esterni. Riconosce le aree elencate in `src/profiles/roles.js`, a cui se ne possono aggiungere altre. Non legge i CV scansionati come immagine: in quel caso usa la modalità senza CV.

#### In alternativa: farsi aiutare da Claude (con l'abbonamento, senza API)

L'analisi a regole conosce solo le aree professionali del dizionario. Per profili più ricchi o per professioni non previste, puoi far scrivere il profilo a Claude su claude.ai. Usi il tuo abbonamento (Pro o gratuito): niente chiavi API e nessun costo in più.

```bash
node src/cli.js profile prompt --cv ~/Documenti/cv.pdf -o prompt.txt
```

1. Il comando prepara un testo con le istruzioni, il formato del profilo, un esempio e il testo del CV. Senza `--cv` il testo ti chiede di allegare il PDF nella chat.
2. Incolla il testo in una nuova chat su claude.ai. Claude riassume il CV e ti fa qualche domanda: che lavoro cerchi, dove, se vuoi anche il remoto, cosa evitare.
3. Dopo le tue risposte, Claude scrive il profilo in un blocco JSON.
4. Copia la risposta in un file ed esegui `node src/cli.js profile import risposta.txt`. In alternativa esegui `node src/cli.js profile import` e incolla la risposta direttamente nel terminale.

Il programma estrae il JSON dalla risposta, lo controlla con le stesse verifiche della ricerca (per esempio che le città siano comuni italiani esistenti) e lo salva in `profiles/`. Se qualcosa non va, l'errore è scritto in modo da poterlo rigirare a Claude per farlo correggere. Il nome del profilo è quello scelto da Claude, a meno di indicarne un altro con `--name`.

Tieni presente che in questo modo il CV, con i dati personali che contiene, viene inviato a claude.ai.

### 2. Cerca

```bash
node src/cli.js search -p redattore-padova
```

Con `-p` indichi il nome del profilo (oppure il percorso di un file JSON). `npm run search` lancia il profilo incluso `redattore-padova`; per un altro profilo: `npm run search -- -p <nome>`. Il comando:

1. interroga i portali per le zone del profilo e per le offerte full remote;
2. tiene solo le offerte pertinenti e dà loro un punteggio (e per ogni fonte ti dice quante ne ha scartate e perché);
3. unisce i duplicati trovati su portali diversi;
4. stampa i risultati e salva un report HTML in `reports/`, con un filtro testuale e l'opzione "solo nuove".

Altri esempi:

```bash
# ricerca veloce senza profilo
node src/cli.js search -k "redattore,editor,correttore di bozze" -l "Padova,Vicenza" -r 40 --remote

# mostra anche le offerte scartate e il motivo (utile per regolare il profilo)
node src/cli.js search -p redattore-padova --explain

# solo le offerte mai viste prima, salvate anche in CSV (apribile con Excel)
node src/cli.js search -p redattore-padova --only-new -o offerte.csv

# solo alcune fonti
node src/cli.js search -p redattore-padova -s linkedin,remotive

# elenco delle fonti e del loro stato (es. chiave API mancante)
node src/cli.js sources

node src/cli.js --help
```

Per installare il comando `job-searcher` globalmente, esegui `npm link`. La cartella dei profili si può cambiare con `JOB_SEARCHER_PROFILES`.

## Interfaccia web

Oltre alla riga di comando c'è un'interfaccia web, in Next.js, che gira sul tuo computer e usa gli stessi file (profili, candidature, risultati, `.env`):

```bash
npm install            # nella cartella principale, se non l'hai già fatto
cd web
npm install
npm run dev            # poi apri http://localhost:3000
```

Per un uso quotidiano è più veloce la versione compilata: `npm run build` una volta, poi `npm start`.

- **Barra laterale:** le sezioni e il *profilo attivo*, che resta scelto anche chiudendo il browser.
- **Offerte:** premi «Avvia ricerca». L'avanzamento di ogni fonte compare mentre arriva. I risultati sono divisi per zona e si filtrano per testo o «solo nuove». Accanto a ogni offerta puoi scegliere uno stato e scrivere una nota; le offerte segnate «non mi interessa» o «non selezionata» spariscono.
- **Candidature:** una bacheca a colonne (da candidarsi, candidato, colloquio, chiuse). Sposti le offerte trascinandole o scegliendo lo stato, scrivi note o smetti di seguirle.
- **Offerte → «Prompt per Claude»:** prepara il testo per confrontare il CV con le offerte migliori dell'ultima ricerca (vedi [Quali offerte scegliere](#quali-offerte-scegliere-con-laiuto-di-claude)). Lo copi, lo incolli su claude.ai e alleghi il CV.
- **Case editrici e affini:** le candidature spontanee a case editrici e aziende di settori affini, con la ricerca di nuove aziende e il «CV su misura» (vedi [Case editrici, aziende affini e candidature spontanee](#case-editrici-aziende-affini-e-candidature-spontanee)).
- **Profili:** l'elenco dei profili e la modifica del JSON, con gli stessi controlli della ricerca prima di salvare (per esempio i comuni).
- **Profili → «Nuovo profilo»:** crea un profilo in due modi, come dalla riga di comando.
  - *Procedura guidata:* carichi il CV in PDF (facoltativo); le aree, gli anni di esperienza, le parole chiave, le lingue e i filtri vengono proposti dal CV. Controlli, correggi e salvi.
  - *Con l'aiuto di Claude:* il programma prepara il testo (con il CV, se l'hai caricato), tu lo incolli su claude.ai e poi incolli qui la risposta con il blocco JSON. Il profilo viene controllato prima di salvarlo.

Si può fare una ricerca alla volta. InfoJobs apre il browser come dalla riga di comando; se non ti serve, spunta «Salta InfoJobs». Il codice dell'interfaccia è in `web/app` (pagine e route `/api`). Il collegamento con il programma è in `web/lib/core.js`.

## Seguire le candidature

Ogni offerta nei risultati ha un codice tra parentesi quadre, per esempio `[3359919]`. Lo stesso codice compare anche nel report HTML. Con il codice puoi segnare a che punto sei:

```bash
node src/cli.js track 3359919 interessante
node src/cli.js track 3359919 candidatura --note "CV inviato il 29/9"
node src/cli.js track 3359919 colloquio
node src/cli.js track                  # elenco per stato
node src/cli.js track colloquio        # solo un certo stato
node src/cli.js track 3359919 rimuovi  # smetti di seguirla (torna "non toccata")
```

Gli stati sono:
- `interessante`
- `candidatura` (candidatura inviata)
- `colloquio`
- `offerta` (offerta ricevuta)
- `rifiutata` (non selezionata)
- `nessuna` (nessuna risposta)
- `scartata` (non mi interessa)

**Solleciti:** quando segni `candidatura`, il programma programma un sollecito dopo 7 giorni; se lo mandi, il secondo 10 giorni dopo. Poi basta: se non rispondono ancora, segna `nessuna`. Il testo del sollecito è nel [kit di candidatura](#kit-di-candidatura). Con un altro stato (colloquio, risposta…) i solleciti si fermano.

```bash
node src/cli.js track 3359919 candidatura --date 2026-09-15   # inviata il 15/9: sollecito il 22/9
node src/cli.js track solleciti                               # quelle da sollecitare oggi
node src/cli.js track 3359919 sollecito                       # sollecito inviato: si programma il prossimo
```

Nella pagina **Candidature** le schede mostrano la data del sollecito, e in cima compaiono quelle da sollecitare.

**Smettere di seguire un'offerta:** nella pagina Offerte scegli «Non seguire più» nel menu dello stato; in Candidature c'è il cestino. L'offerta torna «non toccata» (il kit, se c'è, resta).

**Nelle ricerche successive:** le offerte seguite mostrano il loro stato accanto al titolo. Quelle segnate `scartata` o `rifiutata` non compaiono più, né nei risultati né nelle notifiche.

**Dove sono i dati:** in `.job-searcher/tracking.json`, insieme alla cronologia degli stati e a una copia dei dati dell'offerta, che resta consultabile anche quando l'annuncio sparisce dal portale.

Per ritrovare un'offerta dal codice si usano gli ultimi risultati di ogni profilo, salvati in `.job-searcher/results-<profilo>.json`. Quindi il codice funziona per le offerte dell'ultima ricerca.

## Ricerca automatica ogni giorno (GitHub Actions)

Il repository contiene un workflow (`.github/workflows/ricerca-quotidiana.yml`) che ogni mattina esegue la ricerca sui server di GitHub, gratis, e manda **solo le offerte nuove** su Telegram, per email o su entrambi. Non serve tenere acceso il computer.

- **Fonti:** InfoJobs è escluso, perché richiede un browser e la verifica anti-robot. Tutte le altre fonti funzionano.
- **Prima esecuzione:** arriva un riepilogo con le 10 offerte migliori per zona. Dalla seconda in poi arrivano solo quelle mai viste.
- **Memoria:** l'elenco delle offerte già viste è conservato nella cache di GitHub Actions.
- **Se l'invio fallisce:** l'elenco non viene aggiornato, così le offerte arrivano con l'esecuzione successiva.
- **Report completo:** il report HTML di ogni esecuzione si scarica dalla pagina dell'esecuzione su GitHub (sezione *Artifacts*), a cui porta il link "Report completo" del messaggio.
- **Case editrici e aziende affini:** dopo le offerte, il workflow esegue `publishers auto`. Una volta a settimana cerca nuove aziende nella zona del profilo, sia editoria sia settori affini. Ogni giorno sorveglia tutte quelle in elenco e manda un messaggio con le novità: annunci nuovi nelle pagine «lavora con noi», avvisi come «cerchiamo…», aziende nuove da valutare. Vedi [Sorvegliare le aziende](#sorvegliare-le-aziende). Con i segreti facoltativi `GOOGLE_MAPS_API_KEY` e `BRAVE_SEARCH_API_KEY` la ricerca settimanale usa anche Google Maps e il web. L'elenco usato da GitHub è separato da quello sul tuo computer: vive nella cache del workflow.

### Configurazione

Tutto si fa da GitHub, nel repository: **Settings → Secrets and variables → Actions**.

**1. Scegli il canale e aggiungi i segreti** (scheda *Secrets*):

- **Telegram** (consigliato: gratuito e immediato)
  1. In Telegram scrivi a [@BotFather](https://t.me/BotFather), manda `/newbot` e segui le istruzioni: alla fine ricevi il *token* del bot.
  2. Scrivi un messaggio qualsiasi al tuo nuovo bot, poi apri nel browser `https://api.telegram.org/bot<TOKEN>/getUpdates` e cerca `"chat":{"id":…}`: quel numero è il *chat id*.
  3. Aggiungi i segreti `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID`.
- **Email**
  - Servono `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` (la password del server di posta) ed `EMAIL_TO` (l'indirizzo a cui mandare le offerte).
  - Facoltativo: `EMAIL_FROM`, se deve essere diverso da `SMTP_USER`.
  - Con Gmail: `SMTP_HOST` = `smtp.gmail.com`, `SMTP_PORT` = `465`, `SMTP_USER` = il tuo indirizzo Gmail. Come `SMTP_PASS` crea una [password per le app](https://myaccount.google.com/apppasswords); serve la verifica in due passaggi attiva.

Per le fonti con chiave API aggiungi anche `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` e `JOOBLE_API_KEY`; per la ricerca delle aziende, `GOOGLE_MAPS_API_KEY` e `BRAVE_SEARCH_API_KEY`.

**2. Facoltativo: variabili** (scheda *Variables*):
- `JOB_SEARCHER_PROFILE`: il profilo da usare (default `redattore-padova`); per più profili vedi [Più profili, ognuno con la sua chat](#più-profili-ognuno-con-la-sua-chat). Il profilo deve essere nel repository, cioè in `profiles/` con commit e push.
- `JOOBLE_HOST`: per esempio `it.jooble.org`, se serve.

**3. Prova subito:** scheda **Actions** → *Ricerca quotidiana* → **Run workflow**. Qui puoi anche scegliere un profilo diverso per quella esecuzione.

### Più profili, ognuno con la sua chat

La ricerca automatica può girare per più profili, per esempio uno per te e uno per un'altra persona, o per un altro tipo di lavoro. Ogni profilo ha la sua memoria delle offerte già viste e il suo elenco di aziende, e può mandare i messaggi a una chat Telegram o a un indirizzo email diversi.

1. **Il profilo:** crealo (`profile new` o dalla pagina Profili), poi fai commit e push del file in `profiles/`.
2. **I profili da usare:** nella scheda *Variables* aggiungi `JOB_SEARCHER_PROFILES` con l'elenco in JSON, per esempio `["redattore-padova","grafico-milano"]`. Prende il posto di `JOB_SEARCHER_PROFILE`.
3. **La chat di ogni profilo:** nella scheda *Secrets* aggiungi `TELEGRAM_CHAT_ID_BY_PROFILE`, con una riga per profilo:
   ```
   redattore-padova=123456789
   grafico-milano=987654321
   ```
   (va bene anche il JSON: `{"grafico-milano": "987654321"}`). Il bot è lo stesso (`TELEGRAM_BOT_TOKEN`); chi riceve deve aver scritto almeno un messaggio al bot, e il suo *chat id* si trova con `getUpdates` come sopra. Per una chat di gruppo aggiungi il bot al gruppo: il chat id del gruppo è un numero negativo.
4. **Email, se serve:** allo stesso modo `EMAIL_TO_BY_PROFILE` (`grafico-milano=anna@example.com`).

I profili che non compaiono in questi elenchi usano `TELEGRAM_CHAT_ID` ed `EMAIL_TO`. Le ricerche dei vari profili girano in parallelo, ognuna come un'esecuzione a sé nella pagina del workflow: se una fallisce, le altre vanno avanti. Con **Run workflow** puoi lanciarne una sola, scrivendo il nome del profilo.

Lo stesso vale sul tuo computer: con `-p grafico-milano --notify` il messaggio va alla chat di quel profilo, se le due variabili sono nel file `.env`.

**Orario:** l'ora si cambia nel file del workflow (`cron: '23 5 * * *'` = 5:23 UTC, cioè le 7:23 d'estate e le 6:23 d'inverno in Italia).

**Da sapere:**
- Se il repository è **pubblico**, i profili e i log delle esecuzioni sono visibili a tutti. I segreti restano nascosti; i profili contengono solo parole chiave e città, ma il blocco `candidate` creato da `profile new` riporta anche studi e anni di esperienza. Se preferisci, rendi il repository privato: per un uso come questo i minuti gratuiti di GitHub Actions bastano ampiamente.
- GitHub sospende i workflow pianificati dei repository pubblici dopo 60 giorni senza commit. Per evitarlo il workflow ha un passaggio, «Tieni attiva la ricerca», che ogni giorno chiede a GitHub di riattivarlo (non crea commit). Se un giorno la ricerca risultasse comunque sospesa, GitHub manda un'email: basta riattivarla dalla scheda *Actions*.
- Lo stesso comando funziona anche sul tuo computer, per esempio con cron: `node src/cli.js search -p <nome> --notify`. Le variabili vanno nel file `.env`; lì InfoJobs resta disponibile, a meno di usare `--no-browser`.

## Fonti incluse

| Fonte | Zona geografica | Full remote | Note |
|---|---|---|---|
| LinkedIn | ✓ | ✓ | pagina pubblica delle offerte, senza login. Spesso ignora la località (i risultati vengono filtrati per distanza) e, se si fanno troppe richieste, risponde con errore 429 |
| InfoJobs | ✓ | | **da attivare** (`"enableSources": ["infojobs"]`). Usa un vero browser: vedi sotto |
| Adzuna | ✓ | ✓ | aggregatore con API gratuita, copre l'Italia (per il remoto cerca offerte italiane che citano il lavoro da remoto). Richiede `ADZUNA_APP_ID` e `ADZUNA_APP_KEY` |
| Jooble | ✓ | | aggrega molti portali italiani (InfoJobs, Indeed, siti aziendali…). Richiede `JOOBLE_API_KEY`; se dà sempre 0 risultati prova `JOOBLE_HOST=it.jooble.org` |
| Remotive | | ✓ | API pubblica |
| Remote OK | | ✓ | API pubblica |
| Jobicy | | ✓ | API pubblica |
| Himalayas | | ✓ | API pubblica |
| We Work Remotely | | ✓ | feed RSS |
| inPA | ✓ | | concorsi e avvisi di tutta la pubblica amministrazione (comuni, università, biblioteche, musei…), dal portale inpa.gov.it |

Le fonti che richiedono una chiave vengono **saltate** se la chiave manca: la ricerca funziona lo stesso. Consiglio comunque di registrarti gratis su Adzuna e Jooble, perché sono il modo più affidabile per coprire i portali italiani. Subito blocca le letture automatiche delle sue pagine.

### InfoJobs (con il browser)

InfoJobs non ha un'API pubblica e blocca gli script, quindi questa fonte apre **Chrome** (tramite Playwright, installato da `npm install`) e legge le pagine dei risultati come farebbe una persona.

**Indeed non c'è più.** Anche con il browser vero, la verifica anti-robot di Cloudflare sul suo sito ricominciava all'infinito. Le sue offerte arrivano comunque in parte da Jooble, che lo aggrega. Per seguirlo direttamente si può creare un Google Alert, per esempio `redattore site:it.indeed.com`, e aggiungerne il feed RSS al profilo come quello già presente.

- **Quale browser:** Chrome o Edge se ci sono, altrimenti un altro browser basato su Chromium installato (Chromium, Brave, Vivaldi…). Se non ce n'è nessuno, `npm run browser:install` scarica il Chromium di Playwright, circa 150 MB.
- **Prima esecuzione:** si apre una finestra del browser. Se il sito mostra la verifica "non sono un robot", risolvila a mano nella finestra (hai 2 minuti) e il programma prosegue da solo. Il profilo del browser è salvato in `.job-searcher/browser`, quindi le volte successive la verifica di solito non ricompare.
- **Superare la verifica con calma:** `node src/cli.js browser` apre il browser del programma su InfoJobs. Risolvi la verifica, fai una ricerca qualsiasi e chiudi la finestra: i cookie restano per le ricerche successive.
- **Più lente delle altre fonti:** tra una pagina e l'altra fanno pause di 3–6 secondi.
- **Se un sito cambia struttura** e non viene riconosciuta nessuna offerta, la pagina viene salvata in `.job-searcher/debug/` e il riepilogo lo segnala: quel file serve per aggiornare il riconoscimento.
- **Variabili d'ambiente** (nel file `.env`):
  - `JOB_SEARCHER_HEADLESS=1` nasconde la finestra (utile con cron), ma in quel caso la verifica anti-robot non si può risolvere;
  - `JOB_SEARCHER_BROWSER=msedge` usa Edge invece di Chrome;
  - `JOB_SEARCHER_BROWSER_PATH=/percorso/del/browser` usa un altro browser basato su Chromium (Brave, Chromium…);
  - `JOB_SEARCHER_BROWSER_ARGS="--opzione …"` passa opzioni in più a Chrome (sostituiscono quelle per WSL);
  - `INFOJOBS_SEARCH_URL` cambia l'indirizzo della ricerca su InfoJobs (vedi sotto).
- **Da sapere:** i termini d'uso di InfoJobs non consentono la lettura automatica. Per questo la fonte è disattivata di default e si attiva con `"enableSources": ["infojobs"]` nel profilo; la procedura guidata lo chiede. Per un uso personale, con poche richieste, il rischio pratico è basso, ma la scelta è tua.

**Su WSL (Linux dentro Windows).** Le finestre delle app Linux passano da WSLg, e con Chrome capita che compaia solo l'icona nella barra, senza finestra. Su WSL il programma avvia Chrome con `--disable-gpu --ozone-platform=x11`, che di solito risolve. Per controllare, usa `node src/cli.js browser`. Se la finestra ancora non si vede:
- aggiorna WSL da Windows con `wsl --update` e riavvialo con `wsl --shutdown`;
- prova altre opzioni, per esempio `JOB_SEARCHER_BROWSER_ARGS="--disable-gpu"` oppure `JOB_SEARCHER_BROWSER_ARGS="--disable-gpu --ozone-platform=wayland"`;
- se non ne vale la pena, lascia InfoJobs fuori dal profilo, oppure cerca con `--no-browser`.

**InfoJobs: indirizzo della ricerca.** Il programma riconosce le offerte in tre modi:
- dati strutturati JSON-LD;
- dati della pagina;
- in mancanza, i link alle schede delle offerte.

L'indirizzo predefinito della ricerca non è stato provato sul sito vero. Se InfoJobs restituisce sempre 0 offerte:
1. fai una ricerca a mano sul sito, per esempio "redattore" a "Padova";
2. copia l'indirizzo dalla barra del browser;
3. sostituisci la parola cercata con `{keyword}` e la città con `{place}`;
4. mettilo in `INFOJOBS_SEARCH_URL` nel file `.env`, oppure in `"infojobsUrl"` nel target del profilo.

### Controllare le fonti: `doctor`

```bash
node src/cli.js doctor                          # fonti base
node src/cli.js doctor -p redattore-padova      # le fonti e le parole di un profilo
node src/cli.js doctor -s infojobs,linkedin      # solo alcune (InfoJobs apre il browser)
```

`doctor` fa una ricerca di prova con una sola parola, un solo luogo e una sola pagina su ogni fonte. Per ciascuna dice se funziona, se non restituisce nulla, se è in errore o se è stata saltata perché manca una chiave. Con un profilo (`-p`) dice anche quanti risultati sono pertinenti, cioè passerebbero i filtri, e mostra come esempio uno di questi. Se in zona non trova nulla, riprova con le parole del remoto: così un sito in inglese non risulta vuoto solo perché ha cercato "redattore". Per le pagine "lavora con noi" indica quale pagina ha usato e come l'ha trovata. Se un servizio risponde in un formato diverso da quello atteso lo segnala, invece di mostrare semplicemente 0 risultati. Se una fonte non trova nulla, `doctor` riprova con una parola comunissima (per esempio "impiegato"). Così distingue una fonte che funziona ma non ha offerte per quella parola da una che non funziona. Quando qualcosa non va aggiunge un suggerimento: chiave sbagliata, sito che blocca le richieste, indirizzo cambiato, troppe richieste. Per LinkedIn prova anche il download dei dettagli. Con `-f json` produce il riepilogo completo, utile per segnalare un problema.

Se un portale non risponde o cambia formato, la ricerca continua con gli altri. Nel riepilogo vedi quali fonti hanno funzionato, quante offerte hanno restituito e quante ne sono state tenute.

## Il profilo di ricerca

Un profilo è un file JSON dentro `profiles/`. Di solito si crea con `profile new` (vedi sopra) e poi, se serve, si ritocca a mano.

```jsonc
{
  "name": "Redattore casa editrice",
  "keywords": ["redattore", "redattrice", "editor", "correttore di bozze"],   // almeno una deve comparire
  "relatedKeywords": ["impaginat*", "traduttore"],  // (opz.) ruoli affini: tengono l'offerta ma con meno punti
  "languages": ["italiano", "italian", "inglese", "english"], // (opz.) scarta chi chiede altre lingue nel titolo
  "searchKeywords": ["redattore", "editor"],        // (opz.) parole cercate sui portali; default: keywords
  "enableSources": ["infojobs"],                   // (opz.) fonti disattivate di default da usare
  "excludeKeywords": ["video", "software"],        // scarta le offerte che le hanno nel TITOLO (non se sono dentro una parola chiave trovata: "documentazione tecnica")
  "boostKeywords": ["casa editrice", "libri"],     // alzano il punteggio (non obbligatorie)
  "matchIn": "title",                              // "title-only" (solo il titolo) o "title+description" (più rumore)
  "affine": { "sectors": "auto", "queries": 4 },   // (opz.) offerte dei settori affini: "auto", un elenco o "no"
  "maxAgeDays": 30,                                 // ignora offerte più vecchie
  "maxPages": 2,                                    // pagine di risultati per ogni ricerca
  "targets": [
    { "type": "area", "label": "Padova, Vicenza e dintorni", "places": ["Padova", "Vicenza"], "radiusKm": 35 },
    {
      "type": "remote",
      "label": "Full remote",
      "keywords": ["copy editor", "proofreader"],  // si aggiungono a quelle generali
      "acceptedRegions": ["worldwide", "anywhere", "europe", "eu", "italy", "italia"]
    }
  ],
  "customSources": []
}
```

- **Parole chiave**: maiuscole e accenti non contano. Si cercano parole intere, quindi "editor" non trova "editoriale". Con `*` finale si cerca un prefisso: `redatt*` trova sia "redattore" sia "redattrice". Le parole con `*` servono solo al filtro locale, perché i portali non le capiscono.
- **Target `area`**: una o più località (`place` oppure `places`) con un raggio. Molti portali non rispettano il raggio: cercando "Padova", LinkedIn restituisce offerte di tutta Italia. Per questo il programma riconosce da solo la località di ogni offerta ("Abano Terme", "Provincia di Vicenza", "Castelfranco Veneto, Provincia di Treviso"…) usando le coordinate di tutti i comuni italiani, e tiene solo quelle entro il raggio o nella stessa provincia di uno dei luoghi cercati. Se l'offerta indica solo la regione (es. "Veneto") viene tenuta. Se la località non si riconosce (es. "Italia") viene scartata, a meno di impostare `"unknownLocation": "keep"`. Il filtro per distanza vale per le ricerche in Italia (`"country": "it"`, il default).
- **Target `remote`**: offerte full remote. Un'offerta viene scartata se è riservata a paesi fuori da `acceptedRegions` (per esempio "USA only"); le località italiane vanno bene se tra le regioni c'è "italia". Per le fonti che non dicono se un'offerta è remota si cerca nel testo "full remote", "da remoto" e simili ("smart working" non basta, perché di solito indica un lavoro ibrido).
- **Fonti per target**: con `"sources": ["linkedin", "adzuna"]` dentro un target limiti le fonti usate. Di default si usano tutte quelle compatibili con il tipo di target.
- **Livello, esperienza, contratto e stipendio** (`filters`): il programma ricava dal testo degli annunci:
  - il livello (stage, junior, mid, senior);
  - gli anni di esperienza richiesti ("almeno 3 anni", "3+ years of experience");
  - il tipo di contratto (indeterminato, determinato, autonomo cioè partita IVA/freelance/collaborazione, somministrazione, apprendistato, stage);
  - l'orario (part-time o full-time);
  - lo stipendio ("RAL 28-32k", "1.600 € al mese", "$25 per hour"), con una stima lorda annua.

  Queste informazioni compaiono nei risultati, nel report, nel CSV e nelle notifiche. Nel profilo si possono usare per filtrare:

  ```json
  "filters": {
    "maxYearsRequired": 10,
    "excludeSeniority": ["stage"],
    "excludeContracts": ["stage", "apprendistato"],
    "minSalary": 22000
  }
  ```

  Un'informazione che nell'annuncio non c'è non fa mai scartare l'offerta. Un contratto viene escluso solo se tutti quelli citati sono tra gli esclusi ("somministrazione finalizzata al tempo indeterminato" resta). `minSalary` è lordo annuo in euro (`salaryCurrency` per un'altra valuta). La procedura guidata imposta i filtri in base agli anni di esperienza.
- **Punteggio**: una parola chiave nel titolo vale 10 punti, nella descrizione 2. Un ruolo affine vale 5 punti (una volta sola), quindi resta sotto i ruoli principali. Una parola "boost" vale 5 punti nel titolo e 2 altrove (azienda compresa, quindi ci si possono mettere i nomi degli editori preferiti). Le offerte sono ordinate per punteggio e poi per data.
- **Lingue**: con `languages` si scartano le offerte che nel titolo chiedono una lingua diversa da quelle indicate, per esempio "Hebrew Localization Specialist" o "English to Korean Translator". Senza `languages` la regola non si applica.
- **Offerte nei settori affini (`affine`)**: le stesse competenze servono anche dove il ruolo ha un altro nome: copywriter in un'agenzia, technical writer nella documentazione tecnica, medical writer nella comunicazione scientifica, post-editor nelle traduzioni… (i titoli sono nella tabella `src/publishers/sectors.js`).
  - **Settori:** con `"auto"` (predefinito) il programma sceglie i 3 settori più vicini al profilo; si possono indicare a mano (`"sectors": ["agenzia-comunicazione", "documentazione-tecnica"]`) o spegnere (`"no"`).
  - **Ricerche in più:** i loro titoli si cercano anche sui portali, al massimo `queries` (4) per zona.
  - **Filtro:** un'offerta senza le parole principali ma con un titolo affine resta, con 5 punti e l'etichetta **affine · agenzia di comunicazione** (passandoci sopra si legge perché c'entra).
  - **Kit:** per queste offerte il kit di candidatura valorizza nel CV ciò che conta in quel settore.
- **`matchIn: "title"`**: conta soprattutto il titolo. Se il titolo non ha parole chiave ma il testo dell'annuncio sì (per esempio «Specialista comunicazione» che si occuperà della «redazione di testi», o «Technical documentation specialist» con la «redazione di manuali»), l'offerta resta con pochi punti e l'etichetta **trovata nel testo**: finisce sotto le altre, ma non si perde. Con `"title-only"` si guarda solo il titolo.
- **Descrizioni di LinkedIn**: nei risultati di ricerca LinkedIn mostra solo titolo, azienda e luogo. Il programma scarica la descrizione:
  - delle offerte che passano il filtro sul titolo, al massimo 40 per ricerca (`maxEnrich` nel target), così può assegnare i punti bonus;
  - delle 30 più recenti tra quelle che LinkedIn ha trovato con le nostre parole ma che non le hanno nel titolo (`maxEnrichText`): la parola può essere nel testo.

  I testi scaricati si ricordano per 45 giorni (`.job-searcher/details-cache.json`): le ricerche successive scaricano solo le offerte nuove. Nelle offerte "da remoto" segnala `possibile ibrido` se la descrizione parla di lavoro ibrido o in ufficio.
- **`searchKeywords` e `keywords` sono due cose diverse**: le prime sono le ricerche inviate ai portali (poche, perché ogni parola è una richiesta per fonte e per luogo); le seconde decidono quali risultati tenere. Molti portali restituiscono offerte generiche, ed è il filtro locale a scartarle.

### Il profilo incluso

`profiles/redattore-padova.json` è stato creato dal portale a partire dal CV: 9 anni di esperienza in editoria (anche scientifica), laurea magistrale in linguistica, InDesign, Acrobat ed Excel. Il nome del file è rimasto quello di prima, così la ricerca quotidiana, i risultati salvati e gli esempi continuano a funzionare.

- **ruoli principali**: redazione, editor, correzione e revisione di bozze e testi, i ruoli dell'editoria scientifica internazionale (journal, peer review, manuscript, publishing), il medical/scientific writing e la traduzione e localizzazione (traduttore, interprete, linguista);
- **zone**: Piazzola sul Brenta e 30 km attorno (Padova, Vicenza e Cittadella comprese) e il full remote in Italia ed Europa, con offerte degli ultimi 30 giorni;
- **lingue**: italiano, inglese, francese e tedesco;
- **ruoli affini**, con meno punti: impaginazione/InDesign, sottotitolaggio, terminologia, post-editing, comunicazione scientifica;
- **esclusi**: stage, tirocini e apprendistato, ruoli commerciali ("promotore editoriale", "agente", sales), video, SEO/social media, ruoli tecnici; offerte che chiedono più di 12 anni di esperienza;
- **bonus**: case editrici e libri, strumenti di traduzione (Trados, memoQ, Matecat), contesto scientifico e accademico (riviste, STM, medicina, università) ed editori scientifici internazionali (Elsevier, Springer, Wiley, MDPI, Frontiers…).

- **fonti in più**: un Google Alert su "redattore" e le pagine delle offerte di Springer Nature ed Elsevier (vedi sotto, [Siti delle aziende e piattaforme di selezione](#siti-delle-aziende-e-piattaforme-di-selezione)). Le pagine "lavora con noi" delle case editrici del territorio (Piccin, CLEUP, Neri Pozza, Marsilio, libreriauniversitaria.it) sono state provate, ma nessuna pubblica le offerte online, quindi non sono nel profilo.

Le opzioni da riga di comando `-k`, `-l` e `--remote` sostituiscono quelle del profilo. `-x` si aggiunge alle esclusioni del profilo.

### Il profilo impara dalle tue scelte

Le offerte che segni «non mi interessa» e quelle che segui (interessante, candidatura, colloquio…) dicono cosa ti interessa davvero. Il programma guarda le parole dei loro titoli e propone di ritoccare il profilo:

- **esclusione:** una parola che compare in almeno 3 offerte scartate e in nessuna di quelle che segui, per esempio «Hai segnato «non mi interessa» 4 offerte con «commerciale» nel titolo…»;
- **bonus:** una parola che compare in almeno 2 offerte che segui e in nessuna scartata.

Ogni proposta mostra i numeri, qualche esempio e quante offerte degli ultimi risultati cambierebbe. Le parole chiave del profilo e i nomi dei comuni non vengono mai proposti. Se una coppia di parole («social media») copre le stesse offerte di una parola sola («media»), si propone la coppia, che è più precisa.

Non cambia niente da solo: decidi tu. Le proposte sono nella pagina del profilo, e la pagina **Offerte** avvisa quando ce ne sono. «No, grazie» non ripropone più quella parola (le proposte rifiutate stanno in `.job-searcher/learn.json`).

```bash
node src/cli.js impara -p redattore-padova              # le proposte, numerate
node src/cli.js impara applica 1 -p redattore-padova    # aggiunge la proposta 1 al profilo
node src/cli.js impara ignora 2 -p redattore-padova     # non la propone più
```

### Perché un'offerta non compare?

Durante la ricerca, per ogni fonte vedi quante offerte sono state scartate e per quale motivo, per esempio `LinkedIn: 11 pertinenti su 60 (scartate: 40 fuori zona, 9 nessuna parola chiave)`. Con `--explain`, o aprendo la sezione "Scartate" del report HTML, vedi quali offerte sono state scartate. Così capisci se conviene allargare il raggio, aggiungere parole chiave o togliere un'esclusione.

**Offerte di LinkedIn:** incolla il link di un'offerta che non compare e il programma ti dice perché:
- **Filtro:** se la tiene e con che punteggio, oppure cosa la scarta (parola esclusa, nessuna parola chiave nel titolo, fuori zona…).
- **Ricerche:** se le ricerche del profilo su LinkedIn la trovano, e a che pagina.
- **Titolo:** se non la trova nessuna ricerca, prova a cercare il suo titolo nella stessa località. Così capisci se mancano parole da cercare (`searchKeywords`) o se il problema è la località.
- **Consigli:** alla fine dice cosa cambiare nel profilo.

```bash
node src/cli.js perche https://www.linkedin.com/jobs/view/4470018594/ -p redattore-padova
```

Nella pagina web **Offerte** c'è la casella «Un'offerta di LinkedIn non compare?», in fondo.

## Aggiungere altri portali o siti

### 1. Senza programmare: `customSources` nel profilo

**Feed RSS/Atom**, per esempio un Google Alert, un blog di annunci o la sezione "lavora con noi" di un editore:

```json
{
  "type": "rss",
  "name": "google-alert-redattore",
  "label": "Google Alert redattore",
  "url": "https://www.google.com/alerts/feeds/XXXX/YYYY",
  "supports": ["area"]
}
```

> Suggerimento: su [google.com/alerts](https://www.google.com/alerts) crea un avviso tipo `"redattore" "casa editrice" Padova` e scegli "Invia a: Feed RSS". Così intercetti anche gli annunci pubblicati sui siti degli editori.
>
> Gli elementi di un Google Alert non hanno una località, e il filtro per zona li scarterebbe come "località non riconosciuta". Per questo conviene aggiungere alla fonte `"location": "Padova"`, cioè la città dell'avviso. I link degli alert, che passano da un reindirizzamento di Google, vengono ripuliti automaticamente.

**Pagina HTML** con selettori CSS:

```json
{
  "type": "html",
  "name": "editore-esempio",
  "url": "https://www.editore-esempio.it/lavora-con-noi?q={keyword}",
  "supports": ["area"],
  "selectors": {
    "item": "li.offerta",
    "title": ".titolo",
    "link": "a@href",
    "company": ".azienda",
    "location": ".luogo",
    "date": "time@datetime"
  }
}
```

Nell'URL puoi usare `{keyword}`, `{place}` e `{radiusKm}`. Senza `{keyword}` la pagina viene scaricata una sola volta e poi filtrata in locale. Nei selettori, la forma `selettore@attributo` legge un attributo invece del testo. Una fonte con `"remote": true` segna tutte le sue offerte come remote.

### Siti delle aziende e piattaforme di selezione

Molte aziende, soprattutto le case editrici, pubblicano le offerte solo sul proprio sito. Anche queste fonti si aggiungono in `customSources`, senza programmare.

**Pagine "lavora con noi"** (`careers`): basta l'indirizzo del sito. Se non è già la pagina delle offerte, il programma cerca nella home il link "Lavora con noi" / "Careers" e lo segue. Dalla pagina legge le offerte strutturate (JSON-LD) se ci sono, altrimenti titoli e link. Menu e piè di pagina vengono scartati dal filtro sulle parole chiave, che guarda il titolo. `location` è la sede dell'azienda e serve al filtro per zona.

```json
{
  "type": "careers",
  "name": "editori-veneto",
  "label": "Case editrici del Veneto",
  "pages": [
    { "company": "Piccin Nuova Libraria", "url": "https://www.piccin.it", "location": "Padova" },
    { "company": "Neri Pozza", "url": "https://www.neripozza.it", "location": "Vicenza" }
  ]
}
```

La pagina delle offerte si cerca, in quest'ordine:
1. tra i link della home, preferendo "Lavora con noi" e "Careers" a indizi più vaghi come "Opportunità";
2. nella mappa del sito (`sitemap.xml`);
3. tra gli indirizzi più comuni (`/lavora-con-noi`, `/careers`…).

Se non si trova, forse l'azienda non ha una pagina offerte. Se invece esiste con un indirizzo insolito, indicalo aggiungendo `"direct": true` alla pagina. Se una pagina non funziona, le altre vengono lette lo stesso e il riepilogo segnala quella che non va.

Alcuni siti hanno un certificato HTTPS configurato male: manca il certificato "intermedio" e Node rifiuta la connessione, mentre i browser la accettano. Il programma fa come i browser: scarica il certificato mancante dall'indirizzo indicato nel certificato del sito e verifica la catena completa, senza disattivare nessun controllo di sicurezza.

**Piattaforme di selezione (ATS).** Le grandi aziende, compresi gli editori scientifici internazionali, usano piattaforme con interfacce pubbliche e stabili. Il nome dell'azienda si legge nell'indirizzo della sua pagina delle offerte.

| Piattaforma | Indirizzo tipico della pagina offerte | Configurazione |
|---|---|---|
| Workday | `https://acme.wd3.myworkdayjobs.com/AcmeCareers` | `{ "type": "workday", "name": "acme", "employer": "Acme", "url": "<quell'indirizzo>" }` |
| Greenhouse | `https://boards.greenhouse.io/acme` | `{ "type": "greenhouse", "name": "acme", "board": "acme" }` |
| Lever | `https://jobs.lever.co/acme` (o `jobs.eu.lever.co`) | `{ "type": "lever", "name": "acme", "company": "acme" }` (aggiungi `"region": "eu"` per l'indirizzo europeo) |
| SmartRecruiters | `https://jobs.smartrecruiters.com/Acme` | `{ "type": "smartrecruiters", "name": "acme", "company": "Acme" }` |

Tutte queste fonti funzionano sia per le zone sia per il full remote. Un'offerta remota viene riconosciuta quando la piattaforma lo indica (per esempio "Remote - Europe").

### 2. Con un modulo JavaScript

Crea un file in `src/sources/`, ispirandoti a `remotive.js`, che è il più semplice:

```js
export default {
  name: 'miosito',
  label: 'Mio Sito',
  supports: ['area', 'remote'],   // per quali tipi di target ha senso
  env: ['MIOSITO_API_KEY'],       // (opz.) variabili d'ambiente richieste
  async search({ keywords, target, maxAgeDays, maxPages, warn }) {
    // target.place, target.radiusKm, target.country, target.type
    // restituisce un array di makeJob('miosito', { id, title, company, location, url, postedAt, description, remote })
  },
};
```

Poi registralo in `src/sources/index.js`. Conviene separare una funzione `parse()` pura e testarla con un file d'esempio in `test/fixtures/`, come fanno le altre fonti.

## Quali offerte scegliere (con l'aiuto di Claude)

Quando i risultati sono tanti, Claude può confrontarli con il CV: li ordina per affinità, spiega punti di forza e lacune per le migliori, segnala quelle da evitare e, se vuoi, scrive le lettere di presentazione. Anche qui si usa l'abbonamento su claude.ai, non l'API: il programma prepara soltanto il testo.

```bash
node src/cli.js match -p redattore-padova                   # le 15 offerte migliori dell'ultima ricerca
node src/cli.js match -p redattore-padova --top 8 -o match.txt
node src/cli.js match -p redattore-padova --ids 3359919,4a00168
node src/cli.js match -p redattore-padova --cv ~/Documenti/cv.pdf   # include il testo del CV
```

Senza `--cv`, allega il PDF del CV nella chat. Le offerte sono quelle dell'ultima ricerca del profilo, senza quelle segnate `scartata` o `rifiutata`. Claude le chiama con lo stesso codice tra parentesi quadre, quindi poi puoi segnarle con `track`. Dall'interfaccia web c'è il pulsante «Prompt per Claude» nella pagina Offerte.

## Case editrici, aziende affini e candidature spontanee

Molte case editrici e studi editoriali non pubblicano offerte e non hanno una pagina «lavora con noi»: ci si candida di propria iniziativa. Il programma aiuta a trovarli e a seguire le candidature.

**Non solo case editrici: i settori affini.** Le stesse competenze servono anche dove il ruolo ha un altro nome. Un'agenzia che impagina cataloghi e libretti per le sagre cerca chi sa correggere bozze e usare InDesign, anche se non lo chiama «redattore». La tabella `src/publishers/sectors.js` elenca questi settori, e per ognuno dice perché è affine, che ruoli proporre e come cercarlo:
- editoria: case editrici, studi e servizi editoriali, librerie e librerie universitarie;
- settori affini: agenzie pubblicitarie e di comunicazione, tipografie e prestampa, agenzie di traduzione, comunicazione medico-scientifica, università ed enti di ricerca, musei, e-learning, documentazione tecnica, testate giornalistiche.

I settori vengono ordinati in base al profilo e al CV salvato: `publishers sectors -p <profilo>` mostra quelli consigliati, con il motivo. Per ogni azienda si può segnare il **ruolo da proporre**. Il CV su misura ne tiene conto: valorizza ciò che conta in quel settore e racconta le esperienze editoriali con le sue parole.

```bash
node src/cli.js publishers sectors -p redattore-padova            # settori affini consigliati e perché
node src/cli.js publishers find -l Padova --sectors affini --add   # cerca nei settori consigliati
node src/cli.js publishers find -l Padova --sectors agenzia-comunicazione,tipografia
node src/cli.js publishers prompt -l Padova --sectors affini -o affini.txt   # Claude propone settori e aziende dal CV
```

`--sectors` accetta `editoria` (il valore predefinito: case editrici, studi e librerie), `affini`, `tutti` o un elenco di settori.

- **Trovare:** ci sono quattro modi, da combinare, attorno a una o più città (`-l "Padova,Venezia"`).
  1. **OpenStreetMap e Wikidata:** dati aperti, pensati per essere interrogati. Coprono bene gli editori noti, ma molti piccoli editori indipendenti non ci sono. Da Wikidata si tengono solo le case editrici con il sito ufficiale e fondate dal 1800 in poi: altrimenti arriverebbero anche gli stampatori storici (a Venezia, decine del Cinquecento e del Seicento). Se ne avevi già aggiunti, `publishers clean` (o il pulsante «Toglile» nella pagina web) toglie le voci di Wikidata senza sito che non hai ancora toccato.
  2. **Ricerca web (facoltativa):** con l'API di [Brave Search](https://brave.com/search/api/) cerca le frasi di ogni settore scelto, come "casa editrice Venezia", "studio editoriale Padova" o "agenzia di comunicazione Padova". Scarta grandi catene e negozi online, social ed elenchi. Serve una chiave, gratuita fino a qualche migliaio di ricerche al mese, da mettere in `.env` come `BRAVE_SEARCH_API_KEY=…`. Si usano 2-3 frasi per settore e per città.
  3. **Google Maps (facoltativo):** con la [Places API](https://developers.google.com/maps/documentation/places/web-service/text-search) cerca le stesse frasi della ricerca web, solo dentro la zona. Trova molte più attività di OpenStreetMap, quasi sempre con il sito. Serve una chiave di Google Maps Platform (va bene anche la chiave demo) con "Places API (New)" attiva, da mettere in `.env` come `GOOGLE_MAPS_API_KEY=…`. Le chiamate si contano per mese in `.job-searcher/google-maps-usage.json`: arrivati a 500 (si cambia con `GOOGLE_MAPS_MONTHLY_LIMIT`) la ricerca su Google si ferma fino al mese dopo, così resti nella parte gratuita. Ogni frase è una chiamata, quindi 2-3 per settore e per città. I termini di Google non permettono di conservare i dati dei luoghi: il programma tiene solo nome, sito e comune; email, pagina «lavora con noi» e specializzazione arrivano dalla visita del sito dell'azienda. Per provare la chiave: `node src/cli.js doctor`.
  4. **Con Claude o da un elenco:** `publishers prompt` prepara un testo che chiede a Claude le case editrici e gli studi editoriali della zona, piccoli compresi. Con `--sectors affini` Claude parte dal CV: elenca le competenze trasferibili, propone settori affini (anche meno ovvi) e aziende della zona, ognuna con il ruolo da proporre e il motivo. La risposta si importa con `publishers import`. Si può importare anche un elenco scritto a mano, una per riga (`Nome | sito | città`). Prima di aggiungerle il programma visita ogni sito: quelle inventate o chiuse risultano «sito non raggiungibile».
- **Capire chi sono:** «controlla sito» visita la home e ricava la specializzazione (bambini e ragazzi, scientifica, scolastica, narrativa…), l'email migliore per candidarsi (prima lavoro@, hr@, cv@, poi redazione@, poi info@) e il link alla pagina «lavora con noi», se c'è.
- **A chi scrivere:** «Chi contattare» (o `publishers persone <id>`) legge le pagine «chi siamo», «redazione», «team» e «contatti» del sito e ricava nomi e ruoli, con l'email personale se c'è. Un nome si prende solo se accanto c'è un ruolo, così i titoli dei libri e i nomi degli autori non vengono scambiati per persone. Si usa solo il sito dell'azienda, niente social. La persona più adatta viene prima: chi si occupa del personale, poi la direzione editoriale o il caporedattore, poi editore o fondatore. Il kit di candidatura e il CV su misura le si rivolgono per nome («Gentile Anna De Luca, le scrivo…») e usano il suo indirizzo. Se sul sito c'è solo l'ufficio stampa o nessuno, si scrive all'azienda.
- **Seguire:** ogni casa editrice ha uno stato: da valutare, da contattare, candidatura inviata, sollecito inviato, colloquio, risposta negativa, nessuna risposta, non mi interessa. Poi la data di invio e le note. Tre settimane dopo l'invio senza risposta viene segnata «da sollecitare».

```bash
node src/cli.js publishers find -l "Padova,Venezia" -r 40   # anteprima dei risultati
node src/cli.js publishers find -l Padova -r 40 --add    # li aggiunge all'elenco ("da valutare")
node src/cli.js publishers check                         # visita i siti non ancora controllati
node src/cli.js publishers prompt -l "Padova,Venezia" -r 40 -o editori-prompt.txt
node src/cli.js publishers import risposta.txt           # risposta di Claude o elenco, e controllo dei siti
node src/cli.js publishers add "Edizioni Esempio" --site esempio.it --city Vicenza --note "conosco la redattrice"
node src/cli.js publishers                               # elenco: prima quelle da sollecitare
node src/cli.js publishers edizioni-esempio inviata --date 2026-09-29 --note "CV a lavoro@esempio.it"
node src/cli.js publishers edizioni-esempio sollecitata
```

`editori` è un sinonimo di `publishers`. I dati sono in `.job-searcher/publishers.json`. Nell'interfaccia web c'è la pagina **Case editrici**, con i filtri per stato e specializzazione. In «Cerca nuove» ci sono due schede. In «Mappe e web» si scelgono i settori, con quelli consigliati per il profilo in evidenza. In «Con Claude o da un elenco» si può chiedere a Claude di proporre le case editrici oppure le aziende affini al CV.

## Analisi del mercato

Cosa chiedono davvero gli annunci trovati per un profilo, e come si confronta il tuo CV:
- **competenze e strumenti**, con la percentuale di annunci che li nominano: InDesign, correzione di bozze, LaTeX, SEO…;
- **lingue**, con il livello tipico richiesto;
- **esperienza, contratti e stipendi**, quando gli annunci li indicano;
- **lacune**: quello che molti annunci chiedono e che il CV non nomina. Ognuna ha una priorità, che dipende da quanto spesso compare, i modi per colmarla (risorse, spesso gratuite, e tempo indicativo) e il modo di mostrarla nel CV o in un portfolio.

Le caratteristiche di ogni offerta si accumulano a ogni ricerca in `.job-searcher/market-<profilo>.json`, per gli ultimi 180 giorni. Più ricerche fai, più i numeri sono affidabili. Si contano solo gli annunci con una descrizione. Il catalogo delle competenze, con le risorse, è in `src/market/catalog.js`.

```bash
node src/cli.js market -p redattore-padova             # l'analisi nel terminale
node src/cli.js market -p redattore-padova --prompt    # testo per farsi fare da Claude un piano personale
```

Il prompt passa a Claude i dati e il CV. Claude distingue i requisiti che fanno scartare da quelli graditi e propone un piano di 4-8 settimane con risorse concrete, senza inventarle. Suggerisce anche progetti da portfolio e il modo di valorizzare nel CV quello che sai già fare. Nell'interfaccia web è la pagina **Mercato**, con il pulsante «Piano personale con Claude».

## Sorvegliare le aziende

Molte case editrici e aziende pubblicano un annuncio solo sul proprio sito, e per pochi giorni. La sorveglianza controlla le aziende dell'elenco e segnala:
- **annunci nuovi** nella pagina «lavora con noi», con una ★ quelli che corrispondono alle parole chiave del profilo;
- **avvisi** comparsi nella home, come «cerchiamo», «stiamo cercando» o «posizioni aperte»;
- **una pagina «lavora con noi» comparsa**, dove prima non c'era;
- **una pagina «lavora con noi» cambiata**, anche senza annunci riconosciuti.

Non contano come annunci le voci di menu, le note legali (privacy, cookie, condizioni…), i contatti, i link «vai al contenuto» e i link ad altri siti (partner, mappe), tranne quelli alle piattaforme di selezione come LinkedIn o Workday. Se in una pagina compaiono più di 8 voci nuove insieme, di solito il sito è stato rifatto: arriva un avviso solo («la pagina è cambiata»), non l'elenco.

La prima volta salva solo un'istantanea di ogni pagina: le novità si vedono dal controllo successivo. Le aziende segnate «non mi interessa» o «risposta negativa» non vengono controllate.

```bash
node src/cli.js publishers watch -p redattore-padova            # controlla ora
node src/cli.js publishers auto -p redattore-padova --notify    # il giro della GitHub Action
```

`publishers auto` ripete la ricerca delle aziende ogni 7 giorni (`--every` per cambiare) e sorveglia ogni volta. Poi, con `--notify`, manda un unico messaggio con le novità e le aziende nuove. Zona e settori sono quelli del profilo: le città dei target «area», il loro raggio (al massimo 50 km) e «editoria,affini». Per cambiarli aggiungi al profilo:

```json
"publishers": { "places": ["Padova", "Venezia"], "radiusKm": 40, "sectors": "editoria,affini" }
```

Nell'interfaccia web, in cima alla pagina «Case editrici e aziende affini», c'è il riquadro **Novità dalle aziende seguite** con il pulsante «Controlla ora». Lo stato della sorveglianza è in `.job-searcher/watch.json`.

## Kit di candidatura

Un clic su **Kit candidatura** (su ogni offerta e nella pagina Candidature) prepara tutto per candidarsi, oppure `node src/cli.js kit <codice>`:

- **Analisi:** dall'annuncio si separano requisiti, mansioni, cosa offrono e chi sono. Dell'azienda si usa quello che si sa: l'elenco delle case editrici e aziende (sito, email, pagina «lavora con noi», specializzazione) o il suo sito, se l'annuncio è pubblicato lì. Per ogni requisito e mansione si cercano nel CV le frasi che lo dimostrano. Quelli che il CV non mostra sono **lacune**: non vanno scritte nella candidatura. Se sono vere, vanno aggiunte al CV; altrimenti conviene prepararsi a parlarne al colloquio. Se l'annuncio chiede più anni di quelli del CV, lo segnala.
- **CV:** **solo righe del tuo CV**, riordinate. In ogni esperienza vengono prima i punti che rispondono all'annuncio. Una sezione «Competenze chiave» riprende parola per parola le frasi più pertinenti, e le competenze chieste vanno in cima. L'ordine delle esperienze resta cronologico. Le esperienze che non rispondono a nulla sono indicate come accorciabili.
- **Email:** oggetto e testo nella lingua dell'annuncio. Le attività citate sono frasi del CV; firma e contatti vengono dal CV. Se l'indirizzo dell'azienda è noto, un pulsante apre il programma di posta. Il CV va allegato a mano.
- **Sollecito:** il testo con la data di invio. «Segna come inviata» programma i solleciti (vedi [Seguire le candidature](#seguire-le-candidature)).
- **Con Claude:** un testo con CV, annuncio, azienda e analisi automatica, con la regola di non inventare nulla. Claude restituisce un blocco ```json con analisi, requisiti con le frasi del CV, lacune con un consiglio, CV riscritto, email, sollecito e domande. Si incolla la risposta e il programma la **controlla**: segnala numeri, strumenti, sigle, lingue e indirizzi email che non sono nel CV né nell'annuncio, e le frasi «dal CV» che nel CV non ci sono.

Molti portali (LinkedIn per esempio) mostrano solo un pezzo dell'annuncio: se il testo è breve, il kit chiede di incollarlo completo (nella pagina web, o con `--text`).

```bash
node src/cli.js kit 3359919                        # analisi, CV, email e sollecito nel terminale
node src/cli.js kit 3359919 --text annuncio.txt    # con il testo completo dell'annuncio
node src/cli.js kit 3359919 --prompt -o kit.txt    # testo per claude.ai
node src/cli.js kit 3359919 import risposta.txt    # importa (e controlla) la risposta di Claude
```

Il kit si salva in `.job-searcher/kits.json`, insieme al testo dell'annuncio. Aprire il kit **non** vuol dire seguire l'offerta: la candidatura nasce solo quando scegli uno stato («Mi interessa», «Segna come inviata»…).

## Preparazione al colloquio

Quando arriva un colloquio, apri il kit dell'offerta e vai sulla scheda **Colloquio** (o `node src/cli.js colloquio <codice>`). Si parte dal kit, quindi serve averlo preparato prima.

- **Data e ora:** con modalità (in presenza, online, telefono), luogo o collegamento e chi ti fa il colloquio. Segnarla porta la candidatura allo stato «colloquio». «Nel calendario» scarica l'evento, con un avviso un'ora prima. I colloqui in arrivo compaiono nella pagina **Piano** e nel promemoria su Telegram.
- **Domande probabili:**
  - quelle di ogni colloquio;
  - una per ogni requisito che il CV mostra, con le frasi del CV da usare per rispondere;
  - una per ogni lacuna, con un consiglio onesto e, quando c'è, una risorsa per colmarla;
  - le aspettative economiche, con la fascia di RAL ricavata dagli annunci del profilo (pagina Mercato).
- **Episodi da preparare:** i punti del CV più vicini all'annuncio, da raccontare con situazione, cosa hai fatto e risultato. I dettagli li metti tu: il programma non li inventa.
- **Azienda:** quello che si sa (dall'elenco delle aziende, dal sito e dall'annuncio) e cosa controllare prima.
- **Domande da fare:** adatte al ruolo, con gli strumenti citati nell'annuncio.
- **Email di ringraziamento:** da mandare entro un giorno, rivolta a chi ti ha fatto il colloquio.
- **Con Claude:** un testo per una simulazione del colloquio su claude.ai. Claude fa le 10 domande più probabili con una traccia di risposta basata solo sul CV, poi una domanda alla volta con un commento a ogni risposta.

```bash
node src/cli.js colloquio 3359919                                   # la preparazione nel terminale
node src/cli.js colloquio 3359919 --date "2026-10-05 15:00" --note "Anna De Luca"   # segna il colloquio
node src/cli.js colloquio 3359919 calendario -o colloquio.ics       # l'evento per il calendario
node src/cli.js colloquio 3359919 --prompt -o simulazione.txt       # testo per claude.ai
```

## Piano settimanale e statistiche

La pagina **Piano** (o `node src/cli.js piano`) tiene il ritmo della ricerca:

- **Obiettivi della settimana:** quante candidature a offerte e quante spontanee (predefiniti: 5 e 3; si cambiano nella pagina o con `piano obiettivi 5 3`), con quante ne hai fatte da lunedì.
- **Da fare:** i colloqui in arrivo, i solleciti in scadenza (con il testo pronto nel kit), le offerte segnate «interessante» a cui non ti sei ancora candidata/o e le aziende «da contattare». Accanto a «Piano», nella barra laterale, c'è il numero dei solleciti da fare.
- **Come sta andando:**
  - candidature inviate, risposte, colloqui e tempo di risposta (mediana);
  - l'andamento delle ultime 8 settimane;
  - i numeri **per canale** (LinkedIn, InfoJobs, candidature spontanee…) e, per le spontanee, **per settore**. Così si vede cosa funziona e si insiste lì.

  Nei tassi contano solo le candidature inviate da almeno una settimana, perché prima è presto per una risposta.

Tutto si ricava dai dati che il programma salva già (candidature, aziende e solleciti); gli obiettivi stanno in `.job-searcher/plan.json`.

```bash
node src/cli.js piano                  # la settimana, cosa fare, come sta andando
node src/cli.js piano obiettivi 4 2    # 4 candidature a offerte e 2 spontanee a settimana
node src/cli.js piano --notify         # manda il riepilogo su Telegram o per email
```

Il promemoria su Telegram va lanciato dal tuo computer (per esempio ogni lunedì con cron o con l'Utilità di pianificazione di Windows): la ricerca automatica su GitHub non vede le candidature, che restano sul computer.

## Eventi e associazioni

Nell'editoria i contatti di persona contano molto. La pagina **Eventi** (o `node src/cli.js eventi -p <profilo>`) elenca fiere e festival del settore che si ripetono ogni anno: Bologna Children's Book Fair, Salone del Libro di Torino, Più libri più liberi, BookCity, Pordenonelegge, Festivaletteratura, Incroci di civiltà, Francoforte, Londra… Poi le associazioni utili, come AIE, ADEI, AITI, STradE ed EMWA: i loro elenchi dei soci sono liste di aziende a cui candidarsi.

- **Ordine:** prima i più vicini nel tempo, poi quelli in zona e i più pertinenti al profilo. Per ognuno ci sono cosa fare lì per cercare lavoro e il sito.
- **Date:** cambiano ogni anno e il programma non le inventa. Indica il mese in cui di solito si tiene l'evento, e **«Promemoria nel calendario»** scarica un promemoria (.ics) per il mese prima: «controlla le date di …».
- **«Prepara la visita con Claude»:** un testo con il CV e le aziende della tua lista. Claude prepara la presentazione di 30 secondi, le domande da fare agli editori, come riconoscere gli espositori utili e come fare seguito dopo, senza inventare date o espositori.

```bash
node src/cli.js eventi -p redattore-padova           # i prossimi eventi e le associazioni
node src/cli.js eventi prepara piu-libri -o visita.txt   # testo per claude.ai
node src/cli.js eventi promemoria bologna-childrens -o bologna.ics
```

Il catalogo è in `src/events.js`: per aggiungere un evento basta una riga.

## CV su misura

Lo stesso CV non va bene per tutti. Per un editore di libri per bambini conviene valorizzare il processo editoriale, i rapporti con autori e illustratori e l'impaginazione in InDesign, più dei contenuti scientifici curati. Per un editore accademico vale il contrario. Il lavoro è diviso in due parti:

1. **Lo strumento** (`src/tailor.js`, senza intelligenza artificiale) riconosce la specializzazione del destinatario, dal sito della casa editrice o dal testo dell'annuncio. Da una tabella (`src/publishers/specialties.js`) decide cosa mettere in primo piano e cosa in secondo.
2. **Il prompt** unisce il CV, il destinatario e queste indicazioni. Lo incolli su claude.ai, o in un altro assistente, che riscrive il CV senza inventare nulla. Per le candidature spontanee scrive anche l'email di accompagnamento.

```bash
node src/cli.js cv set ~/Documenti/cv.pdf        # salva il testo del CV (resta sul computer)
node src/cli.js cv tailor edizioni-esempio        # per una casa editrice dell'elenco
node src/cli.js cv tailor 3359919 -o cv-prompt.txt  # per un'offerta (codice tra [ ])
```

Nell'interfaccia web il pulsante **CV su misura** c'è su ogni casa editrice; per le offerte c'è il [kit di candidatura](#kit-di-candidatura), che lo comprende. Il CV caricato nella creazione del profilo viene ricordato; il testo resta in `.job-searcher/cv.txt`.

## Struttura del codice

```
src/
  cli.js           riga di comando
  doctor.js        controllo delle fonti
  tls-chain.js     completamento dei certificati HTTPS incompleti
  notify.js        riepilogo delle offerte nuove su Telegram ed email
  config.js        lettura e validazione del profilo
  search.js        orchestrazione: fonti → filtro → deduplica → ordinamento
  filter.js        corrispondenza delle parole chiave, punteggio, controllo di zona e remoto
  geo.js           riconoscimento delle località italiane e calcolo delle distanze
  dedupe.js        unione delle offerte doppie
  store.js         memoria delle offerte già viste (.job-searcher/)
  tracking.js      candidature, solleciti e ultimi risultati
  match.js         testo per confrontare CV e offerte su claude.ai
  tailor.js        CV su misura: cosa valorizzare e testo per claude.ai
  kit.js           kit di candidatura: analisi, CV riordinato, email, sollecito, prompt e controllo
  learn.js         il profilo che impara: proposte di esclusioni e bonus dalle offerte scartate e seguite
  interview.js     preparazione al colloquio: domande probabili, azienda, ringraziamento, calendario, simulazione
  plan.js          piano settimanale: obiettivi, cose da fare, statistiche per canale e settore
  events.js        fiere, festival e associazioni del settore: catalogo, promemoria, prompt per la visita
  market/          analisi del mercato: competenze richieste, lacune e come colmarle
  publishers/      case editrici e aziende affini: archivio, settori, ricerca (OpenStreetMap, Wikidata, web),
                   specializzazioni, sorveglianza dei siti (watch.js) e giro automatico (auto.js)
  commands/        comandi publishers e cv della riga di comando
  extract.js       livello, esperienza, contratto e stipendio ricavati dal testo
  app.js           percorso completo di una ricerca (usato da riga di comando e interfaccia web)
  paths.js         dove stanno i file (JOB_SEARCHER_HOME)
  job.js           formato comune di un'offerta
  browser.js       browser vero (Playwright) per InfoJobs
  profiles/        archivio dei profili, analisi del CV, procedura guidata, prompt per claude.ai, aree professionali (roles.js)
  sources/         un modulo per portale + fonti generiche (rss, html, careers, piattaforme di selezione)
  output/          terminale, HTML, CSV, JSON
data/comuni.json   comuni italiani con coordinate (rigenerabile con npm run build:comuni)
test/              test (npm test) con file d'esempio in test/fixtures/
web/               interfaccia web (Next.js)
```

Il cuore del programma non dipende dalla riga di comando: il percorso completo di una ricerca è in `app.js` (`searchProfile`) e lo usano sia `cli.js` sia l'interfaccia web.

## Sviluppo

```bash
npm test                         # test con il test runner integrato in Node
npm run format                   # formatta e sistema import e piccoli problemi (Biome)
npm run lint                     # controllo di formattazione e linter, come in CI
```

Formattazione e linter sono di [Biome](https://biomejs.dev), configurato in `biome.json`: controlla anche l'interfaccia web. Con l'estensione Biome per VS Code la formattazione avviene al salvataggio.

Per ricevere ogni giorno le offerte nuove vedi [Ricerca automatica ogni giorno](#ricerca-automatica-ogni-giorno-github-actions).
