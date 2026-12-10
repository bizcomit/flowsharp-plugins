# list_process_maps

Ruolo minimo: ReadOnly. Sola lettura: sì.

Elenca le Process Map del tenant (nome, stato, n. nodi/archi, verdetto salute strutturale). Una mappa compare solo se tutti i flussi collegati sono leggibili dal titolare della chiave: una mappa mista non viene mostrata affatto.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|


## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {},
  "additionalProperties": false
}
```
