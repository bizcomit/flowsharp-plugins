# ingest_document

Ruolo minimo: Operator. Sola lettura: no.

Scarica un documento da una URL esterna HTTPS e lo carica nel catalogo documenti, riusando la stessa macchina di upload delle rotte REST (cardinalità, MIME, quota, versionamento). Sincrono: risponde solo a scaricamento e verifica completati. Con scope="flow" (default) va su un campo di un flusso (opzionalmente di un item): il flusso si indica con flowId oppure flowCode — se passi flowId ha la precedenza, flowCode risolve al flusso Published con quel codice nel tenant (stessa semantica di /trigger/:flowCode), obbligatorio l'uno o l'altro, insieme a fieldPath. Con scope="library" crea/aggiorna un asset della libreria documentale del tenant (nessun flowId/fieldPath/itemId): slug e title sono obbligatori quando crei un asset nuovo, ignorati se passi documentId per versionarne uno esistente. Passa documentId per caricare una nuova versione di un documento esistente invece di crearne uno nuovo (in entrambi gli scope). L'item di destinazione si verifica PRIMA di scaricare la sorgente: item concluso → ITEM_COMPLETED, inesistente → ITEM_NOT_FOUND, di un altro flusso → DOCUMENT_ITEM_FLOW_MISMATCH, senza alcun download.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| url | string | sì | URL HTTPS del documento da scaricare |
| folderId | string | no | SOLO scope library: cartella con manage; una nuova versione resta nella cartella esistente. |
| scope | string | no | Ambito del documento: "flow" (default, campo di un flusso) o "library" (libreria documentale del tenant, senza flusso/campo/item) |
| flowId | string | no | SOLO scope="flow". ID del flusso a cui appartiene il campo documento (alternativo a flowCode; se presente ha la precedenza) |
| flowCode | string | no | SOLO scope="flow". Codice del flusso Published a cui appartiene il campo documento (alternativo a flowId; ignorato se flowId è presente) |
| fieldPath | string | no | SOLO scope="flow". Path del campo documento dichiarato nel flusso |
| itemId | string | no | SOLO scope="flow". ID dell'item su cui allegare il documento (se il campo lo richiede) |
| documentId | string | no | ID di un documento esistente: carica una nuova versione invece di crearne uno |
| filename | string | no | Nome file esplicito (default: dal Content-Disposition della risposta o dal path della URL) |
| contentType | string | no | Content-Type esplicito (default: dal Content-Type della risposta) |
| slug | string | no | SOLO scope="library". Obbligatorio quando crei un asset nuovo (nessun documentId), ignorato se versioni un asset esistente |
| title | string | no | SOLO scope="library". Stessa regola di slug |
| description | string | no | SOLO scope="library", opzionale. Ignorato se versioni un asset esistente |
| agentContext | boolean | no | SOLO scope="library", opzionale. Alla creazione (nessun documentId): se true l'asset entra nel contesto automatico dell'agente, default false. Se versioni un asset esistente (documentId presente): quando passato, AGGIORNA il flag sull'asset (non è più ignorato); se omesso, il flag resta quello attuale. La risposta riporta sempre lo stato effettivo in agentContext. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "url": {
      "type": "string",
      "minLength": 1,
      "maxLength": 2048,
      "description": "URL HTTPS del documento da scaricare"
    },
    "folderId": {
      "type": "string",
      "format": "uuid",
      "description": "SOLO scope library: cartella con manage; una nuova versione resta nella cartella esistente."
    },
    "scope": {
      "type": "string",
      "enum": [
        "flow",
        "library"
      ],
      "description": "Ambito del documento: \"flow\" (default, campo di un flusso) o \"library\" (libreria documentale del tenant, senza flusso/campo/item)"
    },
    "flowId": {
      "type": "string",
      "format": "uuid",
      "description": "SOLO scope=\"flow\". ID del flusso a cui appartiene il campo documento (alternativo a flowCode; se presente ha la precedenza)"
    },
    "flowCode": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200,
      "description": "SOLO scope=\"flow\". Codice del flusso Published a cui appartiene il campo documento (alternativo a flowId; ignorato se flowId è presente)"
    },
    "fieldPath": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200,
      "description": "SOLO scope=\"flow\". Path del campo documento dichiarato nel flusso"
    },
    "itemId": {
      "type": "string",
      "format": "uuid",
      "description": "SOLO scope=\"flow\". ID dell'item su cui allegare il documento (se il campo lo richiede)"
    },
    "documentId": {
      "type": "string",
      "format": "uuid",
      "description": "ID di un documento esistente: carica una nuova versione invece di crearne uno"
    },
    "filename": {
      "type": "string",
      "minLength": 1,
      "maxLength": 255,
      "description": "Nome file esplicito (default: dal Content-Disposition della risposta o dal path della URL)"
    },
    "contentType": {
      "type": "string",
      "minLength": 1,
      "maxLength": 255,
      "description": "Content-Type esplicito (default: dal Content-Type della risposta)"
    },
    "slug": {
      "type": "string",
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$",
      "maxLength": 80,
      "description": "SOLO scope=\"library\". Obbligatorio quando crei un asset nuovo (nessun documentId), ignorato se versioni un asset esistente"
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200,
      "description": "SOLO scope=\"library\". Stessa regola di slug"
    },
    "description": {
      "type": "string",
      "maxLength": 2000,
      "description": "SOLO scope=\"library\", opzionale. Ignorato se versioni un asset esistente"
    },
    "agentContext": {
      "type": "boolean",
      "description": "SOLO scope=\"library\", opzionale. Alla creazione (nessun documentId): se true l'asset entra nel contesto automatico dell'agente, default false. Se versioni un asset esistente (documentId presente): quando passato, AGGIORNA il flag sull'asset (non è più ignorato); se omesso, il flag resta quello attuale. La risposta riporta sempre lo stato effettivo in agentContext."
    }
  },
  "required": [
    "url"
  ],
  "additionalProperties": false
}
```
