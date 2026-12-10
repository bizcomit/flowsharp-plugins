---
name: mag-interview
description: Approfondisce un processo confermato nel Metodo M.A.G. di FlowSharp e ne costruisce scheda e mappa, massimo dieci domande per giro.
version: 0.2.0
---

# mag-interview

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere. I file method/ citati qui sono relativi a `${CLAUDE_PLUGIN_ROOT}`.

## Processo scelto e mappa
Leggi method/interview-guide.md, method/phases.md ed evidence-rules.md. Passo 0 obbligatorio; scegli e fai confermare il processo dall'inventario prima del lavoro sulla mappa.

Conduci fase per fase: inizio, fine, casi ordinari e varianti, eccezioni, ruoli, sistemi, documenti, volumi, tempi di lavoro e attesa, qualità/rilavorazioni, dati sensibili. Massimo dieci domande per giro, numerate con risposta suggerita, usando il profilo di conduzione. Ciò che manca resta requisito aperto. Scrivi domande/risposte/lacune in mag-interview.md e scheda confermata con riferimento alla mappa in mag-process.md.

Verifica → crea con requestId → registra: cerca la mappa in flowsharp-objects.md, controlla l'id con `list_process_maps`; un id scomparso si segnala e si chiede. Prepara la busta flowsharp.map/v2 secondo lo schema di `import_process_map`, prima dryRun: true. Mostra problemi ed effetti e raccogli conferma del processo e dell'importazione. Prenota requestId stabile prima dell'applicazione, poi applica senza cambiare gli argomenti e registra l'id restituito. Dopo timeout ripeti stessa requestId e stessa richiesta di applicazione. Non confondere il dry-run con una mappa creata.

Con `get_process_map_health` verifica struttura, costi e candidati disponibili. Se tool/ruolo/licenza/scope manca, conserva la mappa e le lacune come proposta nel file, dichiara chi può sbloccare. Non chiamare tool di generazione né creare una Bozza di flusso come scorciatoia. Aggiorna flowsharp-objects.md e mag-log.md.
