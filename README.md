# Nivelato Neue 2.0

Redesigned source of the Nivelato system (React + Vite + TypeScript), published for review.

Status:

- Source only. Nothing here deploys automatically; the included workflow is a manual build check with no deployment step.
- Separate from the production app. No live cutover is wired or planned from this repo.
- Production data is read-only and writes are disabled in the app; the UI shows an unavailable state where a write would occur.
- Any customer-looking data in screenshots or fixtures is demo content, not production records.

Build: `npm install && npm run build`. Version in Settings.
