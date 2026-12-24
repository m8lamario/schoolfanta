# SchoolFanta

SchoolFanta is a mobile-first fantasy football web app for high-school tournaments. Students draft a squad of real tournament players, set a weekly lineup, and compete on global and private league standings.

The product vision and original MVP rules are documented in [`Project.md`](./Project.md). Database notes and the matchday automation plan live in [`docs/DATABASE.md`](./docs/DATABASE.md) and [`docs/AUTOMATION_PLAN.md`](./docs/AUTOMATION_PLAN.md).

## Features

### Account and access

- Email/password registration with bcrypt password hashing
- Email verification and welcome messages sent through [Resend](https://resend.com)
- Sign-in with email/password, plus Google OAuth when Google credentials are configured
- JWT sessions via NextAuth (Auth.js) with users and accounts stored in PostgreSQL
- Profile page for display name, email change (with verification), password update, and verification resend
- Route protection: unauthenticated users are sent to login; signed-in users without a team are sent to team creation; `/admin` requires the `isAdmin` flag

### Fantasy game

- Squad draft with a starting budget of 100 credits
- Roster of 15 players: 2 goalkeepers, 5 defenders, 5 midfielders, 3 attackers
- One fantasy team per user; the roster is fixed after creation
- Weekly lineup of 11 starters and 4 bench players, with exactly one starting goalkeeper
- Drag-and-drop lineup editor (`@dnd-kit`)
- Lineups can be saved only while the matchday is `open` and before its deadline
- Dashboard with total points, global rank, next matchday, and a live matchday card when a round is locked
- Live view of locked matchdays: match scores, events, and starter votes, refreshed every 30 seconds
- Standings for leagues the user belongs to, ranked by the sum of matchday scores

### Scoring and matchdays

Player points use this formula (starters only):

```
points = vote + (3 × goals) + assists − (0.5 × yellow cards) − (2 × red cards)
```

A starter without a vote scores 0. Team points are rounded to one decimal and stored per matchday.

Matchday status flow: `open` → `locked` → `scored`.

### Admin and automation

- Admin dashboard with user, team, and player counts, plus recent matchdays
- Admin vote entry for a selected matchday, with manual score recalculation
- Cron endpoint to lock matchdays whose deadline has passed
- Cron endpoint to score a locked matchday and mark it `scored` once matches are finished and votes exist
- GitHub Actions workflow that calls those cron endpoints on a schedule

## Tech stack

Versions below are the ones resolved in `package-lock.json`.

| Layer | Technology | Version |
| --- | --- | --- |
| Runtime | Node.js | 20.x (`engines` in `package.json`) |
| Framework | Next.js (App Router) | 16.1.5 |
| UI | React / React DOM | 18.3.1 |
| Language | TypeScript | 5.9.3 |
| Styling | CSS Modules | — |
| Auth | NextAuth (Auth.js) | 4.24.13 |
| Auth adapter | `@auth/prisma-adapter` | 2.11.1 |
| Database | PostgreSQL | — |
| ORM | Prisma / `@prisma/client` | 6.19.2 |
| Password hashing | bcryptjs | 3.0.3 |
| Email | Resend | 6.9.2 |
| Lineup DnD | `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities` | 6.3.1, 10.0.0, 3.2.2 |
| Env loading | dotenv | 16.6.1 |
| Lint | ESLint / `eslint-config-next` | 9.39.2 / 16.1.6 |

Server Actions handle most game mutations. A small set of Route Handlers covers NextAuth, signup, profile updates, live data, and cron jobs.

## Project structure

```
.
├── .github/workflows/cron.yml   # Scheduled lock-matchday and auto-score jobs
├── docs/                        # Database guide and automation plan
├── prisma/
│   ├── schema.prisma            # Auth, fantasy, match, and league models
│   └── seed.ts                  # Sample schools, players, matchdays, and leagues
├── public/                      # Static assets
├── scripts/test-automation.ts   # Manual automation check script
├── src/
│   ├── app/                     # App Router pages and API routes
│   │   ├── admin/               # Admin dashboard and vote entry
│   │   ├── api/                 # Auth, profile, live, and cron handlers
│   │   ├── create-team/         # Squad draft
│   │   ├── dashboard/           # Team, lineup, live, standings, profile
│   │   ├── login/               # Sign-in
│   │   ├── signup/              # Registration
│   │   └── me/                  # Profile (also available at /dashboard/me)
│   ├── components/              # Shared UI and dashboard navigation
│   ├── lib/                     # Auth, Prisma, email, and scoring helpers
│   └── types/                   # NextAuth type extensions
├── middleware.ts                # Auth, team, and admin route guards
├── Project.md                   # Original product overview
└── package.json
```

Main routes:

| Path | Purpose |
| --- | --- |
| `/` | Public landing page |
| `/login`, `/signup` | Authentication |
| `/create-team` | Squad draft |
| `/dashboard` | Team summary and lineup |
| `/dashboard/live` | Locked matchday view |
| `/dashboard/standings` | League list and standings |
| `/dashboard/me`, `/me` | Profile |
| `/admin`, `/admin/votes` | Admin tools |

## Getting started

### Prerequisites

- Node.js 20.x
- npm
- A PostgreSQL database

### Install

```bash
git clone https://github.com/m8lamario/schoolfanta.git
cd schoolfanta
npm install
```

`npm install` runs `prisma generate` through the `postinstall` script.

### Environment variables

The repository does not ship an example env file. `.env*` files are gitignored. Create `.env.local` in the project root and set the variables you need. Use names only here; never commit real values.

**Required**

| Name | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string used by Prisma |
| `NEXTAUTH_SECRET` | Secret used to sign NextAuth JWTs |

**Required in production**

| Name | Purpose |
| --- | --- |
| `NEXTAUTH_URL` | Public URL of the app. In development, the auth config falls back to `http://localhost:3000` when this is unset |

**Optional / feature-specific**

| Name | Purpose |
| --- | --- |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID. Google sign-in is enabled only when both Google variables are set |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `RESEND_API_KEY` | Resend API key for verification, welcome, and email-change messages |
| `EMAIL_FROM` | Sender used by Resend. Falls back to a Resend onboarding address when unset |
| `CRON_SECRET` | Bearer token required by `/api/cron/lock-matchday` and `/api/cron/auto-score` |

`VERCEL_URL` is read as a fallback base URL for email links when `NEXTAUTH_URL` is unset. Vercel sets this automatically.

The GitHub Actions cron workflow also expects repository secrets named `APP_URL` and `CRON_SECRET`.

In development, Prisma loads `.env.local` through dotenv when needed.

### Database

Prisma migration SQL files are currently excluded by `.gitignore`, so a fresh clone cannot apply the historical migration chain. Push the current schema instead:

```bash
npm run prisma:push
```

Optional sample data (this **deletes existing rows** in the game tables, then inserts demo schools, players, matchdays, teams, and leagues):

```bash
npx prisma db seed
```

Other Prisma commands:

```bash
npm run prisma:generate
npm run prisma:studio
```

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Production build:

```bash
npm run build
npm start
```

## Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `npm run dev` | Start the Next.js development server |
| `build` | `npm run build` | Create a production build |
| `start` | `npm start` | Serve the production build |
| `lint` | `npm run lint` | Run ESLint |
| `prisma:generate` | `npm run prisma:generate` | Generate the Prisma Client |
| `prisma:push` | `npm run prisma:push` | Push `schema.prisma` to the database |
| `prisma:migrate:dev` | `npm run prisma:migrate:dev` | Create and apply a development migration |
| `prisma:migrate:deploy` | `npm run prisma:migrate:deploy` | Apply pending migrations in deployed environments |
| `prisma:studio` | `npm run prisma:studio` | Open Prisma Studio |

Seed the database with `npx prisma db seed`. Run the automation check with `npx tsx scripts/test-automation.ts`.

## Further documentation

- [`Project.md`](./Project.md) — original product overview, planned routes, and MVP rules
- [`docs/DATABASE.md`](./docs/DATABASE.md) — schema walkthrough and matchday operations
- [`docs/AUTOMATION_PLAN.md`](./docs/AUTOMATION_PLAN.md) — cron jobs, admin flow, and remaining automation work
