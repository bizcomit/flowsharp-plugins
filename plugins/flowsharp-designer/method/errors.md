# Codici d'errore dei tool di design e comportamento dell'agente

Leggi il `code` del JSON e anche `saveable.errors[].code`: un esito di validate può avere `saveable.ok: false` senza errore di trasporto. Una diagnostica annidata non diventa un codice top-level. Se il gateway non offre il tool e non restituisce un codice, dichiara il limite senza inventarlo. Un errore di `apply_flow_design` NON consuma il piano, salvo dove indicato. Mai ritentare in cieco.

## Contratto, trasporto e permessi

| Codice | Significato | Cosa fa l'agente |
|---|---|---|
| `DESIGN_CONTRACT_MISMATCH` | Il contratto del server differisce da quello dichiarato dal client | Nessuna scrittura né conversione. Riporta `expected` e `current`; plugin da aggiornare o server da riallineare. Azione `stop_contract`. |
| `DESIGN_CONTRACT_SECTION_UNKNOWN` | Sezione inesistente | Usa uno degli id in `availableSections`. Azione `choose_section`. |
| `DESIGN_CONTRACT_SECTION_TOO_LARGE` | Una pagina supera il tetto | Riduci `limit`. Azione `reduce_page`. |
| `DESIGN_TOOL_UNAVAILABLE_ON_TRANSPORT` | Il trasporto non ha l'adapter del tool | Limite dichiarato: fermati (vedi protocollo). Azione `declare_limit`. |
| `TOOL_NOT_ALLOWED` | Tool non consentito dalla chiave | Di' quale tool manca; non aggirare. Azione `request_permission`. |
| `FLOW_NOT_FOUND` | Flusso inesistente O fuori dal perimetro della chiave (indistinguibili) | Verifica con l'utente l'id; non provare altri id a caso. Azione `ask_identifier`. |
| `FLOW_SCOPE_RESTRICTED` | Chiave limitata a flussi specifici (es. creazione) | Spiega: serve una chiave non limitata a flussi specifici per creare (la sola ACL di categoria non lo impedisce: si crea in una categoria con `manage` o senza categoria). Azione `request_permission`. |
| `CATEGORY_ACL_DENIED` | Livello insufficiente sulla categoria (scrittura: serve `manage`; creazione: `manage` sulla categoria scelta) | Spiega il permesso mancante, indica le categorie elencate nel messaggio in cui si può creare oppure chiedi all'amministratore. Azione `request_permission`. |
| `FLOW_IS_SYSTEM` | Flusso di sistema | Non modificabile da qui. Azione `stop_system_flow`. |
| `AGENT_POLICY_UNAVAILABLE` (409) | Policy non risolvibile al momento | Rileggi `get_design_context`, poi riprova l’anteprima più tardi; non dichiarare conformità. Azione `wait_policy`. |

## Documento e validazione

| Codice | Significato | Cosa fa l'agente |
|---|---|---|
| `INVALID_ARGUMENT` | Argomento mancante o malformato | Correggi la chiamata. Azione `repair_arguments`. |
| `DESIGN_DOCUMENT_TOO_LARGE` | Documento oltre 1 MiB | Dividi il lavoro in più interventi (patch). Azione `split_patch`. |
| `DESIGN_NOT_SAVEABLE` (422) | `saveable.errors` bloccano il salvataggio: nessun piano creato | Esegui `validate-and-repair`: correzioni motivate, massimo tre giri, poi chiedi all'utente. Azione `bounded_repair`. |
| `DESIGN_FIELD_NOT_PERSISTED` | Campo accettato dallo schema ma non persistito | Toglilo dal documento SOLO dichiarandolo all'utente. Azione `declare_field_limit`. |
| `DESIGN_FIELD_DEDICATED_WRITER` | Campo di un writer dedicato | Di' quale operazione lo scrive; non è parte di questo salvataggio. Azione `declare_field_limit`. |
| `FLOW_NAME_INVALID` | Nome del nuovo flusso non valido | Proponi un nome valido. Azione `repair_name`. |
| `SCHEDULED_EVENT_REQUIRES_SCHEDULE` (422) | Un evento `Scheduled` nuovo del documento non porta il blocco `schedule` | Aggiungi `eventDefs[].schedule` con `cronExpression` e `catchUpPolicy` espliciti, chiedendo all'utente cadenza e politica se mancano; la pianificazione nasce disattivata. Azione `add_schedule_block`. |
| `SCHEDULE_FIELD_NOT_ALLOWED_IN_DESIGN` (422) | `schedule` contiene `scriptSource` o `enabled` | Togli i due campi e dichiara all'utente che il filtro script e l'attivazione si fanno solo nell'interfaccia di FlowSharp. Azione `drop_schedule_field`. |
| `FLOW_NOT_DRAFT` | Bersaglio non Bozza (in validazione solo Archived/Disabled; in anteprima anche Unpublished) | Per un pubblicato usa `preview_flow_design` (fork); per Unpublished/Archived/Disabled spiega che non è modificabile da qui e cita `operationHint` (ripubblica, ripristina, riattiva in FlowSharp). Azione `explicit_fork`. |
| `DESIGN_VALIDATION_RATE_LIMITED` (429) | Oltre 10 validazioni al minuto su Bozze esistenti per questa chiave (la validazione prende lock sulla Bozza) | Attendi `retryAfterSeconds`; valida una volta sola e passa all'anteprima. Azione `wait_rate_limit`. |
| `FLOW_DRAFT_ALREADY_EXISTS` | La famiglia ha già una Bozza | Lavora sulla Bozza esistente (leggila con `get_flow_design`). Azione `read_existing_draft`. |
| `TEMPLATE_SECRET_VARIABLE_UNSUPPORTED`, `INVALID_EMBED_URL` e altri codici del writer | Il writer rifiuta un valore | Correggi il valore indicato nel messaggio; mai inserire un segreto per aggirare. Azione `repair_writer_value`. |

## Piano, applicazione e concorrenza

| Codice | Significato | Cosa fa l'agente |
|---|---|---|
| `PLAN_NOT_FOUND` (404) | Piano inesistente o di un'altra chiave | Rifai l'anteprima. Azione `refresh_preview`. |
| `PLAN_EXPIRED` (410) | Oltre i 30 minuti | Nuova anteprima, nuovo diff, nuovo mandato. Azione `refresh_preview`. |
| `PLAN_HASH_MISMATCH` (409) | `planHash` diverso da quello del piano | Usa il `planHash` esatto della risposta dell'anteprima; se persiste rifai l'anteprima. Azione `use_exact_hash`. |
| `PLAN_ALREADY_APPLIED` (409) | Piano già applicato (con altro requestId); `details.appliedFlowId` indica il flusso | Rileggi con `get_flow_design` usando `details.appliedFlowId`. Per una creazione con risposta perduta, ripeti il requestId originale se noto; altrimenti dichiara il risultato non recuperato e chiedi al responsabile di individuare la Bozza. Non inventare un id e non creare un altro flusso. Azione `recover_result`. |
| `REQUEST_ID_REUSED` (409) | Stesso `requestId` con altro piano | Genera un nuovo UUID per un nuovo piano. Azione `new_request_id`. |
| `REVISION_CONFLICT` (409) | Il flusso è cambiato dopo l'anteprima (`writerCode` originale) | Rileggi (`get_flow_design`), ricalcola la modifica sulla nuova revisione, nuova anteprima e nuovo mandato. Mai forzare. Azione `rebase_proposal`. |
| `AI_POLICY_CHANGED` (409) | La policy è cambiata dopo l'anteprima | Rileggi `get_design_context`, rivedi il design, nuova anteprima. Azione `refresh_policy`. |
| `PLAN_LIMIT_REACHED` (429) | 50 piani vivi per chiave | Elenca i piani con `list_design_plans` e annulla quelli superflui con `cancel_design_plan`, oppure attendi la scadenza; non aggirare il tetto con un’altra chiave e non alterare il design. Azione `wait_expiry`. |
| `PLAN_UNREADABLE` (409) | Il documento del piano non è più leggibile sul server (cifratura a riposo) | Rifai l'anteprima: il piano non si può applicare. Azione `refresh_preview`. |

`PLAN_EXPIRED`, `REVISION_CONFLICT` e `AI_POLICY_CHANGED` richiedono SEMPRE una nuova anteprima e un nuovo diff mostrato all'utente.

## Decisioni verificabili e casi senza errore

`error-actions.json` collega ogni codice tabellato a un identificatore di azione e alle letture/validazioni successive. Non è un esecutore: le mosse richiedono sempre il contesto e il mandato indicati qui. Le tre azioni generative/alternative elencate sono **vietate come ripiego**. Un codice ignoto si dichiara e ferma la scrittura, senza retry cieco.

- Policy `status: none`: nessuna policy configurata, **non** conformità verificata. Dichiara l'assenza, non inventare il testo o una policyRef.
- Policy presente ma `shareExternal: false`, testo nullo o non disponibile: il contenuto non è stato letto; dichiara il limite, nessuna conformità.
- Adapter mancante nel manifest: consegna il limite e, se utile, un documento consultivo; nessuna applicazione e nessun ripiego generativo.
- `PLAN_HASH_MISMATCH`: se il valore digitato era diverso, usa quello esatto del piano già mostrato; se coincide già o il difetto persiste, nuova anteprima/diff. Non modificare il documento per far combaciare un hash.
- `REQUEST_ID_REUSED`: UUID nuovo solo per il piano nuovo già verificato; timeout sulla stessa operazione conserva il requestId originale.
- Permessi revocati: fermati e dichiara il limite; non cercare una chiave più potente né un altro canale.

Non usare `ai_generate_flow` come ripiego.
