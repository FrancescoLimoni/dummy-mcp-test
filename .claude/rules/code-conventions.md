---
description: Convenzioni di codice, linting, formatting e TypeScript
globs: src/**/*.ts,src/**/*.tsx
---

# Convenzioni codice

- Package manager: **pnpm** (sempre pnpm, mai npm o yarn).
- Path alias: `@/` mappa a `src/`.
- Naming file: **kebab-case** ovunque.
- Prettier: double quotes, semicolons, trailing commas, plugin Tailwind class sorting.
- ESLint: `@tanstack/eslint-config`. Ignorati: `src/components/ui/`, `src/api/*`, `tailwind.config.js`.
- TypeScript: strict mode con `noUnusedLocals`, `noUnusedParameters`, `verbatimModuleSyntax`.
- Import: usare keyword `type` per import solo-tipo (enforced da `verbatimModuleSyntax`).
