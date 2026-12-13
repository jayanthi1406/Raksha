# RAKSHA

RAKSHA is a personal safety and digital fraud awareness project. It combines a browser based safety interface, an Express API, PostgreSQL storage, and a Capacitor Android shell. The current web client is written in HTML, CSS, and vanilla JavaScript; the repository also retains a separate, inactive Kotlin prototype.

The project is intended as an informational companion. Its maps and fraud checks do not replace official emergency services, verified local safety information, or independent verification of suspicious messages.

## Contents

- [Problem and objectives](#problem-and-objectives)
- [Features and limitations](#features-and-limitations)
- [Technology and architecture](#technology-and-architecture)
- [Repository structure](#repository-structure)
- [Frontend](#frontend)
- [Backend and API](#backend-and-api)
- [Authentication and privacy](#authentication-and-privacy)
- [Database](#database)
- [Local development](#local-development)
- [Environment configuration](#environment-configuration)
- [Database setup and migrations](#database-setup-and-migrations)
- [Build and test](#build-and-test)
- [Android and Capacitor](#android-and-capacitor)
- [Vercel deployment](#vercel-deployment)
- [Troubleshooting](#troubleshooting)
- [Known limitations and future work](#known-limitations-and-future-work)
- [Contributors](#contributors)

## Problem and objectives

People may need practical safety information while travelling and help deciding how to respond to suspicious digital messages. RAKSHA brings together curated location information, route comparison, account-backed emergency contacts and alert history, and rule-based fraud analysis in one interface.

Project objectives:

- Present curated safety information for selected areas in Mysuru and Bengaluru.
- Compare routes using public routing data and local safety scores.
- Help users recognize common suspicious message and URL patterns.
- Record user initiated SOS countdown events and make emergency calling options accessible.
- Provide optional, general safety guidance through a server-side AI integration.

## Features and limitations

- **Safety map:** Leaflet displays curated area and facility information over OpenStreetMap tiles. The risk data is project data; it is not a live crime feed or official real-time safety rating.
- **Route comparison:** the client requests route geometry from the public OSRM service and compares route choices using the project’s area scores. Availability and returned routes depend on that external service.
- **Fraud shield:** rule-based analysis checks user supplied SMS text, URLs, or caller patterns. It is a heuristic aid, not a guaranteed or live threat-intelligence service.
- **Contacts and history:** authenticated API endpoints store emergency contacts, SOS event history, and fraud scan summaries in PostgreSQL.
- **Safety advisor:** some guidance is local static content. The authenticated chat endpoint can use Gemini when `GEMINI_API_KEY` is configured; without it, that API feature is unavailable.
- **Emergency controls:** an SOS action starts a cancellable countdown and records the countdown and preparation/cancellation events when the API is available. On completion, the app can open the phone dialer with `tel:112`.

An SOS record is an application history event. Opening the dialer asks the device to hand off to a calling app; the user must complete the call. RAKSHA does not place the call automatically, send SMS messages, transmit live GPS coordinates to contacts, or notify emergency services.

## Technology and architecture

- Client: HTML, CSS, vanilla JavaScript, Vite, Leaflet, OpenStreetMap, and OSRM.
- API: Node.js 24, TypeScript, Express, Zod, JWT, bcrypt, Helmet, CORS, and rate limiting.
- Database: PostgreSQL through `pg`, intended for a pooled Neon connection in production.
- Optional AI: Google Gen AI SDK, called only from the server.
- Android wrapper: Capacitor 8 and the Android Gradle project under `android/`.
- Deployment configuration: Vercel static output and an Express serverless function.

```mermaid
flowchart LR
  Browser[Browser: Vite-built HTML and JavaScript] -->|same-origin /api| Vercel[Vercel static site and Express function]
  Android[Capacitor Android WebView] -->|HTTPS /api| Vercel
  Vercel -->|pooled PostgreSQL and strict TLS| Neon[(Neon PostgreSQL)]
  Vercel -. optional server-side request .-> Gemini[Gemini API]
  Browser -->|map tiles| OSM[OpenStreetMap]
  Browser -->|route geometry| OSRM[Public OSRM service]
```

In local development, `server.ts` starts Express and mounts Vite in middleware mode. In production, Vercel serves the Vite `dist/` output and routes `/api/*` to `api/index.ts`.

## Repository structure

```text
.
├── README.md
├── .env.example
├── index.html                         # Complete active browser UI and client logic
├── package.json / package-lock.json   # npm project and locked dependencies
├── bun.lock                           # Retained Bun lockfile
├── vite.config.ts
├── capacitor.config.ts
├── server.ts                          # Local Express + Vite entry point
├── api/index.ts                       # Vercel function entry point
├── server/
│   ├── app.ts                          # API routes and middleware
│   ├── database/
│   │   ├── database.ts
│   │   └── migrations/001_initial.sql
│   ├── security/auth.ts
│   ├── services/fraudAnalyzer.ts
│   └── tests/api.test.ts
├── android/                            # Active Capacitor Android project
├── app/src/main/java/com/example/      # Separate inactive Kotlin prototype
└── docs/
    ├── architecture/                   # Architecture reference PDF
    └── archive/                        # Preserved scaffold metadata and ignore file
```

Local environment and source snapshots are kept in the ignored `backups/` directory. They are not part of the tracked project. The untracked `README.before-neon.md` is a local backup and should remain untracked.

The architecture PDF is retained as a historical reference. Some of its descriptions cover prototype capabilities that are not wired into the current application; use the source code and this README for current behavior.

## Frontend

The active UI is the root `index.html`, which contains the app markup, styles, and JavaScript. It uses a single-page tab interface. The JavaScript sends API requests with `fetch`; browser API requests are relative to the current origin. Android builds inject `RAKSHA_API_BASE_URL` so the packaged WebView can call the deployed HTTPS API.

Vite uses the repository root as its project root and writes production output to `dist/`. The React dependency and Vite React plugin remain in the manifest, but this repository has no active React component source tree and does not render the app through React.

## Backend and API

`server/app.ts` configures Express, validation, security middleware, API routes, and database initialization. `server.ts` starts the local server on `PORT` (default `3000`) and attaches Vite middleware in development. `api/index.ts` exports the Express app for Vercel.

All JSON errors use an `error` object with a code and message. Authenticated endpoints expect `Authorization: Bearer <token>`.

| Method | Path | Authentication | Purpose |
|---|---|---|---|
| `GET` | `/api/health` | No | Checks database initialization and a PostgreSQL query. |
| `POST` | `/api/auth/register` | No | Creates an account and returns a JWT. |
| `POST` | `/api/auth/login` | No | Verifies credentials and returns a JWT. |
| `GET` | `/api/auth/me` | Yes | Returns the current user profile. |
| `GET`, `POST` | `/api/contacts` | Yes | Lists or creates owned emergency contacts. |
| `PUT`, `DELETE` | `/api/contacts/:id` | Yes | Updates or deletes an owned contact. |
| `POST` | `/api/alerts` | Yes | Records an SOS countdown or prepared event. |
| `GET` | `/api/alerts` | Yes | Lists recent alert events for the user. |
| `POST` | `/api/alerts/:id/cancel` | Yes | Records cancellation of an active countdown. |
| `POST` | `/api/fraud/scans` | Yes | Analyzes input and stores the resulting summary. |
| `GET` | `/api/fraud/scans` | Yes | Lists recent scan summaries for the user. |
| `POST` | `/api/chat` | Yes | Sends chat context to Gemini when configured. |

The Vercel function includes the SQL migration files using `vercel.json`. The migration is applied by the API’s database initialization code; no production data reset is part of this setup.

## Authentication and privacy

- Passwords are hashed with bcrypt before storage.
- JWTs are issued with the `raksha-api` issuer and a one-hour expiry.
- The browser stores its current token in `sessionStorage`, which is cleared when the session ends or the user signs out.
- Contact, alert, and fraud-history queries are scoped to the authenticated user ID.
- Database credentials and the optional Gemini key belong on the server. Do not use `VITE_` prefixes for secrets or commit `.env` files.
- Fraud scan input is analyzed by the API and is not stored as raw input; the API persists a result summary and findings.
- Review any personal information before entering it. Use the service only with an appropriate PostgreSQL instance and access controls.

## Database

The versioned SQL migration is `server/database/migrations/001_initial.sql`. It creates:

- `schema_migrations` for the schema version.
- `users` for accounts and password hashes.
- `emergency_contacts` linked to users with cascading deletion.
- `alert_history` for countdown, prepared, and cancelled SOS events.
- `fraud_scan_history` for scan type, result level, score, and explanatory summary.

The schema includes ownership foreign keys, validation checks, lookup indexes, and a partial unique index that prevents multiple final events for a single countdown. Production connection configuration requires a Neon pooled hostname and enforces `sslmode=verify-full`.

## Local development

Prerequisites:

- Node.js 24.x (required by `package.json`).
- npm compatible with the committed lockfile.
- A PostgreSQL database for local API use. A Neon development database can be used; do not point experiments at production.

Install dependencies and configure the environment:

```sh
npm ci
cp .env.example .env   # only if .env does not already exist
```

Edit `.env` locally with a PostgreSQL connection string and a random `JWT_SECRET` of at least 32 characters. The API applies the migration at startup.

Start the local app:

```sh
npm run dev
```

The local URL is `http://localhost:3000`. The API health route is `GET http://localhost:3000/api/health` and requires a reachable database.

## Environment configuration

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Local server port; defaults to `3000`. |
| `DATABASE_URL` | Yes for API use | PostgreSQL URL. Production requires a pooled Neon endpoint and strict TLS. |
| `PG_POOL_MAX` | No | PostgreSQL pool size; defaults to `1`, suitable for serverless. |
| `JWT_SECRET` | Yes in production | Random signing secret, at least 32 characters. |
| `GEMINI_API_KEY` | No | Server-only key enabling optional chat. |
| `APP_URL` | No | Additional allowed browser origin. |
| `CORS_ORIGINS` | No | Comma-separated additional allowed origins. |
| `RAKSHA_API_BASE_URL` | Android build only | HTTPS API origin embedded in the Android web bundle. |

`.env.example` contains placeholders only. Keep the local `.env`, archived environment files, and any real credentials out of Git.

## Database setup and migrations

1. Create a PostgreSQL database for development, or a Neon project for deployment.
2. For production, select Neon’s pooled endpoint and use its connection string with `sslmode=verify-full`; keep any supplied `channel_binding=require` parameter.
3. Set `DATABASE_URL` and `JWT_SECRET` in the local environment or deployment settings.
4. Start the API. It reads `server/database/migrations/001_initial.sql` and records migration version 1.

Do not run manual destructive SQL or point development tests at production. API tests use `pg-mem` and do not verify a live Neon database.

## Build and test

```sh
npm run lint
npm run build
npm test
```

`npm run lint` runs TypeScript checking. `npm run build` writes the web app to `dist/`. `npm test` runs the API suite against an in-memory PostgreSQL-compatible database and starts an ephemeral local HTTP server; the environment running it must allow binding to `127.0.0.1`.

To preview a production build locally, run `npm run preview` after the build.

## Android and Capacitor

The active Android application is the Capacitor project in `android/`. Its package ID is `com.zertech.raksha`; Capacitor uses `webDir: "dist"` and the HTTPS Android scheme. The app loads the web UI in a WebView.

The Kotlin source tree under `app/src/main/java/com/example/` is preserved as a separate prototype. It is not included in the configured Capacitor Gradle project and is not built by these instructions.

Install Android Studio, an Android SDK, and the required SDK platform/build tools. Set `RAKSHA_API_BASE_URL` to the deployed HTTPS API origin in the local environment before synchronization; the build intentionally rejects an empty or non-HTTPS value.

```sh
npm run android:sync
cd android
./gradlew assembleDebug
```

Open the native project in Android Studio with `npx cap open android`. Android synchronization packages the generated `dist/` output; it does not package server credentials. A successful web build alone does not verify an Android Gradle build or physical-device behavior.

## Vercel deployment

The repository root is the Vercel project root after this restructuring. `vercel.json` builds with `npm run build`, serves `dist/`, routes `/api/*` to `api/index.ts`, and includes the database migration files in the function bundle.

If the existing Vercel project still has `t2c2-zertech` set as its Root Directory, change that setting to the repository root (`./`) in the Vercel dashboard before the next deployment. This repository change does not update the dashboard. No deployment or live health check is claimed here.

Configure `DATABASE_URL` and `JWT_SECRET` in Vercel’s server environment. Add `GEMINI_API_KEY` only if the optional chat feature is enabled. Keep database credentials, JWT signing keys, and AI keys out of frontend variables. Confirm provider plans and database usage directly in their dashboards before deployment.

## Troubleshooting

- **Database connection fails:** verify `DATABASE_URL`, credentials, network access, and that a production Neon URL uses the pooled hostname and strict TLS.
- **Production startup complains about JWT configuration:** set a stable `JWT_SECRET` of at least 32 characters in the server environment.
- **Android build rejects the API URL:** set `RAKSHA_API_BASE_URL` to an HTTPS origin before `npm run android:sync`.
- **Android build cannot find SDK components:** install Android Studio and its recommended SDK/build tools, then configure the SDK path.
- **API tests hang or fail with `listen EPERM`:** run them in an environment that permits local ephemeral server binds. The test setup now surfaces bind errors instead of waiting indefinitely.
- **Vercel returns static 404s or API routing errors:** confirm its Root Directory is the repository root and that the configured build command/output match `vercel.json`.

## Known limitations and future work

- Map locations and safety assessments are curated project data, not an authoritative or continuously updated source.
- Route alternatives depend on the public OSRM service; route scoring is an application heuristic, not a guarantee of safety.
- Fraud analysis can miss scams or flag legitimate messages. Verify senders and URLs independently.
- SOS countdown events are recorded when the API is available, and the interface can open a dialer. The app does not send messages or dispatch emergency help.
- Gemini chat is optional, depends on external service availability, and should not be treated as emergency advice.
- Android toolchain and device testing are separate from web build verification.

Possible future work includes updating and citing local safety datasets, adding accessible responsive UI checks, establishing a configured Android build pipeline, and adding privacy-reviewed integrations only where their behavior and consent are clear.

## Contributors

RAKSHA is a college mini-project. Add verified contributor names and roles here before publication.
