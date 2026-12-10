# create_flow_kpi

Ruolo minimo: FlowDesigner. Sola lettura: no.

Crea un KPI di flusso solo su una Bozza; su un flusso pubblicato crea prima la nuova versione con il Designer. Richiede manage sulla categoria.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | sì | ID della versione del flusso, soggetta a visibilità e scope della chiave. |
| key | string | sì | Valore del campo. Campi del catalogo: [kpi.editor.key] Chiave KPI: Identificatore dei riferimenti del KPI: deve essere valido e univoco nel suo ambito; non confonderlo con l’etichetta visualizzata. Modificarla può rompere le formule che la citano. |
| label | string | sì | Valore del campo. Campi del catalogo: [kpi.editor.label] Etichetta: Nome leggibile sulle card e nei grafici; cambiare questo testo non rinomina la Key usata dai riferimenti. |
| description | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [kpi.editor.description] Descrizione: Spiega significato e unità dell’indicatore; questa descrizione non viene eseguita come formula. |
| formula | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [kpi.editor.formula] Formula: Usa i picker per scrivere la formula: per le metriche di pratica sono ammessi solo campi dichiarati data.*, metric.*, kpi.* e variabili non segrete flow.vars.*/global.vars.*; per i KPI di flusso, KPI e variabili disponibili. Correggi riferimenti inesistenti e cicli prima di salvare. |
| aggregation | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [kpi.editor.aggregation] Aggregazione: Scegli l’operatore con cui riassumere i valori delle pratiche; conteggio per etichetta richiede anche l’etichetta da contare. |
| sourceRef | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [kpi.editor.source] Sorgente: Seleziona il campo dichiarato o la metrica di pratica da aggregare; un riferimento a un’altra sorgente non viene dedotto dall’etichetta. |
| labelFilter | string / null | no | Valore del campo; null lo svuota. Campi del catalogo: [kpi.editor.labelFilter] Etichetta da contare: Indica l’esatta etichetta di soglia per il conteggio per etichetta; il campo serve solo con quell’aggregazione. |
| format | string | sì | Valore del campo. Campi del catalogo: [kpi.editor.format] Formato: Scegli come presentare il valore; cambiare formato non cambia la formula né converte i dati di origine. |
| ranges | array / null | no | Soglie del KPI. Campi del catalogo: [kpi.editor.ranges] Soglie ed etichette: Definisci fasce con limite superiore, etichetta e avviso; la legenda descrive tutte le righe e l’ultimo limite può restare aperto. |
| aggAlert | object / null | no | Regola di allerta aggregata, come REST. Campi del catalogo: [kpi.editor.aggregateAlert] Regola aggregata: Attiva la regola aggregata sulle metriche di pratica dopo aver definito fasce etichettate; non è un’aggregazione del KPI di flusso. La regola viene valutata una volta al giorno. |
| dashboard | object / null | no | Configurazione della scheda dashboard, come REST. Campi del catalogo: [kpi.editor.dashboard] Mostra in dashboard: Abilita la visualizzazione dell’indicatore in dashboard; spegnerla non elimina la definizione. |
| sortOrder | integer | no | Ordine della definizione. Campi del catalogo: [kpi.editor.order] Ordinamento: Stabilisce l’ordine di comparsa degli indicatori: usa interi coerenti, non il valore che vuoi misurare. I numeri più bassi vengono prima. |
| isActive | boolean | no | Attivazione della definizione, come REST. |
| requestId | string | no | Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "description": "ID della versione del flusso, soggetta a visibilità e scope della chiave.",
      "format": "uuid"
    },
    "key": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [kpi.editor.key] Chiave KPI: Identificatore dei riferimenti del KPI: deve essere valido e univoco nel suo ambito; non confonderlo con l’etichetta visualizzata. Modificarla può rompere le formule che la citano.",
      "maxLength": 100,
      "minLength": 1
    },
    "label": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [kpi.editor.label] Etichetta: Nome leggibile sulle card e nei grafici; cambiare questo testo non rinomina la Key usata dai riferimenti.",
      "maxLength": 200,
      "minLength": 1
    },
    "description": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 2000,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [kpi.editor.description] Descrizione: Spiega significato e unità dell’indicatore; questa descrizione non viene eseguita come formula."
    },
    "formula": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 2000,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [kpi.editor.formula] Formula: Usa i picker per scrivere la formula: per le metriche di pratica sono ammessi solo campi dichiarati data.*, metric.*, kpi.* e variabili non segrete flow.vars.*/global.vars.*; per i KPI di flusso, KPI e variabili disponibili. Correggi riferimenti inesistenti e cicli prima di salvare."
    },
    "aggregation": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 20,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [kpi.editor.aggregation] Aggregazione: Scegli l’operatore con cui riassumere i valori delle pratiche; conteggio per etichetta richiede anche l’etichetta da contare."
    },
    "sourceRef": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 220,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [kpi.editor.source] Sorgente: Seleziona il campo dichiarato o la metrica di pratica da aggregare; un riferimento a un’altra sorgente non viene dedotto dall’etichetta."
    },
    "labelFilter": {
      "type": [
        "string",
        "null"
      ],
      "maxLength": 100,
      "description": "Valore del campo; null lo svuota.\nCampi del catalogo: [kpi.editor.labelFilter] Etichetta da contare: Indica l’esatta etichetta di soglia per il conteggio per etichetta; il campo serve solo con quell’aggregazione."
    },
    "format": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [kpi.editor.format] Formato: Scegli come presentare il valore; cambiare formato non cambia la formula né converte i dati di origine.",
      "maxLength": 20,
      "enum": [
        "number",
        "currency",
        "percent",
        "duration"
      ]
    },
    "ranges": {
      "type": [
        "array",
        "null"
      ],
      "maxItems": 100,
      "description": "Soglie del KPI.\nCampi del catalogo: [kpi.editor.ranges] Soglie ed etichette: Definisci fasce con limite superiore, etichetta e avviso; la legenda descrive tutte le righe e l’ultimo limite può restare aperto.",
      "items": {
        "type": "object",
        "properties": {
          "upTo": {
            "type": [
              "number",
              "null"
            ],
            "description": "Limite superiore o null.\nCampi del catalogo: [kpi.editor.rangeLimit] Fino a: Limite superiore della fascia; un valore vuoto rappresenta il limite aperto finale, non zero."
          },
          "label": {
            "type": "string",
            "description": "Valore del campo.\nCampi del catalogo: [kpi.editor.rangeLabel] Etichetta: Nome assegnato alla fascia: gli avvisi e gli obiettivi per etichetta usano questo valore, quindi evita nomi ambigui.",
            "maxLength": 100,
            "minLength": 1
          },
          "alert": {
            "type": "boolean",
            "description": "Segnala il cambio di fascia.\nCampi del catalogo: [kpi.editor.rangeAlert] Alert: Seleziona le fasce che devono generare un avviso; non cambia il valore misurato né la formula."
          }
        },
        "required": [
          "label"
        ],
        "additionalProperties": false
      }
    },
    "aggAlert": {
      "type": [
        "object",
        "null"
      ],
      "description": "Regola di allerta aggregata, come REST.\nCampi del catalogo: [kpi.editor.aggregateAlert] Regola aggregata: Attiva la regola aggregata sulle metriche di pratica dopo aver definito fasce etichettate; non è un’aggregazione del KPI di flusso. La regola viene valutata una volta al giorno."
    },
    "dashboard": {
      "type": [
        "object",
        "null"
      ],
      "description": "Configurazione della scheda dashboard, come REST.\nCampi del catalogo: [kpi.editor.dashboard] Mostra in dashboard: Abilita la visualizzazione dell’indicatore in dashboard; spegnerla non elimina la definizione."
    },
    "sortOrder": {
      "type": "integer",
      "description": "Ordine della definizione.\nCampi del catalogo: [kpi.editor.order] Ordinamento: Stabilisce l’ordine di comparsa degli indicatori: usa interi coerenti, non il valore che vuoi misurare. I numeri più bassi vengono prima."
    },
    "isActive": {
      "type": "boolean",
      "description": "Attivazione della definizione, come REST."
    },
    "requestId": {
      "type": "string",
      "description": "Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS.",
      "minLength": 1,
      "maxLength": 100
    }
  },
  "required": [
    "flowId",
    "key",
    "label",
    "format"
  ],
  "additionalProperties": false
}
```
