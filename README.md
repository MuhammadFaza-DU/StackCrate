<p align="center">
  <img src="public/favicon.svg" width="64" height="64" alt="">
</p>
<h1 align="center">StackCrate</h1>
<p align="center">Find audio and video assets for your next edit.</p>

<p align="center">
  <a href="https://stack-crate.vercel.app/explore"><strong>Open StackCrate</strong></a> ·
  <a href="#run-locally">Run locally</a>
</p>

<p align="center">
  <a href="https://stack-crate.vercel.app/explore"><img src="docs/media/readme-catalog.webp" width="820" alt="StackCrate's public catalog shows category filters above a grid of video and audio assets."></a><br>
  <sub>Public catalog in Indonesian, captured on November 15, 2026.</sub>
</p>

**Demo status (November 27, 2026):** The page opens, but the hosted catalog
could not load its assets during verification.

## How the catalog works

The catalog is designed for browsing intros, outros, overlays, sound effects,
music, and stock video. Search or filter by category, then open an asset to
preview or download it without an account. Sign in to save favorites. The admin
workspace handles uploads, publishing, and category management.

The frontend uses Next.js, React, and TypeScript. Supabase provides the
database and authentication. Cloudflare R2 stores the media.

## Run locally

You need Node.js 22 or newer, npm, a Supabase project, and a Cloudflare R2 bucket
with credentials that can read and write objects.

1. Install dependencies with `npm ci`.
2. Copy [`.env.example`](.env.example) to `.env.local`, then fill in the
   Supabase and R2 settings for your own projects.
3. Apply the SQL files in [`supabase/migrations/`](supabase/migrations/) in
   filename order (`000`, `001`, `002`).
4. Run `npm run dev` and open [localhost:3000](http://localhost:3000).

Only `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` among the
required settings are for the browser. Keep `SUPABASE_SERVICE_ROLE_KEY` and
the R2 credentials on the server, and do not commit `.env.local`.

## Development

| Command | Purpose |
| --- | --- |
| `npm run build` | Build the Next.js app for production. |
| `npm start` | Serve a production build. |
| `npm run lint` | Run ESLint. |
| `npm test` | Run Vitest unit tests. |
| `npm run test:e2e` | Run Playwright end-to-end tests. |

The app and API routes live in [`src/app/`](src/app/), shared components in
[`src/components/`](src/components/), and tests in [`tests/`](tests/).
