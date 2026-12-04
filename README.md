# Secret Santa

Draw names with rules (no spouses, etc.), tell your Secret Santa what you'd love,
and get gift ideas. Web first, iOS and Android later. See [`docs/PLAN.md`](docs/PLAN.md).
Current status and the task queue: [`docs/TASKS.md`](docs/TASKS.md).

## Layout

| Path | What |
|---|---|
| `packages/core` | Draw algorithm, rule handling, post-draw repairs (add/remove someone), validation. Pure TypeScript, shared by web and mobile. |
| `apps/web` | Next.js web app |
| `supabase/migrations` | Database schema and privacy rules (Row Level Security) |
| `supabase/tests` | Privacy tests run against plain Postgres |
| `supabase/seed.sql` | Dry-run data: one test group, 12 people, 5 couples, a few questionnaires. Never run in production |
| `docs/DRY-RUN.md` | Checklist for the pre-launch dry run with a throwaway group |
| Live site | [bassl.xyz](https://bassl.xyz) on Vercel (`www.bassl.xyz` and the old `.vercel.app` address redirect there) |
| Email | Resend SMTP through Nodemailer, sent from `santa@bassl.xyz` (`SMTP_*` settings; leave `SMTP_PASS` empty to print emails to the server log) |

## Privacy rules (enforced in the database)

- Everyone, **the organizer included**, can see only their own match until the organizer turns on "reveal" after the exchange.
- Questionnaire answers are visible only to the person and their Secret Santa.
- Matches are written only by the server; the organizer's screens get counts, never pairings.

## Develop

Requires Node 22 and pnpm.

```bash
pnpm install
```

```bash
pnpm test        # draw algorithm tests
```

```bash
scripts/test-db.sh   # schema + privacy tests (needs a local Postgres)
```

```bash
cp apps/web/.env.example apps/web/.env.local   # then fill in Supabase keys
pnpm dev
```

### Preview the design without a database

With `pnpm dev` running, open <http://localhost:3000/dev/preview>. It shows each person's page and the
organizer page with made-up data (`?view=match`, `match-empty`, `waiting`, `admin`, `admin-draft`).
This page returns 404 in production.

### Family photo

Signed-in pages can show a family photo. See `apps/web/lib/family-photo.ts` for the two-line change.
