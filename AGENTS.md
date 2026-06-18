# Agent Instructions

This is an Astro static personal website deployed through GitHub Pages.

## Commands

- Install dependencies with `npm ci`.
- Run a production build with `npm run build`.
- Start local dev with `npm run dev`.

## Content conventions

- Project pages live in `src/content/projects/*.md`.
- Project frontmatter must match `src/content.config.ts`:
  - `title`
  - `category`: `software`, `design`, or `games`
  - `coverImage`
  - `date`
  - `description`
  - optional `highlight`
- Project images live under `public/resources/` and are referenced as `/resources/<filename>`.
- Game pages should follow the existing short format: media first, concise description, itch.io link, separator, then `# Behind the build`.

## Safety

- Keep commits focused and run `npm run build` before pushing website changes.
- Do not rewrite existing project copy unless asked.
