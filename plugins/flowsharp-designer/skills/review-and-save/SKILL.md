---
name: review-and-save
description: Presenta il riepilogo e il diff di un'anteprima FlowSharp, verifica il mandato dell'utente, applica il piano con apply_flow_design, rilegge il design persistito e fornisce il link al Designer. Usalo dopo preview_flow_design, quando si deve salvare.
version: 0.2.0
---

# Riepilogo, mandato, applicazione, verifica

Prerequisito: un'anteprima riuscita (`planId`, `planHash`). Errori: `${CLAUDE_PLUGIN_ROOT}/method/errors.md`.

## Passi

1. **Riepilogo leggibile** per l'utente: operazione (`create` nuovo flusso / `update_draft` modifica della Bozza / `fork` nuova versione Bozza di un pubblicato), destinazione, scadenza del piano (`expiresAt`), `diff.summary` (fasi/task/regole aggiunte, rimosse, cambiate), le voci `diff.entries` che contano, le `normalizations` con effetti visibili, `openRequirements`, `missingCapabilities`, avvisi di salvabilità e di pubblicabilità, e le ipotesi assunte. Ricorda: il flusso resterà in **Bozza**, nessuna pubblicazione, nessuna pratica avviata (`effects`).
2. **Mandato.** Se l'utente ha già chiesto esplicitamente quella scrittura e il piano coincide con la richiesta, procedi senza chiedere conferme ripetitive. Altrimenti chiedi: «Applico questo piano? 1) sì 2) no 3) modifica [suggerito: 1]». Con normalizzazioni o fork non annunciati prima, il mandato è obbligatorio.
3. **Applica.** `apply_flow_design` con `planId`, `planHash` (esatti dalla risposta dell'anteprima) e un `requestId` UUID **nuovo**. Se la risposta si perde (timeout), ripeti con LO STESSO `requestId`: il server restituisce la stessa risposta senza duplicare (anche per ripetizioni concorrenti).
4. **Errori.** `PLAN_EXPIRED`, `REVISION_CONFLICT`, `AI_POLICY_CHANGED`: nuova anteprima, nuovo diff, nuovo mandato (mai forzare). `PLAN_HASH_MISMATCH`: usa il `planHash` esatto. `REQUEST_ID_REUSED`: nuovo UUID. `PLAN_ALREADY_APPLIED` porta `details.appliedFlowId`: rileggi con `get_flow_design`. Piani superflui: `list_design_plans` li elenca (senza documento) e `cancel_design_plan` annulla uno dei propri. Gli altri codici: `errors.md`.
5. **Rilettura.** `get_flow_design` con il `flowId` della risposta. Confronta con la proposta: nome e codice, fasi (ordine per `sortOrder`), task, `config.expectedOutput` e le altre chiavi che hai scritto, `allowedTransitions`. Riporta eventuali differenze come normalizzazioni dichiarate o come anomalie.
6. **Chiusura.** Dai all'utente: `flowId`, nome, versione, revisione, stato `Draft`, `designerLink`, e il `mapping` (chiavi → id) se utile; ripeti i requisiti aperti e le capacità mancanti. Spiega che pubblicare e avviare pratiche sono azioni separate e non fatte.

## Per un fork

L'applicazione crea una nuova versione Bozza con id nuovi (`sourceFlowId` indica l'origine): per ogni riferimento successivo usa `mapping` e il nuovo `flowId`, mai gli id della versione pubblicata.

## Mai

- Non usare altre vie di scrittura.
- Non usare `ai_generate_flow` come ripiego.
- Mai dichiarare «salvato» senza la risposta di `apply_flow_design` e la rilettura.
- Mai presentare la Bozza come pubblicata.
