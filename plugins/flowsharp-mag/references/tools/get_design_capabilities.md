# get_design_capabilities

Ruolo minimo: FlowDesigner. Sola lettura: sì.

Capability manifest del design per QUESTA chiave: versione del prodotto, contractVersion e schemaHash del contratto di design, formati, operazioni e tool di design disponibili o assenti (con il motivo, per esempio adapter mancante sul trasporto), sezioni del contratto con indicazione di modificabilità, ruolo e scope della chiave (se può creare flussi), consenso del tenant alla condivisione della policy e limiti di risposta. Chiamalo per primo: confronta contractVersion e schemaHash con quelli con cui il client è stato verificato. Nessun segreto, nessun dato di pratica, nessuna chiamata a un provider AI.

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
