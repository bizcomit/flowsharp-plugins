# get_process_map_health

Ruolo minimo: ReadOnly. Sola lettura: sì.

Stato di salute di una Process Map: salute strutturale (structuralHealth dal reconcile), attività, tempi vs attesi, costi, alert operativi, candidati all'automazione e advisories. Per nodo `measurementStatus`: MEASURED (flusso pubblicato), FLOW_RETIRED (flusso ritirato: misure storiche della finestra, advisory FLOW_RETIRED_HISTORICAL), FLOW_DRAFT (solo bozza mai pubblicata, nessuna misura). Solo aggregati.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| mapId | string | sì | ID della mappa |
| days | integer | no | Periodo in giorni (default 30, max 90) |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "mapId": {
      "type": "string",
      "format": "uuid",
      "description": "ID della mappa"
    },
    "days": {
      "type": "integer",
      "minimum": 1,
      "maximum": 90,
      "description": "Periodo in giorni (default 30, max 90)"
    }
  },
  "required": [
    "mapId"
  ],
  "additionalProperties": false
}
```
