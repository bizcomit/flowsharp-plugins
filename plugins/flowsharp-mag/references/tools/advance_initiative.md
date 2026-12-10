# advance_initiative

Ruolo minimo: FlowDesigner. Sola lettura: no.

Muove una iniziativa nel grafo ammesso. verified è rifiutato con AUTOMATION_VERIFY_REQUIRED: usa verify_initiative.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| initiativeId | string | sì | ID dell’iniziativa nel tenant autenticato. |
| to | string | sì | Mossa richiesta; verified richiede la verifica dedicata. |
| comment | string | no | Valore del campo. Campi del catalogo: [maps.automationTask.description] Descrizione dell’intervento: Spiega il lavoro previsto e il risultato atteso; il testo non configura automaticamente l’automazione. |
| expectedStatusKey | string | no | Stato atteso; se cambiato, 409 senza effetti. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "initiativeId": {
      "type": "string",
      "description": "ID dell’iniziativa nel tenant autenticato.",
      "format": "uuid"
    },
    "to": {
      "type": "string",
      "description": "Mossa richiesta; verified richiede la verifica dedicata.",
      "enum": [
        "planned",
        "in_progress",
        "live",
        "dismissed",
        "verified"
      ]
    },
    "comment": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [maps.automationTask.description] Descrizione dell’intervento: Spiega il lavoro previsto e il risultato atteso; il testo non configura automaticamente l’automazione.",
      "maxLength": 2000
    },
    "expectedStatusKey": {
      "type": "string",
      "description": "Stato atteso; se cambiato, 409 senza effetti.",
      "enum": [
        "proposed",
        "planned",
        "in_progress",
        "live",
        "verified",
        "dismissed"
      ]
    }
  },
  "required": [
    "initiativeId",
    "to"
  ],
  "additionalProperties": false
}
```
