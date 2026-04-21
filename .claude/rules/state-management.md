---
description: Gestione dello stato applicativo e dei form
globs: src/**/*.ts,src/**/*.tsx
---

# State Management

- Server state: TanStack Query (`staleTime: 30s`, `gcTime: 5min`).
- Global UI state: React Context (`theme-provider`, `company-provider`, `breadcrumb-counter`).
- Form: React Hook Form + validazione Zod. TanStack Form per scenari complessi.
