---
name: flowsharp-mag
description: Conduce e instrada una sessione del Metodo M.A.G. di FlowSharp; usa per avvio, scelta della fase e controllo del progetto.
version: 0.2.0
---

# flowsharp-mag

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere. I file method/ citati qui sono relativi a `${CLAUDE_PLUGIN_ROOT}`.

## Avvio e instradamento
Leggi il protocollo e method/role-profiles.md. Verifica che FlowSharp Designer sia installato accanto sulla stessa connessione, almeno nella versione minima dichiarata nel protocollo. Non simularne la presenza. Leggi tools/list: i tool assenti restano un limite, non tentare chiamate equivalenti.

1. Prima di ogni lavoro chiama `get_design_capabilities`, poi `get_organization`. Confronta id e name con organizzazione_id e organizzazione_flowsharp di qualunque cartella locale esistente. Se diversi, stop: «chiave del cliente sbagliato», nessuna chiamata ulteriore. Non leggere gli altri file del progetto prima di questo confronto.
2. Se l'organizzazione coincide e la cartella esiste: invoca mag-resume. Se manca e la chiave è Admin/FlowDesigner non limitata a flussi: cerca con `list_library` e scope mag_projects, tutte le pagine e tutti i discendenti. Recupera prima l'intestazione del registro o del diario tramite `get_document_text`, confronta id/nome; non continuare se diversi. Se trovato ricostruisci con mag-resume, se assente usa mag-brief.
3. Con Operator/ReadOnly o scope limitato non chiamare la Libreria di progetto: lascia la proposta locale, dichiara il limite e chi può sbloccarlo. Non presentare l'assenza di permessi come un progetto inesistente.
4. Instrada brief → mag-brief; fonti → mag-ingest-context; processo da confermare → mag-interview; baseline e opportunità → Measure; design confermato → Designer; verifica → Grow. Usa solo le skill installate in questa versione; non inventare un'implementazione di una fase ancora assente.

Prima domanda del brief: «Sei un consulente MAG, un FlowSharp Integration Partner o il cliente utilizzatore?»; il ruolo metodologico non eleva key.role. Registra punto di ripresa e limiti in mag-log.md.
