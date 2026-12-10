# import_solution

Ruolo minimo: Admin. Sola lettura: no.

Importa una busta versionata flowsharp.solution/v1 con il servizio REST canonico. Anteprima senza scritture per default (stesso import reale in una transazione annullata, come POST /solutions/import con dryRun: true: stessi errori, stesso codice adattato, stessi componenti creati o ricollegati); le buste lineage.preview non sono importabili. Per applicare servono dryRun: false, requestId e acceptPolicies: true se sono presenti Agent Policy o connettori. Il replay non duplica componenti. Richiede Admin e funzione Soluzioni attiva; rispetta scope della chiave e ACL, limite documento 8 MiB e quota di nuove applicazioni per chiave.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| document | object | sì | Busta portabile versionata flowsharp.solution/v1; non un export MCP preview |
| dryRun | boolean | no |  |
| requestId | string | no | Obbligatoria per applicare; stessa richiesta = replay |
| acceptPolicies | boolean | no | Consenso esplicito ad applicare Agent Policy e importare connettori |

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
      "description": "Busta portabile versionata flowsharp.solution/v1; non un export MCP preview"
    },
    "dryRun": {
      "type": "boolean",
      "default": true
    },
    "requestId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "description": "Obbligatoria per applicare; stessa richiesta = replay"
    },
    "acceptPolicies": {
      "type": "boolean",
      "default": false,
      "description": "Consenso esplicito ad applicare Agent Policy e importare connettori"
    }
  }
}
```
