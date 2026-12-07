# Igor Vieira — personal blog

An Astro site for Igor’s projects and writing. The homepage shows a short introduction, recent posts, and current projects. `/blog/` lists every article by year; article URLs stay at `/blog/<post-id>/`.

## Design

- Monospaced system font stack: `ui-monospace`, Menlo, and SF Mono; 15px body text with 1.7 line height.
- A centered content column up to 680px wide, with dates aligned beside article titles on desktop.
- Light theme: `#F0EEE6` background, black text, and muted gray secondary text.
- Dark theme: `#0D0D0D` background, `#E8E8E3` text, and muted gray secondary text.
- The theme switch keeps the existing 44×22px control and follows `prefers-color-scheme` until a choice is saved in `localStorage`.
- On small screens, homepage dates move above post titles, archive dates stay beside titles, and project details stack vertically.

## Pages and content

- `/` — introduction, eight recent posts, project list, and footer links.
- `/blog/` — all posts grouped by year, generated from the Astro `blog` content collection.
- `/blog/<post-id>/` — article pages; existing URLs remain unchanged.
- `/rss.xml` — RSS feed.

Blog titles and publication dates come from each post’s frontmatter in `src/content/blog/`. Project descriptions on the homepage use the descriptions already present in the site.

## Run locally

Install Bun and dependencies, then start Astro’s development server:

```sh
bun install
bun run dev
```

Open `http://localhost:4321`.

## Build and preview

```sh
bun run build
bun run preview
```

The production build is written to `dist/`; the preview serves that build locally.

## Project structure

```text
public/                 Static assets
src/components/         Shared page components
src/content/blog/       Markdown and MDX articles
src/layouts/            Article layout
src/pages/              Routes, including the homepage and /blog archive
src/styles/global.css   Site-wide colors, typography, and responsive styles
```
