# list_process_baselines

Ruolo minimo: FlowDesigner. Sola lettura: sì.

Elenca le baseline della famiglia di mappa visibile; costi della mappa, solo aggregati.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| mapId | string | sì | ID della versione della mappa; tutti i flussi collegati devono essere leggibili. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "mapId": {
      "type": "string",
      "description": "ID della versione della mappa; tutti i flussi collegati devono essere leggibili.",
      "format": "uuid"
    }
  },
  "required": [
    "mapId"
  ],
  "additionalProperties": false
}
```
