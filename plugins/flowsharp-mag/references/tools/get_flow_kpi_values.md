# get_flow_kpi_values

Ruolo minimo: ReadOnly. Sola lettura: sì.

Legge aggregati KPI con le stesse redazioni della REST; nessun dato di singola pratica. Ogni KPI aggregato porta coverage: pratiche con e senza valore, motivo (aperta, non calcolata, senza valore) e ultimo aggiornamento.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | sì | ID della versione del flusso, soggetta a visibilità e scope della chiave. |
| days | string | no | Numero di giorni, parsing e codici come query REST. |
| from | string | no | Inizio intervallo, come REST. |
| to | string | no | Fine intervallo, come REST. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "description": "ID della versione del flusso, soggetta a visibilità e scope della chiave.",
      "format": "uuid"
    },
    "days": {
      "type": "string",
      "description": "Numero di giorni, parsing e codici come query REST."
    },
    "from": {
      "type": "string",
      "description": "Inizio intervallo, come REST."
    },
    "to": {
      "type": "string",
      "description": "Fine intervallo, come REST."
    }
  },
  "required": [
    "flowId"
  ],
  "additionalProperties": false
}
```
