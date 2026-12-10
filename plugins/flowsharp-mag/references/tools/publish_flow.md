# publish_flow

Ruolo minimo: FlowDesigner. Sola lettura: no.

Pubblica un flusso (Draft → Published), rendendolo avviabile per nuovi item. Restituisce eventuali warning non bloccanti (es. stati AI senza provider). Completa il ciclo crea→popola→pubblica→crea item via API.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | sì | ID del flusso da pubblicare |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "format": "uuid",
      "description": "ID del flusso da pubblicare"
    }
  },
  "required": [
    "flowId"
  ],
  "additionalProperties": false
}
```
