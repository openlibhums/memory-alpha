# Managing users at press level

From the **Press manager** you can manage users across all journals through the **All users** interface.
You can filter users by activity, staff status, role and journal.

You can see what roles and permissions any given user has across all journals. You can remove or grant additional roles and/or permissions for multiple journals without needing to go into each journal or the admin area. For each user, there is also a link available to view their history, edit their profile or [control the user](../accounts-and-roles/controlling-users.md).

## Merging users

If one person has more than one account, you can merge the accounts into one. This often happens when someone changes institution and creates a new account because they can no longer use their old email address.

You merge accounts at press level, so a merge covers every journal on the press. Only users with staff permission can merge accounts. You can't merge superuser accounts; this will result in a server error.

On the **Merge user accounts** page, you choose two accounts: one under **Merge from** and one under **Merge into**.

An account merge work as follows:

- Janeway moves everything linked to the account in the **Merge from** column to the account in the **Merge into** column. This includes articles, author records, review assignments and other tasks, roles and files.
- Janeway then deletes the **Merge from** account.
- The **Merge into** account keeps its profile, including the name, email address, password and (if applicable) ORCID iD. Profile information from the **Merge from** account isn't copied and is permanently lost.
- If both accounts have the same role on the same journal, the merged account keeps one copy of that role.
- Frozen author records keep the metadata they had when the article was submitted. They're linked to the merged account afterwards.

> [!CAUTION]
> A merge can't be undone. Before you click **Merge users**, check that you have selected the right account in each column. If you merge the wrong accounts, contact your system administrator or support team as soon as possible. There is no guarantee that a merge can be reversed.

## How to merge accounts

1. On the **Press manager**, click **Merge users**.
2. In the **Merge from** box, enter the email address, first name or last name of the account you want to remove.
3. In the **Merge into** box, enter the email address, first name or last name of the account you want to keep.
4. Click **Search**.
   The matching accounts appear in two tables: the account to remove on the left and the account to keep on the right. Each table shows the email address, name and status (**Active** / **Inactive**) of each account.
5. Select one account in each table.
6. Check both email addresses, then click **Merge users**.
