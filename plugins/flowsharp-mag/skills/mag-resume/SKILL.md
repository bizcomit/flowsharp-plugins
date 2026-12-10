---
name: mag-resume
description: Riprende un progetto del Metodo M.A.G. di FlowSharp da cartella o Libreria, verifica identità e oggetti senza duplicarli.
version: 0.2.0
---

# mag-resume

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere. I file method/ citati qui sono relativi a `${CLAUDE_PLUGIN_ROOT}`.

## Ripresa verificabile
Leggi method/project-files.md e method/errors.md. Prima di ogni lettura del progetto esegui get_design_capabilities e get_organization come nel passo 0: id e nome diversi dall'intestazione → stop, nessuna chiamata oltre.

Se non hai la cartella e sei Admin/FlowDesigner con scope ammesso usa `list_library` con scope mag_projects, tutte le pagine/cartelle discendenti. Recupera prima il registro/diario via `get_document_text`, confronta organizzazione_id e organizzazione_flowsharp, poi ricostruisci i 14 file e verifica che tutte le intestazioni concordino. Un altro utente può riprendere con la stessa organizzazione ma non deve presumere replay server fra identità diverse. Con Operator/ReadOnly/scope limitato dichiara il limite e chiedi a un FlowDesigner una consegna ammessa, senza fingere accesso o enumerare la cartella. Non trasformare un errore di lettura in «oggetto assente».

Leggi mag-log.md e flowsharp-objects.md. Per ogni riga verifica l'id: `get_initiative` per iniziative; `get_flow` per flussi; `list_flow_kpis` sul flowId registrato per KPI; `list_process_baselines` sulla mappa registrata per baseline; `list_process_maps` per mappe; `list_library` per documenti/cartelle. Registra stato reale e data verifica. Registra anche relazioni mapId/flowId, argomenti e requestId nel diario. Eventuali righe mancanti o non più accessibili sono divergenze da segnalare e chiedere, mai ricrea in silenzio.

Verifica → crea con requestId → registra vale solo per un oggetto nuovo approvato. Per richiesta prenotata con esito incerto e stesso attore ripeti stessi argomenti e stessa requestId; con attore diverso prima riconcilia tramite letture e chiedi, non assumere dedup trasversale. REQUEST_ID_REUSED → rileggi e chiedi; niente nuovo id per aggirare. Azioni senza requestId richiedono rilettura dello stato, non replay cieco.

Riparti dalla fase e dalla prima decisione aperta, tenendo intatti Bozza/pubblicazione e mandato esplicito. Proponi upload dei file cambiati con documentId della versione corretta. Chiudi aggiornando mag-log.md e le verifiche in flowsharp-objects.md.
