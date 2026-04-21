Scarica e applica il workflow 3D configurato per questo progetto (CLAUDE.md, skills, rules).

1. Leggi il file `.claude/3D-config.json`. Se non esiste, informa l'utente che deve prima eseguire `/workflow-config`.
2. Estrai `team`, `dev_type` e `project_name` dal config.
3. Chiama il tool MCP `3d_generate` passando `team`, `dev_type` e `project_name`.
4. Il tool restituisce un JSON con `files` (CLAUDE.md, rules e comandi agent), `skills` e `agents` (ogni agent in `.claude/agents/<nome>/` con `agent.md` e `spec.md`). Mostra all'utente il file tree completo di ciò che verrà scritto, indicando il valore di `overwrite`.
5. Chiedi conferma esplicita all'utente prima di procedere.
6. Dopo conferma, per ogni elemento in `files`, `skills` e `agents`: crea le directory intermedie se necessario, poi scrivi il file al `path` relativo indicato.
7. Scrivi il file `.claude/3D-manifest.json` con il seguente JSON:
   ```json
   {
     "generated_at": "<ISO timestamp corrente>",
     "checksum": "<checksum dal risultato 3d_generate>",
     "file_checksums": "<file_checksums dal risultato 3d_generate>"
   }
   ```
8. Aggiorna il file `.claude/memory/project_context.md` inserendo i valori corretti di team, dev_type e project_name letti dal config.
9. Informa l'utente che il workflow è attivo e pronto all'uso.
