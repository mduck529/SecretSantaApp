# Secret Santa: handoff for next year

_Written 2026-12-27, at the end of the 2026 season, for whoever runs or develops this next._

**Start here.** This file explains what exists, how it is built, what is unfinished, and what to do
before the 2027 exchange. Everything needed is in this repository. The only things kept elsewhere
are account logins and secret keys (section 4), which must never be committed: **this repository is public.**

Older documents in `docs/` were written during the build. Where they disagree with this file, trust this file.

## 1. Where things stand

The app ran the family's 2026 exchange. It lets an organizer enter people and "can't draw" rules, draws
names, and emails everyone their match. Each person fills in a questionnaire that only their Santa
can read, and their Santa gets AI gift ideas based on it. After the exchange the organizer can reveal who had whom.

| Item | State |
|---|---|
| The finished code | Branch **`main`** (commit `35b1dae`, plus this handoff) |
| Checks on that code, 2026-12-27 | Build, lint, typecheck, 172 unit tests and the database privacy tests all pass. The browser test last passed in CI on 2026-11-18 |
| Live site | `bassl.xyz` (older address: `secretsantaapp-web.vercel.app`) |
| Finished but never merged | Three pieces of work, saved in [`docs/handoff/unmerged/`](docs/handoff/unmerged/) (section 7) |
| Mobile apps, public sign-up | Planned in `docs/PLAN.md`, not started |

Not checked for this handoff, because the dashboards were not reachable: the current Vercel and Supabase settings, which
migrations production has recorded, and whether Reveal was pressed. That the live site runs
`main` is inferred from the emails it sent in December, which match `main`'s wording and link format.

> **Trap:** GitHub's *default* branch was still `claude/gracious-thompson-la2itv` when this was written. That is
> an early version with most features missing. Until it is changed (section 3), run
> `git checkout main` after cloning.

## 2. Architecture

```text
 Phone / laptop browser
        │
        ▼
 Next.js app on Vercel (apps/web) ──────► Claude API      gift ideas
   │  pages read with the user's login ─► Supabase        Postgres + sign-in
   │  organizer actions use the             (Row Level Security decides who reads what)
   │  service-role key
   └──────────────────────────────────► Resend (SMTP)    all app email
        ▲
 Vercel cron, daily at 16:00 UTC: /api/cron/notify
```

It is a TypeScript monorepo (pnpm + Turborepo). There is no separate backend: Next.js server
actions do that job.

| Path | What it holds |
|---|---|
| `packages/core/src` | Pure logic with no dependencies: the draw (`draw.ts`), add/remove repair (`repair.ts`), rules, the questionnaire, and the gift prompt, schema and validator (`gifts/`) |
| `apps/web/app` | Pages. `/login`, `/auth/confirm`, `/home`, `/new`, `/g/[id]` (a person's page), `/g/[id]/admin` (organizer), `/dev/preview` (design preview, 404 in production) |
| `apps/web/lib/group-service.ts` | Organizer actions: roster, rules, Match, Send, Reveal. **The riskiest file** |
| `apps/web/lib/notify-service.ts` | Reminders, bulk resend, announcements, progress |
| `apps/web/lib/gifts.ts` | Calls Claude, validates, caches. Design: `docs/GIFT-IDEAS.md` |
| `apps/web/lib/links.ts`, `auth.ts` | Sign-in links, access checks, safe redirects |
| `apps/web/lib/email/` | Templates and SMTP sending |
| `apps/web/components` | Screens; `festive/` is the holiday look |
| `supabase/migrations` | The database schema and privacy rules. The SQL is the authority |
| `supabase/tests/rls_test.sql` | Proves the privacy rules hold |
| `.github/workflows/ci.yml` | Build, lint, typecheck, tests, privacy tests, browser test |

### Database

| Table | Holds | Who can read it |
|---|---|---|
| `groups` | Name, budget, exchange date, status, `revealed_at` | Members |
| `memberships` | One row per person per group: name, email, role, email status | Members, limited to certain columns |
| `member_contacts` | Optional phone | That person and organizers |
| `exclusion_rules` | "Can't draw" pairs | Organizers |
| `assignments` | Who has whom | Only your own row; everyone in the group after Reveal |
| `questionnaire_answers` | Answers as JSON | That person and their Santa |
| `gift_suggestions` | Cached gift ideas | Only the Santa |
| `profile_notifications`, `gift_generation_log` | Email throttle; daily AI cap | Server only |
| `audit_log` | Organizer actions, never pairings | Organizers |

### How a season flows

1. **Draft.** The organizer creates a group and adds people and rules.
2. **Match** → status `matched`. The draw makes one big random loop when the rules allow. Nothing is emailed. Editing the
   roster or rules now clears the match.
3. **Send** → status `sent`. Everyone gets an email with a sign-in link.
4. **Questionnaires.** Saving one refreshes that person's gift ideas and emails their Santa, at most once per 30
   minutes. The daily cron sends anything held back.
5. **Changes after Send.** Adding or removing someone repairs the loop, changing as few matches as possible.
6. **Reveal.** Available on or after the exchange date (US Eastern). It can't be undone, and locks the roster.

### Rules that must not be broken

1. **The organizer is a player too.** No organizer screen, message, log line or audit entry may show or hint at
   who has whom. Return counts only.
2. **Clients never write matches.** Only the server does, using the service-role key.
3. **Every new table or function must revoke Supabase's default access**, grant only what is needed, and add a
   "cannot read" test to `rls_test.sql`.
4. **Never edit a migration that has been applied.** Add a new timestamped file.
5. **Apply a migration before deploying code that needs it.**
6. **The AI sees only answers and budget**, never names, emails or who the Santa is.
7. **Never test with real family addresses.**

## 3. Do these now, before everyone forgets

- [ ] **Make `main` the default branch:** GitHub → Settings → General → Default branch.
- [ ] **Write down who owns each account in section 4** in a password manager, and give the next person access.
- [ ] **Check `bassl.xyz` renews automatically.** If it lapses, the site address and all email stop working.
- [ ] **Decide what happens to this year's data.** Supabase holds names, emails, optional phone numbers and
      questionnaire answers. Keep it if next year's organizer wants the roster. Otherwise delete it (section 6).
- [ ] **Turn off what isn't needed:** remove or cap the Anthropic key so it can't be charged.
- [ ] **Expect Supabase to pause if it's on the Free plan.** Free projects pause after about a week of low activity. Supabase's
      [documentation](https://supabase.com/docs/guides/platform/free-project-pausing) gives one year to resume from the dashboard.
      Export a backup if the data matters.

## 4. Accounts and settings

| Service | Used for | Where |
|---|---|---|
| GitHub | Code and CI | `mduck529/SecretSantaApp` |
| Vercel | Hosting and the daily cron | Project `secretsantaapp-web`, team `bassi-labs`, root directory `apps/web`, production branch `main` |
| Supabase | Database and sign-in | Project "Secret Santa 2026" |
| Resend | App email, from `santa@bassl.xyz` | Domain `bassl.xyz` (verified as of 2026-12-27) |
| Domain registrar | `bassl.xyz` | **Owner to fill in, in the password manager** |
| Anthropic | Gift ideas | API key |
| Gmail | `secretsanta8@gmail.com`: the original sender | Check whether Supabase's own sign-in emails still use it |

Vercel environment variables (`apps/web/.env.example` is the template for local use):

| Name | What it is |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase address and public key |
| `SUPABASE_SERVICE_ROLE_KEY` | **Secret.** Bypasses every privacy rule |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | For Resend: `smtp.resend.com`, `465`, `resend`, and a Resend API key (**secret**) |
| `EMAIL_FROM` | `Family Secret Santa <santa@bassl.xyz>` |
| `APP_URL` | `https://bassl.xyz` |
| `ORGANIZER_EMAILS` | Comma-separated. Only these people can start a group |
| `CRON_SECRET` | **Secret.** Long random string that protects the cron job |
| `ANTHROPIC_API_KEY` | **Secret.** Leave empty to turn gift ideas off |

If `SMTP_HOST` is missing, `main` falls back to Gmail, so it must be set for Resend. Redeploy after changing any variable.

`docs/SETUP.md` walks through creating the accounts from nothing. It describes Gmail; use the Resend values above instead.
Two Supabase settings matter most: **"Allow new users to sign up" must be off**, and the sign-in email limit should be about 100 per hour
(the default was 2).

## 5. Run it on your own computer

You need Node 22, pnpm, and Docker (for the local database).

```bash
git clone https://github.com/mduck529/SecretSantaApp.git && cd SecretSantaApp && git checkout main
```

```bash
pnpm install
```

To look at the screens with made-up data and no accounts, run `pnpm dev`, then open
<http://localhost:3000/dev/preview>.

To run the whole app, install the [Supabase CLI](https://supabase.com/docs/guides/cli), then:

```bash
supabase start
```

Copy `apps/web/.env.example` to `apps/web/.env.local` and fill in the values `supabase start` prints. Leave `SMTP_PASS` empty, so
emails print in the terminal instead of being sent. `supabase db reset` loads a 12-person test group.

Before every pull request:

```bash
pnpm build && pnpm lint && pnpm typecheck && pnpm test
```

```bash
scripts/test-db.sh
```

The second needs a local Postgres server. The browser test is described in `apps/web/e2e/README.md`; CI also runs it.

**Deploying:** merge to `main` and Vercel deploys it. If the change adds a migration, apply that first.
**Before the first `supabase db push`,** run `scripts/migrate-status.sh`. The gift ideas migration was
recorded in production under a different number (`20261115200853`, while the file is `20261115000000`), so the tool may list it as
pending and fail trying to create a table that exists. If the table is there, mark it applied:

```bash
supabase migration repair --status applied 20261115000000
```

## 6. Running the 2027 exchange

The app supports several groups, so **no code change is required.** Start a new group; don't reuse the 2026 one.

**October**
- [ ] Resume Supabase if it is paused. Check that the domain, Resend and Vercel still work.
- [ ] Update dependencies and get CI green. Check that the gift model (`GIFT_MODEL` in `packages/core/src/gifts/prompt.ts`, currently
      `claude-sonnet-5-5`) is still offered. If you change it, bump `GIFT_PROMPT_VERSION` and try it against the sample profiles.
- [ ] Decide on the unmerged work and known gaps in section 7.
- [ ] Set `ORGANIZER_EMAILS` to next year's organizer.

**Early November**
- [ ] Do the dry run in `docs/DRY-RUN.md`, using made-up people and willing testers.
- [ ] Create the real group: people, budget, exchange date, rules. To avoid repeating last year's pairs, add each as a **one-way** "can't draw" rule.
      The app does not do this for you, and it is only possible if 2026 was revealed.
- [ ] Match, then Send once. `docs/LAUNCH.md` sections 4 and 5 cover launch day and troubleshooting.

**Exchange day:** press Reveal.

### Deleting a group

There is **no delete button**, although older docs mention one. Use Supabase → SQL Editor. This permanently deletes the group and its people,
matches, answers and gift ideas. Sign-in accounts stay, under Authentication → Users.

```sql
select id, name, created_at from public.groups;
```

```sql
delete from public.groups where id = 'PASTE-THE-ID-HERE';
```

## 7. Unfinished work

### Written but not merged

Saved as patches so that nothing depends on old branches. Each was compared with the finished `main`.

| Patch | What it does | State | Advice |
|---|---|---|---|
| `1-resend-defaults.patch` | Makes Resend and `bassl.xyz` the defaults; adds `EMAIL_REPLY_TO`. From [pull request 13](https://github.com/mduck529/SecretSantaApp/pull/13) | Applies cleanly | Merge. It matches how the live site already sends email |
| `2-long-lived-email-links.patch` | Email links work for 60 days, not 24 hours, and a new email no longer breaks older links | Applies cleanly. With patch 1, typecheck and all 179 tests pass | Most useful fix, but review it first: anyone holding a forwarded email can sign in as that person for 60 days |
| `3-festive-email-design.patch` | Nicer, card-style emails | **Conflicts** with `main` in `templates.ts` and `group-service.ts`, and predates later wording changes | Reuse the design and redo it on the current templates. Keep the giftee's name out of the emails |

```bash
git apply --3way docs/handoff/unmerged/1-resend-defaults.patch
```

[Pull request 14](https://github.com/mduck529/SecretSantaApp/pull/14) only updates the old launch guide. This file replaces it, so it can be closed.
All other branches are already in `main`, or differ only by a removed debug line or a squashed merge.

### Known gaps, most useful first

1. **Sign-in links expire after 24 hours, and each new email kills the last link.** Patch 2 fixes it.
2. **No delete-group button** (section 6).
3. **No copying last year's roster, or avoiding last year's pairs.**
4. **The six low-severity items in `docs/SECURITY-REVIEW.md`**, such as missing security headers and no limit on sign-in requests. L-6 is
   partly fixed. Settle these before opening the app beyond the family.
5. **Gift idea quality was never formally measured** (task G5). The 21 sample profiles are in `packages/core/src/gifts/eval-profiles.ts`.
6. **`group-service.ts` is not tested against a real database** beyond the browser test (task P9).
7. **Not built:** co-organizer controls (P4), anonymous Santa messages (P6), two people sharing one email address (P7). Gmail
   plus-addresses (`name+grandpa@gmail.com`) work around the last one.

The announcement email and activity log (P3 and P5) **are** built, although `docs/TASKS.md` lists them as open.

## 8. Which document to read

| Document | Use it for | Still accurate? |
|---|---|---|
| `HANDOFF.md` | Everything first | Yes |
| `docs/GIFT-IDEAS.md` | How gift ideas work | Yes |
| `docs/SECURITY-REVIEW.md` | Privacy reasoning, open findings | Yes, as of November 2026 |
| `docs/DRY-RUN.md` | Rehearsal checklist | Yes |
| `docs/LAUNCH.md` | Launch day and troubleshooting | Sections 4 and 5. The rest is 2026 history |
| `docs/SETUP.md` | Creating accounts from nothing | Yes, except email is now Resend |
| `docs/PLAN.md` | Product reasoning, mobile and public plans | Ideas yes, dates and status no |
| `docs/TASKS.md` | Detailed task descriptions | Status is out of date |

If you use an AI coding tool, ask it to read this file first, then section 3 of `docs/TASKS.md` (working rules).
