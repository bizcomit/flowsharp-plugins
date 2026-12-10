# search_company_knowledge

Ruolo minimo: ReadOnly. Sola lettura: sì.

Ricerca testuale nei documenti aziendali autorizzati: restituisce citazioni della versione corrente, copertura ed evidenza verificabile. Non usare per stati, scadenze o conteggi delle pratiche. Lo scope è compilato dal server.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| query | string | sì |  |
| entityRefId | string | no |  |
| limit | integer | no |  |

## Schema completo e vincoli

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "query"
  ],
  "properties": {
    "query": {
      "type": "string",
      "minLength": 1,
      "maxLength": 500
    },
    "entityRefId": {
      "type": "string",
      "maxLength": 200
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 8
    }
  }
}
```
