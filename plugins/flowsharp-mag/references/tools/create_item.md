# create_item

Ruolo minimo: Operator. Sola lettura: no.

Nell'interfaccia FlowSharp un item si chiama «pratica» (EN «case»): stesso oggetto, stesso id. Crea un nuovo item su un flusso pubblicato. Restituisce requestedStatusId (fase iniziale), effectiveStatusId/currentStatusId dopo l’ingresso ed entryPending sempre booleano; i replay idempotenti rileggono lo stato senza ripetere l’ingresso. Se il flusso richiede conferma per gli avvii da agente AI («Richiedi conferma», attivo per default) l’item nasce IN ATTESA DI CONFERMA: awaitingStartConfirmation: true, startPending: true, warning START_CONFIRMATION_REQUIRED, nessun task e nessuna chiamata AI finché una persona non conferma l’avvio in FlowSharp (dettaglio item). Se il flusso ha una scadenza di conferma configurata, la risposta porta anche startConfirmationDeadlineAt (ISO 8601): se nessuno conferma entro quel momento l’item si chiude in automatico (rifiuto per scadenza) o resta in attesa con un avviso, secondo l’impostazione del flusso — in entrambi i casi questo tool non può prolungarla né forzarla. Non puoi confermarlo né rifiutarlo tu: transition_item e force_transition rispondono ITEM_START_CONFIRMATION_REQUIRED; avvisa l’utente che l’item attende la sua decisione (conferma o rifiuto, sempre in FlowSharp, mai da qui). Negli altri casi awaitingStartConfirmation è false e startConfirmationDeadlineAt è assente. Usa data:{campo:valore}. La busta data annidata è rifiutata con 400 ITEM_DATA_ENVELOPE_AMBIGUOUS solo se data è l’unica chiave e il flusso non dichiara un campo data; con un campo data dichiarato la stessa forma è accettata.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | sì | ID del flusso (deve essere Published) |
| entityRefId | string | no | Riferimento entità esterna (opzionale, generato se omesso) |
| data | object | no | Dati iniziali dell'item (JSON) Usa data:{campo:valore}. La forma data:{data:{campo:valore}} è rifiutata con 400 ITEM_DATA_ENVELOPE_AMBIGUOUS solo se data è l’unica chiave e il flusso non dichiara un campo data; con un campo data dichiarato la stessa forma è accettata. Campi del catalogo: [items.start.dataJson] Dati iniziali (JSON): Oggetto JSON dei dati della nuova pratica: rivedi il campione ed evita metadati di sistema o la definizione completa del flusso. |
| assignedTo | string | no | Utente assegnatario |
| scheduledAt | string | no | Avvio differito ISO 8601 (opzionale): se nel futuro, l'item parte a quell'orario invece che subito |
| idempotencyKey | string | no | Chiave di idempotenza opzionale: un retry con la stessa key non crea un item duplicato, rigioca quello già creato (deduplicated: true) |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "format": "uuid",
      "description": "ID del flusso (deve essere Published)"
    },
    "entityRefId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200,
      "description": "Riferimento entità esterna (opzionale, generato se omesso)"
    },
    "data": {
      "type": "object",
      "additionalProperties": true,
      "description": "Dati iniziali dell'item (JSON) Usa data:{campo:valore}. La forma data:{data:{campo:valore}} è rifiutata con 400 ITEM_DATA_ENVELOPE_AMBIGUOUS solo se data è l’unica chiave e il flusso non dichiara un campo data; con un campo data dichiarato la stessa forma è accettata.\nCampi del catalogo: [items.start.dataJson] Dati iniziali (JSON): Oggetto JSON dei dati della nuova pratica: rivedi il campione ed evita metadati di sistema o la definizione completa del flusso."
    },
    "assignedTo": {
      "type": "string",
      "description": "Utente assegnatario"
    },
    "scheduledAt": {
      "type": "string",
      "format": "date-time",
      "description": "Avvio differito ISO 8601 (opzionale): se nel futuro, l'item parte a quell'orario invece che subito"
    },
    "idempotencyKey": {
      "type": "string",
      "description": "Chiave di idempotenza opzionale: un retry con la stessa key non crea un item duplicato, rigioca quello già creato (deduplicated: true)"
    }
  },
  "required": [
    "flowId"
  ],
  "additionalProperties": false
}
```
