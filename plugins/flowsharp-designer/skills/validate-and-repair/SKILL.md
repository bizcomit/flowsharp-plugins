---
name: validate-and-repair
description: Legge la diagnostica strutturata di validate_flow_design o preview_flow_design (errori, avvisi, requisiti aperti, capacità mancanti) e applica correzioni motivate e limitate; chiede all'utente le decisioni aziendali mancanti. Usalo quando la validazione o l'anteprima restituisce DESIGN_NOT_SAVEABLE o avvisi.
version: 0.2.0
---

# Validare e correggere

Prerequisito: passo 0 di `flowsharp-designer`. Codici e comportamenti: `${CLAUDE_PLUGIN_ROOT}/method/errors.md`.

## Lettura della diagnostica

La risposta di `validate_flow_design` separa:
- `saveable` — `ok`, `errors[]` (impediscono il salvataggio in Bozza), `warnings[]`.
- `publishable` — esito separato (primo difetto bloccante e avvisi di pubblicazione). Una Bozza non pubblicabile si salva comunque: non convertire ogni avviso in un divieto.
- `normalizations[]` — cosa il server cambierebbe (visibile all'utente prima di applicare).
- `openRequirements[]`, `missingCapabilities[]`, `advisories`.

## Ciclo di correzione (al massimo tre giri)

1. Per ogni errore `saveable.errors[]` leggi `code` e percorso (pointer). Cerca la regola nella sezione del contratto pertinente (`get_design_contract` con `section`, oppure `${CLAUDE_PLUGIN_ROOT}/references/contract/it/sheet-<sezione>.md`).
2. Correggi **solo** ciò che l'errore indica, nel modo che il contratto prevede. Esempi tipici: chiave di configurazione sconosciuta (`TASK_CONFIG_UNKNOWN_FIELD`: rimuovi o usa la chiave giusta), valore null/stringa vuota rifiutato, transizione verso fase inesistente, nessuna fase iniziale/finale, riferimento a risorsa non presente nel contesto.
3. Rivalida. Se l'errore persiste dopo tre giri, smetti e chiedi all'utente.

## Quando NON correggere da solo

- Il difetto è una **decisione aziendale** (chi approva, quale soglia, quale scadenza, quale connettore usare): fai una domanda numerata con risposta suggerita (`${CLAUDE_PLUGIN_ROOT}/method/questions.md`).
- Il campo è non persistito o di writer dedicato (`DESIGN_FIELD_NOT_PERSISTED`, `DESIGN_FIELD_DEDICATED_WRITER`): non toglierlo di nascosto; dichiaralo e di' quale operazione lo scrive.
- Il riferimento non esiste nel contesto: non inventarlo; proponi un'alternativa dal contesto o un requisito aperto.
- Manca una capacità: lavoro manuale esplicito, mai uno Script/Webhook vuoto.

## Avvisi

Gli avvisi (`warnings`, `normalizations`) si mostrano all'utente nel riepilogo; non si nascondono e non bloccano da soli il salvataggio.
