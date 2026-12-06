# React slide workspace

This workspace uses React, TypeScript, Vite, and [open-slide](https://github.com/open-slide/open-slide) to develop and export presentations on a 1920 × 1080 canvas. The included Getting Started deck comes from the upstream scaffold.

![Built open-slide workspace displaying the Getting Started deck and page thumbnails](assets/getting-started-preview.png)

The static build opens the 13-page sample deck from the workspace index.

## Develop a deck

1. Install Node.js and pnpm, then run `pnpm install` from the repository root.
2. Run `npm run dev` and open the local URL printed by the CLI.
3. Inspect [`slides/getting-started/index.tsx`](slides/getting-started/index.tsx) for the deck metadata, design tokens, and React page exports.
4. Add each new deck under `slides/<deck-id>/` with an `index.tsx` entry and any required local files in `assets/`. See [`AGENTS.md`](AGENTS.md) and the [slide authoring guide](.agents/skills/slide-authoring/SKILL.md) for the canvas and file conventions.

## Build and preview

```sh
npm run build
npm run preview
```

The build writes `dist/`. Serve that directory with an `index.html` fallback for client-side routes such as `/s/getting-started`. [`netlify.toml`](netlify.toml) and [`vercel.json`](vercel.json) provide the corresponding route rules. Use the development server to edit source, comments, and design settings.

## Release and attribution

The [latest release](https://github.com/lhlizdabezt/my-slide/releases/latest) pairs the workspace source with the checked preview. The original framework and scaffold are maintained by [open-slide](https://github.com/open-slide/open-slide).
