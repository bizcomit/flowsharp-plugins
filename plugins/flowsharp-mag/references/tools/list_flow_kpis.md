# list_flow_kpis

Ruolo minimo: ReadOnly. Sola lettura: sì.

Elenca le definizioni KPI di una versione del flusso leggibile.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | sì | ID della versione del flusso, soggetta a visibilità e scope della chiave. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "description": "ID della versione del flusso, soggetta a visibilità e scope della chiave.",
      "format": "uuid"
    }
  },
  "required": [
    "flowId"
  ],
  "additionalProperties": false
}
```
