# FlowSharp Designer — protocollo allegato

## Contratto di design della confezione

contractVersion: 1
schemaHash: 2e14d4dec34f5f075c78bb5f340311e594c4fc8cdbde10daae5468707f06efe3

Valori generati dalla fonte del contratto di design. Dove i passi sotto dicono «del PLUGIN», usa questi valori. Confrontali con quelli di get_design_capabilities: se differiscono non scrivere, dichiara il limite.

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
