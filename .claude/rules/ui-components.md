---
description: Regole per componenti UI, styling e theming
globs: src/**/*.tsx,src/styles.css
---

# UI e Componenti

- Costruire la UI con componenti shadcn/ui (primitive Radix) + classi utility Tailwind CSS v4.
- `src/components/ui/**` è gestito dalla CLI shadcn. Aggiungere componenti con `pnpx shadcn@latest add <component>`. Non modificare manualmente.
- Icone: `lucide-react`.
- Toast: Sonner.
- Dark mode: class-based via `next-themes`.
- Theming: token colore oklch come CSS variable in `src/styles.css`.
