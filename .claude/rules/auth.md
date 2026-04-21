---
description: Autenticazione OAuth2 PKCE con Keycloak e gestione ruoli
globs: src/**/*.ts,src/**/*.tsx
---

# Autenticazione

- OAuth2 PKCE flow con Keycloak. Auth wrapper: `src/hooks/use-auth-pkce.tsx`.
- L'interceptor Axios attacca automaticamente Bearer token e header `Current-User-Company-Id`.
- Tre ruoli: `ADMIN`, `REGIONAL_OPERATOR`, `OPERATOR`. Controllo permessi via `src/lib/utils-permissions.ts`.
- Non implementare flussi di autenticazione custom — usare sempre il wrapper esistente.
