---
name: understand-process
description: Comprende un processo aziendale nuovo prima di progettare il flusso FlowSharp. Usalo quando l'utente descrive un processo a parole o con documenti e serve restituire "Cosa ho capito", AS-IS/TO-BE, confini, attori e al massimo sette domande numerate con risposte suggerite.
version: 0.2.0
---

# Comprendere il processo

Prerequisito: passo 0 di `flowsharp-designer` (versione/capacità). Metodo comune: `${CLAUDE_PLUGIN_ROOT}/method/protocol.md`; forma delle domande: `${CLAUDE_PLUGIN_ROOT}/method/questions.md`.

Questa skill NON scrive nulla sul server. Produce una comprensione condivisa che alimenta `design-flow`.

## Passi

1. **Contesto reale (sola lettura).** Chiama `get_design_context` con i tipi pertinenti (`roles`, `users`, `events`, `connectors`, `ai_providers`, `policy`). Servono per sapere chi può essere assegnatario e quali integrazioni esistono davvero. Se la policy non è condivisa (`policy.shareWithExternalAgents` falso), annota il limite: lo ripeterai nel riepilogo.
2. **Cosa ho capito.** Riassumi in poche righe: scopo del processo, chi lo avvia, cosa lo conclude, esito atteso. Distingui ciò che l'utente ha detto da ciò che deduci.
3. **AS-IS / TO-BE.** Se l'utente descrive il processo com'è oggi e lo vuole cambiare, separa i due stati. Non inventare passi che non sono stati citati.
4. **Confini e attori.** Dove inizia e dove finisce; chi agisce in ogni passo (ruoli reali del contesto, non nomi inventati); quali passi sono lavoro manuale, quali decisioni, quali attese, quali automazioni realmente disponibili.
5. **Capacità mancanti.** Ogni passo che richiederebbe un'integrazione che non risulta in `connectors`/`ai_providers`/`events` va elencato come **requisito aperto**, con la proposta di tenerlo come lavoro manuale esplicito.
6. **Domande.** Massimo sette, numerate, ciascuna con risposta suggerita (formato in `questions.md`). Solo domande che cambiano il design: approvazioni e ritorni, soglie, scadenze, eccezioni, dati da raccogliere. Se la richiesta è già completa, salta le domande.
7. **Esito.** Presenta: «Cosa ho capito», attori e confini, ipotesi assunte, requisiti aperti, domande. Attendi le risposte (o «procedi») e passa a `design-flow`.

## Regole

- Nessuna regola aziendale inventata: ciò che non è noto è un requisito aperto o una domanda.
- Nessun nome di persona o ruolo che non compaia nel contesto o nel brief.
- Non chiamare `create_flow` o altri tool di scrittura in questa fase.

Non usare `ai_generate_flow` come ripiego.
