---
name: mag-measure
description: Stabilisce baseline e decisione di miglioramento nel Metodo M.A.G. di FlowSharp, dopo conferma di processo e perimetro.
version: 0.2.0
---

# mag-measure

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere.

Leggi `${CLAUDE_PLUGIN_ROOT}/method/phases.md`, `${CLAUDE_PLUGIN_ROOT}/method/evidence-rules.md` e `${CLAUDE_PLUGIN_ROOT}/method/project-files.md`.

## Baseline e scelta
Passo 0, processo confermato e mappa validata sono prerequisiti. Usa `get_process_map_health` per struttura, costi e candidati, `get_analytics` per osservazioni ammesse. Distingui origine, periodo, copertura, ipotesi, unità e popolazione. Il prima vive nella baseline, nei costi di mappa e in mag-baseline.md: nessun KPI sui flussi esistenti.

Verifica → crea con requestId → registra: cerca flowsharp-objects.md, verifica mapId con `list_process_maps` e baseline con `list_process_baselines`. Un id registrato assente si segnala e si chiede. Prenota requestId stabile prima di `propose_process_baseline` (mapId, name, windowFrom/windowTo in formato data); registra l'id. Usa `freeze_process_baseline` solo dopo accordo sui numeri: overrides fino a 100, ciascuno con target flow/sticker, id, field, value e reason (origine e ipotesi, 1–500 caratteri); nessun campo inventato. Rileggi la baseline e verifica lo stato frozen. Congelamento non accetta requestId: dopo timeout rileggi, non applicare un'azione cieca.

Confronta candidati per beneficio, fattibilità, investimento, rischio, dipendenze e disponibilità al cambiamento. Usa `list_initiatives` per verificare esistenti; prenota requestId prima di `create_initiative`, origin candidate/whatif/manual/ai_analysis secondo provenienza, mapId e sourceNodeId solo se noti. Registra id e richiesta; stessa requestId e argomenti dopo timeout. La decisione di passaggio è un accordo su intervento, criteri di successo, limiti di spesa e piano di verifica; scrivila in mag-opportunities.md e nella description dell'iniziativa. Usa `update_initiative` per aggiornare la descrizione verificata, non per creare duplicati. Se dati deboli: esperimento delimitato e data di riesame.

Senza map_costs o auto_tasks (`FEATURE_NOT_LICENSED`), ruolo, scope o tool: interrompi quella famiglia di chiamate, scrivi la proposta in mag-baseline.md e mag-opportunities.md, comunica il limite e chi può sbloccarlo, annota mag-log.md. Non presentare una proposta come baseline congelata o iniziativa reale. Non inventare simulate_process_baseline. Aggiorna flowsharp-objects.md a ogni creazione e mag-log.md a fine sessione.
