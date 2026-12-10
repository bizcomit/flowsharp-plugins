# get_item

Ruolo minimo: ReadOnly. Sola lettura: sì.

Include stallRecovery: the same server-calculated recovery actions, warnings and channels as REST, without case data. Include outcome e descrizione della pratica conclusa; testi riservati redatti per ogni ruolo. Nell'interfaccia FlowSharp un item si chiama «pratica» (EN «case»): stesso oggetto, stesso id. Dettaglio di un item con stato corrente, dati, task e sintesi AI asincrona. aiOverviewStatus e sempre esplicito: pending significa che la sintesi e accodata/in corso; attendi aiOverviewRetryAfterMs e richiama get_item. ready espone aiOverview e aiOverviewAt quando disponibili per il ruolo: una cache v4 resta leggibile da Operator/FlowDesigner/Admin ma viene nascosta a ReadOnly con CACHE_VERSION. Leggere la pratica non genera chiamate AI e la sola CACHE_VERSION non impone una rigenerazione; failed espone solo aiOverviewFailureReason; disabled indica che la funzione e disattivata; skipped che non e mai stata richiesta o non era prevista per lo storico item. overviewStale/overviewStaleReason segnalano quando una sintesi ready non descrive piu i fatti correnti dell'item (es. transizione, escalation SLA dopo la generazione): overviewStaleReason e uno tra SLA_ESCALATED, SLA_BREACHED, TIMEOUT_UNRESOLVED, AUTOMATION_STALLED, AWAITING_WIP, HISTORY_ADVANCED, CACHE_VERSION, LOCALE_CHANGED. origin (stesso campo pubblico della UI/REST) riassume come l'item e nato: uno tra manual, api, mcp, agent, trigger, spawn, scheduled, import — mai i dettagli interni di provenienza (attore, chiave API, evento sorgente). I task con scala espongono escalation.steps con i gradini reali System One/System Two/persona; risposte e motivazione solo se policy e sensibilità lo consentono, mai claim o diario interno. I Manual espongono skippable; gli Ask aggiungono mode, askIntent letterale, askFields con sole chiavi/optional/stato present|missing|invalid e confirmRequired, senza valori. AwaitingHuman Ask è conferma con fallback:null, distinto dal ripiego.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| itemId | string | sì | ID dell'item |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "itemId": {
      "type": "string",
      "format": "uuid",
      "description": "ID dell'item"
    }
  },
  "required": [
    "itemId"
  ],
  "additionalProperties": false
}
```
