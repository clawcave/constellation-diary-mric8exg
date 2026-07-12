# Constellation Diary

A mood-and-moment journal where each entry becomes a "star" on a nightly sky map, positioned by time and tagged emotions, with color and size reflecting intensity. Users can add/edit entries, filter by tags, and watch their sky form evolving constellations (auto-grouped clusters) with a simple name generator and a details panel for each star. Everything runs client-side with localStorage, featuring a split layout (sky canvas, entry form, and constellation list) using Tailwind + shadcn/ui for dialogs, tabs, and filters.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
