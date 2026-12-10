# get_saving_challenge_report

Ruolo minimo: Admin. Sola lettura: sì.

Legge il report di una Saving Challenge; simulazione futura solo di lettura, nessuna attivazione.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| challengeId | string | sì | ID della Saving Challenge. |
| dryRunMonths | integer | no | Mesi del dry-run opzionale; il motore limita la simulazione a 24 come REST. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "challengeId": {
      "type": "string",
      "description": "ID della Saving Challenge.",
      "format": "uuid"
    },
    "dryRunMonths": {
      "type": "integer",
      "minimum": 1,
      "maximum": 9007199254740991,
      "description": "Mesi del dry-run opzionale; il motore limita la simulazione a 24 come REST."
    }
  },
  "required": [
    "challengeId"
  ],
  "additionalProperties": false
}
```
