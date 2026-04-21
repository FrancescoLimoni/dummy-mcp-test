Configura il progetto con il workflow 3D corretto.

Leggi i parametri da: $ARGUMENTS

---

## Modalità A — auto-detect (nessun parametro)

Se `$ARGUMENTS` è vuoto, rileva automaticamente lo stack tecnologico del progetto:

1. Scansiona i file nella root del progetto per determinare il `dev_type`:
   - **frontend**: presenza di `package.json` con dipendenze tipiche frontend (react, vue, angular, next, nuxt, svelte, vite) e assenza di indicatori backend significativi
   - **backend**: presenza di `pom.xml`, `build.gradle`, `go.mod`, `Cargo.toml`, `requirements.txt`, `Gemfile`, oppure `package.json` con dipendenze tipiche backend (express, fastify, nestjs, hono) e assenza di indicatori frontend significativi
   - **fullstack**: presenza contemporanea di indicatori frontend e backend, oppure monorepo con cartelle `client`/`server`, `frontend`/`backend`, `apps`/`packages`
2. Chiama il tool MCP `3d_list_workflows` per ottenere i workflow disponibili.
3. Filtra i workflow compatibili con il `dev_type` rilevato.
4. Presenta all'utente un riepilogo:
   - file analizzati e stack rilevato
   - `dev_type` proposto
   - workflow compatibili trovati
5. Chiedi all'utente di confermare o correggere il `dev_type` e di selezionare il `team` tra quelli disponibili.
6. Chiedi opzionalmente il nome del progetto (default: nome della directory corrente).
7. Crea o aggiorna il file `.claude/3D-config.json` con il seguente JSON:
   ```json
   {
     "team": "<team selezionato>",
     "dev_type": "<dev_type confermato>",
     "project_name": "<nome progetto>"
   }
   ```
8. Conferma all'utente il salvataggio e suggerisci il passo successivo: eseguire `/workflow-generate`.

---

## Modalità B — selezione manuale (`list-out`)

Se `$ARGUMENTS` contiene `list-out`:

1. Chiama il tool MCP `3d_list_workflows` per ottenere la lista completa dei workflow disponibili.
2. Mostra la lista raggruppata per team e dev_type.
3. Chiedi all'utente di selezionare il `team`.
4. Chiedi all'utente di selezionare il `dev_type`.
5. Chiedi opzionalmente il nome del progetto (default: nome della directory corrente).
6. Crea o aggiorna il file `.claude/3D-config.json` con il seguente JSON:
   ```json
   {
     "team": "<team selezionato>",
     "dev_type": "<dev_type selezionato>",
     "project_name": "<nome progetto>"
   }
   ```
7. Conferma all'utente il salvataggio e suggerisci il passo successivo: eseguire `/workflow-generate`.
