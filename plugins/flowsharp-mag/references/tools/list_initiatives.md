# list_initiatives

Ruolo minimo: FlowDesigner. Sola lettura: sì.

Elenca le iniziative del Piano di Implementazione del tenant autenticato.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| mapId | string | no | Filtro per ID mappa. |
| sourceFlowId | string | no | Filtro per flusso sorgente. |
| page | integer | no | Pagina base zero, come REST; richiede limit. |
| limit | integer | no | Dimensione pagina, massimo 200. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "mapId": {
      "type": "string",
      "description": "Filtro per ID mappa."
    },
    "sourceFlowId": {
      "type": "string",
      "description": "Filtro per flusso sorgente."
    },
    "page": {
      "type": "integer",
      "minimum": 0,
      "maximum": 9007199254740991,
      "description": "Pagina base zero, come REST; richiede limit."
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 200,
      "description": "Dimensione pagina, massimo 200."
    }
  },
  "required": [],
  "additionalProperties": false
}
```
