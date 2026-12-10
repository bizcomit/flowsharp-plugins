# Tre livelli, senza conversioni implicite

| Livello | Uso | Identità e writer |
|---|---|---|
| `flowsharp.flow/v2` | Trasferimento o creazione di una nuova versione mediante il funnel di import | Fasi per chiave, eventi per nome, SOP per codice/versione, dipendenze dichiarate. Il server risolve risorse nel tenant e genera nuovi ID. Il marker v2 è obbligatorio semanticamente anche se lo schema strutturale lo lascia opzionale. |
| `FlowDesignPayload` | Snapshot del design di una Bozza, oppure fork esplicito | `PUT /flows/:id/design` e `POST /flows/:id/fork-with-design`; ID reali autorizzati, `statuses` obbligatorio, top-level chiuso. Preferire `expectedRevision`; se presente prevale sul controllo timestamp esistente. Conflitto: 409 `FLOW_VERSION_CONFLICT`. |
| Operazione | Contenitore futuro per azione, contratto atteso, destinazione, revisione, idempotenza | Solo dichiarato; nessuno schema di accettazione o nuovo tool eseguibile. |

Mai copiare un export completo nel design-save. `tenantId` proviene dall'identità autenticata e non è un campo del payload. ID, famiglia, versione, revisione, stato di pubblicazione e timestamp sono gestiti dal server. Lo schema Prisma non è il protocollo per un client di design.
