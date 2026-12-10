# Protocollo di progettazione FlowSharp Designer (condiviso da tutte le skill)

Questo file è il metodo comune. Non duplica schema, campi o policy: quelli si leggono dal server (`get_design_contract`, `get_design_context`) e, offline, da `${CLAUDE_PLUGIN_ROOT}/references/`.

## Versione del plugin e del contratto

Il plugin dichiara il contratto con cui è stato verificato in `${CLAUDE_PLUGIN_ROOT}/references/contract.json`: `contractVersion` e `schemaHash`. Il server dichiara il proprio in `get_design_capabilities` (`contract.contractVersion`, `contract.schemaHash`). La compatibilità richiesta è **esatta**: se i due valori differiscono NON si scrive, non si converte e non si «adatta» il documento; si spiega la differenza all'utente e ci si ferma al limite (vedi «Limiti dichiarati»).

## Sequenza canonica (non saltare passi, non riordinarli)

1. `get_design_capabilities` — confronta contratto, controlla `operations.*.available`, `formats.write`, `key.role`, `key.canCreateFlows`, `policy.shareWithExternalAgents`, `limits`.
2. `get_design_contract` — solo le sezioni utili al lavoro (passa `contractVersion` e `schemaHash` del PLUGIN; paginazione `offset`/`limit`). Sezioni tipiche: `phases`, `tasks`, `task_config.<Tipo>.<modo>`, `rules`, `references`.
3. `get_design_context` — i riferimenti reali (`users`, `roles`, `ai_providers`, `connectors`, `events`, `subflows`) e, se il tenant la condivide, la `policy`. Usa SOLO id e nomi restituiti qui: mai inventare riferimenti.
4. `get_flow_design` — solo se il flusso esiste. Annota `flow.revision`, `protectedFields`, `omittedFields`, `notPersistedFields`, `operationHint` (`update_draft` Bozza; `fork` Pubblicato; `publish` Unpublished; `restore` Archived; `enable` Disabled). La lettura è registrata nell'audit (`flow.design.read`).
5. `validate_flow_design` — nessuna scrittura. Leggi `saveable` (si può salvare in Bozza?) e `publishable` (separata: una Bozza con avvisi si salva comunque; se negativa `publishable.defects[]` elenca TUTTI i difetti bloccanti e `errors[0]` il primo), `normalizations`, `openRequirements`, `missingCapabilities`.
6. `preview_flow_design` — crea un piano sul server (non tocca i flussi). Mostra all'utente `diff`, `normalizations`, `openRequirements`, `missingCapabilities`, `effects`, `expiresAt`.
7. Mandato dell'utente sul piano mostrato (vedi `review-and-save`).
8. `apply_flow_design` con `planId`, `planHash` e un `requestId` UUID nuovo. Ripeti LO STESSO `requestId` solo per ripetere LA STESSA applicazione.
9. `get_flow_design` di rilettura: confronta il persistito con ciò che hai proposto (nomi, codici, fasi, task, `config.expectedOutput`).
10. Restituisci `designerLink` e `mapping`. Se il link è relativo, indica che va aperto dalla base dell’installazione configurata (l'indirizzo chiesto all'attivazione del plugin), senza inventare un host; conserva il flowId. Pubblicazione e avvio di pratiche restano azioni separate: il flusso resta in **Bozza**.

## Regole che non cambiano mai

- Non usare `create_flow` + riempimento come ripiego, né `import_solution`, al posto di questa sequenza. Se un tool di design manca o il contratto è incompatibile si dichiara il limite. Nessuna seconda generazione AI interna: il lavoro creativo lo fa l’agente, il server valida, mostra il diff e scrive.
- Non usare `ai_generate_flow` come ripiego.
- **Indica sempre `sortOrder` di ogni fase** (0, 1, 2…): se omesso il server assegna la posizione nell'array (0, 1, 2…) e non riordina chi lo dichiara; indicalo comunque, così l'ordine voluto è esplicito.
- **Valori protetti**: se `protectedFields` non è vuoto, la lettura NON è un input di aggiornamento. Modifica con `format: "patch"` (operazioni `set_flow_field`, `set_status_field`, `set_task_field`, `set_task_config`, `remove_task_config`): il valore resta sul server. Un marker di redazione non è mai un valore da scrivere.
- **Campi non persistiti** (`stickyNotes`, `statuses[].positionX/positionY`, `wipReleasePolicy`) e **campi di writer dedicato** (categoria, schema dati, form del flusso, variabili, KPI, viste…): il server li rifiuta (`DESIGN_FIELD_NOT_PERSISTED`, `DESIGN_FIELD_DEDICATED_WRITER`). Non rimuoverli di nascosto: di' all'utente che non si possono scrivere da qui e quale operazione/rotta li scrive.
- **Capacità mancanti**: se il processo richiede qualcosa che FlowSharp non offre (connettore assente, automazione non disponibile), registrala come requisito aperto / lavoro manuale esplicito. Mai uno Script o un Webhook vuoti o finti per «coprire» la mancanza.
- **Un piano = un flusso.** Un flusso pubblicato non si modifica sul posto: la stessa anteprima produce un **fork** (nuova versione Bozza con id nuovi: usa `mapping`).
- **Policy**: verifica sia il consenso del manifest `policy.shareWithExternalAgents` sia lo stato e il testo della risposta (`status`, `shareExternal`). Con `status: none` dichiara «nessuna policy configurata», non conformità verificata e non inventare una policyRef. Se il consenso è falso, `get_design_context` non restituisce il testo: dichiaralo come limite («non ho potuto leggere le regole aziendali»), non affermare conformità alla policy. Un hash non è la lettura della regola.
- **Segreti**: non chiedere né scrivere chiavi, token o credenziali in chat; non copiarle nel documento. Una credenziale inline entra solo come l'utente la configura in FlowSharp.
- **Tenant e permessi** vengono dalla chiave MCP, mai dal documento. Risorse fuori dal perimetro della chiave risultano inesistenti (`FLOW_NOT_FOUND`): non insistere e non aggirare.

## Fasi Loop ed esito

Usa `isLoop` anche su una fase iniziale o finale quando il lavoro si ripete per ogni elemento. Proponi una sola `loopConfig.collection` per percorso della lista, ricavato dai dati dichiarati; chiedi il percorso se manca. Assegna un codice stabile alla fase e ai task; nei titoli delle istanze usa `{{iteration.element.codice}}` quando serve. Le finali possono configurare `outcomeTemplate` e `outcomeDescriptionTemplate`. Per un Loop non finale, `duringLoop` vale solo su regole non predefinite: usa `_loops.<fase>.summary` nelle condizioni JSON e `loops['fase']` in JavaScript, mai `loops` nei campi AI. Non proporre la chiusura anticipata della finale in automatico e conserva le condizioni già configurate. Controlla le reference del contratto prima di validare la proposta.

## Limiti numerici (dal manifest, verifica `limits`)

Documento 1 MiB; patch 50 operazioni; contratto 20 campi per pagina (max 50); contesto 50 elementi per tipo (max 100); piano valido 30 minuti; 50 piani vivi per chiave (`list_design_plans`, `cancel_design_plan`); validazione di una Bozza esistente 10 al minuto per chiave.

## Limiti dichiarati — cosa dire e dove fermarsi

| Situazione | Cosa fare |
|---|---|
| `get_design_capabilities` assente dal manifest (server senza i tool di design) | Dichiara: «questo server non offre i tool di design». Puoi preparare un documento portabile (`flowsharp.flow/v2`) per l'import fatto da una persona; NON dichiarare di aver salvato nulla. |
| `contract` del server ≠ `contract.json` del plugin (`DESIGN_CONTRACT_MISMATCH`) | Nessuna scrittura. Riporta le due versioni/hash, di' che il plugin va aggiornato o il server riallineato. Le reference del plugin non si usano per scrivere. |
| `operations.preview` o `operations.apply` non disponibili (`ADAPTER_MISSING_ON_THIS_TRANSPORT`, `NOT_ALLOWED_FOR_THIS_KEY`) | Fermati dopo `validate_flow_design`: consegna il documento validato e di' che il salvataggio richiede una chiave/trasporto con quei tool. |
| `key.canCreateFlows` falso | Puoi solo modificare i flussi dell'elenco. Per crearne uno serve una chiave non limitata (amministratore). |
| Ruolo della chiave sotto FlowDesigner | I tool di design non sono offerti. |

## Gestione dei codici d'errore

Vedi `${CLAUDE_PLUGIN_ROOT}/method/errors.md` (tabella completa: cosa significa e cosa fa l'agente).

## Domande all'utente

Il client potrebbe non avere un'interfaccia di domande: usa sempre elenchi **numerati** con una risposta suggerita (`1) … [suggerito: …]`), massimo sette domande per giro, e continua con la risposta suggerita se l'utente dice «procedi». Vedi `${CLAUDE_PLUGIN_ROOT}/method/questions.md`.
