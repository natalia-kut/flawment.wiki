How Flawment tells people what happened, and how it connects to other tools: the
notification bell, Slack and Discord channels, daily deadline reminders, the calendar
feed and personal access tokens. Everything here works on free plans, Vercel Hobby
included.

## Notifications

![The notification bell open over the dashboard, with unread comments, status changes and a reminder](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/notifications.webp)

The bell at the foot of the sidebar shows how many notifications are unread. Click it
for the list; click a notification to open its task or project, or use **Mark all read**.

| You hear when | Who hears |
| --- | --- |
| a task is assigned to you | the assignee |
| a task's status changes, on the board or in the task form | the assignee and whoever created the task |
| someone comments on a task | the assignee and the creator; on a reply, also the author of the answered comment |
| you are added to a project | the person added |
| a team lead suggests a new job title | administrators |
| an administrator decides a suggestion | the lead who made it |
| a task of yours is due today or tomorrow, or became overdue yesterday | the assignee, each morning |

Nobody is notified of their own change, and deactivated accounts are skipped. A
notification is saved in the same database transaction as the change itself, so a save
that fails leaves none behind.

Notifications show names as they are now: rename a task and its old notifications show
the new name; delete it and they go too. They follow your access. Someone removed from a
project no longer sees its notifications, just as they no longer see its tasks. Read
notifications are cleared after 90 days.

The bell checks for news when the app opens, every minute while the tab is visible,
when you come back to the tab, and when you open it.

## Slack and Discord

![A project's Integrations tab with a Discord and a Slack channel](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/integrations.webp)

A project can post its news to up to five team channels. A channel is set up **once per
project**, not per person: after that, every change by anyone on the project reaches it.
Team members only need to be in the channel.

**Connecting a channel** (the project's owner or a coordinator, or an administrator):

1. Get the channel's incoming webhook address:
   - **Discord:** the channel's settings → **Integrations** → **Webhooks** → **New Webhook**
     → **Copy Webhook URL**.
   - **Slack:** create a Slack app with **Incoming Webhooks**, add it to the channel and
     copy its webhook URL.
2. In Flawment, open the project → **Integrations** → **Connect a channel**. Name it
   (for example `#design`) and paste the address.
3. Choose what the channel hears about: assignments, status changes, comments, people
   joining, and daily deadline reminders.
4. Use **Send test** to check it.

Each channel shows when its last message was delivered, or why it failed.

A status change as it arrives in Discord, with a link to the task and the project in the footer:

![A Flawment message in a Discord channel: Natalia Kwiatek moved a task to In progress](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/discord-message.webp)

**What is posted.** Who did what, the task's name and a link to it. Comments are only
announced ("Anna commented on …"), never quoted, and time off never appears. Anyone in
the channel can read the messages, including people outside the project; this is why
only those who may change the project can connect a channel.

**Safety.**
- Only Slack's (`hooks.slack.com`) and Discord's (`discord.com/api/webhooks`) own addresses
  are accepted, and redirects are refused. The server cannot be made to call anything else.
- A task called `@everyone` or `<!channel>` does not ping anyone.
- The webhook address works like a password: anyone with it can post to the channel.
  After saving, Flawment shows only its last characters.

**Delivery.** A message is saved in an outbox in the same transaction as the change, and
sent right after the response, so saving never waits for Slack. If a channel does not
answer, the message is tried again by the daily job, up to five times. Delivered and given-up
messages are cleared after 30 days.

## Daily deadline reminders

Every morning, the daily job finds open, assigned tasks that are due today or tomorrow, or
became overdue yesterday. Each assignee gets a reminder in the bell, and each project's
channels that follow reminders get **one** message listing its tasks. Running the job twice
on the same day does not remind anyone twice.

The job is `/api/cron/daily`, scheduled in `vercel.json` at 06:00 UTC (07:00 or 08:00 in
Warsaw). On Vercel Hobby, crons run at most once a day, and the time is approximate:
anywhere within that hour.

### Set CRON_SECRET on Vercel

The route refuses every call without the right secret, including when none is set.

1. Generate a secret:
   `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
2. In Vercel, open the project → **Settings** → **Environment Variables**. Add
   `CRON_SECRET` with that value, for **Production**.
3. Redeploy: variables reach only deployments made after they are set.

Vercel's cron sends the secret by itself. To check it, open **Settings** → **Cron Jobs**
and use **Run**. The log shows a response such as
`{"reminders":{"reminded":2,"channels":1},"deliveries":{"sent":1,"failed":0},"pruned":0}`.
A 401 means the variable is missing, or the deployment predates it.

**Locally**, put `CRON_SECRET=<anything>` in `.env`, restart `npm run dev`, and call:

```sh
curl -H "Authorization: Bearer <anything>" http://localhost:3000/api/cron/daily
```

## Access tokens

![My profile, Sign-in & security tab, with the password card and two access tokens](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/profile-security.webp)

Personal access tokens let tools outside the browser act as you. Create them on **My
profile → Sign-in & security**: give a name, choose one use, and an expiry of 30, 90 or
365 days.

| Use | What it may do |
| --- | --- |
| AI assistants (MCP) | read your work through the MCP server; with changes allowed, also edit tasks. See below |
| Calendar feed | serve your calendar feed, and nothing else |

- A token is shown **once**, right after it is made. Flawment keeps only a hash of it and its
  first characters, like it does with sessions.
- Up to 10 tokens each. The list shows when each expires and was last used. **Revoke**
  stops a token at once.
- Changing your password revokes all your tokens.
- A token can see exactly what you can see, no more.

## AI assistants (MCP)

Flawment is an [MCP](https://modelcontextprotocol.io) server, so assistants such as Claude
Code, Claude Desktop, Cursor or VS Code can answer questions about your work: "what is
overdue in the portal project?", "what did I finish last week?".

1. Create a token for **AI assistants (MCP)** on **My profile → Sign-in & security**.
2. Flawment shows a ready command for Claude Code; run it in a terminal:
   `claude mcp add --transport http flawment https://<your Flawment>/api/mcp --header "Authorization: Bearer flw_…"`
3. Other clients: an HTTP (streamable) MCP server at `/api/mcp`, with the header
   `Authorization: Bearer <token>`.

Asked about a project, Claude Code called the tools four times and answered from them:

![Claude Code answering "What is the status of the Customer Self-Service Portal project? Who is involved in it?" with progress by stage, late and unassigned tasks, and the people on the project, from the Flawment MCP server](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/claude-code-mcp.webp)

The tools see exactly what the token's owner sees, with the same rules as the app
(administrators stay hidden from standard users; others' time off shows only as dates).
Every token for AI assistants can read:

| Tool | What it returns |
| --- | --- |
| `get_current_date` | today in Warsaw |
| `get_current_user` | who you are: name, pronouns, job title, team, your projects and role in each |
| `list_projects` | the projects you can see, with status, dates, your role and open tasks |
| `get_project` | a project's details, stages and members, with deactivated accounts listed apart |
| `get_project_health` | how a project is doing: progress against time, a forecast of when it finishes, each stage, and what needs attention first |
| `list_tasks` | tasks, filtered by project, assignee, "mine", title, status, open, overdue, this or last week or a date range, with the total |
| `get_task` | one task with its description, who added it and its latest comments |
| `list_comments` | the latest comments across all tasks you can see, or in one project or by one person |
| `count_tasks` | task counts by status, with overdue ones, per person or per project |
| `summarize_week` | a week's created, completed and still-open tasks |
| `find_people` | people you work with: on a shared project or in your team |
| `list_absences` | their time off in a period; the type only for yourself and, for a lead, the team |
| `list_notifications` | your latest notifications, without marking them read |
| `find_planning_candidates` | for those who may start projects: people who could staff one, with skills, job titles, past projects, time off and open tasks |
| `get_template_format`, `list_templates`, `render_document` | document templates and documents written from them |

A token that may also make changes adds these, with the app's permissions and notifications:

| Tool | What it does |
| --- | --- |
| `create_task`, `update_task`, `update_task_status` | adds, edits and moves tasks |
| `add_comment` | comments on a task, or replies |
| `delete_task` | deletes one task for good, with its comments and files |
| `create_stage`, `update_stage` | adds and changes stages in a project you manage |
| `delete_stage` | deletes a stage; its tasks stay in the project |
| `update_project` | changes the name, description, status or dates of a project you manage |
| `add_project_member` | adds an active person to a project you manage |
| `remove_project_member` | takes a person off a project you manage; their tasks there become unassigned |
| `add_time_off`, `remove_time_off` | records and cancels your own time off |
| `send_email` | emails up to 10 people you work with, one message each; replies go to you. Needs `SMTP_URL` |
| `save_template` | saves a document template |

In the chat with [Flawiusz](Flawiusz), emails, deleting and removing people wait for a click on a card. MCP
has no cards, so the client's question before each call takes their place: keep it on for `send_email`,
`delete_task`, `delete_stage` and `remove_project_member`, as the app cannot enforce it. These calls must
name the person, task or stage, not just the id, and are refused when they do not match, so you can see
what you are approving.

Apart from those four, they are Flawiusz's own tools, so the assistant in the app and MCP clients answer from the same code. A tool reaches MCP only by being listed in
`lib/mcp/server.ts`; tools that draw buttons or cards in the chat never do. Unlike the calendar link,
a token for AI assistants travels in a header, never in an address.

## Calendar feed

Subscribe to your work in Google Calendar, Outlook or Apple Calendar. The feed holds:

- the deadlines of your open tasks;
- when your active projects end;
- time off, as the dashboard calendar shows it: your own, with its type, and your team's
  if you lead it. Notes never appear.

Each event links back to Flawment. Your own time off shows as busy; the rest does not
block your day.

**Setting it up.** Create a token for the **Calendar feed**. Flawment then shows the
subscription link (`…/api/calendar/flw_….ics`); copy it and, in your calendar, add a
calendar from a URL.

- A calendar token is part of a link that calendar services store and log, so it can do
  nothing else.
- **Google Calendar and Outlook on the web fetch the feed from their own servers**, so they
  need a public address: a deployment such as flawment.vercel.app, not `localhost`.
  Flawment warns when the link points to your own computer. To check a local feed, open
  the link, save the `.ics` file and import it.
- Google refreshes subscribed calendars only every several hours, so changes appear late.

An unknown, expired or revoked link answers 404.
