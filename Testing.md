```sh
npm test
npm run test:integration
npm run lint
```

Unit tests cover password hashing, permissions, project and task filters, overdue
dates, progress, workspace task aggregation, time off, birthdays, anniversaries and
statuses. Integration tests check account and project access (who may start a
project and name coordinators), task creation/editing/deletion by each role, status
changes, the task page, its comments and files, stages, profiles, teams, job titles, time off and who may see what,
access tokens, invitation and password reset links (single use, expiry, signing out everywhere), the calendar feed, notifications, Slack and Discord webhooks and deadline reminders.

They run on a database of their own beside yours: for `flawment` it is `flawment_test`,
which `npm run test:integration` creates on first use and migrates on every run. Your
data never changes, and it cannot change the results either, which matters for jobs that
cover the whole database, such as the deadline reminders. Only the database server must be
running (`npm run db:up`). Tests create their records with a unique prefix and remove them
afterward, also after a failure, and run one file at a time. To run one file:
`npm run test:integration -- tests/integration/tasks.test.ts`.

To check the UI manually, sign in as a sample
manager (for example `aleksandra.lewandowska@flawment.dev`) and a contributor
(`michal.zielinski@flawment.dev`, password `flawment123`) and compare what each can do.

## Manual checks

### Editing a task

Create a task, click it, change its status and
priority, save and refresh the project. Confirm the changes remain visible.
Run the database integration coverage with `npm run test:integration`.

### Task page

Open a task's page, change its priority and deadline, refresh, and
confirm they stayed. Post, edit, answer and delete a comment.
Add an image and a PDF, open both, delete one. Sign in as a contributor who is
assigned a task someone else added: only its status can be changed.

### Deleting a task

Create a disposable task, click its bin, cancel once, then
confirm on a second attempt. Refresh and confirm the task stays removed.

### Workspace Tasks page

Open Tasks, combine filters, clear them, then open a task and its page.
Refresh the Tasks page and check browser back/forward. Sign in as a user belonging
to fewer projects to confirm that only their project tasks are visible.

### Interactive board

Move a disposable task from TO DO to IN PROGRESS, refresh and
confirm the saved status. Check By person, Only my tasks and Overdue.
Use the Move to select as a keyboard alternative and check a contributor account.

### Project stages

Create Planning, assign a task to it, filter by Planning, rename
the stage, then delete it. The task must remain visible with No stage.
Tests cover permissions, project boundaries, validation, assignment and deletion.

### Invitations and password resets

As the administrator, open **People**, choose **Add person** and fill in the form. The
dialog says the link was emailed: find the email in Mailpit (http://localhost:8025) and
open its link in a private window: it greets the person by name and shows their
email. Set a password: you are signed in. Open the link again: it no longer works. Back
as the administrator, the person is no longer marked **Invited**. Then open someone's edit
dialog, choose **Generate new password link**, and check that their old password still
signs in until the link is used, and that using it signs out their other sessions.
Finally invite someone else and choose **Revoke invitation** in their edit dialog: they
disappear from People and their link says it no longer works.

### Deactivating an account

Sign in as a sample user in one browser and as the administrator in another. Deactivate
the user from their edit dialog on **People**: the page says how many open tasks became
unassigned, and the user's own tab ends up on the sign-in page, where their password is
refused. Their comments now say *deactivated*, and their projects show the badge.
Reactivate them under **Deactivated**: they sign in again with the same password.

### Roles and time off

Run `npm test`, `npm run test:integration` and `npm run lint`.
For the UI, compare a manager and a contributor (the sample accounts above): starting a project,
adding and editing tasks, naming a coordinator, and what each sees about time off.
