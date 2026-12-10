---
name: edit-flow
description: Modifica un flusso FlowSharp esistente con un intervento circoscritto (per esempio cambiare gli output attesi dei task), preservando i campi estranei e i valori protetti e mostrando il diff. Usalo quando l'utente chiede di cambiare, aggiungere o togliere qualcosa in un flusso già presente.
version: 0.2.0
---

# Modificare un flusso esistente

Prerequisito: passo 0 di `flowsharp-designer`. Metodo: `${CLAUDE_PLUGIN_ROOT}/method/protocol.md`; errori: `${CLAUDE_PLUGIN_ROOT}/method/errors.md`.

## Passi

1. **Individua il flusso.** Se l'utente non dà l'id, usa `list_flows` (solo lettura, dentro il perimetro della chiave) e conferma con lui quale. `FLOW_NOT_FOUND` significa inesistente O non accessibile: non provare altri id.
2. **Leggi il design.** `get_flow_design` con `flowId`. Annota `flow.revision` (sarà la `baseRevision`), `flow.publishStatus`, `operationHint`, `protectedFields`, `omittedFields`, `notPersistedFields`.
   - Bozza → si modifica sul posto (`update_draft`).
   - Pubblicato (`operationHint: fork`) → la stessa anteprima crea una **nuova versione Bozza** (fork, id nuovi): dillo all'utente prima di procedere.
   - Unpublished (`publish`), Archived (`restore`) o Disabled (`enable`) → non modificabile da qui (`FLOW_NOT_DRAFT` in anteprima): spiega che il passo successivo è quello indicato da `operationHint` (ripubblicare, ripristinare, riattivare) e che si fa in FlowSharp.
3. **Scegli la forma dell'intervento.**
   - **Patch tipizzata** (`format: "patch"`) per modifiche mirate e SEMPRE se `protectedFields` non è vuoto: operazioni `set_flow_field`, `set_status_field`, `set_task_field`, `set_task_config` (con `key`), `remove_task_config`. Il server applica la patch al design corrente e conserva i valori protetti.
   - `FlowDesignPayload` completo solo quando riscrivi molto e `protectedFields` è vuoto. La lettura redatta non si rispedisce mai com'è se ci sono campi protetti.
   - Esempio PLG03 — cambiare gli output attesi: una `set_task_config` per task con `key: "expectedOutput"`. Vedi `${CLAUDE_PLUGIN_ROOT}/examples/edit-expected-output.patch.json`.
4. **Intervento circoscritto.** Cambia solo ciò che l'utente ha chiesto: non toccare configurazioni, riferimenti, id o altri task. Mantieni gli id esistenti.
5. **Valida.** `validate_flow_design` con `flowId`, `baseRevision`, `expectedContract`, `format`, `operations`/`document`. Per un pubblicato la validazione valuta il documento come anteprima di fork (`operation: fork`, `operationHint: fork`); per un Unpublished valuta i gate del fork con `publishable.reason: TARGET_NOT_PUBLISHED` e `operationHint: publish`. Su una Bozza esistente il server limita la validazione a 10 al minuto per chiave (`DESIGN_VALIDATION_RATE_LIMITED`): validare una volta, poi passare all'anteprima.
6. **Anteprima.** `preview_flow_design` con `flowId` e `baseRevision`. Il `diff` indica scope, tipo di cambiamento, percorso e chiavi di configurazione cambiate (mai i valori): verifica che contenga SOLO le modifiche richieste. Se compare altro, ferma e correggi.
7. Passa a `review-and-save`.

## Regole

- Un `REVISION_CONFLICT` non si forza: rileggi, ricalcola, nuova anteprima.
- Se la modifica richiede campi non persistiti o di writer dedicato, dichiaralo e non salvare un successo parziale in silenzio.
- Non rigenerare il flusso con altri strumenti di generazione.

Non usare `ai_generate_flow` come ripiego.
