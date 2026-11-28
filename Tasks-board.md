## Workspace Tasks page

![Tasks board grouped by project, with search and filters](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/tasks.webp)

The sidebar **Tasks** page displays an interactive board across projects returned
by the authorized workspace loader. Standard users see their projects; super
admins see all projects. Search titles and descriptions, or filter by project,
assignee, stage, priority, **Overdue**, **Due this week** and **Only my tasks**. Grouped by project,
hovering a column shows **+ Create new**, which adds a task to that project in that column's status;
**New task** in the header lets you pick the project (the tab you are on is chosen first).
Under All projects, a project you can add to but with no tasks yet has its own folded group.
If your filters hide a task you just created, the board says so.
Click a card to open task details, then use the project name or **Open task page** to
go further. Existing project permissions apply. No tasks are fetched from a separate
unrestricted endpoint.

What the board shows is kept in the address: the project tab (`in`), search (`q`),
`assignee`, `stage`, `priority`, `overdue`, `week`, `mine` and `group=person`. A refresh,
back/forward or a shared link shows the same board, and clicking **Tasks** in the sidebar
starts afresh. With none of these in the address, the board opens on the tab you last
picked on this device. A link that sets a filter but no project (such as **Overdue** on
the dashboard) shows all projects.
The per-project task lists and their management actions remain available.

## Interactive board

The workspace Tasks page groups cards by project or person. Drag a card
between status columns within the same group to save a status change. Click a
card to open its details. The **Move to** selector in task details provides
keyboard and touch access. Only the status changes: drag does not reassign a task
or move it to a different project.

Owners, coordinators and administrators can move any project task. Contributors can
move the tasks they added or are assigned while they remain members. The server rechecks access,
project boundaries and the previous status; stale changes are rejected with an
error. Cards remain in their saved column if the request fails.

Search and filter by project, assignee, stage, priority, **Overdue** or
**Only my tasks**.
Overdue means a deadline before today's Warsaw date, excluding completed and
cancelled tasks. Due this week means a deadline from today to Sunday. Urgent tasks
have a ring around their red priority dot; High ones a plain red dot. Progress counts completed tasks out of non-cancelled tasks and
is calculated for the complete group, independently of filters.
The Cancelled column appears for groups that contain cancelled tasks.
