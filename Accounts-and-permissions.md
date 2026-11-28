## Signing up and the administrator

Open `/register` to create a standard account (username, name, email and a password
of 10–128 characters). Registration signs you in automatically. Returning users
sign in at `/login` with their email and password; use **Sign out** in the account
menu (your name at the foot of the sidebar) to end the session. Email and username uniqueness is case-insensitive.

To change your password, open **My profile** and use **Change password** on the Password
card: enter the current one and the new one twice. Changing it signs you out on every other
device; this one stays signed in. **Sign out other devices** on the same card does only that,
for a lost phone or a shared computer. Wrong current passwords are limited like failed logins
(10 tries per 15 minutes). There is no reset by email for a forgotten password.
Changing your password also revokes your personal access tokens (see
[Integrations](Integrations#access-tokens)), which live on the same **Sign-in & security**
tab of **My profile**.

Bootstrap creates the local administrator with:

- Email: `admin@flawment.local`
- Password: `FlawmentAdmin123!`

To seed it into an existing installation after applying migrations and generating
the client, run `npm run db:seed:admin`. Set `SUPER_ADMIN_EMAIL` and
`SUPER_ADMIN_PASSWORD` in `.env` before the first seed to choose other credentials.
Rerunning the seed preserves the existing account and password and refuses to
promote a colliding standard account. Production seeding requires explicit
credentials. Sample users/projects remain optional via `npm run db:seed`; sample
users use `flawment123` as their local-only password.

## Three layers of permissions

Permissions come in three independent layers: the **account** (company-wide),
the **team** (people) and the **project** (work).

**Account.** An **administrator** acts as the company's IT department: they see every
project and may do everything in it without being a member, and they alone manage
accounts, job titles and teams (the **People** and **Teams** pages). Administrators
never join teams or projects and are never assigned tasks; their accounts and
photos stay hidden from standard users. Everyone else has a **standard** account.

**Team.** An administrator places people in teams and may make someone with a
managerial job title the team's **lead**. A lead sees *why* their own people are
away (vacation, sick leave, business trip, other) and their team's time off in the
dashboard calendar. Everyone else sees only that a colleague is out of office, and
the reason for their own time off. Team membership is visible to everyone.

**Project.** Only **managers** (people whose job title can lead a team) and super
admins can start a project; the creator becomes its **Owner**.

| Capability | Contributor | Coordinator | Owner | Administrator |
| --- | --- | --- | --- | --- |
| View the project, its people, stages and tasks | Yes | Yes | Yes | Every project |
| Add tasks | Yes, for themselves or unassigned | Yes | Yes | Yes |
| Edit or delete tasks | Those they added | All | All | All |
| Change task status | Tasks they added or are assigned | All | All | All |
| Assign tasks | Only to themselves | Any member | Any member | Any member |
| Comment on tasks and add files | Yes | Yes | Yes | Yes |
| Edit comments | Their own | Their own | Their own | Their own |
| Delete comments and files | Their own | All | All | All |
| Edit project details and stages | — | Yes | Yes | Yes |
| Add or remove members | — | Contributors only | Yes | Yes |
| Make someone a Coordinator | — | — | Yes | Yes |
| Delete the project | — | — | Yes | Yes |

There is exactly one Owner, who cannot be removed or demoted. Coordinators run the
work: the project, its stages, every task and its contributors. Contributors often
spot work themselves, so they add tasks too, but hand them only to themselves.
Removing a member clears their task assignments in that project. Deleting a
project also deletes its tasks, stages, memberships and project-specific document
templates. Standard users only see projects they belong to. Project permissions
live in `lib/rbac.ts`; every server action rechecks them.

## Sessions and passwords

Sessions use random opaque cookies (`HttpOnly`, `SameSite=Lax`, `Secure` in
production) and hashed tokens in PostgreSQL, expire after seven days, and are
revoked on logout. Passwords use salted scrypt hashes, compatible with the
existing seed. Login allows ten attempts per email per 15-minute window. Production
must use HTTPS for the secure session cookie. Email invitations and password
recovery are not implemented yet.
