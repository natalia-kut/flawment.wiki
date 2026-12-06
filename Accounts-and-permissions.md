## Signing up and the administrator

Open `/register` to create a standard account (username, name, email and a password
of 10–128 characters). Registration signs you in automatically. Returning users
sign in at `/login` with their email and password; use **Sign out** in the account
menu (your name at the foot of the sidebar) to end the session. Email and username uniqueness is case-insensitive.

To change your password, open **My profile** and use **Change password** on the Password
card: enter the current one and the new one twice. Changing it signs you out on every other
device; this one stays signed in. **Sign out other devices** on the same card does only that,
for a lost phone or a shared computer. Wrong current passwords are limited like failed logins
(10 tries per 15 minutes). A forgotten password is reset with a one-time link from an
administrator (see below).
Changing your password also revokes your personal access tokens (see
[Integrations](Integrations#access-tokens)), which live on the same **Sign-in & security**
tab of **My profile**.

### Invitations and forgotten passwords

An administrator makes a **one-time link** to set a password. Flawment emails it to the
person when an SMTP server is set in `SMTP_URL` (locally, Mailpit catches the email:
open http://localhost:8025). When the email was sent, the dialog says so and keeps the
link behind **Email didn't arrive? Show the link**; with no email set up, or when sending
fails, it shows the link straight away to pass on by hand. Open registration stays
available alongside it.

- **Adding a person.** On **People**, **Add person** creates the account (name, email,
  username, optionally a team) and shows the link. The account has no password until
  the person opens the link at `/set-password`, chooses one and is signed in. Nobody
  else ever knows it: there is no temporary password. Until then the person is marked
  **Invited** on the People page. The link works for 7 days; if it is lost or
  expires, **Generate invitation link** in their edit dialog makes another.
  **Revoke invitation** there deletes the unused account, and its link stops working.
  Once the person has set a password, the invitation can no longer be revoked.
- **Forgotten password.** The person asks an administrator: the login page says so, with
  the address in `ADMIN_CONTACT_EMAIL` when it is set (see
  [Setup and configuration](Setup-and-configuration)).
  In that person's edit dialog on **People**, **Generate new password link** makes a
  link valid for 24 hours. The old password keeps working until the new one is set.

Each link is shown once and works once; a new link replaces the previous one. Only its
SHA-256 hash is stored (table `PasswordLink`), like session tokens; the token exists
only in the email and on the administrator's screen. Setting a password
from a link signs the person out on every device, revokes their access tokens and
clears failed login attempts, as changing the password does.

![The Add a person dialog on the People page: the link was emailed to Iga, valid for 7 days, and can still be shown and copied](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/add-person-link.webp)

![The invitation email in Mailpit: Your Flawment account is ready, with a Set your password button](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/invitation-email.webp)

![A person's edit dialog on the People page: a new password link, valid for 24 hours, was emailed to them and can still be copied](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/password-reset-link.webp)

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

## Deactivating an account

Accounts are deactivated, not deleted, so comments, files, tasks and projects keep their
author. In someone's edit dialog on **People**, **Deactivate account** (after a
confirmation):

- signs them out on every device at once and stops them signing in; their access tokens
  and any password link stop working;
- makes their open tasks (to do, in progress, in review) unassigned, so someone else can
  take them; finished tasks keep who did them;
- ends their team lead role and drops pending job title suggestions about or from them;
- leaves them out of People, Teams, notifications, reminders and the lists for adding
  members or assigning tasks. Where they still appear (their projects, their comments,
  the Deactivated list) their face is greyed out with **Deactivated** written round the foot of the circle,
  and the text beside it says so too.

You cannot deactivate yourself or the last active administrator. Deactivated accounts are
listed under **Deactivated** on the People page, with the date; **Reactivate** lets the
person sign in again with their old password. Their tasks stay with whoever took them, and
a lead role has to be given back on the People or Teams page. An invitation nobody has used yet is
revoked instead (see above), which deletes the account.

![The confirmation before deactivating Ola's account, listing what happens](https://raw.githubusercontent.com/wiki/natalia-kut/flawment/images/deactivate-account.webp)

## Sessions and passwords

Sessions use random opaque cookies (`HttpOnly`, `SameSite=Lax`, `Secure` in
production) and hashed tokens in PostgreSQL, expire after seven days, and are
revoked on logout. Passwords use salted scrypt hashes, compatible with the
existing seed. Login allows ten attempts per email per 15-minute window. Production
must use HTTPS for the secure session cookie. Invitations and password resets use
one-time links, emailed when `SMTP_URL` is set and shown to the administrator either
way (see above).
