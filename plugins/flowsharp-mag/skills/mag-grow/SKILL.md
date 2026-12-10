---
name: mag-grow
description: Verifica e consolida il valore nel Metodo M.A.G. di FlowSharp confrontando periodi, misure e capacità liberata con limiti espliciti.
version: 0.2.0
---

# mag-grow

Leggi `${CLAUDE_PLUGIN_ROOT}/method/mag-protocol.md` prima di procedere.

Leggi `${CLAUDE_PLUGIN_ROOT}/method/phases.md` e `${CLAUDE_PLUGIN_ROOT}/method/evidence-rules.md`. Passo 0 e periodo di osservazione concordato prima della verifica.

## Verificare, valorizzare, replicare
Con `get_flow_kpi_values` e `get_analytics` leggi il dopo del flusso nuovo; confronta con baseline, costi di mappa e mag-baseline.md. Unità, perimetro, periodo e popolazione comparabili; dichiara volumi, stagionalità, complessità e altri cambiamenti. Con `get_initiative` verifica live; `verify_initiative` usa misura disponibile (days 1–90) oppure declaredSaving solo su dichiarazione esplicita con origine e ipotesi. Non inventare saving per rendere verificabile un oggetto; non ripetere una verifica già conclusa. Nessun requestId su verifica: dopo timeout rileggi stato e risultato.

Solo con Admin e saving_challenge: `list_saving_challenges`, `get_process_map_saving_report` e `get_saving_challenge_report` per letture, mai attivazione, scritture o modifica di obiettivi. FlowDesigner dichiara questo limite e chiede a un Admin un report autorizzato; non tenta una lettura Saving per aggirarlo.

Distingui atteso/ottenuto, misurato/stimato/dichiarato, capacità liberata/risparmio di spesa, beneficio operativo/ritorno investimento, proiezione/periodo chiuso. Verifica iniziativa e Saving Challenge hanno perimetri e formule diversi: dopo una nuova versione del flusso la verifica confronta per famiglia, la Challenge per versione esatta (volume e saving 0 per quel flusso). Verifica quando le pratiche della versione precedente si sono esaurite: con advisories OLDER_FLOW_VERSIONS_IN_WINDOW il saving è diluito e la verifica resta definitiva; un cambio di stato non certifica valore. Includi costi pertinenti una sola volta. Non attribuire fatturato al solo tempo liberato.

Scrivi mag-review.md: confronto prima/dopo, misura usata e limiti, qualità, adozione ed eccezioni; assegna l'impiego della capacità liberata a un ruolo responsabile con data di verifica. Considera crescita economica sostenibile, capacità di servizio e autonomia organizzativa. Decisione di chiusura: mantenere, estendere, correggere o interrompere; risultati deboli alimentano Measure. Aggiorna procedure, versioni e condizioni di riuso; prossimo ciclo con perimetro e accettazione nuovi.

Tool/ruolo/licenza/scope mancanti: proposta scritta nel file di fase, limite comunicato e mag-log.md, nessun ripiego. Se servisse una nuova iniziativa torna a Measure con verifica → crea con requestId → registra e prenotazione nel registro; Grow non inventa tool o nuove scritture. Aggiorna stati verificati in flowsharp-objects.md e diario a fine sessione.
