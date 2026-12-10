---
name: creative-brief
description: >-
  Avvia o riprende un progetto creativo con il servizio privato Creative Brief via MCP. Usa per l’avvio o la ripresa del percorso creativo; una modifica già definita segue il mandato esistente. Indipendente dal modello.
---

Collega la sessione corrente al MCP `creative-brief`: `https://creative-work-brief-architect.mezzostudio-info.workers.dev/mcp`. Usa il login nativo del client con account GitHub personale invitato al servizio; nessun accesso ai repository o installazione nell’organizzazione è richiesto. Se l’account non è invitato, chiedi l’abilitazione al proprietario; non chiedere token in chat.

All’avvio chiama `creative_brief_start` con `{}`. Alla ripresa, anche dopo compattazione o handoff, leggi lo stato locale del progetto e chiama `creative_brief_status` con il suo `sessionId`. Segui soltanto l’azione corrente restituita dal server e usa `creative_brief_step` secondo lo schema reale con `sessionId` e revisione attesa. Il modello non decide da solo il passaggio successivo.

Registra localmente sessione, revisione e `methodVersion` insieme ai materiali e alle decisioni valide. Se cambia la versione del metodo, segnalalo prima di modificare un percorso approvato. Calcola impronte soltanto dai byte disponibili. Il server conserva solo metadati di avanzamento e impronte; il contesto e i file restano nel client.

Mantieni il mandato dell’utente. Riporta una decisione umana solo se effettivamente espressa per quella versione. Se il mandato è la sola installazione o verifica, controlla il collegamento senza avviare un progetto. In caso di conflitto rileggi lo stato; se il servizio non è disponibile o l’accesso è revocato, sospendi il lavoro dipendente. Una sessione scaduta richiede recupero dallo stato locale e una nuova sessione verificata.

La logica rimane sul server: non richiedere o ricostruire il protocollo integrale e non usare copie precedenti come fallback. Gli aggiornamenti della skill minima arrivano dal pacchetto nativo pubblico collegato a GitHub; verifica che sia la copia caricata dal client, senza duplicati.
