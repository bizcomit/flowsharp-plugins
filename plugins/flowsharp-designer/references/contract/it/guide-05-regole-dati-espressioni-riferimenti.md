# Regole, dati, espressioni, riferimenti

Regole JSON: alberi `all`/`any`/`not`, operatori del vocabolario canonico, field/value e target adiacente nel grafo; priorità e regola di default esplicite. L'elenco degli operatori accettati e il normalizzatore esistente sono esposti per descrivere il comportamento attuale, senza introdurre nuovi alias. `evalMode: "js"` consuma JavaScript booleano nella sandbox; il JSON non deve sostituirlo. Target vuoto ha una semantica di rimozione/non creazione della regola, non una destinazione inventata.

Schema dei dati delle pratiche, form e schema del design sono distinti. Percorsi di output e riferimenti Ask devono essere dichiarati; chiavi riservate del runtime non diventano campi business. I campi Documento richiedono riferimenti/configurazioni canonici e i loro controlli di pubblicazione; non trasportare un allegato come oggetto libero.

La sezione `data_forms` riporta le opzioni del Data Schema. Mantieni il tipo base quando dichiari `format` su una stringa, `enum` su uno scalare oppure `items.type` su un elenco di testi o numeri. La modalità strict applica questi vincoli alle nuove scritture.

Per un’anteprima dai campi dichiarati usa `preview_form_from_fields` o `POST /flows/:id/form-from-fields`. Il contratto `data_forms` descrive gli input e il risultato. L’anteprima è disponibile a livello `manage` e il salvataggio resta un’operazione di design separata.

I template del canale ricevono il contesto del chiamante: `item.data`, metadati dell'item e variabili `flow.vars`/`global.vars` quando disponibili. Il namespace `library` può esistere solo se già fornito: questo contratto non aggiunge RAG o letture della Library. Il contesto è governato e specifico del campo: non presumere che un'espressione supportata nel corpo Webhook sia supportata nell'URL o negli header. Lo script Auto riceve `item` e capability esplicite, non l'ambiente completo di Node. I ritorni e le scritture sono distinti anche nelle regole.

Provider, assistant/preset, connettori, eventi, SOP, utenti/team e sottoprocessi si risolvono nel tenant autorizzato; mai UUID o endpoint di clienti inventati. Ruolo, scope della chiave quando pertinente, ACL di categoria/flusso, proprietà dei riferimenti e stato della versione sono verifiche separate. Variabili secret sono segnaposti nel portabile e vanno riconfigurate nella destinazione. Nessuna policy, prompt del wizard, credenziale o dato reale è aggiunto all'export. I marker di redazione non provano eseguibilità.
