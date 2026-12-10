# create_initiative

Ruolo minimo: FlowDesigner. Sola lettura: no.

Registra una decisione di miglioramento e la sua pratica di governo. Non esegue l’automazione.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| origin | string | no | Origine: candidate, whatif, manual oppure ai_analysis. Valori non validi ricevono la validazione di dominio REST. |
| mapId | string | no | ID della mappa di origine. |
| sourceNodeId | string | no | ID del nodo di origine; richiede mapId. |
| sourceFlowId | string | no | ID del flusso sorgente. |
| sourceFlowTaskId | string | no | ID del task sorgente. |
| title | string | no | Valore del campo. Campi del catalogo: [maps.automationTask.title] Titolo dell’intervento: Dai un nome all’intervento di automazione da seguire; non è il nome del nodo o del flusso. |
| description | string | no | Valore del campo. Campi del catalogo: [maps.automationTask.description] Descrizione dell’intervento: Spiega il lavoro previsto e il risultato atteso; il testo non configura automaticamente l’automazione. |
| expectedSavingMeasured | number | no | Importo non negativo nella valuta dell’organizzazione. Campi del catalogo: [maps.automationTask.declaredSaving] Risparmio dichiarato: Registra il risparmio dichiarato quando la verifica lo richiede; una dichiarazione non equivale a una misura automatica. |
| expectedSavingEstimated | number | no | Importo non negativo nella valuta dell’organizzazione. Campi del catalogo: [maps.automationTask.declaredSaving] Risparmio dichiarato: Registra il risparmio dichiarato quando la verifica lo richiede; una dichiarazione non equivale a una misura automatica. |
| baselineCostMonthly | number | no | Importo non negativo nella valuta dell’organizzazione. Campi del catalogo: [maps.baseline.stickerCost] Costo mensile del nodo: Rivedi il costo mensile del lavoro manuale o del documento; non duplicare i costi già attribuiti ai flussi. |
| estimatedInvestment | number | no | Importo non negativo nella valuta dell’organizzazione. Campi del catalogo: [maps.automationTask.investment] Investimento iniziale: Inserisci il costo iniziale dell’intervento per valutarne il ritorno; non ripetere qui i costi ricorrenti mensili. |
| plannedDate | string | no | Valore del campo. Campi del catalogo: [maps.automationTask.plannedDate] Data pianificata: Indica quando prevedi di completare l’intervento; una data pianificata non ne attesta la conclusione. |
| externalCode | string | no | Valore del campo. Campi del catalogo: [maps.automationTask.externalCode] Codice esterno: Aggiungi il riferimento usato per seguire l’intervento in un altro sistema; non inserire credenziali o indirizzi segreti. |
| assignedTo | string | no | ID dell’utente responsabile della pratica di governo. |
| requestId | string | no | Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "origin": {
      "type": "string",
      "description": "Origine: candidate, whatif, manual oppure ai_analysis. Valori non validi ricevono la validazione di dominio REST.",
      "maxLength": 20
    },
    "mapId": {
      "type": "string",
      "description": "ID della mappa di origine."
    },
    "sourceNodeId": {
      "type": "string",
      "description": "ID del nodo di origine; richiede mapId.",
      "maxLength": 200
    },
    "sourceFlowId": {
      "type": "string",
      "description": "ID del flusso sorgente.",
      "maxLength": 200
    },
    "sourceFlowTaskId": {
      "type": "string",
      "description": "ID del task sorgente.",
      "maxLength": 200
    },
    "title": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [maps.automationTask.title] Titolo dell’intervento: Dai un nome all’intervento di automazione da seguire; non è il nome del nodo o del flusso.",
      "maxLength": 200
    },
    "description": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [maps.automationTask.description] Descrizione dell’intervento: Spiega il lavoro previsto e il risultato atteso; il testo non configura automaticamente l’automazione.",
      "maxLength": 5000
    },
    "expectedSavingMeasured": {
      "type": "number",
      "minimum": 0,
      "maximum": 1000000000,
      "description": "Importo non negativo nella valuta dell’organizzazione.\nCampi del catalogo: [maps.automationTask.declaredSaving] Risparmio dichiarato: Registra il risparmio dichiarato quando la verifica lo richiede; una dichiarazione non equivale a una misura automatica."
    },
    "expectedSavingEstimated": {
      "type": "number",
      "minimum": 0,
      "maximum": 1000000000,
      "description": "Importo non negativo nella valuta dell’organizzazione.\nCampi del catalogo: [maps.automationTask.declaredSaving] Risparmio dichiarato: Registra il risparmio dichiarato quando la verifica lo richiede; una dichiarazione non equivale a una misura automatica."
    },
    "baselineCostMonthly": {
      "type": "number",
      "minimum": 0,
      "maximum": 1000000000,
      "description": "Importo non negativo nella valuta dell’organizzazione.\nCampi del catalogo: [maps.baseline.stickerCost] Costo mensile del nodo: Rivedi il costo mensile del lavoro manuale o del documento; non duplicare i costi già attribuiti ai flussi."
    },
    "estimatedInvestment": {
      "type": "number",
      "minimum": 0,
      "maximum": 1000000000,
      "description": "Importo non negativo nella valuta dell’organizzazione.\nCampi del catalogo: [maps.automationTask.investment] Investimento iniziale: Inserisci il costo iniziale dell’intervento per valutarne il ritorno; non ripetere qui i costi ricorrenti mensili."
    },
    "plannedDate": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [maps.automationTask.plannedDate] Data pianificata: Indica quando prevedi di completare l’intervento; una data pianificata non ne attesta la conclusione.",
      "maxLength": 200
    },
    "externalCode": {
      "type": "string",
      "description": "Valore del campo.\nCampi del catalogo: [maps.automationTask.externalCode] Codice esterno: Aggiungi il riferimento usato per seguire l’intervento in un altro sistema; non inserire credenziali o indirizzi segreti.",
      "maxLength": 100
    },
    "assignedTo": {
      "type": "string",
      "description": "ID dell’utente responsabile della pratica di governo."
    },
    "requestId": {
      "type": "string",
      "description": "Identificatore della richiesta (1–100). Stessa identità e argomenti: replay; argomenti diversi: REQUEST_ID_REUSED; lavoro in corso: REQUEST_IN_PROGRESS.",
      "minLength": 1,
      "maxLength": 100
    }
  },
  "required": [],
  "additionalProperties": false
}
```
