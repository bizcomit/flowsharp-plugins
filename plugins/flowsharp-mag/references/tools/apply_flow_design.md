# apply_flow_design

Ruolo minimo: FlowDesigner. Sola lettura: no.

Applica il documento ESATTO di un piano creato da preview_flow_design: nessuna rigenerazione, nessuna chiamata a provider AI. Pubblicazione e avvio di pratiche sono esclusi: il flusso resta in Bozza. Ruolo, scope e ACL sono rivalutati al momento dell'applicazione; anche policy (AI_POLICY_CHANGED se cambiata dopo l'anteprima), revisione di base (REVISION_CONFLICT se il flusso è cambiato) e scadenza (PLAN_EXPIRED). planHash deve coincidere con quello dell'anteprima (PLAN_HASH_MISMATCH). requestId (UUID scelto dal client) rende la richiesta idempotente: lo stesso requestId con lo stesso piano restituisce la STESSA risposta senza creare un secondo flusso; con un altro piano è REQUEST_ID_REUSED; un piano si applica una sola volta (PLAN_ALREADY_APPLIED, con details.appliedFlowId); più chiamate concorrenti con lo stesso requestId ricevono la stessa risposta. Effetti, registro della richiesta e audit sono un'unica transazione: se uno fallisce non resta nulla. Risposta: flowId, operation, revision, publishStatus, mapping chiavi→id (stati, task, regole), avvisi e link al Designer. Dopo l'applicazione rileggi con get_flow_design.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| planId | string | sì | Identificativo del piano restituito da preview_flow_design. |
| planHash | string | sì | planHash restituito dall'anteprima: verifica che il piano applicato sia quello mostrato. |
| requestId | string | sì | UUID scelto dal client per rendere la richiesta idempotente (stessa risposta in caso di ripetizione). |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "planId": {
      "type": "string",
      "format": "uuid",
      "description": "Identificativo del piano restituito da preview_flow_design."
    },
    "planHash": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$",
      "description": "planHash restituito dall'anteprima: verifica che il piano applicato sia quello mostrato."
    },
    "requestId": {
      "type": "string",
      "format": "uuid",
      "description": "UUID scelto dal client per rendere la richiesta idempotente (stessa risposta in caso di ripetizione)."
    }
  },
  "required": [
    "planId",
    "planHash",
    "requestId"
  ],
  "additionalProperties": false
}
```
