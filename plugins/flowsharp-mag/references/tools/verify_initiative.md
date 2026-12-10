# verify_initiative

Ruolo minimo: FlowDesigner. Sola lettura: no.

Verifica il risparmio di una iniziativa Live. Il valore è calcolato SOLO su una misura reale: nodo collegato a un flusso pubblicato, baseline congelata della mappa al passaggio a Live, pratiche concluse e task valorizzati nella finestra che parte dal passaggio a Live; il risultato porta realizedSource measured. Dopo una nuova versione del flusso il confronto è per famiglia: vale la baseline congelata su una versione precedente e contano le pratiche di tutte le versioni concluse dal Live (realizedBasis riporta versione della baseline e versioni osservate). Con pratiche di versioni precedenti alla corrente nella finestra la risposta porta advisories OLDER_FLOW_VERSIONS_IN_WINDOW: il saving può essere diluito e la verifica è definitiva. Senza misura risponde 422 DECLARED_SAVING_REQUIRED con reason (STICKER_ESTIMATE, NO_COMPLETED_ITEMS, TASKS_WITHOUT_COST, NO_FROZEN_BASELINE, …) e nessun effetto: ripeti con declaredSaving esplicito (realizedSource declared, con autore e data). Nessuna generazione.

| Parametro | Tipo | Obbligatorio | Descrizione canonica |
|---|---|---|---|
| initiativeId | string | sì | ID dell’iniziativa nel tenant autenticato. |
| days | number | no | Ignorato: la finestra di misura parte dal passaggio a Live (campo mantenuto per compatibilità). |
| declaredSaving | number | no | Risparmio mensile dichiarato; precede la misura ed è obbligatorio quando la verifica risponde DECLARED_SAVING_REQUIRED. Resta marcato dichiarato, mai misurato. Campi del catalogo: [maps.automationTask.declaredSaving] Risparmio dichiarato: Registra il risparmio dichiarato quando la verifica lo richiede; una dichiarazione non equivale a una misura automatica. |

## Schema completo e vincoli

```json
{
  "type": "object",
  "properties": {
    "initiativeId": {
      "type": "string",
      "description": "ID dell’iniziativa nel tenant autenticato.",
      "format": "uuid"
    },
    "days": {
      "type": "number",
      "minimum": 1,
      "maximum": 90,
      "description": "Ignorato: la finestra di misura parte dal passaggio a Live (campo mantenuto per compatibilità)."
    },
    "declaredSaving": {
      "type": "number",
      "minimum": 0,
      "maximum": 1000000000,
      "description": "Risparmio mensile dichiarato; precede la misura ed è obbligatorio quando la verifica risponde DECLARED_SAVING_REQUIRED. Resta marcato dichiarato, mai misurato.\nCampi del catalogo: [maps.automationTask.declaredSaving] Risparmio dichiarato: Registra il risparmio dichiarato quando la verifica lo richiede; una dichiarazione non equivale a una misura automatica."
    }
  },
  "required": [
    "initiativeId"
  ],
  "additionalProperties": false
}
```
