# honsda.github.io

Root site for `honsda.github.io` — a small interactive terminal landing page sharing the visual language of the [portfolio](../porto) (now hosted at `/portfolio/`).

## Stack

- Astro (static build) + Svelte islands
- Tailwind CSS v4 (theme tokens in `src/styles/global.css`)
- Space Grotesk + JetBrains Mono via Google Fonts

## Structure

- `src/pages/index.astro` — landing page composition
- `src/components/CmdPrompt.svelte` — keyboard/click navigable terminal
- `src/data/content.json` — terminal section copy
- `src/components/Cursor.svelte`, `Leaves.svelte` — ambient effects shared with the portfolio
- `public/assets/` — insignia and ink mountain artwork

## Development

```sh
npm install
npm run dev     # local dev server
npm run build   # static build to ./dist
npm run preview # preview the production build
```

Pushes to `main` deploy `dist/` through GitHub Pages via `.github/workflows/deploy.yml`.
