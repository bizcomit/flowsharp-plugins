---
name: mag-automate
description: Realizza il processo confermato nel Metodo M.A.G. di FlowSharp usando il Designer e KPI solo sulla nuova Bozza; pubblica esclusivamente su decisione registrata.
version: 0.2.0
---

# mag-automate

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere.

Leggi `${CLAUDE_PLUGIN_ROOT}/method/phases.md`, `${CLAUDE_PLUGIN_ROOT}/method/publish-advice.md` e `${CLAUDE_PLUGIN_ROOT}/method/evidence-rules.md`.

## Processo futuro e Designer
Esegui passo 0. Serve processo confermato e decisione di passaggio di Measure registrata; se manca resta una proposta in Bozza e non proporre pubblicazione.
Invoca le skill del Designer: `understand-process` → `design-flow`/`edit-flow` → `validate-and-repair` → `review-and-save`. Sono l'unica via di scrittura dei flussi; non duplicarne il protocollo. Rispetta contratto servito, mandato, anteprima/diff, apply idempotente e rilettura; annota id/versione/stato in flowsharp-flows.md. Nessuna scrittura da processi non confermati.

Verifica → crea con requestId → registra: flowsharp-objects.md, poi `get_flow` e `list_flow_kpis` per id. Prenota requestId stabile prima di ogni creazione. Dopo la nuova Bozza usa `get_flow_kpi_context` e `create_flow_kpi` con flowId, key, label, format e unità/perimetro coerenti con la baseline. Non creare KPI sul pubblicato: FLOW_NOT_DRAFT → nuova versione tramite Designer, mai aggirare. Registra gli id reali; dopo timeout ripeti gli stessi argomenti e la stessa requestId.

Rileggi `get_initiative`; usa `advance_initiative` per planned poi in_progress con expectedStatusKey reale e comment. Conflitto → rileggi e chiedi, mai mossa generica su item di sistema. Questa azione non accetta requestId: prima di ritentare verifica lo stato. Non raggiungere verified per transizione.

## Consiglio e mandato
Applica i cinque segnali di publish-advice.md, una riga di motivazione per segnale. Registra in flowsharp-flows.md la decisione esplicita della persona, id/versione, data, ruolo e perimetro. `publish_flow` solo se il mandato esiste, publishable è positivo, requisiti chiusi e Measure decisa; altrimenti Bozza obbligata senza proposta di pubblicazione.

`create_item` e `get_item` solo dopo pubblicazione confermata su Published, con dati sintetici e casi ordinari, rifiuti corretti, incompleti, errori di integrazione e recupero. create_item non offre requestId: conserva un riferimento sintetico stabile, verifica gli item con le letture ammesse e chiedi se l'esito dopo timeout è incerto. Con Bozza scrivi solo il piano in mag-acceptance.md, nessuna organizzazione di prova. Registra esiti e accettazione operatori, assistenza, alternativa manuale, responsabile tecnico e data di avvio. Solo alla data di avvio muovi l'iniziativa a live con stato atteso.

Non usare `ai_generate_flow` come ripiego.
Non usare `transition_item` sugli item di sistema.
Non usare `force_transition`, `raise_event` né `publish_flow` come ripiego senza mandato registrato.

Permessi/licenze/tool mancanti: proposta nel file di fase e limite dichiarato con chi può sbloccarlo. A ogni creazione aggiorna flowsharp-objects.md, a fine sessione mag-log.md; proponi upload dei file cambiati con documentId corretto.

## Limite delle misure operative
Il contratto crea definizioni Flow, non KPI Item né campi dichiarati. Un'aggregazione usa soltanto data.<path> dichiarato o kpi.<key> Item già esistente nel contesto: metric.<nome> non è una sourceRef aggregabile. Se mancano, scrivi la proposta in flowsharp-flows.md e chiedi la configurazione nell'interfaccia; non inventare un tool o una misura. Il copione sintetico crea un riferimento costante dichiarato (20 minuti/caso), etichettato come stima: non misura automaticamente il lavoro e non è un beneficio ottenuto. Grow resta un piano finché la misura operativa non è configurata.
