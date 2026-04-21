# CLAUDE.md

Area: Sanità | Team: FE | Dev Type: frontend

## Overview

Progetto frontend del team Sanità. Stack: React 19 + TypeScript strict + Vite 7 + TanStack Router file-based. Il contesto di dominio e le specifiche funzionali del singolo progetto sono in `CLAUDE.local.md` — questo file contiene esclusivamente i vincoli tecnici dello stack.

## Vincoli critici

- **File auto-generati**: non modificare mai `src/api/**`, `src/routeTree.gen.ts`, `src/components/ui/**`.
- **Data fetching**: usare solo gli hook React Query generati da Orval in `src/api/`. Mai chiamate Axios manuali.
- **Package manager**: sempre `pnpm`, mai npm o yarn.
- **File naming**: kebab-case ovunque.
- **Autenticazione**: gestita da Keycloak via PKCE — non implementare flussi auth custom.
- **TypeScript**: strict mode, usare `type` keyword per import solo-tipo.

## Tech Stack

React 19 + TypeScript (strict) + Vite 7 + TanStack Router (file-based, auto code-splitting) + TanStack Query + TanStack Table + TanStack Form + React Hook Form + Tailwind CSS v4 + shadcn/ui (New York style, Radix primitives) + Zod v4 + Axios + Orval v8 (OpenAPI codegen) + i18next + react-oauth2-code-pkce (Keycloak PKCE flow).
