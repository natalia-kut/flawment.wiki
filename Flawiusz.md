Flawiusz is the assistant in the app: a chat on the dashboard, in the corner of every other page,
and full screen with the arrows button. To set him up, see the
[README](https://github.com/natalia-kut/flawment#set-up-flawiusz). He replies in the language
you write in.

![Flawiusz says whether a project will finish on time and what needs attention](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/flawiusz.webp)

An empty chat offers questions to start with. While he works, the chat lists each step. After an
answer, the message box offers what you may want to ask next: **Tab** or **→** takes it.

## What he can do

- **Answer questions** about your projects (status, stages, members), tasks (open, overdue,
  this or last week), recent comments across a project, who is away, workload per person or project, and
  what is new in your notifications. It knows who is asking, so "my tasks" needs no name.
- **Say how a project is doing:** whether it will finish in time at the recent pace, and what
  needs attention first, from the same figures as the Documents page.
- **Prepare a document** such as a weekly update or a roadmap: a card in the chat previews it and
  opens it on the Documents page to export as PDF. The preview also opens over the full-screen chat; **Esc** closes it first.
- **Change tasks** when asked: add them, edit their title, description, priority,
  deadline, assignee or stage, move them on the board and comment, with your permissions.
  Deleting takes a click on **Delete** on the card it shows.
- **Run a project** you manage: add, change and delete stages, edit the project's details and
  status, and bring people in or take them off. Deleting a stage or removing someone also waits
  for a click on a card.
- **Record your time off**, or cancel it.
- **Link** the tasks and projects it mentions, so you can open them from the chat.
- **Suggest your next message:** it shows in the empty message box; **Tab** or **→** puts it
  in, ready to send. It comes with the answer, so it uses no extra request.
- **Ask with buttons:** when there are a few clear options, it shows them to click.
- **Plan a new project** with tasks and suggested people, shown as a draft to edit and
  approve.
- **Draft an email** to people you work with (on a shared project or in your team). The
  draft appears on a card where you can edit it; only its **Send** button sends it, one message per person, with
  replies going to you. This needs `SMTP_URL` (Mailpit locally).
- **Create document templates**, previewed before you save them.

## Plan a project

Describe the goal, the dates and who you need. He checks skills, time off and open tasks, then
shows a draft. Deadlines stay off weekends unless you ask for one. **Edit plan** changes anything;
nothing is saved until **Create project**.

![A conversation where Flawiusz drafts a newsletter project with four tasks, dates and people](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/flawiusz-plan.webp)

## Documents and emails

A report is a real document from the [Documents](Documents) page, with live data. An email is a
draft you can edit, sent only with its own **Send** button.

![A conversation with a card for the weekly update and an email draft to the person with a late task](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/flawiusz-document.webp)

## Changes that need your click

Deleting tasks or a stage and removing someone from a project show a card first, with what happens to the
tasks. **Tool activity** under an answer lists what he looked up, with the names of the tools.

![A card asking to confirm removing a person from a project, with the tool activity open](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/flawiusz-confirm.webp)

## Good to know

Flawiusz is scoped to Flawment and project work. Its tools use the signed-in
person's permissions. Others' time off shows only as dates: the type is visible only to
the person and their team lead. Project creation requires approval on the draft card,
and in the chat tasks and stages are deleted, members removed and emails sent only from their cards.
Staffing suggestions are based on recorded data and cannot guarantee someone
has capacity. Weekly summaries use recorded completion dates and the task's
current state, so they omit reopened tasks and older completions without a
recorded date. The tool activity shows names and outcomes. Chat-only cards
(drafts, emails, questions with buttons) stay in the app, while read tools such as
the weekly summary also work through MCP.

## Model limitations

Flawiusz runs on a free model, so his answers are not always polished. The app's
checks and cards stop wrong changes, but the wording can still be off:

- **Mixed languages.** In Polish he sometimes slips in a word from another
  language or invents one, for example a German verb with a Polish ending.
- **Grammar and spelling.** Names can come out in the wrong case, and the odd typo
  appears.
- **Who is who.** Now and then he writes about the person he is talking to in the
  third person, or as if he were them.
- **Following the rules.** Occasionally he writes a plan as plain text instead of
  showing the card, or repeats what a card already shows. Asking again, for example
  "show it as a draft", usually fixes it.
- **Daily limit.** Without OpenRouter credits there are 50 requests a day, and one
  question can take several of them.

A stronger model fixes most of this: set `LLM_MODEL` to it, as described in the
README.

## Try the demo

Load the optional fixture into a migrated local development database. From
PowerShell at the repo root:

```powershell
Get-Content -Raw prisma/seed-flawiusz-demo.sql | docker compose exec -T db psql -v ON_ERROR_STOP=1 -U app_user -d flawment
```

In a POSIX shell, use
`docker compose exec -T db psql -v ON_ERROR_STOP=1 -U app_user -d flawment < prisma/seed-flawiusz-demo.sql`.
Sign in as `flawiusz.demo.manager@example.test` with `FlawiuszDemo2026!`.
The fixture uses the current Warsaw week. Rerunning resets the seeded tasks
and moves the fictional time off to next week.

1. Ask **“Plan a demo dashboard for next week with an API, a React UI and
   accessibility checks. Consider only Adam Demo, Ola Demo and Nina Demo.
   Check availability and explain who fits. Show me a draft.”**
2. Watch the steps appear while Flawiusz works, then expand **Tool activity** to see them
   again with the names of the tools.
   The staffing lookup uses skills, job titles, visible completed-project
   memberships, recorded time off and the visible open-task count.
3. Open **Edit plan**, change a task or assignee, and click **Apply edits**.
   The draft stays in chat. **Create project** rechecks permissions and time off
   before saving the project, tasks and memberships together.
4. Ask **“Summarize last week for [Demo] Customer Portal. What was completed,
   and what was due that week and is still open?”** Expect **3 created,
   2 completed, and 2 due and still open**. Nina Demo is away the following
   Monday through Friday. Expand **Tool activity** to see `summarize_week`.

To show tool calls in a demo, expand **Tool activity** by the staffing
recommendation or weekly summary.

The same tools are available to other assistants: see [AI assistants (MCP)](Integrations#ai-assistants-mcp).
