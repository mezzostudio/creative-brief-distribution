# Creative Brief 2.3.0

Pacchetti pubblici minimi per collegarsi al servizio privato Creative Brief. Chiunque può leggere e installare questi file senza accesso ai repository privati; l’uso del servizio è riservato agli account GitHub personali invitati dal proprietario.

[Prompt unico: prima installazione o migrazione da versioni precedenti](docs/INSTALL_PROMPT.md).

## Scegli il canale

Un unico plugin installa due skill. Usa `/creative-brief` per la stabile e `/creative-brief-beta` per provare le novità in una sessione distinta. Nelle interfacce che usano il prefisso del plugin puoi trovare `/creative-brief:creative-brief` e `/creative-brief:creative-brief-beta`. Nei client con selettore di skill usa i nomi mostrati, anche nella forma `$creative-brief` e `$creative-brief-beta`.

Il metodo cambia sul server per il solo canale aggiornato. Dopo un rilascio, richiama la skill prescelta. Non trasferire ID, autorizzazioni o file di lavoro da un canale all’altro. Per ricevere entrambi i comandi occorre sincronizzare il pacchetto da GitHub almeno alla versione 2.3.0. Una modifica alle skill raggiunge automaticamente solo i client che seguono il repository con aggiornamenti abilitati. I file copiati a mano richiedono un aggiornamento manuale o il passaggio a un’installazione collegata.

Per provarli senza avviare il lavoro, richiama la skill e scrivi «Verifica solo il collegamento. Indicami canale e versione del metodo, quindi fermati prima dell’audit». Per la beta il servizio conferma anche il campo `channel` con valore `beta`.

## Installazione e aggiornamenti

- **Claude Code**, anche scheda Code desktop: installare `creative-brief` dal marketplace `mezzostudio-creative-work` e attivarne l’auto-update. Comando nelle versioni supportate: `/plugin install creative-brief --marketplace mezzostudio/creative-brief-distribution`. Integrare i soli campi di `docs/claude-settings.fragment.json`, preservando le altre impostazioni. Il comando della skill può essere `/creative-brief:creative-brief`.
- **ChatGPT workspace**: Admin → Plugins → Import marketplace; Source `https://github.com/mezzostudio/creative-brief-distribution`, Path vuoto, Branch `main`. Verificare import e sincronizzazione automatica; può servire un amministratore. Il catalogo pubblico non impone un pluginId di un altro workspace. Per migrare un plugin esistente usare il mapping supportato senza eliminare installazioni prima della verifica.
- **Antigravity** con supporto ai plugin nativi. Verifica la presenza del manifest Antigravity nella versione pubblicata. Usa `agy plugin install https://github.com/mezzostudio/creative-brief-distribution` oppure la procedura nativa equivalente. Verifica la skill e l’accesso MCP dopo il login. Controlla separatamente gli aggiornamenti del client.
- **Conductor**. Identifica l’agente attivo. Nelle organizzazioni locali usa il collegamento HTTP OAuth in Settings → MCP se manca un collegamento funzionante e se la portata è autorizzata. Con Antigravity usa l’avvio MCP descritto nel [prompt](docs/INSTALL_PROMPT.md) se le skill non sono esposte.
- **Ivy di FLORA**. Configura il server HTTP con OAuth e usa i campi delle skill personali come descritto nel [prompt](docs/INSTALL_PROMPT.md). Sono disponibili i testi per [stabile](skills/creative-brief/SKILL.md) e [beta](skills/creative-brief-beta/SKILL.md). Verifica la connessione nel client. La sincronizzazione GitHub delle skill personali non è confermata.
- **Gemini CLI**: `gemini extensions install https://github.com/mezzostudio/creative-brief-distribution --ref main --auto-update`.

La skill minima si aggiorna attraverso il pacchetto nativo. Claude può richiedere reload; ChatGPT sincronizza secondo i tempi del workspace; Gemini può chiedere una nuova conferma quando cambia il contenuto. Uno ZIP o una copia autonoma della skill non si aggiornano automaticamente. I client consumer/web possono offrire capacità diverse: il prompt verifica l’applicazione reale.

## Login e inviti

MCP: `https://creative-work-brief-architect.mezzostudio-info.workers.dev/mcp`, trasporto Streamable HTTP e OAuth nativo del client con GitHub personale. L’autorizzazione richiede solo identità read:user, senza permessi sui repository. Non installare app sull’organizzazione mezzostudio e non chiedere accesso ai sorgenti.

Se l’account non è invitato, chiedere al proprietario di abilitare lo username nel servizio. Soltanto il proprietario dispone del tool `creative_brief_access` per invitare, revocare o elencare accessi. La stabile usa `creative_brief_start`, `creative_brief_status` e `creative_brief_step`. La beta usa `creative_brief_beta_start`, `creative_brief_beta_status` e `creative_brief_beta_step`.

## Metodo privato e migrazione

La logica, lo stato di avanzamento e i controlli del metodo sono sul server. Il client riceve soltanto il passo corrente, conserva i file del progetto e registra sessione/revisione localmente. Il protocollo integrale non viene scaricato nella skill. Le istruzioni del passo e gli output restano osservabili; nessuna distribuzione può impedire ogni inferenza dall’uso.

La versione 2 sostituisce il vecchio endpoint anonimo contenente `-test`, ora ritirato. Migrare con backup; mantenere file, stato/handoff e decisioni valide. Non usare il vecchio dump del metodo come fallback. Gli aggiornamenti della logica arrivano dal servizio, separatamente dalla skill minima.

Le sessioni scadono dopo 24 ore; il servizio conserva solo metadati di avanzamento, identificativi e impronte e li elimina automaticamente. I report vengono validati durante le richieste, non persistiti. I file e il contesto creativo restano nel client. Le dichiarazioni del client non sono certificazioni di approvazione umana.

## Contenuto della distribuzione

Questo repository contiene solo skill minima, manifest dei client, connessione MCP, istruzioni e automazione di rilascio. Non contiene backend, logica del metodo, protocollo completo, storico dei sorgenti, segreti o materiali di progetto. `distribution-manifest.json` elenca versione, file e SHA-256. Per i controlli tecnici usare dati sintetici.
