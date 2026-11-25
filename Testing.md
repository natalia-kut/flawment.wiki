```sh
npm test
npm run test:integration
npm run lint
```

Unit tests cover password hashing, permissions, project and task filters, overdue
dates, progress, workspace task aggregation, time off, birthdays, anniversaries and
statuses. Integration tests check account and project access (who may start a
project and name coordinators), task creation/editing/deletion by each role, status
changes, the task page, its comments and files, stages, profiles, teams, job titles, time off and who may see what. They require the migrated PostgreSQL
database, create temporary records and remove them afterward. They run
sequentially to avoid interfering transactions on the shared database. Run them
against a local development database. To check the UI manually, sign in as a sample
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

### Roles and time off

Run `npm test`, `npm run test:integration` and `npm run lint`.
For the UI, compare a manager and a contributor (the sample accounts above): starting a project,
adding and editing tasks, naming a coordinator, and what each sees about time off.
