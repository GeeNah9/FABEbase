# XbotGo Falcon Knowledge Base

This project is a full-stack knowledge base web app for XbotGo Falcon, built with:

- NestJS backend (`server/`)
- Vite + React frontend (`client/`)
- Shared types and utilities (`shared/`)

The information architecture is designed for XbotGo Falcon product support content:

- Home portal
- Quick start guides
- Technical parameters
- FAQ
- Admin-style technical parameter management

## Requirements

- Node.js `>=22`
- npm `>=10`

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Start local development:

```bash
npm run dev
```

3. Open the app in browser (default):

- Frontend: `http://localhost:5173`
- Backend/API: `http://localhost:3000`

## Build for Production

```bash
npm run build
```

This builds:

- server bundle via Nest (`dist/`)
- client assets via Vite (`dist/client/`)

## Run Production

```bash
npm run start
```

## Environment Variables

Configure via `.env` at project root.

Common variables used by the app:

- `SERVER_HOST` (default `localhost`)
- `SERVER_PORT` (default `3000`)
- `CLIENT_BASE_PATH` (default `/`)
- `FALCON_KB_DB_PATH` (optional, default `data/falcon-kb.sqlite`)

## Falcon Local Database Workflow

The technical parameter APIs now use a local SQLite database file to keep Falcon data portable and editable.

1. Place your Falcon CSV files in:
   - `data/import/parameter_category.csv`
   - `data/import/parameter_item.csv`

2. Initialize local database schema:

```bash
npm run db:init
```

3. Import/replace current specs from CSV:

```bash
npm run db:import:csv
```

You can run the import command again anytime to replace specs with updated Falcon files.

## Release Checklist

- Ensure all pages load without console errors:
  - `/`
  - `/quick-start`
  - `/technical-parameters`
  - `/faq`
- Verify search/filter/pagination behavior on technical parameter screens.
- Run lint and type checks:

```bash
npm run lint
```

- Build and smoke test production:

```bash
npm run build
npm run start
```

## Notes

- The previous script references to `./scripts/*.sh` were removed so the project can run on Windows and Linux/macOS without extra shell files.
- Keep content and taxonomy aligned with your final Falcon support content strategy before launch.
