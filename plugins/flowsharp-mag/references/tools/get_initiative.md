# get_initiative

Ruolo minimo: FlowDesigner. Sola lettura: sì.

Legge una singola iniziativa e lo stato reale della sua pratica di governo.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| initiativeId | string | sì | ID dell’iniziativa nel tenant autenticato. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "initiativeId": {
      "type": "string",
      "description": "ID dell’iniziativa nel tenant autenticato.",
      "format": "uuid"
    }
  },
  "required": [
    "initiativeId"
  ],
  "additionalProperties": false
}
```
