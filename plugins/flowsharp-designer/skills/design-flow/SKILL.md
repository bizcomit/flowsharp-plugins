---
name: design-flow
description: Traduce un brief chiaro in un nuovo flusso FlowSharp (fasi, task, regole, dati) e lo porta fino all'anteprima tramite i tool MCP di design. Usalo per creare un flusso nuovo dopo understand-process o quando il brief è già completo.
version: 0.2.0
---

# Progettare un flusso nuovo

Prerequisiti: passo 0 di `flowsharp-designer` e, se il processo non è chiaro, `understand-process`. Metodo comune e regole: `${CLAUDE_PLUGIN_ROOT}/method/protocol.md`. Errori: `${CLAUDE_PLUGIN_ROOT}/method/errors.md`.

Per creare serve `key.canCreateFlows` vero e `operations.preview/apply` disponibili: altrimenti dichiara il limite e fermati dopo la validazione.

## Passi

1. **Leggi il contratto per sezione**, non tutto: `get_design_contract` con `contractVersion` e `schemaHash` del plugin per `phases`, `tasks` e le sezioni `task_config.<Tipo>.<modo>` dei tipi che userai (Manual, Auto, Webhook, AI, Event). Per i campi di regole `rules`, per i riferimenti `references`. Offline: schede in `${CLAUDE_PLUGIN_ROOT}/references/contract/it/sheet-<sezione>.md`.
2. **Riferimenti reali.** Rileggi `get_design_context` per assegnatari, ruoli, provider, connettori, eventi, sottoprocessi. Usa solo gli id/nomi restituiti.
3. **Scegli le modalità giuste.** Lavoro umano → task `Manual`; attesa/decisione → fase `Human`; automazioni → solo tipi per cui esiste la capacità reale (connettore, provider, evento). Esempi sintetici validati: `${CLAUDE_PLUGIN_ROOT}/references/examples/design-examples.json` (e `${CLAUDE_PLUGIN_ROOT}/examples/`). Non copiare id di esempio nel flusso: genera UUID nuovi.
4. **Scrivi il `FlowDesignPayload`** (nome, fasi con `id` UUID nuovo, `code`, `type`, **`sortOrder` esplicito per OGNI fase**, `isInitial`/`isFinal`, `allowedTransitions`, task con `executionOrder`, `type`, `description`, `code`, `config`). Una fase iniziale e almeno una finale. Per ogni task `Manual` scrivi `config.instructions` e `config.expectedOutput` concreti.
5. **Capacità mancanti = lavoro manuale esplicito.** Se un passo non è automatizzabile oggi, crea il task `Manual` con istruzioni chiare e riporta il requisito aperto nel riepilogo. Mai Script/Webhook vuoti o finti.
6. **Non scrivere** campi non persistiti o di writer dedicato (`stickyNotes`, `positionX/Y`, `wipReleasePolicy`, `categoryId`, `dataSchema`, form del flusso, variabili, KPI, viste): vedi protocollo. Se servono, annota che si configurano a parte.
7. **Valida.** `validate_flow_design` con `format: "FlowDesignPayload"`, `document`, `expectedContract` (il tuo, verificato al passo 0). Niente `flowId` = nuovo flusso. Se `saveable.ok` è falso passa a `validate-and-repair`.
8. **Anteprima.** `preview_flow_design` con gli stessi argomenti. Passa a `review-and-save` con `planId`, `planHash`, `diff`, `normalizations`, `openRequirements`, `missingCapabilities`.

## Regole

- Documento sintetico e proprio: nessun dato di cliente copiato da esempi, nessun segreto.
- Il nome del flusso è breve e valido; se rifiutato (`FLOW_NAME_INVALID`) proponi un altro.
- Non usare altri generatori al posto di questa sequenza: se manca un tool, dichiara il limite.
- Non usare `ai_generate_flow` come ripiego.
- Un'anteprima crea solo un piano temporaneo (30 minuti): non è un salvataggio.
