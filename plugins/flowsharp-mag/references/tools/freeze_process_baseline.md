# freeze_process_baseline

Ruolo minimo: FlowDesigner. Sola lettura: no.

Congela una baseline con override motivati; contenuto immutabile dopo il congelamento.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| baselineId | string | sì | ID della baseline visibile. |
| overrides | array | sì | Override espliciti tracciati, con motivazione obbligatoria. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "baselineId": {
      "type": "string",
      "description": "ID della baseline visibile.",
      "format": "uuid"
    },
    "overrides": {
      "type": "array",
      "maxItems": 100,
      "description": "Override espliciti tracciati, con motivazione obbligatoria.",
      "items": {
        "type": "object",
        "properties": {
          "target": {
            "type": "string",
            "description": "Tipo di componente.",
            "enum": [
              "flow",
              "sticker"
            ]
          },
          "id": {
            "type": "string",
            "description": "ID del flusso o nodo sticker."
          },
          "field": {
            "type": "string",
            "description": "Campo da modificare.\nCampi del catalogo: [maps.baseline.unitCost] Costo unitario del flusso: Rivedi il costo per pratica chiusa proposto per ciascun flusso; una correzione manuale richiede la motivazione prevista dal wizard.\n[maps.baseline.volume] Volume mensile del flusso: Rivedi il numero medio di pratiche al mese; non inserire qui il costo o il totale dell’intero periodo.\n[maps.baseline.stickerCost] Costo mensile del nodo: Rivedi il costo mensile del lavoro manuale o del documento; non duplicare i costi già attribuiti ai flussi.",
            "enum": [
              "unitCostPerItem",
              "avgMonthlyVolume",
              "monthlyCost"
            ]
          },
          "value": {
            "type": "number",
            "description": "Valore numerico; vincoli semantici verificati dal servizio della baseline."
          },
          "reason": {
            "type": "string",
            "description": "Valore del campo.\nCampi del catalogo: [maps.baseline.overrideReason] Motivo della correzione: Spiega perché modifichi il valore proposto; serve alla tracciabilità della baseline e non va sostituito con una nota generica.",
            "maxLength": 500,
            "minLength": 1
          }
        },
        "required": [
          "target",
          "id",
          "field",
          "value",
          "reason"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "baselineId",
    "overrides"
  ],
  "additionalProperties": false
}
```
