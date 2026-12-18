# Managing user accounts

The **Users and roles** section of the Manager dashboard has various controls for managing users and permissions. Who can manage what will depend on their role and the permissions associated with it.

![The users and roles section of the manager dashboard highlighted.](../images/manager-users-roles.png)

Editors and journal managers can:

- Manage user accounts at the journal level.
- Assign and remove roles for users on the journal.
- View and update account activation status.

Staff have additional controls for:

- Viewing all accounts for the press (Janeway installation), including their journal roles and activation status.
- Merging duplicate user accounts.

These additional controls are only available at the press level.

## Journal users

If you are an editor, journal manager or staff member, you can manage user accounts for a journal via the **Journal users** page.

![The Journal Users page.](../images/journal-users.png)

From this page you can:

- Search by name, email address, ORCID, institution, or biography.
- Filter users by role and account activation status.
- Add or remove journal roles.
- Edit user account details.
- Create new user accounts where required.

Each user's assignment history (for example, editorial or review activity) is also available from this view.

This page cannot be used to delete accounts, only deactivate them. Accounts can only be deleted using through the [Admin area](../admin/deleting-accounts.md).

## All press users

Staff users can access a press-wide view of all accounts across the press or the Janeway installation. This view is available from the **Press manager** interface only.

![The press manager dashboard with All users highlighted.](../images/press-manager-all-users.png)

![The All Users page at the press level.](../images/press-all-users.png)

At press level you can:

- Filter users by journal role and staff status.
- Manage roles across multiple journals.
- Perform all actions available to editors at journal level.

## Editing user accounts

Click **Edit** next to a user to open the **Edit user** interface, where you can update a user's account details.

Some changes are restricted by permission level. For more information, see the [**Permissions** page](./roles-and-permissions-on-janeway.md).

> [!IMPORTANT]
> Editing a user account does **not** change author metadata on articles that have already been accepted.  
> To update author details on an accepted article, you must edit the _frozen author record_ on the article's metadata page.

## Merge users (staff only)

When users have multiple accounts (often due to different email addresses having been used), it may be helpful to merge accounts. Users with staff permission can merge two user accounts to remove duplicates, using the **Press manager interface**. When searching for users to merge, note that the user account in the left column (source account) will be merged into the user account in the right column (destination account).

![The press manager dashboard with Merge users highlighted.](../images/press-manager-merge-users.png)

![The merge users page](../images/merge-users.png)

> [!WARNING]
> An account merge **cannot** be undone. Only merge accounts when you are certain they can be merged.

When accounts are merged:

- All associated items (including articles, tasks, roles, and files) are transferred from the source account to the destination account.
- The destination account profile is retained.
- Any profile information from the source account is permanently lost. This includes information like email, name, ORCID iD, social media usernames, and preferences about things like profile visibility and preferred time zone.

## Authenticated users

The **Authenticated users** page shows a list of users currently logged in to your Janeway installation.

![The authenticated users section of the manager dashboard highlighted.](../images/manager-authenticated-users.png)

This page is only accessible to users with staff permission.
