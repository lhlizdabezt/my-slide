# React presentation workspace

This workspace uses React, TypeScript, and Vite to build [open-slide](https://github.com/open-slide/open-slide) presentations on a 1920 by 1080 canvas. The 13-page Getting Started deck comes from Yiwei Ho's upstream template.

![The Getting Started sample deck in the static viewer with page thumbnails](assets/getting-started-preview.png)

## Edit a deck

1. Install Node.js and pnpm. From the repository root, run `pnpm install`, then `pnpm dev`. Open the local URL printed by the CLI.
2. Open [`slides/getting-started/index.tsx`](slides/getting-started/index.tsx). The `meta` export sets the title. The `design` export holds shared styles. The default export sets the page order, from `Cover` to `Recap`.
3. For a new deck, create `slides/<deck-id>/index.tsx` and put images in its adjacent `assets/` folder. See the [workspace conventions](AGENTS.md) and [slide authoring guide](.agents/skills/slide-authoring/SKILL.md).

![The deck exports its title, design settings, and an ordered array of 13 React pages.](assets/portfolio-motion.svg)

## Build and preview

```sh
pnpm build
pnpm preview
```

The build writes the static site to `dist/`. Open the preview URL, choose Getting Started, and confirm that all 13 pages appear in order. Return to the development server to edit slides, comments, or design settings.

**Why can a direct link return a 404?** A route such as `/s/getting-started` needs the host to serve `index.html` when a file is missing. [`netlify.toml`](netlify.toml) and [`vercel.json`](vercel.json) show the fallback.

## Attribution

The [license and attribution notice](LICENSE) identifies the upstream scaffold, demo deck, and original authors. The example brand logos belong to their respective owners and are excluded from the MIT license. Check each brand's terms before reusing them.
