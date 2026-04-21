Aggiorna solo i file del workflow 3D che sono cambiati rispetto all'ultima generazione.

1. Leggi il file `.claude/3D-config.json`. Se non esiste, informa l'utente che deve prima eseguire `/workflow-config`.
2. Leggi il file `.claude/3D-manifest.json`. Se non esiste, informa l'utente: "Nessun manifest trovato. Esegui `/workflow-generate` per la prima installazione." e termina.
3. Estrai `team`, `dev_type` e `project_name` dal config.
4. Chiama il tool MCP `3d_generate` passando `team`, `dev_type` e `project_name`.
5. Il tool restituisce un JSON con `files`, `skills`, `agents` e `file_checksums`.
6. Confronta ogni voce in `file_checksums` (dal risultato) con il campo `file_checksums` del manifest:
   - **Nuovi**: path presenti nel risultato ma assenti nel manifest.
   - **Modificati**: path presenti in entrambi ma con checksum diverso.
   - **Rimossi**: path presenti nel manifest ma assenti nel risultato.
   - **Invariati**: path presenti in entrambi con checksum uguale.
7. Se non ci sono nuovi, modificati o rimossi: mostra "Workflow aggiornato — nessuna modifica rilevata." e termina.
8. Mostra all'utente un riepilogo:
   - File nuovi (con prefisso `+`)
   - File modificati (con prefisso `~`)
   - File rimossi (con prefisso `-`)
   - File invariati (conteggio, senza elencarli)
9. Chiedi conferma esplicita all'utente prima di procedere.
10. Dopo conferma:
    - Scrivi i file nuovi e modificati (cercandoli in `files`, `skills`, `agents` del risultato) creando le directory intermedie se necessario.
    - Per i file rimossi: avvisa l'utente che questi path non sono piu' nel workflow, ma NON cancellarli automaticamente. L'utente decidera' se rimuoverli.
11. Aggiorna `.claude/3D-manifest.json` con il nuovo stato:
    ```json
    {
      "generated_at": "<ISO timestamp corrente>",
      "checksum": "<checksum globale dal risultato>",
      "file_checksums": { "<path>": "<sha256>", ... }
    }
    ```
12. Aggiorna il file `.claude/memory/project_context.md` inserendo i valori corretti di team, dev_type e project_name letti dal config.
13. Mostra un riepilogo finale: quanti file scritti, quanti invariati, quanti segnalati come rimossi.
