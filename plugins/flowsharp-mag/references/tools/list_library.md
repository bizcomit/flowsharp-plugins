# list_library

Ruolo minimo: ReadOnly. Sola lettura: sì.

Solo se l’installazione ha attivato la scansione antivirus, espone scanStatus della versione corrente; scanEnabled indica se la funzione è attiva. Elenca gli asset della libreria documentale del tenant (documenti condivisi a livello tenant, non legati a un flusso) che sono abilitati al contesto agente: ogni slug elencato qui è risolvibile da get_document_text/get_document_link. Con scope=mag_projects, solo Admin e FlowDesigner con chiave non limitata a un elenco di flussi leggono anche i file di progetto senza agentContext, nel solo sottoalbero Progetti MAG. Nel default gli asset non marcati non compaiono. La libreria è organizzata in cartelle: la lista mostra UNA cartella (folderId, default la radice) con le sue sotto-cartelle leggibili in `folders` e i suoi asset in `items` (ognuno con `folderPath`); recursive=true include anche gli asset delle sotto-cartelle. Le cartelle non leggibili dal titolare della chiave non compaiono. Filtra per testo libero su slug/titolo: i caratteri % _ \ sono cercati come caratteri letterali, non come jolly. MAI un URL firmato in questa lista: usa get_document_link con lo slug per ottenere il link di download, get_document_text con lo slug per leggerne il testo.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| scope | string | no | Default agent_context; mag_projects richiede FlowDesigner o Admin, limita al sottoalbero Progetti MAG e include i file senza contesto agente. |
| q | string | no | Ricerca testuale parziale case-insensitive su slug e titolo. I caratteri % _ \ valgono come caratteri letterali, non come jolly. |
| folderId | string | no | Cartella da elencare: "root" (default) oppure l'id di una cartella preso da `folders` di una risposta precedente |
| recursive | boolean | no | true = includi anche gli asset delle sotto-cartelle leggibili (default false: solo la cartella indicata) |
| offset | integer | no | Indice della prima riga da restituire (paginazione): 0 = prima pagina. La risposta porta sempre al più 200 righe, con hasMore a indicare se ce ne sono altre. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "scope": {
      "type": "string",
      "enum": [
        "agent_context",
        "mag_projects"
      ],
      "description": "Default agent_context; mag_projects richiede FlowDesigner o Admin, limita al sottoalbero Progetti MAG e include i file senza contesto agente."
    },
    "q": {
      "type": "string",
      "maxLength": 200,
      "description": "Ricerca testuale parziale case-insensitive su slug e titolo. I caratteri % _ \\ valgono come caratteri letterali, non come jolly."
    },
    "folderId": {
      "type": "string",
      "maxLength": 40,
      "description": "Cartella da elencare: \"root\" (default) oppure l'id di una cartella preso da `folders` di una risposta precedente"
    },
    "recursive": {
      "type": "boolean",
      "description": "true = includi anche gli asset delle sotto-cartelle leggibili (default false: solo la cartella indicata)"
    },
    "offset": {
      "type": "integer",
      "minimum": 0,
      "description": "Indice della prima riga da restituire (paginazione): 0 = prima pagina. La risposta porta sempre al più 200 righe, con hasMore a indicare se ce ne sono altre."
    }
  },
  "additionalProperties": false
}
```
