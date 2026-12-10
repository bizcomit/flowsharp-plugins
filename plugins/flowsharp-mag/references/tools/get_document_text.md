# get_document_text

Ruolo minimo: ReadOnly. Sola lettura: sì.

Restituisce il testo estratto di un documento attivo (di un flusso o della libreria del tenant), con estrazione automatica se non ancora in cache. Passa documentId oppure slug (esattamente uno dei due: lo slug identifica un asset della libreria). status="pending" significa che l'estrazione è appena stata accodata: riprova dopo retryAfterSeconds secondi. status="ok" porta il testo; "failed"/"skipped" indicano che non è stato possibile estrarlo (dettaglio in error).

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| documentId | string | no | ID del documento (alternativo a slug; passane esattamente uno dei due) |
| slug | string | no | Slug di un asset della libreria documentale del tenant (alternativo a documentId; passane esattamente uno dei due) |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "documentId": {
      "type": "string",
      "format": "uuid",
      "description": "ID del documento (alternativo a slug; passane esattamente uno dei due)"
    },
    "slug": {
      "type": "string",
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$",
      "maxLength": 80,
      "description": "Slug di un asset della libreria documentale del tenant (alternativo a documentId; passane esattamente uno dei due)"
    }
  },
  "additionalProperties": false
}
```
