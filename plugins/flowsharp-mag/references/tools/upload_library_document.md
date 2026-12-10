# upload_library_document

Ruolo minimo: FlowDesigner. Sola lettura: no.

Carica un file o una nuova versione sotto Progetti MAG: massimo 6 MiB di byte e 8 MiB di base64. Non lo abilita come contesto del Flow Agent. Applica MIME, quote e scansione antivirus come REST.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| folderId | string | sì | Cartella sotto Progetti MAG con permesso manage. |
| filename | string | sì | Valore del campo. Campi del catalogo: [library.file] File del documento: Scegli il contenuto da caricare; per un documento esistente usa Nuova versione invece di crearne una copia. |
| contentType | string | sì | Tipo MIME dichiarato. |
| sizeBytes | integer | sì | Dimensione dei byte prima della codifica, verificata prima dell’upload. |
| contentBase64 | string | sì | Base64 canonico dei byte; massimo 8 MiB di testo codificato. |
| slug | string | no | Valore del campo. Campi del catalogo: [library.slug] Slug del documento: Usa un identificatore univoco nel formato ammesso; dopo una modifica manuale non segue più il titolo, neppure se lo svuoti. |
| title | string | no | Valore del campo. Campi del catalogo: [library.title] Titolo del documento: Dai un titolo riconoscibile al documento; in creazione lo slug segue il titolo finché non lo modifichi manualmente. |
| description | string | no | Valore del campo. Campi del catalogo: [library.description] Descrizione del documento: Riassumi il contenuto per chi consulta la libreria; le istruzioni complete restano nel documento. |
| documentId | string | no | ID del documento di progetto da versionare. |
| requestId | string | no | Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "folderId": {
      "type": "string",
      "description": "Cartella sotto Progetti MAG con permesso manage.",
      "format": "uuid"
    },
    "filename": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [library.file] File del documento: Scegli il contenuto da caricare; per un documento esistente usa Nuova versione invece di crearne una copia.",
      "maxLength": 500,
      "minLength": 1
    },
    "contentType": {
      "type": "string",
      "description": "Tipo MIME dichiarato.",
      "minLength": 1,
      "maxLength": 200
    },
    "sizeBytes": {
      "type": "integer",
      "minimum": 0,
      "maximum": 9007199254740991,
      "description": "Dimensione dei byte prima della codifica, verificata prima dell’upload."
    },
    "contentBase64": {
      "type": "string",
      "description": "Base64 canonico dei byte; massimo 8 MiB di testo codificato."
    },
    "slug": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [library.slug] Slug del documento: Usa un identificatore univoco nel formato ammesso; dopo una modifica manuale non segue più il titolo, neppure se lo svuoti.",
      "maxLength": 80,
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$"
    },
    "title": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [library.title] Titolo del documento: Dai un titolo riconoscibile al documento; in creazione lo slug segue il titolo finché non lo modifichi manualmente.",
      "maxLength": 200
    },
    "description": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [library.description] Descrizione del documento: Riassumi il contenuto per chi consulta la libreria; le istruzioni complete restano nel documento.",
      "maxLength": 2000
    },
    "documentId": {
      "type": "string",
      "description": "ID del documento di progetto da versionare.",
      "format": "uuid"
    },
    "requestId": {
      "type": "string",
      "description": "Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS.",
      "minLength": 1,
      "maxLength": 100
    }
  },
  "required": [
    "folderId",
    "filename",
    "contentType",
    "sizeBytes",
    "contentBase64"
  ],
  "additionalProperties": false
}
```
