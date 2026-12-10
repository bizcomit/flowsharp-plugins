# Prova uscita: contratto della previsione

`POST /api/v1/flows/:id/simulate-rules` e MCP `simulate_flow_rules` chiamano lo stesso servizio core. Il corpo REST non contiene `flowId` né `tenantId`; MCP aggiunge `flowId` e usa il tenant della chiave. Gli schemi canonici sono `RuleSimulationRequestSchema` e `RuleSimulationResultSchema`. Questi campi sono input temporanei della prova e non diventano proprietà persistite di `FlowDesignPayload`. Per verificare salvabilità e pubblicabilità usa `validate_flow_design`.

| Campo | Forma / significato |
|---|---|
| `statusId` | Obbligatorio, ID della fase del design salvato o del corpo |
| `mode` | `evaluation` (default) oppure `timeout` |
| `design` | `FlowDesignPayload` completo, anche non salvato; ammesso soltanto su una Bozza |
| `cause` | `ordinary` oppure `event`; gli eventi ricevuti attivano il canale evento della fase Human |
| `input.data` | Oggetto JSON; profondità massima 10 |
| `input.title`, `input.score`, `input.metadata` | Titolo e metadati per la prova. Usa lo score della pratica prima degli esiti simulati della fase |
| `input.tasks[]` | Al massimo 50, ID della fase selezionata, senza duplicati. `status`: Pending, Running, AwaitingHuman, Done, Skipped, Failed. Omettere il task significa NotStarted. Opzionali: `outcome`, `note` (max 4.000 caratteri), `rating`, `errorCode` per i codici di contatto partecipante supportati, `retryPending` |
| `input.receivedEvents[]` | Al massimo 20, `{ eventName, payload? }`; payload oggetto JSON. Nomi estranei alle sottoscrizioni sono ignorati con avviso |
| `input.awaitingWip` | Riproduce la coda WIP; non riserva capacità |

Limite complessivo 1 MiB. Il servizio core e la REST restituiscono 422 per task fuori dalla fase e stati non ammessi con `details[].path`, senza valori. Il trasporto MCP può rifiutare prima la forma degli argomenti con `INVALID_ARGUMENT`. Fase assente: 404. Destinazione assente dal design: regola esclusa con `TARGET_NOT_IN_DESIGN`. Regola verso una fase presente ma senza arco: corpo rifiutato 422; design salvato incoerente dichiarato non simulabile. Loop/finali: `not_simulatable`, senza risultato parziale. Le relazioni runtime con sotto-pratiche e Loop non sono ricostruite.

Esempio sintetico su una Bozza (gli ID devono appartenere al design usato nella prova):

```json
{
  "mode": "evaluation",
  "statusId": "phase-approval",
  "input": {
    "data": { "amount": 1200 },
    "score": 2,
    "tasks": [{ "taskId": "task-approval", "status": "Done", "outcome": "approve" }],
    "receivedEvents": [],
    "awaitingWip": false
  }
}
```

Il `design` non salvato può essere aggiunto alla stessa richiesta soltanto su una Bozza. Una risposta di esempio, con diagnostiche opzionali omesse:

```json
{
  "simulation": { "kind": "forecast", "guarantee": false, "mode": "evaluation", "designSource": "saved", "flowStatus": "Draft", "flowRevision": 1 },
  "outcome": "transition",
  "winningRule": { "ruleId": "rule-approve", "priority": 1, "isDefault": false },
  "target": { "statusId": "phase-approved", "name": "Approvata" },
  "via": "rules",
  "blocked": null,
  "score": {
    "input": 2,
    "tasks": 10,
    "total": 12,
    "byTask": [{ "taskId": "task-approval", "outcome": "approve", "score": 10 }]
  },
  "rules": [
    { "ruleId": "rule-approve", "priority": 1, "isDefault": false, "result": "matched" },
    { "ruleId": "rule-default", "priority": 99, "isDefault": true, "result": "not_evaluated", "reason": "HIGHER_PRIORITY_MATCHED" }
  ],
  "notExecuted": [{ "kind": "sub_items" }, { "kind": "task", "taskId": "task-approval", "type": "Manual" }],
  "warnings": []
}
```

`outcome`: transition, blocked, waiting, no_match, not_simulatable. `via`: rules, default, explicit-target, single-allowed oppure null. `blocked` contiene motivo, task nominati con stato e campi mancanti; `winningRule` e `target` possono essere null. `rules[].result`: matched, not_matched, error, inert, not_evaluated, excluded. Le note descrivono forma e motivo, senza valori inseriti. Dopo la prima regola vera non si valutano le successive; budget JS esaurito: `excluded/JS_BUDGET`.

Il campo facoltativo `score` riporta la base, la somma dei punteggi configurati degli esiti completati e il totale letto dalle regole. Nell’esempio l’esito `approve` vale 10 punti nel design. `byTask` elenca i contributi diversi da zero.

Per la scadenza imposta `mode: timeout`: la destinazione esplicita non ha una regola vincente (`winningRule: null`); è mantenuto il recupero preliminare degli eventi già registrati. Auto-anello: blocked/TIMEOUT_SELF_LOOP; nessuna scadenza configurata: warning TIMEOUT_NOT_CONFIGURED e la prova procede. Bloccanti manuali ed eventi trattenuti hanno gli stessi motivi del motore. Le variabili secret sono assenti e le regole che le usano restano non valutate (`SECRET_VARIABLE_NOT_SIMULATED`); le variabili pubbliche si leggono senza restituirne i valori. Le regole che leggono task di altre fasi restano non valutate (`TASK_OUTSIDE_PHASE_NOT_SIMULATED`): la prova conosce solo i task della fase. Una regola senza destinazione è ignorata come al salvataggio e non decide l’esito. Se una regola non valutata ha priorità uguale o più alta della vincente, o nessuna regola valutata è vera, l’esito è `not_simulatable` con motivo `OUTCOME_DEPENDS_ON_UNSIMULATED_RULE` e un warning con lo stesso codice per ogni regola che decide: nessuna destinazione. `notExecuted` dichiara task, AI di fase e sotto-pratiche, senza eseguirli.

Nessun input è salvato o loggato. La previsione non crea pratiche, task, eventi, storico, audit, outbox o job e non chiama provider, webhook o script Auto. Gli esiti e gli output di queste attività sono input. `guarantee: false` resta obbligatorio in ogni risultato: non certifica il comportamento futuro di una pratica né una catena di fasi. Ruolo Admin/FlowDesigner, scope e ACL di lettura; 30/min per utente REST o chiave MCP. Gli errori sono descritti nella reference API.

Il servizio non aggiunge scritture di dominio. L’autenticazione comune può aggiornare metadati di sessione o chiave o registrare rifiuti di sicurezza, senza includere i dati della prova.
