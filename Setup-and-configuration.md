The quick start is in the [README](https://github.com/natalia-kut/flawment#quick-start).
This page has the details.

## What bootstrap does

`npm run bootstrap` works in Windows PowerShell, Command Prompt, and macOS shells.
It checks Node.js and Docker, copies `.env.example` to `.env` if missing, installs
exact dependencies from `package-lock.json` using `npm ci`, starts PostgreSQL in
Docker Compose, waits up to 120 seconds for its health check, applies committed
migrations, generates Prisma Client, and seeds the administrator. No separate `npm install` is needed.
It exits on failure; fix the reported problem and rerun it.

Start the web application afterward:

```sh
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Stop the development server
with Ctrl+C; PostgreSQL continues running in Docker.

Bootstrap is safe to rerun: it keeps your existing `.env` and database data and
applies only pending migrations. `npm ci` replaces `node_modules`; commit changes
to both dependency files together. Bootstrap does not create new migrations or
seed sample data. It is intended for local development and uses the database
selected by your existing `DATABASE_URL`.

## Environment configuration

`.env.example` is the committed template. `.env` is your local configuration and
is ignored by Git. Bootstrap creates it automatically, with:

```dotenv
DATABASE_URL="postgresql://app_user:test@localhost:5432/flawment?schema=public"
POSTGRES_PORT=5432
```

Next.js loads the root `.env` automatically. Prisma CLI and the seed script load
it using the explicitly installed `dotenv` dependency. Docker Compose reads
`POSTGRES_PORT` from the same file. Keep shared local configuration here; avoid
overriding `DATABASE_URL` in `.env.local`, since Prisma uses `.env`.
Variables already exported in your shell take precedence over `.env`.
Restart the development server after changing configuration.

Optional settings, all described in `.env.example`:

| Variable | What for |
| --- | --- |
| `LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY` | Flawiusz (see the README) |
| `SMTP_URL`, `MAIL_FROM` | email for invitations, new password links and emails sent from Flawiusz's drafts. Locally `smtp://localhost:1025`, the Mailpit container: read the email at http://localhost:8025. On Vercel, a provider's SMTP URL (for example `smtps://user:password@smtp.example.com:465`). Empty: no email, links are passed on by hand |
| `ADMIN_CONTACT_EMAIL` | optional; the address the sign-in page gives for a forgotten password, such as your IT team's. Use a shared address, not an administrator's login: the page is public |
| `APP_URL` | the address in links sent outside the app: Slack and Discord messages and the emails with a password link; on Vercel it defaults to the production address |
| `CRON_SECRET` | protects `/api/cron/daily`; required on Vercel for reminders and webhook retries, see [Integrations](Integrations#set-cron_secret-on-vercel) |

The Compose database, user, and password are `flawment`, `app_user`, and `test`.
These credentials are for local development only. PostgreSQL is exposed only on
the host's loopback interface. If port 5432 is occupied, change `POSTGRES_PORT`
and the port in `DATABASE_URL` to the same free port, then rerun bootstrap.
If you change database credentials in Compose, also update `DATABASE_URL`.
PostgreSQL initialization settings only apply to a new volume; changing them
does not change credentials in an existing database.

### Why PowerShell set DATABASE_URL=... failed

`set NAME=value` is Command Prompt syntax. PowerShell uses `$env:NAME = "value"`;
macOS shells use `export NAME="value"`. Using `.env` avoids this difference.
You do not need a shell assignment for normal project commands.

To remove a stale override before rerunning commands:

```powershell
# Windows PowerShell
Remove-Item Env:DATABASE_URL -ErrorAction SilentlyContinue
```

```sh
# macOS
unset DATABASE_URL
```

## After pulling changes, migrations and sample data

After pulling dependency or migration changes, rerun bootstrap. After editing
`prisma/schema.prisma`, run `db:migrate` and then `db:generate`, and commit the
resulting migration. Prisma 7 does not automatically generate the client when
running migrations. The sample-data seed skips when standard users already exist.

The sample projects live in `prisma/demo/story.ts`, with dates in working days from today.
`npm run db:demo` puts them into a database that already has the sample people, or moves
them to the present when they have aged. It resets the status, dates, people and priority
of its own tasks and the teams of the sample people (and sets two statuses and a few days
off), keeps descriptions that were written, and leaves everything else alone. Like the seed, it is not for production data.

## Upgrading an existing installation

After pulling schema changes into an installed environment, start Docker Desktop,
stop the development server and run:

```sh
npm run db:up
npm run db:deploy
npm run db:generate
npm run dev
```

Alternatively, run `npm run bootstrap` and then `npm run dev`.

**Restart `npm run dev` after any migration that adds a model.** A development server
started before it keeps the old Prisma Client, and every page or request that touches the
new model fails with "Cannot read properties of undefined", while the tests still pass.

For notifications and integrations: the `api_tokens`, `notifications` and `webhooks`
migrations only add tables and an enum value; no existing data changes.
The stage migration adds `ProjectStage` and a nullable task-stage reference;
existing tasks start without a stage. Do not reset the database.

For task comments and files:

The `task_comments`, `comment_replies` and `task_files` migrations add `TaskComment` and
`TaskFile`; after applying them, run
`npm run db:generate` and restart `npm run dev`.

For profiles, teams, job titles and time off:

For existing installations, stop the dev server, run `npm install`,
`npm run db:deploy` and `npm run db:generate`, then restart `npm run dev`.
`npm run bootstrap` includes the migrations and generation for fresh installations.
The migrations preserve existing data: free-text job titles become list entries
(titles with a managerial word such as "manager" or "lead" are marked managerial,
and leads whose title is not lose the role), project
specializations and the profile description are removed, and project roles become Owner (the project's
creator), Coordinator (former admins and managers) and Contributor (former
participants). `npm run db:seed` adds sample teams, job titles, birthdays, time
off and a sample administrator profile and photo, filling in only what is empty.

## Troubleshooting

- **Docker unavailable:** start Docker Desktop, wait for its engine to be ready,
  and check `docker info`. On Windows, ensure Linux containers are selected.
- **Database startup failure:** run `docker compose ps` and `docker compose logs db`.
  Check for port conflicts and available Docker resources.
- **Migration authentication/connection errors:** check `.env`, shell overrides,
  and the credentials originally used to initialize the database volume.
- **PowerShell blocks npm.ps1:** use `npm.cmd run bootstrap` (and `npm.cmd run dev`)
  instead of changing the execution policy.
- **npm missing:** reinstall Node.js with npm and open a new terminal; verify
  `node --version` and `npm --version`.

`npm run db:down` preserves the named `postgres_data` volume. To deliberately
delete all local database data, use `docker compose down --volumes`, then rerun
bootstrap. This deletion cannot be undone.
