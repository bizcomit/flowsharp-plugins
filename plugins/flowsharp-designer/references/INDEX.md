# Reference del contratto di design / Design contract references

Generate dal contratto di design di FlowSharp — non modificare a mano / Generated from the FlowSharp design contract — do not edit by hand.
contractVersion: 1 — schemaHash: 2e14d4dec34f5f075c78bb5f340311e594c4fc8cdbde10daae5468707f06efe3

La fonte di verità a runtime è il contratto SERVITO dal server (`get_design_contract`): queste pagine servono per leggere offline il metodo, i livelli e i limiti. Se `get_design_capabilities` riporta una versione o un hash diversi, NON usare questi file per scrivere: dichiara il limite.

## Guide (IT)
- `contract/it/guide-01-consultazione-e-manutenzione.md` — Consultazione e manutenzione
- `contract/it/guide-02-tre-livelli-senza-conversioni-implicite.md` — Tre livelli, senza conversioni implicite
- `contract/it/guide-03-writer-e-omissione.md` — Writer e omissione
- `contract/it/guide-04-configurazioni-ed-eseguibilita.md` — Configurazioni ed eseguibilità
- `contract/it/guide-05-regole-dati-espressioni-riferimenti.md` — Regole, dati, espressioni, riferimenti
- `contract/it/guide-06-esempi-e-prove.md` — Esempi e prove
- `contract/it/guide-07-prova-uscita-contratto-della-previsione.md` — Prova uscita: contratto della previsione
- `contract/it/guide-08-schede-dei-campi-generate.md` — Schede dei campi generate

## Guides (EN)
- `contract/en/guide-01-reading-and-maintenance.md` — Reading and maintenance
- `contract/en/guide-02-three-layers-without-implicit-conversion.md` — Three layers, without implicit conversion
- `contract/en/guide-03-writers-and-omission.md` — Writers and omission
- `contract/en/guide-04-configuration-and-execution-readiness.md` — Configuration and execution readiness
- `contract/en/guide-05-rules-data-expressions-and-references.md` — Rules, data, expressions and references
- `contract/en/guide-06-examples-and-evidence.md` — Examples and evidence
- `contract/en/guide-07-try-exit-forecast-contract.md` — Try exit: forecast contract

## Schede campo per sezione / Field sheets per section
- `identity` — IT `contract/it/sheet-identity.md` · EN `contract/en/sheet-identity.md`
- `metadata` — IT `contract/it/sheet-metadata.md` · EN `contract/en/sheet-metadata.md`
- `phases` — IT `contract/it/sheet-phases.md` · EN `contract/en/sheet-phases.md`
- `tasks` — IT `contract/it/sheet-tasks.md` · EN `contract/en/sheet-tasks.md`
- `task_config.Manual.ordinary` — IT `contract/it/sheet-task_config.Manual.ordinary.md` · EN `contract/en/sheet-task_config.Manual.ordinary.md`
- `task_config.Manual.ask` — IT `contract/it/sheet-task_config.Manual.ask.md` · EN `contract/en/sheet-task_config.Manual.ask.md`
- `task_config.Auto.script` — IT `contract/it/sheet-task_config.Auto.script.md` · EN `contract/en/sheet-task_config.Auto.script.md`
- `task_config.Auto.delay` — IT `contract/it/sheet-task_config.Auto.delay.md` · EN `contract/en/sheet-task_config.Auto.delay.md`
- `task_config.Auto.spawn` — IT `contract/it/sheet-task_config.Auto.spawn.md` · EN `contract/en/sheet-task_config.Auto.spawn.md`
- `task_config.Webhook.http` — IT `contract/it/sheet-task_config.Webhook.http.md` · EN `contract/en/sheet-task_config.Webhook.http.md`
- `task_config.AI.llm` — IT `contract/it/sheet-task_config.AI.llm.md` · EN `contract/en/sheet-task_config.AI.llm.md`
- `task_config.AI.systemOne` — IT `contract/it/sheet-task_config.AI.systemOne.md` · EN `contract/en/sheet-task_config.AI.systemOne.md`
- `task_config.Event.emit` — IT `contract/it/sheet-task_config.Event.emit.md` · EN `contract/en/sheet-task_config.Event.emit.md`
- `rules` — IT `contract/it/sheet-rules.md` · EN `contract/en/sheet-rules.md`
- `data_forms` — IT `contract/it/sheet-data_forms.md` · EN `contract/en/sheet-data_forms.md`
- `expressions` — IT `contract/it/sheet-expressions.md` · EN `contract/en/sheet-expressions.md`
- `references` — IT `contract/it/sheet-references.md` · EN `contract/en/sheet-references.md`
- `integrations` — IT `contract/it/sheet-integrations.md` · EN `contract/en/sheet-integrations.md`
- `readiness` — IT `contract/it/sheet-readiness.md` · EN `contract/en/sheet-readiness.md`
- `security` — IT `contract/it/sheet-security.md` · EN `contract/en/sheet-security.md`

## Esempi / Examples
- `examples/design-examples.json` — 15 design di esempio SINTETICI + un documento portabile (`portable`); gli id sono segnaposto, nessun dato reale.
