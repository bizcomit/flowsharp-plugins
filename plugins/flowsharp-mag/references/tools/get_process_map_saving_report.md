# get_process_map_saving_report

Ruolo minimo: Admin. Sola lettura: sì.

Legge la Saving Challenge della mappa; solo Admin con saving_challenge.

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
