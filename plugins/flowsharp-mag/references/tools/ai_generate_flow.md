# ai_generate_flow

Ruolo minimo: FlowDesigner. Sola lettura: no.

Genera o modifica un flusso tramite AI a partire da una descrizione testuale. Se flowId è omesso crea un nuovo flusso Draft e ci genera dentro gli stati (salvataggio automatico). Se flowId è presente, opera sul flusso esistente.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| flowId | string | no | ID del flusso esistente su cui operare. Se omesso, ne viene creato uno nuovo. |
| name | string | no | Nome del nuovo flusso (usato solo se flowId è omesso) |
| prompt | string | sì | Descrizione del flusso da generare o delle modifiche da applicare. Le variabili e le sottoscrizioni a eventi si configurano nei pannelli dedicati; questi riferimenti descrittivi non aggiungono proprietà al payload del tool. Campi del catalogo: [designer.phase.name] Nome della fase: Dai alla fase un nome riconoscibile nel processo, distinto dal suo codice tecnico. [designer.task.kind] Tipo dell’attività: Scegli la forma di lavoro necessaria al processo; controlla la configurazione quando cambi tipo. [designer.variables.key] Chiave della variabile: Identifica la variabile nelle espressioni; usa una chiave stabile e distinta dalle altre dello stesso ambito. [designer.variables.type] Tipo della variabile: Scegli il tipo che descrive il valore: stringa, numero, booleano oppure segreto da proteggere. |
| applyChanges | boolean | no | Se true, salva gli stati generati nel flusso esistente (default false — solo preview). Ignorato quando si crea un flusso nuovo: in quel caso si salva sempre. |
| categoryId | string | no | Categoria del nuovo flusso (usata solo se flowId è omesso). In un tenant con categorie ristrette una chiave non Admin può creare solo in una categoria su cui ha il diritto di modifica (livello manage); se omessa il flusso nasce senza categoria. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "flowId": {
      "type": "string",
      "format": "uuid",
      "description": "ID del flusso esistente su cui operare. Se omesso, ne viene creato uno nuovo."
    },
    "name": {
      "type": "string",
      "maxLength": 200,
      "description": "Nome del nuovo flusso (usato solo se flowId è omesso)"
    },
    "prompt": {
      "type": "string",
      "description": "Descrizione del flusso da generare o delle modifiche da applicare. Le variabili e le sottoscrizioni a eventi si configurano nei pannelli dedicati; questi riferimenti descrittivi non aggiungono proprietà al payload del tool.\nCampi del catalogo: [designer.phase.name] Nome della fase: Dai alla fase un nome riconoscibile nel processo, distinto dal suo codice tecnico.\n[designer.task.kind] Tipo dell’attività: Scegli la forma di lavoro necessaria al processo; controlla la configurazione quando cambi tipo.\n[designer.variables.key] Chiave della variabile: Identifica la variabile nelle espressioni; usa una chiave stabile e distinta dalle altre dello stesso ambito.\n[designer.variables.type] Tipo della variabile: Scegli il tipo che descrive il valore: stringa, numero, booleano oppure segreto da proteggere."
    },
    "applyChanges": {
      "type": "boolean",
      "description": "Se true, salva gli stati generati nel flusso esistente (default false — solo preview). Ignorato quando si crea un flusso nuovo: in quel caso si salva sempre."
    },
    "categoryId": {
      "type": "string",
      "format": "uuid",
      "description": "Categoria del nuovo flusso (usata solo se flowId è omesso). In un tenant con categorie ristrette una chiave non Admin può creare solo in una categoria su cui ha il diritto di modifica (livello manage); se omessa il flusso nasce senza categoria."
    }
  },
  "required": [
    "prompt"
  ],
  "additionalProperties": false
}
```
