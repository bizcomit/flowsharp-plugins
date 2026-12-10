# import_process_map

Ruolo minimo: FlowDesigner. Sola lettura: no.

Importa una busta flowsharp.map/v2 o flowsharp.processmap/v1 con lo stesso servizio REST. Anteprima senza scritture per default (dryRun: true). Per applicare servono dryRun: false e requestId: ripeterla non duplica la mappa. Rispetta scope della chiave e ACL di destinazione; una chiave limitata non può creare nuovi flussi. Limite documento 8 MiB; nuove applicazioni soggette alla quota per chiave.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| document | object | sì | Busta portabile flowsharp.map/v2 o flowsharp.processmap/v1 |
| dryRun | boolean | no |  |
| requestId | string | no | Obbligatoria per applicare; il replay non crea componenti nuovi |

## Schema completo e vincoli

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "document"
  ],
  "properties": {
    "document": {
      "type": "object",
      "description": "Busta portabile flowsharp.map/v2 o flowsharp.processmap/v1"
    },
    "dryRun": {
      "type": "boolean",
      "default": true
    },
    "requestId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "description": "Obbligatoria per applicare; il replay non crea componenti nuovi"
    }
  }
}
```
