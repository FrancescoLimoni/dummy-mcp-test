---
description: Convenzioni di routing con TanStack Router file-based
globs: src/routes/**/*.ts,src/routes/**/*.tsx
---

# Routing

- Aggiungere route creando file in `src/routes/`. Il plugin TanStack Router gestisce code-splitting e generazione del route tree automaticamente.
- `_auth/` wrappa tutte le route autenticate; `_da` contiene i moduli utente; `admin/` contiene la sezione admin.
- `src/routeTree.gen.ts` è auto-generato — non modificarlo manualmente.
