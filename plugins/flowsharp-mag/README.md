# Metodo M.A.G. di FlowSharp / FlowSharp M.A.G. Method

Measure. Automate. Grow.

## Il pacchetto

Il pacchetto `plugins/flowsharp-mag/` conduce il **Metodo M.A.G. di FlowSharp**, ciclo Measure. Automate. Grow. `method/` è la fonte unica; `skills/` contiene le istruzioni per fase; `references/` contiene schede generate dal catalogo e template; `gpt/` è il percorso delle istruzioni personalizzate e dei file di conoscenza; `examples/` contiene un progetto inventato e un copione. Le otto skill sono: `flowsharp-mag`, `mag-brief`, `mag-ingest-context`, `mag-interview`, `mag-measure`, `mag-automate`, `mag-grow`, `mag-resume`. Non attiva una Skill del Flow Agent né un comando nella sua chat.

## Installazione

Installazione rapida: `/plugin install flowsharp-mag --marketplace bizcomit/flowsharp-plugins`

Le vie sono due, a seconda del tipo di client.

- **Installazione da catalogo** (consigliata: CLI da terminale; il plugin installato in ambito utente compare anche nell'app desktop, nelle sessioni locali). Il catalogo `flowsharp` è nella radice del repository: i comandi esatti, verificati, sono nel README di `plugins/flowsharp-designer/` (sezione «Installazione da catalogo»). Per M.A.G. si installa `flowsharp-mag@flowsharp` con le stesse due opzioni `--config` (`flowsharp_base_url`, `flowsharp_mcp_key`): installa anche FlowSharp Designer, da cui M.A.G. dipende. Il Designer chiede i propri valori all'attivazione, oppure lo si installa prima con le stesse opzioni. La chiave è un valore sensibile, tenuto nell'archivio protetto dell'utente e non nei file del plugin.
- **CLI e client che caricano il plugin da cartella** (per esempio con l'opzione `--plugin-dir`). Carica la cartella come plugin locale e installa accanto FlowSharp Designer 0.1.0 o successivo; i valori `flowsharp_base_url` e `flowsharp_mcp_key` vanno presenti nelle impostazioni dell'utente (la sola variabile d'ambiente non basta più). Ogni plugin dichiara il proprio server MCP: con due plugin il CLI apre due connessioni separate verso FlowSharp, con la stessa chiave e la stessa organizzazione. L'autenticazione è la chiave MCP nell'header `x-api-key`. Una installazione per cliente = una chiave MCP (`flowsharp_mcp_key`) = una organizzazione; indirizzo e chiave si impostano all'attivazione del plugin, mai nei file del progetto o in chat.
- **Client web** (connettore remoto di un assistente nel browser). Non si carica nessuna cartella e non si invia nessun header: l'autenticazione valida è OAuth sull'URL del profilo MCP, `https://<host>/api/v1/mcp/<profileId>`, che si copia dalla card del profilo. Le skill si caricano con lo zip scaricato dal prodotto (Impostazioni → «Collega la tua AI» → «Scarica il plugin»); senza lo zip si lavora con i soli tool o con la confezione `gpt/` descritta sotto.
- **App desktop**: usa il plugin installato dal catalogo in ambito utente (sessioni locali); il caricamento da cartella non è supportato. Prova sull'app desktop vera: da verificare (nota di verifica del Designer, 10/12/2026).

Tre avvertenze operative.

1. Il consenso OAuth viene rifiutato se l'Admin è in impersonazione o ha cambiato organizzazione: accedi con il tuo utente, in login diretto.
2. Rigenerare o revocare la chiave personale elimina le chiavi personali dell'utente e, a cascata, le autorizzazioni dei connettori collegate a quella chiave. Le autorizzazioni create sull'URL del profilo seguono invece la chiave del profilo. Non toccare la chiave personale durante una prova.
3. Per creare flussi il profilo MCP deve avere «tutti i flussi». Un profilo limitato a flussi specifici può solo modificarli.

Prima di lavorare, capacità della chiave e organizzazione vengono lette dal server; `organizzazione_id` e `organizzazione_flowsharp` devono coincidere con id e nome restituiti. Se diversi: «chiave del cliente sbagliato», nessuna lettura o scrittura successiva. Se la capacità Designer è negata dal ruolo o dalla whitelist, si verifica comunque l'organizzazione e si mantiene la proposta locale, chiedendo a un FlowDesigner di proseguire. Nessuna capacità viene dedotta da un errore.

La prima domanda è «Sei un consulente MAG, un FlowSharp Integration Partner o il cliente utilizzatore?». La risposta determina il linguaggio e la profondità; non concede permessi. Brief: sette domande numerate con risposta suggerita. Interrogatorio: massimo dieci per giro sul processo scelto e confermato. Le fonti sono citate per documento/blocco, i loro estratti restano da confermare; per consulente/partner le evidenze restano da validare dal responsabile. Nessuna Bozza da un processo non confermato.

## Senza file system: istruzioni personalizzate e file di conoscenza

Per i client web, e per ogni assistente senza file system, usa `gpt/instructions.md` e allega `gpt/knowledge/mag-method.md` e `gpt/knowledge/designer-protocol.md` nell'assistente che ammette questi contenuti. I file sono generati dalla stessa fonte di metodo. Il secondo file riporta `contractVersion` e `schemaHash` del contratto di design a cui la confezione è allineata, generati dalla fonte del contratto: il checker del pacchetto fallisce se non coincidono. La cartella vive solo nella Libreria «Progetti MAG/<progetto>»; carica i file del cliente dall'interfaccia della Libreria e leggili con `get_document_text`. Se il connettore non consente il caricamento, conserva e consegna il testo da caricare: non dichiararlo salvato. Con Operator/ReadOnly la proposta resta nella conversazione finché un FlowDesigner non la carica. L'autenticazione del connettore è OAuth sull'URL del profilo, come descritto sopra; questa confezione non aggiunge capacità al connettore.

## Cartella di progetto

La cartella locale `mag-<cliente>-<processo>/` corrisponde a «Progetti MAG/<progetto>» in Libreria, con le fonti nella sottocartella `fonti`. I 14 file iniziali sono:

| File | Contenuto |
|---|---|
| `mag-brief.md` | Brief, ruolo, cliente, bisogno, sponsor/responsabile come ruoli, perimetro e vincoli |
| `sources/README.md` | Fonti originali e provenienza, nessun dato personale nel progetto |
| `mag-sources.md` | Registro delle fonti con data, affidabilità, id/slug e citazioni |
| `mag-context.md` | Contesto estratto con evidenze, ipotesi e conferme |
| `mag-process-inventory.md` | Processi, fasi/stati, task, ruoli, sistemi, documenti, lacune e stato di conferma |
| `mag-interview.md` | Domande e risposte per fase, lacune aperte |
| `mag-process.md` | Scheda del processo confermato e riferimento alla mappa |
| `mag-baseline.md` | Origine, periodo, copertura, unità e ipotesi delle misure iniziali |
| `mag-opportunities.md` | Candidati, intervento scelto, criteri, spesa, verifica e decisione di passaggio |
| `flowsharp-flows.md` | Versione, stato, id, consiglio motivato e mandato Bozza/pubblicazione |
| `flowsharp-objects.md` | Id, tipo, requestId prenotata, data, ruolo e verifica degli oggetti |
| `mag-acceptance.md` | Piano delle prove, esiti dopo pubblicazione, accettazione, presa in carico e avvio |
| `mag-review.md` | Confronto prima/dopo, misura usata, capacità liberata e chiusura |
| `mag-log.md` | Diario, decisioni, limiti dichiarati e punto di ripresa |

Ogni file usa queste nove chiavi nell'ordine indicato. `connessione_mcp` è il nome della connessione, mai la chiave. `fase` ammette brief, measure, automate, grow, chiuso; `autore_ruolo` consulente, partner, cliente. Aggiorna data e fase a fine sessione.

```yaml
---
formato: flowsharp.mag-project/v1
progetto: mag-studio-esempio-paghe
cliente: Studio Esempio
connessione_mcp: studio-esempio
organizzazione_flowsharp: <nome-organizzazione>
organizzazione_id: <id>
fase: brief
ultimo_aggiornamento: 2026-11-09
autore_ruolo: partner
---
```

`flowsharp-objects.md` è il registro: cerca la riga e verifica l'esistenza via tool per id prima di creare; se registrato ma assente, segnala e chiedi, mai ricreare in silenzio. Prenota una `requestId` stabile prima della chiamata e registra gli argomenti per ripeterli identici dopo timeout. L'applicazione del Designer richiede un UUID, da conservare per quella stessa applicazione. Il replay server non si estende automaticamente a un altro utente: prima riconcilia con letture. Le azioni prive di requestId richiedono rilettura dello stato e domanda se l'esito è incerto.

La ripresa da Libreria legge tutte le pagine e cartelle, verifica le intestazioni e ricostruisce il progetto; `get_document_text` verifica i documenti noti, senza presumere che la lista restituisca i loro id interni. I binari non ricostruibili dal testo restano nell'interfaccia della Libreria. A fine fase proponi upload dei file cambiati, usando `documentId` per versionare il documento corretto. Slug `<progetto>-<file-senza-estensione>`, massimo 80 caratteri: accorcia solo il progetto. Oltre 6 MiB di byte o 8 MiB di base64 dividi o mantieni locale e dichiara il limite. Nessun dato personale o segreto, solo ruoli; i dati dei casi restano in FlowSharp.

## Limiti

Admin e FlowDesigner possono creare gli oggetti ammessi; Saving rimane lettura Admin con licenza. Operator e ReadOnly non vedono «Progetti MAG», nemmeno con una ACL: lasciano proposte locali e chiedono a un FlowDesigner di caricarle. Licenza assente (`map_costs`/`auto_tasks`), tool mancante, whitelist o chiave limitata a flussi: proposta nel file di fase, limite e responsabile dello sblocco nel diario, nessun ripiego. Il pacchetto non aggiunge tool, simulazione baseline, writer, obiettivi, scritture Saving o cancellazioni.

Il Designer resta l'unica via di scrittura dei flussi; i KPI si definiscono solo sulla nuova Bozza. Il metodo crea KPI Flow: per aggregazioni servono campi dichiarati o KPI Item già disponibili nel contesto. Se mancano, proponi la configurazione nell'interfaccia e mantieni il piano nel file; una metrica per pratica non è una sourceRef aggregabile. Nel copione il KPI è un riferimento stimato costante di 20 minuti per caso, esplicitamente dichiarato: non è una misura automatica né un beneficio ottenuto. Grow operativo richiede prima la configurazione della misura.

Il consiglio Bozza/pubblicazione motiva i cinque segnali (semplicità, effetti esterni, dati sensibili, validazione/requisiti, decisione Measure). Decide la persona e il mandato viene registrato in `flowsharp-flows.md`; con publishable negativo, requisiti aperti o Measure non decisa, Bozza obbligata. Pratiche sintetiche solo dopo Published: in Bozza `mag-acceptance.md` conserva il piano. Un cambio di stato non certifica valore; capacità liberata e risparmio di spesa restano distinti, come verifica iniziativa e Saving Challenge.

## Verifiche

Il client MCP scriptato sul trasporto HTTP reale e il finto server in memoria verificano copione, contratti e persistenza, con storage simulato e zero chiamate generative. La ripresa riusa gli stessi requestId senza nuovi oggetti o versioni; sono provati anche organizzazione errata, feature mancanti, Operator e assenza di mandato a pubblicare. Non dimostrano la qualità semantica di una conversazione generativa. Gli altri client sono **non verificati** finché non provati da FlowSharp: nessuna compatibilità commerciale è dedotta dalla presenza dei tool. Il progetto di esempio contiene solo dati inventati e segnaposto; il test produce un registro con gli id della propria istanza di prova.

## The package

The `plugins/flowsharp-mag/` package guides the **FlowSharp M.A.G. Method**, Measure. Automate. Grow. `method/` is the single method source; `skills/` holds phase instructions; `references/` holds catalog-generated tool sheets and templates; `gpt/` is the path for custom instructions and knowledge files; `examples/` contains an invented project and a script. The eight skills are: `flowsharp-mag`, `mag-brief`, `mag-ingest-context`, `mag-interview`, `mag-measure`, `mag-automate`, `mag-grow`, `mag-resume`. This does not activate a Flow Agent skill or a command in its chat.

## Installation

Quick install: `/plugin install flowsharp-mag --marketplace bizcomit/flowsharp-plugins`

There are two routes, depending on the client type.

- **Installation from the catalog** (recommended: CLI in the terminal; the plugin installed at user scope also appears in the desktop app, local sessions). The `flowsharp` catalog is at the repository root: the exact, verified commands are in the README of `plugins/flowsharp-designer/` (section «Installation from the catalog»). For M.A.G., install `flowsharp-mag@flowsharp` with the same two `--config` options (`flowsharp_base_url`, `flowsharp_mcp_key`): this also installs FlowSharp Designer, which M.A.G. depends on. Designer asks for its own values when enabled, or install it first with the same options. The key is a sensitive value, kept in the user's protected store and not in plugin files.
- **CLI and clients that load the plugin from a folder** (for example with `--plugin-dir`). Load the folder as a local plugin and install FlowSharp Designer 0.1.0 or later alongside it; the `flowsharp_base_url` and `flowsharp_mcp_key` values must be present in the user settings (an environment variable alone is no longer enough). Each plugin declares its own MCP server: with two plugins the CLI opens two separate connections to FlowSharp, with the same key and the same organization. Authentication is the MCP key in the `x-api-key` header. One installation per customer = one MCP key (`flowsharp_mcp_key`) = one organization. Address and key are set when the plugin is enabled, never in project files or chat.
- **Web clients** (a remote connector of a browser assistant). No folder is loaded and no header is sent: the valid authentication is OAuth on the MCP profile URL, `https://<host>/api/v1/mcp/<profileId>`, copied from the profile card. The skills load with the zip downloaded from the product (Settings → “Connect your AI” → “Download the plugin”); without the zip, work with the tools alone or with the `gpt/` package described below.
- **Desktop app**: use the plugin installed from the catalog at user scope (local sessions); loading from a folder is not supported. Test on the real desktop app: to be verified (Designer verification note, 2026-12-10).

Three operational warnings.

1. The OAuth consent is refused if the Admin is impersonating or has switched organization: sign in directly with your own user.
2. Regenerating or revoking the personal key deletes the user's personal keys and, in cascade, the connector authorizations tied to that key. Authorizations created on the profile URL follow the profile key instead. Do not touch the personal key during a trial.
3. To create flows the MCP profile must have «all flows». A profile limited to specific flows can only edit them.

Before working, read key capabilities and organization from the server. Compare id/name with `organizzazione_id` and `organizzazione_flowsharp` in the header. A mismatch stops all further reads and writes: wrong customer's key. If the Designer capability is denied by role or allowlist, still verify the organization, then retain a local proposal and ask a FlowDesigner to continue. A denied capability does not reveal the caller's role.

The first brief question asks whether the person is a method consultant, a FlowSharp Integration Partner or the customer user. That answer sets language and depth, never permissions. The brief has seven numbered questions with suggested answers; interviews use at most ten per round for the selected, confirmed process. Cite each source by document/block; extracted entries remain unconfirmed until validated by the process owner. Consultants/partners prepare evidence for validation. No Draft from an unconfirmed process.

## Without a file system: custom instructions and knowledge files

For web clients, and for any assistant without a file system, use `gpt/instructions.md`, attaching `gpt/knowledge/mag-method.md` and `gpt/knowledge/designer-protocol.md` in an assistant that supports them. They are generated from the same method source. The second file carries the `contractVersion` and `schemaHash` of the design contract the package is aligned with, generated from the contract source: the package checker fails if they differ. The project folder lives only in «Progetti MAG/<project>» in the Library. Upload customer files through the Library interface and read them with `get_document_text`. If the connector cannot upload, deliver the text for manual upload; do not claim it is saved. Operator/ReadOnly retain a proposal in the conversation until a FlowDesigner uploads it. The connector authenticates with OAuth on the profile URL, as described above; this package adds no connector capabilities.

## Project folder

The local `mag-<customer>-<process>/` folder maps to «Progetti MAG/<project>» in the Library, with source files under `fonti`. The initial 14 files are:

| File | Content |
|---|---|
| `mag-brief.md` | Brief, role, customer, need, sponsor/process owner as roles, scope and constraints |
| `sources/README.md` | Source files and provenance; no personal data in the project |
| `mag-sources.md` | Source register with date, reliability, id/slug and citations |
| `mag-context.md` | Extracted context with evidence, assumptions and confirmations |
| `mag-process-inventory.md` | Processes, phases/states, tasks, roles, systems, documents, gaps and confirmation status |
| `mag-interview.md` | Questions and answers by phase, open requirements |
| `mag-process.md` | Confirmed process sheet and map reference |
| `mag-baseline.md` | Origin, period, coverage, units and assumptions of the initial measures |
| `mag-opportunities.md` | Candidates, selected intervention, criteria, spending, verification and phase decision |
| `flowsharp-flows.md` | Version, status, id, reasoned advice and Draft/publication authorization |
| `flowsharp-objects.md` | Id, type, reserved requestId, date, role and object verification |
| `mag-acceptance.md` | Test plan, outcomes after publication, acceptance, operational ownership and start |
| `mag-review.md` | Before/after comparison, measure used, released capacity and closure |
| `mag-log.md` | Session log, decisions, disclosed limits and resume point |

Each file uses these nine header keys in this order. `connessione_mcp` is a connection name, never a key. Phase values are brief, measure, automate, grow, chiuso; author roles are consulente, partner, cliente. Update date and phase at each session's end.

```yaml
---
formato: flowsharp.mag-project/v1
progetto: mag-studio-esempio-paghe
cliente: Studio Esempio
connessione_mcp: studio-esempio
organizzazione_flowsharp: <nome-organizzazione>
organizzazione_id: <id>
fase: brief
ultimo_aggiornamento: 2026-11-09
autore_ruolo: partner
---
```

`flowsharp-objects.md` is the object register: check its row and verify the object's existence by id through a tool before creating. If a recorded object is missing, report it and ask; never silently recreate it. Reserve a stable `requestId` before the call, keeping arguments for identical retry after timeout. Designer application requires a UUID that is retained for that same application. Server replay does not automatically extend to another user: reconcile through reads first. Actions without requestId require a state reread and a question when the outcome remains uncertain.

Resume from the Library by reading all pages and folders, checking headers and reconstructing the project. `get_document_text` verifies known documents; do not assume listing exposes their internal ids. Binary sources that cannot be reconstructed from text remain available through the Library interface. At phase end, propose uploads of changed files, using `documentId` for a new version of the correct document. Slugs are `<project>-<filename-without-extension>`, at most 80 characters: shorten only the project. Above 6 MiB of bytes or 8 MiB of base64, split or retain locally and disclose the limit. No personal data or secrets: role names only; case data stays in FlowSharp.

## Limits

Admin and FlowDesigner can create authorized objects; Saving remains Admin-only reading with a license. Operator and ReadOnly cannot see «Progetti MAG», even with an ACL grant: retain local proposals and ask a FlowDesigner to upload. Missing `map_costs`/`auto_tasks`, tools, allowlist entries or tenant-wide key scope lead to a written phase proposal, a disclosed limit and an owner for resolving it in the log. No fallback. The package adds no tools, baseline simulation, writers, goals, Saving writes or deletion.

The Designer is the only path for writing flows; define KPIs only on the new Draft. The method creates Flow KPIs: aggregation needs declared fields or Item KPIs already present in context. If absent, propose configuration through the interface and keep the plan in the file; an item metric is not an aggregate sourceRef. The script's KPI is an explicitly declared constant estimate of 20 minutes per case. It is neither an automatic measurement nor an achieved benefit. Operational Grow requires measurement configuration first.

Draft/publication advice explains five signals: simplicity, external effects, sensitive data, validation/open requirements and the Measure decision. The person decides, recording authorization in `flowsharp-flows.md`; negative publishable, open requirements or undecided Measure require a Draft. Synthetic cases run only after Published; `mag-acceptance.md` holds a plan while in Draft. Status alone certifies no value. Released capacity differs from reduced spending; initiative verification differs from Saving Challenge calculations.

## Verification

The scripted MCP client on real HTTP transport and the in-memory simulated server verify script, contracts and persistence, with simulated storage and no generative calls. Resume uses identical requestId values without new objects or versions. Tests also cover wrong organization, missing features, Operator and no publication authorization. They do not establish semantic quality of a generative conversation. Other clients are **not verified** until tested by FlowSharp; tool availability does not imply commercial-client compatibility. Example projects contain invented data and placeholders; the test produces a register containing ids from its own test instance.
