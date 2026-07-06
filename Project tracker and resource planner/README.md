# Project Tracker & Resource Planner

A polished macOS-inspired web app for project Gantt tracking, BOQ planning, short-time tasks, long-time calendar tasks, and dashboard reporting.

## Run Locally

```powershell
pnpm install
pnpm dev
```

Open the Vite URL shown in the terminal, usually `http://127.0.0.1:5173`.

## Build

```powershell
pnpm build
```

## Windows Installer

The app can be packaged as a Windows 10/11 desktop installer with Electron.

```powershell
pnpm dist:win
```

The installer is written to:

```text
D:\PTRP-release\Project Tracker Resource Planner Setup 1.0.0.exe
```

Run that `.exe` on a Windows 10/11 PC to install the desktop app. The installer creates Start Menu and desktop shortcuts.

## Data

The app ships with demo seed data and persists changes in browser storage through a repository-style data layer. This keeps the demo self-contained while preserving a clear migration path to an Express/Fastify API with PostgreSQL/SQLite and Prisma.

Use **Reset Demo Data** in the sidebar footer to restore the seed dataset.

## Scope Decisions

- The Gantt timeline is custom-built so sticky headers, sticky identity columns, zooming, status colors, and export formatting are fully controlled.
- BOQ print uses native browser print CSS for reliable A4 output.
- Excel export uses SheetJS-compatible lazy import (`xlsx`) for filtered project data and BOQ exports.
- Destructive actions use confirmations and soft archival where the specification calls for recoverability.
