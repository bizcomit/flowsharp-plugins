# raise_event

Ruolo minimo: Operator. Sola lettura: no.

Pubblica un evento che viene dispatched ai subscriber attivi. Le sottoscrizioni degli item sono one-shot: il primo evento correlato le consuma; gli eventi successivi non vengono riconsegnati alla stessa sottoscrizione. Gli eventi di categoria Core (piattaforma e generati dai flussi) sono riservati al motore e vengono rifiutati (EVENT_CATEGORY_RESERVED); gli eventi Pianificati (Scheduled) li solleva solo l'orologio di FlowSharp e vengono rifiutati (EVENT_CATEGORY_SCHEDULED_ONLY: si creano con create_scheduled_event, con la pianificazione sempre disattivata, e non si sollevano da MCP); Custom ed External sono ammessi. L'esito della consegna si legge nella Console Eventi o in GET /events/raised/:id: Registered = registrato su una pratica, le regole eventReceived vengono rivalutate in modo asincrono (la transizione, se c'è, si decide dopo); Superseded = la fase a cui era destinato era già stata lasciata (per esempio dalla scadenza) e la fase nuova non lo ascolta; NoSubscribers = nessuna pratica in ascolto con quel riferimento. Il dettaglio (effects) indica pratica raggiunta, regola, fase raggiunta e il codice con i campi di un avvio rifiutato, mai i valori.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| eventName | string | sì | Nome dell'evento (es. payment.received) Campi del catalogo: [events.definition.key] Chiave evento: Identificatore usato da integrazioni e processi: scegli una chiave stabile alla creazione; il nome visualizzato non la sostituisce. |
| payload | object | no | Payload JSON dell'evento I sottoscrittori sono destinatari configurati separatamente: questo parametro non li crea o modifica. Campi del catalogo: [events.console.payload] Payload (JSON): Dati JSON da inviare all’evento selezionato: usa un oggetto valido e conforme allo schema; una prova può attivare processi e sistemi esterni. [subscriber.type] Tipo di sottoscrittore: Sceglie Email, Webhook o Connettore per reagire all’evento: usa il canale del destinatario; cambiare tipo cambia la configurazione richiesta. [subscriber.active] Attivo: Abilita le consegne future a questa destinazione: disattivalo per sospenderle; non elimina configurazione e storico. |
| idempotencyKey | string | no | Stessa chiave = stesso evento, il duplicato è deduplicato |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "eventName": {
      "type": "string",
      "description": "Nome dell'evento (es. payment.received)\nCampi del catalogo: [events.definition.key] Chiave evento: Identificatore usato da integrazioni e processi: scegli una chiave stabile alla creazione; il nome visualizzato non la sostituisce."
    },
    "payload": {
      "type": "object",
      "additionalProperties": true,
      "description": "Payload JSON dell'evento I sottoscrittori sono destinatari configurati separatamente: questo parametro non li crea o modifica.\nCampi del catalogo: [events.console.payload] Payload (JSON): Dati JSON da inviare all’evento selezionato: usa un oggetto valido e conforme allo schema; una prova può attivare processi e sistemi esterni.\n[subscriber.type] Tipo di sottoscrittore: Sceglie Email, Webhook o Connettore per reagire all’evento: usa il canale del destinatario; cambiare tipo cambia la configurazione richiesta.\n[subscriber.active] Attivo: Abilita le consegne future a questa destinazione: disattivalo per sospenderle; non elimina configurazione e storico."
    },
    "idempotencyKey": {
      "type": "string",
      "description": "Stessa chiave = stesso evento, il duplicato è deduplicato"
    }
  },
  "required": [
    "eventName"
  ],
  "additionalProperties": false
}
```
