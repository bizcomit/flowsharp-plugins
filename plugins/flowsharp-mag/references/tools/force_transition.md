# force_transition

Ruolo minimo: Admin. Sola lettura: no.

Forza come Admin un item verso qualsiasi altro stato dello stesso flusso, scavalcando routing, task bloccanti e coda WIP. Il motivo obbligatorio resta nello storico.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| itemId | string | sì | ID dell'item |
| targetStatusId | string | sì | ID dello stato destinazione nello stesso flusso |
| reason | string | sì | Motivo obbligatorio della forzatura (1-2000 caratteri dopo trim) |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "itemId": {
      "type": "string",
      "format": "uuid",
      "description": "ID dell'item"
    },
    "targetStatusId": {
      "type": "string",
      "format": "uuid",
      "description": "ID dello stato destinazione nello stesso flusso"
    },
    "reason": {
      "type": "string",
      "minLength": 1,
      "description": "Motivo obbligatorio della forzatura (1-2000 caratteri dopo trim)"
    }
  },
  "required": [
    "itemId",
    "targetStatusId",
    "reason"
  ],
  "additionalProperties": false
}
```
