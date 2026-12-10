# update_initiative

Ruolo minimo: FlowDesigner. Sola lettura: no.

Aggiorna descrizione, pianificazione, riferimento esterno e costi di una iniziativa.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| initiativeId | string | sì | ID dell’iniziativa nel tenant autenticato. |
| description | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [maps.automationTask.description] Descrizione dell’intervento: Spiega il lavoro previsto e il risultato atteso; il testo non configura automaticamente l’automazione. |
| plannedDate | string / null | no | Data pianificata o null. Campi del catalogo: [maps.automationTask.plannedDate] Data pianificata: Indica quando prevedi di completare l’intervento; una data pianificata non ne attesta la conclusione. |
| externalCode | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [maps.automationTask.externalCode] Codice esterno: Aggiungi il riferimento usato per seguire l’intervento in un altro sistema; non inserire credenziali o indirizzi segreti. |
| estimatedInvestment | number / null | no | Importo non negativo nella valuta dell’organizzazione. Campi del catalogo: [maps.automationTask.investment] Investimento iniziale: Inserisci il costo iniziale dell’intervento per valutarne il ritorno; non ripetere qui i costi ricorrenti mensili. |
| costEntries | array | no | Voci di investimento, come PATCH REST. |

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
    "description": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 5000,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [maps.automationTask.description] Descrizione dell’intervento: Spiega il lavoro previsto e il risultato atteso; il testo non configura automaticamente l’automazione."
    },
    "plannedDate": {
      "type": [
        "string",
        "null"
      ],
      "description": "Data pianificata o null.\nCampi del catalogo: [maps.automationTask.plannedDate] Data pianificata: Indica quando prevedi di completare l’intervento; una data pianificata non ne attesta la conclusione."
    },
    "externalCode": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 100,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [maps.automationTask.externalCode] Codice esterno: Aggiungi il riferimento usato per seguire l’intervento in un altro sistema; non inserire credenziali o indirizzi segreti."
    },
    "estimatedInvestment": {
      "type": [
        "number",
        "null"
      ],
      "minimum": 0,
      "maximum": 1000000000,
      "description": "Importo non negativo nella valuta dell’organizzazione.\nCampi del catalogo: [maps.automationTask.investment] Investimento iniziale: Inserisci il costo iniziale dell’intervento per valutarne il ritorno; non ripetere qui i costi ricorrenti mensili."
    },
    "costEntries": {
      "type": "array",
      "maxItems": 100,
      "description": "Voci di investimento, come PATCH REST.",
      "items": {
        "type": "object",
        "properties": {
          "label": {
            "type": "string",
            "description": "Descrizione del costo.",
            "maxLength": 200
          },
          "amount": {
            "type": "number",
            "minimum": 0,
            "maximum": 1000000000,
            "description": "Importo non negativo nella valuta dell’organizzazione.\nCampi del catalogo: [maps.automationTask.investment] Investimento iniziale: Inserisci il costo iniziale dell’intervento per valutarne il ritorno; non ripetere qui i costi ricorrenti mensili."
          },
          "date": {
            "type": "string",
            "description": "Data del costo."
          }
        },
        "required": [
          "label",
          "amount"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "initiativeId"
  ],
  "additionalProperties": false
}
```
