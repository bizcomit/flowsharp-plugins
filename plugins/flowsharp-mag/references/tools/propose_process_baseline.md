# propose_process_baseline

Ruolo minimo: FlowDesigner. Sola lettura: no.

Propone una baseline Draft dal periodo di osservazione: windowFrom è inclusivo, windowTo è ESCLUSIVO (per includere il giorno X passa X+1). Non congela né crea una Saving Challenge.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| mapId | string | sì | ID della versione della mappa; tutti i flussi collegati devono essere leggibili. |
| name | string | sì | Valore del campo. Campi del catalogo: [maps.baseline.name] Nome della baseline: Identifica lo scenario iniziale che congelerai; usa un nome che chiarisca periodo e ipotesi, senza confonderlo con una simulazione. |
| windowFrom | string | sì | Data YYYY-MM-DD, primo giorno osservato (INCLUSIVO, 00:00 UTC). Campi del catalogo: [maps.baseline.dateFrom] Inizio della finestra: Scegli il primo giorno del periodo osservato per la proposta; nel wizard può coincidere con il giorno finale (un giorno intero) e deve rappresentare il lavoro abituale. |
| windowTo | string | sì | Data YYYY-MM-DD, limite ESCLUSIVO (00:00 UTC non compreso): per includere il giorno X passa X+1; deve essere successivo a windowFrom, altrimenti 422 INVALID_WINDOW. Campi del catalogo: [maps.baseline.dateTo] Fine della finestra: Scegli la fine del periodo osservato (nel wizard il giorno finale è compreso; via API `windowTo` è un limite esclusivo, vedi la descrizione dello strumento); usa una finestra coerente con i volumi che confronterai in seguito. |
| requestId | string | no | Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "mapId": {
      "type": "string",
      "description": "ID della versione della mappa; tutti i flussi collegati devono essere leggibili.",
      "format": "uuid"
    },
    "name": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [maps.baseline.name] Nome della baseline: Identifica lo scenario iniziale che congelerai; usa un nome che chiarisca periodo e ipotesi, senza confonderlo con una simulazione.",
      "maxLength": 200,
      "minLength": 1
    },
    "windowFrom": {
      "type": "string",
      "description": "Data YYYY-MM-DD, primo giorno osservato (INCLUSIVO, 00:00 UTC).\nCampi del catalogo: [maps.baseline.dateFrom] Inizio della finestra: Scegli il primo giorno del periodo osservato per la proposta; nel wizard può coincidere con il giorno finale (un giorno intero) e deve rappresentare il lavoro abituale.",
      "maxLength": 10,
      "format": "date"
    },
    "windowTo": {
      "type": "string",
      "description": "Data YYYY-MM-DD, limite ESCLUSIVO (00:00 UTC non compreso): per includere il giorno X passa X+1; deve essere successivo a windowFrom, altrimenti 422 INVALID_WINDOW.\nCampi del catalogo: [maps.baseline.dateTo] Fine della finestra: Scegli la fine del periodo osservato (nel wizard il giorno finale è compreso; via API `windowTo` è un limite esclusivo, vedi la descrizione dello strumento); usa una finestra coerente con i volumi che confronterai in seguito.",
      "maxLength": 10,
      "format": "date"
    },
    "requestId": {
      "type": "string",
      "description": "Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS.",
      "minLength": 1,
      "maxLength": 100
    }
  },
  "required": [
    "mapId",
    "name",
    "windowFrom",
    "windowTo"
  ],
  "additionalProperties": false
}
```
