# Esempi del plugin / Plugin examples

Documenti SINTETICI (nessun dato reale, id segnaposto): servono come forma di riferimento.

- `new-flow-rimborso-spese.design.json` — `FlowDesignPayload` per un flusso nuovo: lavoro manuale, verifica con esito e ritorno in correzione, registrazione contabile tenuta come lavoro manuale esplicito (nessun connettore inventato). Gli id vanno rigenerati (UUID nuovi) prima di ogni uso.
- `edit-expected-output.patch.json` — operazioni di patch tipizzata per modificare solo `config.expectedOutput` di un task.
- Altri esempi validati dal contratto: `../references/examples/design-examples.json`.

- `new-flow-controllo-documenti-loop.design.json` — fase Loop con titolo per elemento e regola JSON `duringLoop` su un conteggio di elementi approvati; il completamento avviene per ID istanza. Esempio sintetico: rigenerare gli UUID prima dell’uso. / Loop phase with a per-element title and a JSON `duringLoop` rule over approved-element counts; complete tasks by instance ID. Synthetic example: regenerate UUIDs before use.
- `../references/examples/design-examples.json`: `loop_single_phase` mostra la combinazione iniziale + Loop + finale con un solo outcome dall’ultima scrittura valida. / `loop_single_phase` shows a single initial + Loop + final phase with one outcome from the last valid write.
