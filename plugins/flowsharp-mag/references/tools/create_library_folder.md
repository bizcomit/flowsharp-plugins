# create_library_folder

Ruolo minimo: FlowDesigner. Sola lettura: no.

Crea una cartella solo sotto Progetti MAG; in assenza di parentId usa la radice di sistema.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| name | string | sì | Valore del campo. Campi del catalogo: [library.folderName] Nome della cartella: Scegli un nome riconoscibile nella cartella superiore; un nome già usato nello stesso percorso viene rifiutato. |
| parentId | string | no | Cartella padre sotto Progetti MAG; assente usa la radice di sistema. |
| requestId | string | no | Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [library.folderName] Nome della cartella: Scegli un nome riconoscibile nella cartella superiore; un nome già usato nello stesso percorso viene rifiutato.",
      "maxLength": 120,
      "minLength": 1
    },
    "parentId": {
      "type": "string",
      "description": "Cartella padre sotto Progetti MAG; assente usa la radice di sistema.",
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
    "name"
  ],
  "additionalProperties": false
}
```
