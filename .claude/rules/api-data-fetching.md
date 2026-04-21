---
description: Regole per API, data fetching e generazione codice da OpenAPI
globs: src/**/*.ts,src/**/*.tsx
---

# API e Data Fetching

- Usare sempre gli hook React Query auto-generati da `src/api/` per il data fetching.
- Mai scrivere chiamate Axios manuali — tutto l'HTTP passa dall'istanza condivisa in `src/lib/axios-config.ts`.
- `src/api/**` è generato da Orval. Per rigenerare: `pnpm generate:api`.
- Non modificare manualmente nessun file in `src/api/`.
