# create_flow

Ruolo minimo: FlowDesigner. Sola lettura: no.

Crea un nuovo flusso vuoto in stato Draft e ne restituisce il flowId. Usa poi ai_generate_flow o gli strumenti di design per popolarlo.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| name | string | sì | Nome del flusso |
| description | string | no | Descrizione opzionale |
| code | string | no | Codice univoco opzionale (es. per /trigger); viene normalizzato in minuscolo |
| categoryId | string | no | Categoria in cui creare il flusso. In un tenant con categorie ristrette una chiave non Admin può creare solo in una categoria su cui ha il diritto di modifica (livello manage); se omessa il flusso nasce senza categoria. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "maxLength": 200,
      "description": "Nome del flusso"
    },
    "description": {
      "type": "string",
      "maxLength": 2000,
      "description": "Descrizione opzionale"
    },
    "code": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "pattern": "^[a-zA-Z0-9_-]+$",
      "description": "Codice univoco opzionale (es. per /trigger); viene normalizzato in minuscolo"
    },
    "categoryId": {
      "type": "string",
      "format": "uuid",
      "description": "Categoria in cui creare il flusso. In un tenant con categorie ristrette una chiave non Admin può creare solo in una categoria su cui ha il diritto di modifica (livello manage); se omessa il flusso nasce senza categoria."
    }
  },
  "required": [
    "name"
  ],
  "additionalProperties": false
}
```
