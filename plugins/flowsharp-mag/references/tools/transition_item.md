# transition_item

Ruolo minimo: Operator. Sola lettura: no.

Nell'interfaccia FlowSharp un item si chiama «pratica» (EN «case»): stesso oggetto, stesso id. Esegue una transizione manuale su un item verso uno stato di destinazione. Codici d’errore allineati alla REST: ITEM_NOT_FOUND (item inesistente o non visibile alla chiave), ITEM_COMPLETED (item concluso), INVALID_TRANSITION (destinazione non ammessa dalla fase corrente), ITEM_START_CONFIRMATION_REQUIRED (l’avvio attende la conferma di una persona), ENTRY_IN_PROGRESS (la fase corrente è ancora in ingresso: ritenta dopo details.retryAfterSeconds), ITEM_EXPECTED_STATUS_MISMATCH (se è stato passato expectedStatusId e non corrisponde più alla fase corrente: nessun effetto, retry sicuro).

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| itemId | string | sì | ID dell'item |
| targetStatusId | string | sì | ID dello stato destinazione Campi del catalogo: [items.transition.target] Stato di destinazione: Scegli lo stato di destinazione fra quelli disponibili: il commento spiega il passaggio ma non rende valida una destinazione esclusa. |
| comment | string | no | Commento opzionale per la transizione |
| expectedStatusId | string | no | Opzionale: fase da cui si pensa di partire. Se diversa dalla fase corrente, risponde ITEM_EXPECTED_STATUS_MISMATCH senza effetti — utile per ritentare in sicurezza dopo un esito di rete ambiguo |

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
      "description": "ID dello stato destinazione\nCampi del catalogo: [items.transition.target] Stato di destinazione: Scegli lo stato di destinazione fra quelli disponibili: il commento spiega il passaggio ma non rende valida una destinazione esclusa."
    },
    "comment": {
      "type": "string",
      "description": "Commento opzionale per la transizione"
    },
    "expectedStatusId": {
      "type": "string",
      "format": "uuid",
      "description": "Opzionale: fase da cui si pensa di partire. Se diversa dalla fase corrente, risponde ITEM_EXPECTED_STATUS_MISMATCH senza effetti — utile per ritentare in sicurezza dopo un esito di rete ambiguo"
    }
  },
  "required": [
    "itemId",
    "targetStatusId"
  ],
  "additionalProperties": false
}
```
