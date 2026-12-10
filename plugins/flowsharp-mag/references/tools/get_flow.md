# get_flow

Ruolo minimo: ReadOnly. Sola lettura: sì.

Dettaglio di un flusso con tutti gli stati, task e regole di transizione. wipLimit (flusso e stato) e maxIterations (stato) sono la SORGENTE: un letterale intero ("60") o un'espressione Handlebars ("{{flow.vars.sla}}") risolta solo a runtime contro l'item. wipLimitValue/maxIterationsValue sono campi aggiuntivi: il valore numerico quando la sorgente è un letterale, null se assente o se è un'espressione (dipende dall'item, nessun valore noto a questo livello). 0 o campo assente equivalgono a "nessun limite". wipLimitStatus (flusso e stato) qualifica la sorgente del solo limite WIP: unlimited (assente o vuoto), ok (intero valido, 0 incluso), template (espressione), invalid (letterale fuori contratto: decimale, negativo, testo). Con invalid il motore tratta il limite come non risolvibile (fail-closed sulle fasi con parcheggio) e wipLimitValue è null: la sorgente NON viene corretta, va riscritta come intero o espressione. Per i ruoli Operator e ReadOnly la vista è RIDOTTA (nessuna configurazione runtime oltre i campi documentali, nessun retryPolicy, regole Eval senza condizione), come in GET /flows/:id. Le credenziali inline riconosciute (header di autenticazione, userinfo e query param di URL, JSON di body) non sono MAI restituite, a nessun ruolo: al loro posto compare __FLOWSHARP_REDACTED__ e la risposta porta redactions (quante) e un warning neutro. Per cambiare una credenziale imposta un nuovo valore: il marker non è accettato in scrittura. I flussi non leggibili dal titolare della chiave non compaiono.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | sì | Identificativo UUID del flusso da consultare. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "format": "uuid",
      "description": "Identificativo UUID del flusso da consultare."
    }
  },
  "required": [
    "flowId"
  ],
  "additionalProperties": false
}
```
