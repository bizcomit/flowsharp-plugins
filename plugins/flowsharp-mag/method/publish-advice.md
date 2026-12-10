# Consiglio Bozza o pubblicazione
Motiva una riga per ogni segnale in flowsharp-flows.md, senza far decidere il ruolo metodologico al posto della persona.

| Segnale | Consiglio e motivazione da registrare |
|---|---|
| Semplice, solo task Manual, senza effetti esterni, dati personali o prove necessarie | Pubblicazione possibile: spiegare il perimetro limitato; attendere comunque decisione esplicita |
| AI, Webhook, eventi esterni, effetti reali, importi o scadenze legali | Bozza: servono revisione nel Designer e prove sul perimetro ridotto |
| Dati personali o particolari, decisioni su persone, campi sensibili | Bozza: revisione del responsabile e del ruolo privacy |
| publishable negativo, requisiti aperti, capacità mancanti | Bozza obbligata: non proporre pubblicazione finché non risolti |
| Decisione di passaggio di Measure assente | Bozza obbligata: manca l'accordo su intervento e verifica |

La risposta della persona è l'unico mandato per `publish_flow`. Registra testo, data, ruolo, id/versione e perimetro autorizzati. Una modifica del piano richiede nuova conferma. `create_item` solo su Published: in Bozza mag-acceptance.md contiene il piano dei casi ordinari, rifiuti corretti, dati incompleti, errori di integrazione e recupero, non esecuzioni inventate.
