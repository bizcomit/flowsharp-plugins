# File di progetto — Metodo M.A.G. di FlowSharp

Cartella locale mag-<cliente>-<processo>/, in Libreria «Progetti MAG/<progetto>» con fonti in fonti/. I 14 template sono:

| File | Contenuto |
|---|---|
| `mag-brief.md` | Cliente e organizzazione; Bisogno; Sponsor e responsabile di processo (ruoli); Perimetro e vincoli; Ruolo di conduzione; Punto d’ingresso; Risposte e ipotesi |
| `mag-sources.md` | Provenienza, data e affidabilità; Id e slug documento ingerito; Citazioni documento e blocco; Stato da confermare e validazione |
| `mag-context.md` | Quadro del cliente; Evidenze citate; Ipotesi e conferme |
| `mag-process-inventory.md` | Inventario dei processi; Conferme e lacune |
| `mag-interview.md` | Domande e risposte per fase; Lacune aperte; Conferme del responsabile |
| `mag-process.md` | Scheda del processo; Inizio, fine e casi inclusi; Mappa condivisa e id; Stati, task, ruoli, documenti e sistemi |
| `mag-baseline.md` | Misure iniziali; Origine, periodo e copertura; Ipotesi e unità; Baseline congelata e id oppure proposta dichiarata |
| `mag-opportunities.md` | Candidati confrontati; Intervento scelto; Criteri di successo; Limiti di spesa; Piano di verifica; Decisione di passaggio |
| `flowsharp-flows.md` | Flussi: versione, stato e id reali; Consiglio motivato sui cinque segnali; Decisione esplicita Bozza o pubblicazione; Perimetro e mandato registrato |
| `flowsharp-objects.md` | Registro oggetti; Prenotazioni requestId prima delle chiamate; Divergenze e riletture MCP |
| `mag-acceptance.md` | Piano delle prove; Casi ordinari, rifiuti corretti, dati incompleti, errori di integrazione e recupero; Esiti dopo pubblicazione e accettazione operatori; Presa in carico e data di avvio |
| `mag-review.md` | Confronto prima e dopo; Misura usata e limiti; Impiego della capacità liberata e responsabile; Decisione di chiusura e prossimo ciclo |
| `mag-log.md` | Diario delle sessioni; Data e lavoro svolto; Decisioni e limiti dichiarati; Punto di ripresa |
| `sources/README.md` | File originali del cliente; Provenienza e riferimenti agli asset in fonti; Nessun dato personale nei file del progetto |

## Intestazione YAML
Ogni file, incluso sources/README.md, usa le nove chiavi in questo ordine:

```yaml
---
formato: flowsharp.mag-project/v1
progetto: <progetto>
cliente: <ragione-sociale>
connessione_mcp: <nome-connessione>
organizzazione_flowsharp: <nome-organizzazione>
organizzazione_id: <id>
fase: brief
ultimo_aggiornamento: <data-ISO>
autore_ruolo: consulente
---

```
Fase: brief, measure, automate, grow, chiuso. Autore: consulente, partner, cliente. Aggiorna data ISO e fase a ogni sessione. connessione_mcp è un nome, mai il valore della chiave.

## Regole
1. flowsharp-objects.md è la fonte di verità per l'idempotenza: verifica la riga e l'esistenza MCP per id prima di creare. Assente ma registrato: segnala e chiedi, mai ricreare in silenzio. Prenota requestId prima della chiamata, massimo 100 caratteri; ripeti identica dopo timeout.
2. Nessun segreto o dato personale; solo nomi di ruolo, dati dei casi reali in FlowSharp.
3. Testi vendor-neutral, citazioni documento/blocco, estratti da confermare.
4. Registra la decisione di passaggio nel file di fase e nella descrizione dell'iniziativa, dove disponibile. Il file non sostituisce un oggetto creabile.
5. Slug `<progetto>-<file-senza-estensione>` entro 80 caratteri: accorcia solo il progetto, mai il file. Per sources/README.md usa il nome README senza il percorso, normalizzato in minuscolo. Rispetta 6 MiB di byte e 8 MiB di base64; oltre dividi o lascia locale dichiarando il limite. Proponi versioni successive con documentId verificato, mai sovrascrivere un altro progetto. `list_library` con scope mag_projects, tutti i discendenti e tutte le pagine; verifica intestazioni e id prima di ricostruire. Non promettere recupero di un binario con `get_document_text`: una fonte priva di testo rimane nell'interfaccia della Libreria.
