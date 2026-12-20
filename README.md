# Safe Path

A map-based web app built with Next.js and Leaflet, with a separate backend folder for server-side API code and Netlify deployment configuration.

## Overview

- Interactive maps rendered with Leaflet / React Leaflet
- App routes under `src/app/` (including `dashboard/` and `app/` sections)
- `backend/` contains the server-side code: project config (`backend/config`) and the `api` app (with migrations and management commands)
- Deployed via Netlify (`netlify.toml`: build with `npm run build`, publish `.next`)

## Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Leaflet / React Leaflet · Lucide icons

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
```

Production: `npm run build && npm start`. Lint: `npm run lint`.

## Project structure

```
src/app/        App Router pages (dashboard/, app/)
src/components/ UI components
src/lib/        Shared utilities
backend/        Server-side API (config/ + api/)
netlify.toml    Netlify deployment settings
```

## License

Private project — all rights reserved.
