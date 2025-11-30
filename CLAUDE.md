# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
npm run dev      # Start dev server at localhost:4321
npm run build    # Build for production (outputs to dist/)
npm run preview  # Preview production build locally
```

## Deployment

This site deploys to Cloudflare Pages. Push to main triggers automatic builds via Cloudflare's GitHub integration (once configured).

The `@astrojs/cloudflare` adapter is configured in `astro.config.mjs`. The `wrangler.jsonc` file contains Cloudflare-specific settings.

## Architecture

**Stack:** Astro + React + Tailwind CSS v4

- **Astro** handles static site generation and routing
- **React** is available for interactive components (use `client:*` directives to hydrate)
- **Tailwind v4** uses the new CSS-first configuration via `@tailwindcss/vite` plugin

### Content Collections

Content lives in `src/content/` with schemas defined in `src/content.config.ts`:

- **blog/** - Markdown posts with frontmatter: `title`, `description`, `pubDate`, `tags[]`, `draft`
- **projects/** - Project writeups with: `title`, `description`, `pubDate`, `category` (woodworking|sewing|other), `tags[]`, `featured`, `draft`

Set `draft: true` in frontmatter to hide content from production.

### Key Files

- `src/layouts/BaseLayout.astro` - Main layout wrapper with nav and footer
- `src/styles/global.css` - Tailwind imports and typography plugin
- `src/pages/` - File-based routing (Astro pages)

### Adding Content

Create a new `.md` file in the appropriate `src/content/` subdirectory with the required frontmatter fields. The site rebuilds automatically in dev mode.
