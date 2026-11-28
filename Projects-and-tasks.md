## Project browser

Projects are displayed as cards: name and description, a progress ring with
the share of tasks done, status, deadline ("Due in 5 days" when close, red once
past), overdue tasks (a link to them on the Tasks board) and the people. Search
names and descriptions, combine with a status filter, or
enable Show archived. Selecting the Archived status also reveals archived
projects. Clear filters restores the default view, which excludes archived items.

Completion is calculated from task statuses: completed tasks divided by all
non-cancelled tasks. 100% means every task is done and 0% that none is: 199 of 200
shows 99%, never 100%, and the ring turns green only when all are done. A project
without active tasks shows "No tasks yet" instead of a percentage. Project status
remains an independently managed value. Click anywhere on a card to open the
project. The displayed **Planned** status corresponds to `TO_DO` in the database.

## Project page

![Project page with progress, status, period, next stage and the open tasks](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/project.webp)

Projects opens as cards. Clicking a project name shows its dedicated view; use
the **Projects → project name** breadcrumb to return to the list. The selected
project is stored in the URL, so refresh and browser back/forward preserve
navigation. A project's page shows its description and key facts, then one tab at a time:
**Tasks** (open work by deadline, finished work folded underneath), **Stages** and
**People**; the open tab is in the URL too (`?tab=`). **New project**, **Edit project** and **Add member** open dialogs with
Cancel, Escape and backdrop dismissal. **Working on this project** shows the
members as tiles; **⋯** on a tile opens a small menu (role and **Remove from
project**) that closes when you click elsewhere. Deleting the project lives at the
foot of **Edit project**, for whoever may delete it. Deletions and removals ask
for confirmation in an in-app dialog.

## Managing tasks

Open a project in **Projects** to see its tasks as a compact table: a priority dot
and the title over its stage and description, then status, assignee and due date
(red once overdue). Every member can use **New task**. Click a task you may edit
(see [Accounts and permissions](Accounts-and-permissions)) to open the edit dialog: title, description, priority,
deadline, assignment and these statuses: TO DO, IN PROGRESS, IN REVIEW, COMPLETED
and CANCELLED. **Open on the Tasks board** shows the project there, to search and
filter its tasks.

Tasks can only be assigned to active standard users who belong to the project.
Contributors assign tasks only to themselves (or leave them unassigned), edit and
delete the tasks they added, and change the status of tasks they added or are
assigned, by dragging a card or using **Move to** in task details.
Failed validation in the task form keeps its values for correction.

## Task page

![Task page with a file, a discussion and the details panel](https://raw.githubusercontent.com/natalia-kut/flawment/main/.github/screenshots/task.webp)

Every task has its own page at `/?task=ID`, for everyone who sees its project. Get
there with **Open task page** in the task dialog (Tasks board, project or dashboard);
someone who may not edit a task opens the page straight from the project's task list.
The dialog stays for a quick look or change without leaving the board; its link to
the page is hidden while there are unsaved changes.

The description is formatted text: headings, bold, italics, lists, checklists, quotes,
code and links, from the toolbar, with shortcuts, by typing Markdown (`- `, `## `,
`[ ] `) or by pasting from a document. It is stored as Markdown in the same column, so
older plain descriptions keep working; tables, images and HTML stay plain text. Reading
uses a small renderer of React elements (`components/rich-text`); the editor (Tiptap)
loads only when someone starts editing. Whoever may edit the task can tick its
checklists without opening the editor. Search and generated documents use the plain text.

The details on the right save as soon as they change, the title on Enter or when you
leave it, and the description with its own button (or Ctrl+Enter). Only the changed field is sent, so
an open page does not overwrite what others changed meanwhile. **Discussion** holds
the comments, formatted with the same editor, and their replies (one level deep: a reply
to a reply joins the same thread). Deleting a comment that has replies leaves "Comment
deleted" in its place. Administrators appear there as "Administrator" to standard users.
**Files** holds up to 10 files of up to 4 MB (PNG, JPEG, WebP, PDF, DOCX, XLSX, PPTX, TXT,
CSV): picked, dropped anywhere on the page, or pasted as a screenshot. They are stored in
PostgreSQL (`TaskFile`) like profile photos, so they go with their task and its backups.
The type is recognised from the content and must match the name; documents with macros,
SVG and HTML are refused. Uploads use `POST /api/tasks/ID/files`, outside the Server
Action size limit. `GET /api/files/ID` checks access to the project every time: images can
be viewed, everything else is only downloaded.
A click shows a file in the app: images, PDF, text, CSV and Excel (as tables) and Word.
Everything is read in the browser, with `mammoth` and `read-excel-file` loaded only when
needed; a Word document appears in a sandboxed frame without scripts. PowerPoint files are
downloaded.

**Copy link** copies the address. **Delete task** returns to the project.

## Deleting tasks

Owners, coordinators and administrators can delete any task in a project's task
list with the bin that appears on hover, or on its page; contributors the tasks they added.
Confirming in the dialog permanently removes that task; Cancel keeps it.
Permissions and project ownership of the task are checked again on the server.
Deleting a task does not delete its project or other tasks.

## Project stages

A project has a **Stages** tab. Owners, coordinators and administrators
can create, edit and delete a stage with a name, description and optional deadline.
Contributors can read stages. Names are checked for duplicates within the project.
Stage cards show the number of completed tasks and total tasks assigned.

The task create/edit dialog includes **Stage**. A task can belong to one stage
from the same project, or **No stage**. Filter tasks by stage on the workspace
Tasks board. Task details show the stage without enlarging
board cards. Deleting a stage preserves its tasks and clears their stage link.
