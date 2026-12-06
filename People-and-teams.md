## Profiles, statuses and celebrations

Click your name/photo at the foot of the sidebar to open the account menu
(**Set a status**, **My profile**, **Time off**, **Sign out**). **My profile**
saves everything where you edit it, with no Save button: click a contact detail
(phone, location, working hours, birthday, pronouns) to change it, add or remove
skills as chips, and upload or remove your photo. Click a colleague's name or face
(a project's people, comments, a task's assignee, the dashboard, Teams) to see their
profile. Colleagues see the birthday as
day and month only; the year never leaves the server. Your job title and team
are read-only, because an administrator sets them; **Reports to** lists your team's
leads. Skills replace the earlier free-text description, which has been removed.

A **status** ("🍽️ Lunch", "🚗 Commuting") is a short note with one emoji that
clears itself after 30 minutes, 1 or 4 hours, at the end of the day or week, or
never. Expiry times are worked out on the server in Europe/Warsaw time. Statuses
show on the profile, in the account menu, on team pages and in project People
lists. Work anniversaries count from the day the account was created. On your
birthday or anniversary the Dashboard greets you with a banner; on the day,
colleagues see a "🎂 Birthday today" or "🎉 3 years today" badge on team pages.

Profile photos accept non-animated JPEG, PNG or WebP, up to 2 MB and 16
megapixels. The server decodes the image, removes metadata, crops/resizes it to a
square of at most 512 pixels, and encodes WebP. The result is stored in
`User.photo`, a PostgreSQL `BYTEA` column (Prisma `Bytes`). Photo bytes are never
included in workspace JSON or session data. The authenticated photo endpoint
serves any standard user's photo to signed-in users (the company directory is
open) with private, non-cached responses; administrators' photos stay hidden.

## Teams, people and job titles

![Teams page with this month's new teammate and promotion, and a tile per team](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/team.webp)

**Teams** shows every team as a tile, your own first and marked **Your team**.
Open a tile to see its people: availability, lead, job title and up to two
skills; click a person for their contact details, birthday, start date, status
and all skills. The Dashboard shows your own team as rings with each person's
open and late tasks (counted from projects you share) and who is away or
celebrating today; you are always among them, and in a big team **+N more** leads to
the team's page. **This month** on the Teams page greets everyone who joined
this month (an administrator sees **New hires** to finish setting up above it). Empty teams are visible only to administrators.

An administrator also creates, renames and deletes teams, adds people to a team
(moving someone from another team asks for confirmation first), picks its lead
and sees warnings when a team has no lead. **New hires** on the Teams page is one
line of accounts still missing a job title or a team; click one to finish it.

**Job title requests.** A team lead opens someone in their team and chooses
**Suggest a new job title** (from the list or a new name, with an optional
reason). One request waits per person; a new one replaces it, and the lead can
withdraw it. An administrator approves or declines it on the dashboard: approving
sets the title (adding it to the list when new) and, if it cannot lead, ends a
lead role, which the request card warns about first. The lead sees the outcome
on that person's card, and **Promoted this month** on the Teams page lets
everyone congratulate them in the same card.

**An administrator's dashboard** is about people rather than tasks: **Needs you**
(requests to decide, who still needs a job title or a team, teams without a
lead), across the full width. It lists the first five people to set up, with **Show N more**
for the rest, and **Set up →** opens that person's set-up on the Teams page.
**People** (administrators only) lists every account to edit name, email, job title,
team and lead. **Add person** creates an account and gives a one-time link to set its
password, and each person's edit dialog makes a password reset link (see
[Accounts and permissions](Accounts-and-permissions#invitations-and-forgotten-passwords)).
**Deactivate account** there is for someone who left; deactivated accounts are listed
below everyone else, with **Reactivate** (see
[Deactivating an account](Accounts-and-permissions#deactivating-an-account)). Job titles come from a shared list: type to pick one, or type a new
name to add it. A new title is managerial when its name says so (manager, lead,
head, director, chief, CTO…, or kierownik, dyrektor, lider, szef); **Job titles**
on the same page lists every title with a switch to correct that guess. Only people
with a managerial job title can lead a team or start a project, and a team has one
lead: making someone its lead replaces the previous one (the form names them first).
Losing that title, its managerial switch, moving team or deleting the team ends a
lead role. Deleting a team leaves its people without a team.

## Time off

**Time off** (account menu) lets you add or remove your own time off: vacation,
sick leave, business trip or other, with an optional note. Ranges cannot overlap
and can reach back at most 30 days. Colleagues only ever see that you are away
("Out of office until 20 Nov", or "Away 24 – 28 Nov" within the next 14 days).
The type (sick leave is health data) is added only for your team's lead, not
even for administrators; the server leaves it out for everyone else. The note is visible to
you alone. Away badges appear on team pages, in project People lists, when adding
a project member and when assigning a task; back-to-back ranges read as one
absence. The dashboard calendar stripes your own days off, and shows a team lead
how many of their team are away each day.
