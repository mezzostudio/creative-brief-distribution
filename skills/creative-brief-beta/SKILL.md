---
name: creative-brief-beta
description: >-
  Solo su richiesta esplicita di creative-brief-beta. Avvia o riprende il canale sperimentale di Creative Brief via MCP, inclusa la revisione indipendente facoltativa. Per un avvio ordinario usa creative-brief.
---

Usa questa skill solo se l’utente sceglie la beta. Apri dichiarando il canale e la versione del metodo realmente restituita. Una richiesta di prova collegamento si limita ad avvio e lettura dello stato a revisione zero, senza operazioni di progetto.

Identifica l’applicazione e il motore attivo separatamente, anche dentro Conductor. Collega la sessione corrente al MCP `creative-brief`: `https://creative-work-brief-architect.mezzostudio-info.workers.dev/mcp`. Usa il login nativo del client con account GitHub personale invitato al servizio; nessun accesso ai repository o installazione nell’organizzazione è richiesto. Se l’account non è invitato, chiedi l’abilitazione al proprietario; non chiedere token in chat.

A ogni attivazione e ripresa controlla gli strumenti, le funzioni native e i modelli pertinenti realmente esposti in questa sessione. Rileggi lo schema corrente, anche con prefissi del client. Confronta le novità con lo stato locale e segnala le differenze che cambiano la scelta. Mantieni i permessi esistenti. Non installare né attivare nulla per il solo controllo.

All’avvio chiama `creative_brief_beta_start` con `{}`. Alla ripresa, anche dopo compattazione o handoff, leggi lo stato locale del progetto e chiama `creative_brief_beta_status` con il suo `sessionId`. Segui soltanto l’azione corrente restituita dal server e usa `creative_brief_beta_step` secondo lo schema reale con `sessionId` e revisione attesa. Riporta host e harness effettivi nei campi supportati. Il modello non decide da solo il passaggio successivo.

Verifica `channel: beta` e la presenza di tutti e tre gli strumenti beta. Se mancano, aggiorna la discovery tramite la procedura del client. Se restano assenti segnala il limite e fermati. Non usare gli strumenti stabili in sostituzione di quelli beta.

Mantieni separati per canale la sessione, i file di stato e i risultati. In una prova sullo stesso brief conserva le fonti originali e usa una cartella di lavoro distinta. Non ereditare approvazioni o ripetere operazioni a pagamento. L’avvio della beta non comporta consenso a deleghe, condivisioni o generazioni.

Registra localmente sessione, revisione e `methodVersion` insieme ai materiali e alle decisioni valide. Se cambia la versione del metodo, segnalalo prima di modificare un percorso approvato. Calcola impronte soltanto dai byte disponibili. Il server conserva solo metadati di avanzamento e impronte; il contesto e i file restano nel client.

Mantieni il mandato dell’utente. Riporta una decisione umana solo se effettivamente espressa per quella versione. Se il mandato è la sola installazione o verifica, controlla il collegamento senza avviare un progetto. In caso di conflitto rileggi lo stato; se il servizio non è disponibile o l’accesso è revocato, sospendi il lavoro dipendente. Una sessione scaduta richiede recupero dallo stato locale e una nuova sessione verificata.

La logica rimane sul server: non richiedere o ricostruire il protocollo integrale e non usare copie precedenti come fallback. Gli aggiornamenti della skill minima arrivano dal pacchetto nativo pubblico collegato a GitHub; verifica che sia la copia caricata dal client, senza duplicati.
