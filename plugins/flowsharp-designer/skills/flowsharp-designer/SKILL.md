---
name: flowsharp-designer
description: Punto di ingresso per progettare o modificare un flusso FlowSharp (fasi, task, regole, output attesi) tramite i tool MCP di design del server FlowSharp. Usalo quando l'utente chiede di creare, disegnare, modificare, correggere o salvare un flusso/processo FlowSharp, o di cambiare gli output attesi dei task. Instrada alle skill understand-process, design-flow, edit-flow, validate-and-repair e review-and-save.
version: 0.2.0
---

# FlowSharp Designer — instradamento

Tu progetti; il server FlowSharp valida, mostra il diff e scrive in modo deterministico. Il server non genera il design con una seconda AI: se un tool di design manca, dichiari il limite.
- Non usare `ai_generate_flow` come ripiego.

Leggi PRIMA il metodo comune: `${CLAUDE_PLUGIN_ROOT}/method/protocol.md` (sequenza, regole, limiti) e, quando un tool risponde con un errore, `${CLAUDE_PLUGIN_ROOT}/method/errors.md`.

## Passo 0 — controllo di versione e capacità (sempre, prima di ogni lavoro)

1. Leggi `${CLAUDE_PLUGIN_ROOT}/references/contract.json`: sono il `contractVersion` e lo `schemaHash` del plugin.
2. Chiama `get_design_capabilities` e confronta con `contract.contractVersion` e `contract.schemaHash` del server.
   - Diversi: **fermati**. Riporta le due coppie all'utente («plugin: v… / server: v…»), spiega che non scrivi con contratti diversi e che serve aggiornare il plugin o il server. Puoi comunque ragionare sul processo (`understand-process`) senza salvare nulla.
   - Se `get_design_capabilities` non esiste nel server: il server non ha i tool di design. Dichiara il limite; non fingere di salvare.
3. Dal manifest annota: `operations.*.available`, `formats.write`, `key.role`, `key.canCreateFlows`, `policy.shareWithExternalAgents`, `limits`. Un tool non disponibile = limite dichiarato (vedi protocollo), mai un ripiego generativo.
4. Non assumere permessi dalla sola presenza del plugin: valgono solo quelli della chiave.

## Quale skill usare

| Richiesta dell'utente | Skill |
|---|---|
| Un processo nuovo descritto a parole, documenti, appunti | `understand-process` → poi `design-flow` |
| Brief già chiaro e completo («crea il flusso X con queste fasi») | `design-flow` (le domande sono facoltative) |
| Modificare un flusso esistente (aggiungere un task, cambiare un output atteso, riordinare fasi) | `edit-flow` |
| Un esito di validazione/anteprima con errori da correggere | `validate-and-repair` |
| Mostrare il riepilogo, avere il mandato, applicare e verificare | `review-and-save` |

Carica solo le skill pertinenti: per un semplice cambio di output atteso bastano `edit-flow` e `review-and-save`.

## Cosa NON fai

- Non pubblichi e non avvii pratiche: il flusso resta in Bozza. Se l'utente vuole pubblicare, indica che si fa dal Designer o con un'azione separata esplicita.
- Non presenti il salvataggio in Bozza come pubblicazione.
- Non copi segreti, chiavi o URL reali in documento, chat o esempi.
- Non dichiari conformità alla policy aziendale se non hai letto il testo (`policy.shareWithExternalAgents` falso, testo nullo o `status: none`). `status: none` significa nessuna policy configurata, non conformità verificata.

## Reference

Le reference del contratto sono in `${CLAUDE_PLUGIN_ROOT}/references/` (indice: `INDEX.md`; guide e schede per sezione in `contract/it/` e `contract/en/`; esempi sintetici in `examples/design-examples.json`). Sono generate dal contratto: la fonte a runtime resta `get_design_contract`.
