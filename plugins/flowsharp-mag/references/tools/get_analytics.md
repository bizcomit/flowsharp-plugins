# get_analytics

Ruolo minimo: ReadOnly. Sola lettura: sì.

Dataset Analytics completo e read-only, coerente con la pagina web: panoramica operativa, KPI di automazione e fasi WIP sature. Rispetta ruolo, visibilita e whitelist flussi del profilo MCP. automation.perFlow[].decisions distingue System One, System Two e persona; escalationRate deriva dalle esecuzioni concluse nella stessa finestra di avvio item. period.coverageFrom/coverageTo/partial dichiarano quanto della finestra richiesta e coperto dagli snapshot del trend.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| days | integer | no | Finestra dei KPI di automazione in giorni (default 90) |
| categoryId | string | no | Filtra opzionalmente per cartella e relativo sottoalbero |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "days": {
      "type": "integer",
      "minimum": 1,
      "maximum": 365,
      "description": "Finestra dei KPI di automazione in giorni (default 90)"
    },
    "categoryId": {
      "type": "string",
      "format": "uuid",
      "description": "Filtra opzionalmente per cartella e relativo sottoalbero"
    }
  },
  "additionalProperties": false
}
```
