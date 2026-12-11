# FlowSharp Designer — plugin per agenti esterni / plugin for external agents

Versione del plugin / plugin version: **0.2.0**.
Contratto di design dichiarato / declared design contract: vedi `references/contract.json` (`contractVersion`, `schemaHash`).

---

## Italiano

### Che cos'è

Un pacchetto di skill e reference che guida un agente esterno compatibile con MCP a **progettare e modificare flussi FlowSharp** usando i tool di design del server MCP FlowSharp esistente: legge contratto e contesto, valida, mostra l'anteprima con il diff e applica **esattamente** il design prodotto, poi lo rilegge. Il server non fa una seconda generazione AI: il lavoro creativo lo fa l'agente.

Il pacchetto **non** contiene un server, **non** aggiunge permessi e **non** contiene credenziali. Estende il connettore MCP esistente (stesso server): la chiave MCP per CLI e client che caricano la cartella, OAuth sull'URL del profilo per i client web.

### Contenuto

| Percorso | Cosa |
|---|---|
| `.claude-plugin/plugin.json` | Manifest del plugin |
| `.mcp.json` | Connessione al server MCP FlowSharp con segnaposto |
| `skills/` | `flowsharp-designer` (instradamento), `understand-process`, `design-flow`, `edit-flow`, `validate-and-repair`, `review-and-save` |
| `method/` | Metodo comune scritto a mano: protocollo, codici d'errore, forma delle domande |
| `references/` | Reference **generate** dal contratto di design (non modificare a mano) |
| `examples/` | Documenti di esempio sintetici |

### Installazione

Le vie sono due, a seconda del tipo di client.

- **Installazione da catalogo** (consigliata: Claude Code da terminale; il plugin installato in ambito utente compare anche nell'app desktop, nelle sessioni locali): chiave MCP nell'header `x-api-key`, chiesta una sola volta all'attivazione del plugin. Passi in «Installazione da catalogo» qui sotto.
- **CLI che carica il plugin da cartella** (`--plugin-dir`): stessa chiave MCP, ma i valori vanno già presenti nelle impostazioni dell'utente (vedi sotto).
- **Client web** (connettore remoto di un assistente nel browser): nessuna cartella e nessun header. L'autenticazione valida è OAuth sull'URL del profilo MCP, `https://<host>/api/v1/mcp/<profileId>`, che si copia dalla card del profilo. Le skill di questo pacchetto si caricano nei client web con lo zip scaricato dal prodotto (Impostazioni → «Collega la tua AI» → «Scarica il plugin»); senza lo zip si lavora con i soli tool, oppure con la confezione `gpt/` del pacchetto M.A.G.
- **App desktop**: usa il plugin installato dal catalogo in ambito utente (sessioni locali). Il caricamento da cartella non è supportato. Prova sull'app desktop vera: da verificare (vedi la nota di verifica in fondo).

#### Installazione da catalogo

1. Crea una chiave MCP in FlowSharp con ruolo **FlowDesigner** (o Admin) e i tool di design consentiti. Non incollarla in chat né in file del pacchetto.
2. Aggiungi il catalogo (dal repository pubblico dei plugin o da una cartella che ti è stata consegnata; sostituisci il percorso con la cartella che contiene `.claude-plugin/marketplace.json`):
   `claude plugin marketplace add <percorso-del-catalogo>`
3. Installa il plugin, indicando indirizzo e chiave (senza barra finale dopo l'indirizzo):
   `claude plugin install flowsharp-designer@flowsharp --config flowsharp_base_url=https://<host> --config flowsharp_mcp_key=<chiave>`
   Se non passi `--config`, i valori vengono chiesti all'attivazione. Il valore della chiave è sensibile: non finisce nei file del plugin né in `settings.json`, ma nell'archivio protetto dell'utente (su Linux il file `~/.claude/.credentials.json`, sul Mac il portachiavi).
4. Verifica: `claude mcp list` mostra il server `plugin:flowsharp-designer:flowsharp` con l'indirizzo scelto seguito da `/api/v1/mcp`; poi chiedi all'agente `get_design_capabilities`.

Un solo plugin per volta richiede i propri valori: se installi anche M.A.G. (che dipende dal Designer) e passi `--config` soltanto per uno dei due, l'altro li chiede all'attivazione.

Per i client a cartella (`--plugin-dir`) il plugin legge gli stessi valori dalle impostazioni; la sola variabile d'ambiente non basta più. Passi:

1. Copia la cartella `plugins/flowsharp-designer/` dal repository dei plugin (o dalla cartella che ti è stata consegnata) in una posizione locale.
2. Crea una chiave MCP in FlowSharp con ruolo **FlowDesigner** (o Admin) e i tool di design consentiti, e impostala nelle impostazioni dell'utente con le due opzioni del plugin: `flowsharp_base_url` (indirizzo del tuo FlowSharp, per esempio `https://<host>`, senza barra finale) e `flowsharp_mcp_key` (la chiave MCP, inviata nell'header `x-api-key`). Non incollarla in chat né in file del pacchetto.
3. Carica il plugin nell'agente come plugin locale (per Claude Code: `claude --plugin-dir <percorso>/flowsharp-designer`).
4. Verifica la connessione: chiedi all'agente di eseguire `get_design_capabilities`. Il risultato deve elencare i tool di design disponibili per la tua chiave e il contratto del server.

Tre avvertenze operative.

1. Il consenso OAuth viene rifiutato se l'Admin è in impersonazione o ha cambiato organizzazione: accedi con il tuo utente, in login diretto.
2. Rigenerare o revocare la chiave personale elimina le chiavi personali dell'utente e, a cascata, le autorizzazioni dei connettori collegate a quella chiave. Le autorizzazioni create sull'URL del profilo seguono invece la chiave del profilo.
3. Per creare flussi il profilo (o la chiave) deve avere «tutti i flussi»: con flussi specifici si possono solo modificare.

### Come funziona e limiti

- Prima di lavorare la skill principale confronta `contractVersion` e `schemaHash` del plugin con quelli del server: **se differiscono non si scrive** (nessuna conversione).
- Si scrive solo se il server offre `preview_flow_design` e `apply_flow_design` alla tua chiave; altrimenti l'agente può validare e preparare il documento ma lo dichiara come limite.
- Il flusso resta in **Bozza**: pubblicazione e avvio di pratiche sono azioni separate.
- Per creare flussi serve una chiave non limitata a flussi specifici; per modificarne basta il livello di scrittura sul flusso.
- Il testo della policy aziendale arriva all'agente solo se l'amministratore ha acceso «Condividi la policy con gli agenti esterni autorizzati»; altrimenti l'agente non può dichiarare conformità.
- Limiti: documento 1 MiB, patch 50 operazioni, piano valido 30 minuti, 50 piani vivi per chiave.
- Il pacchetto non verifica da solo che un client supporti MCP o le skill: la disponibilità dei tool si legge dal server (`get_design_capabilities`).

---

## English

### What it is

A package of skills and references that guides an MCP-compatible external agent to **design and edit FlowSharp flows** with the design tools of the existing FlowSharp MCP server: it reads contract and context, validates, shows a preview with the diff, applies **exactly** the design it produced, and reads it back. The server performs no second AI generation: the creative work is the agent's.

The package contains **no** server, adds **no** permissions and holds **no** credentials. It extends the existing MCP connector (same server): the MCP key for CLI and folder-loading clients, OAuth on the profile URL for web clients.

### Contents

| Path | What |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.mcp.json` | Connection to the FlowSharp MCP server with placeholders |
| `skills/` | `flowsharp-designer` (router), `understand-process`, `design-flow`, `edit-flow`, `validate-and-repair`, `review-and-save` |
| `method/` | Hand-written shared method: protocol, error codes, question format |
| `references/` | References **generated** from the design contract (do not edit by hand) |
| `examples/` | Synthetic sample documents |

### Installation

There are two routes, depending on the client type.

- **CLI and clients that load the plugin from a folder**: MCP key in the `x-api-key` header, as in the steps below.
- **Web clients** (a remote connector of a browser assistant): no folder and no header. The valid authentication is OAuth on the MCP profile URL, `https://<host>/api/v1/mcp/<profileId>`, copied from the profile card. This package's skills load in web clients with the zip downloaded from the product (Settings → “Connect your AI” → “Download the plugin”); without the zip, work with the tools alone, or with the `gpt/` package of the M.A.G. package.
- **Desktop app**: use the plugin installed from the catalog at user scope (local sessions). Loading from a folder is not supported. Test on the real desktop app: to be verified (see the verification note at the end).

#### Installation from the catalog

1. Create an MCP key in FlowSharp with the **FlowDesigner** (or Admin) role and the design tools allowed. Never paste it in chat or into package files.
2. Add the catalog (from the public plugins repository or from a folder you were given; replace the path with the folder that contains `.claude-plugin/marketplace.json`):
   `claude plugin marketplace add <catalog-path>`
3. Install the plugin, giving address and key (no trailing slash after the address):
   `claude plugin install flowsharp-designer@flowsharp --config flowsharp_base_url=https://<host> --config flowsharp_mcp_key=<key>`
   Without `--config` the values are asked for when the plugin is enabled. The key is a sensitive value: it is not stored in plugin files or in `settings.json` but in the user's protected store (on Linux the `~/.claude/.credentials.json` file, on the Mac the keychain).
4. Check: `claude mcp list` shows the `plugin:flowsharp-designer:flowsharp` server with the chosen address followed by `/api/v1/mcp`; then ask the agent for `get_design_capabilities`.

Each plugin asks for its own values: if you also install M.A.G. (which depends on Designer) and pass `--config` for only one of the two, the other asks when it is enabled.

For clients that load a folder (`--plugin-dir`) the plugin reads the same values from the user settings; an environment variable alone is no longer enough. Steps:

1. Copy the `plugins/flowsharp-designer/` folder from the plugins repository (or the folder you were given) to a local location.
2. Create an MCP key in FlowSharp with the **FlowDesigner** (or Admin) role and the design tools allowed, and set it in the user settings with the plugin's two options: `flowsharp_base_url` (your FlowSharp address, for example `https://<host>`, no trailing slash) and `flowsharp_mcp_key` (the MCP key, sent in the `x-api-key` header). Never paste it in chat or into package files.
3. Load the plugin in the agent as a local plugin (Claude Code: `claude --plugin-dir <path>/flowsharp-designer`).
4. Check the connection: ask the agent to run `get_design_capabilities`. It must list the design tools available to your key and the server contract.

Three operational warnings.

1. The OAuth consent is refused if the Admin is impersonating or has switched organization: sign in directly with your own user.
2. Regenerating or revoking the personal key deletes the user's personal keys and, in cascade, the connector authorizations tied to that key. Authorizations created on the profile URL follow the profile key instead.
3. To create flows the profile (or key) must have «all flows»: with specific flows you can only edit them.

### How it works and limits

- Before working, the main skill compares the plugin's `contractVersion` and `schemaHash` with the server's: **if they differ nothing is written** (no conversion).
- Writing happens only if the server offers `preview_flow_design` and `apply_flow_design` to your key; otherwise the agent can validate and prepare the document but declares the limit.
- The flow stays a **Draft**: publishing and starting cases are separate actions.
- Creating flows needs a key not restricted to specific flows; editing needs write level on the flow.
- The company policy text reaches the agent only if an administrator turned on "Share the policy with authorized external agents"; otherwise the agent cannot claim compliance.
- Limits: document 1 MiB, patch 50 operations, plan valid 30 minutes, 50 live plans per key.
- The package does not by itself verify that a client supports MCP or skills: tool availability is read from the server (`get_design_capabilities`).

## Verifiche / Verification

IT — Al 06/11/2026 (plugin 0.1.0, contratto 1), il CLI 2.1.312 valida il pacchetto e ne carica l’inventario: sei skill e un server MCP. Questa prova locale non verifica la connessione o una conversazione generativa. Il client MCP scriptato esercita il trasporto reale con design sintetici registrati; non è un giudice della qualità di un modello. Connettore web e client desktop restano non verificati. La policy assente (`status: none`) non equivale a conformità verificata; un link relativo va aperto dalla base configurata.

EN — As of 2026-11-06 (plugin 0.1.0, contract 1), CLI 2.1.312 validates the package and loads its inventory: six skills and one MCP server. This local check does not verify connection or a generative conversation. The scripted MCP client exercises real transport with recorded synthetic designs; it does not judge model quality. Web connector and desktop client remain unverified. An absent policy (`status: none`) is not verified compliance; open relative links from the configured installation base.

IT — 10/12/2026 (plugin 0.2.0, CLI 2.1.325, HOME isolata, server locale finto): `claude plugin validate` passa per i due plugin e per il catalogo; `marketplace add` da cartella, `install flowsharp-mag@flowsharp` (installa anche la dipendenza Designer) e `list` riescono; `${user_config.…}` viene risolto sia nell'indirizzo sia nell'header, e la richiesta arriva all'indirizzo scelto con l'header `x-api-key` presente. Con `--plugin-dir` e nessun valore configurato il server MCP non compare; con i valori nelle impostazioni compare. Da verificare: la prova sull'app desktop vera (su macOS), la richiesta dei valori in interattivo e la conversazione con un server FlowSharp reale.

EN — 2026-12-10 (plugin 0.2.0, CLI 2.1.325, isolated HOME, fake local server): `claude plugin validate` passes for both plugins and the catalog; `marketplace add` from a folder, `install flowsharp-mag@flowsharp` (which also installs the Designer dependency) and `list` succeed; `${user_config.…}` is resolved in both the address and the header, and the request reaches the chosen address with the `x-api-key` header present. With `--plugin-dir` and no configured values the MCP server does not appear; with the values in settings it does. To be verified: the test on the real desktop app (on macOS), the interactive prompt for the values, and a conversation with a real FlowSharp server.

Distribuzione e termini d'uso sono definiti da BizCom.IT S.r.l. / Distribution and terms of use are defined by BizCom.IT S.r.l.
