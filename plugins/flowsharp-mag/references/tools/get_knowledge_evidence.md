# get_knowledge_evidence

Ruolo minimo: ReadOnly. Sola lettura: sì.

Apre il blocco citato da una ricerca aziendale con i blocchi vicini e la provenienza; accesso, versione e ammissione sono ricontrollati al consumo. L’evidenza appartiene alla chiave che l’ha ottenuta.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| evidenceId | string | sì |  |
| chunkId | string | sì |  |

## Schema completo e vincoli

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "evidenceId",
    "chunkId"
  ],
  "properties": {
    "evidenceId": {
      "type": "string",
      "format": "uuid"
    },
    "chunkId": {
      "type": "string",
      "format": "uuid"
    }
  }
}
```
