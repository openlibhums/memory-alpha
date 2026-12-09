# Janeway admin area

The admin area is Janeway's direct view of its database. This section is for users with both staff and superuser permission, on hosted and self-hosted installations of Janeway. As such, only users with existing admin area access can give other users admin area access. The staff permission covers access to the admin area portal and the superuser permission grants access to the content within this part of Janeway.

The admin area allows users with staff permission to find, inspect and edit records that the back office doesn't show (and in ways not allowed in the back office). Ordinarily, you only need it only for a small number of tasks, such as deleting accounts, creating a custom issue type, changing journal codes, and adding elements to the workflow bar for imported articles. The admin area is a built-in part of the underlying Janeway infrastructure and _cannot_ be edited or changed like the Janeway back office. It is not possible to change its appearance, add features or reorganize its information.
Server configuration is not covered through admin; for that, contact your system administrator.

> [!NOTE]
> Advanced users: As Janeway uses Django, thus the admin area is a [Django admin area](https://www.w3schools.com/django/django_admin.php).

> [!CAUTION]
> Changes in the admin area take effect immediately and can't be undone. They bypass the checks, permissions and emails built into the back office. If you are unsure about a change, contact your system administrator before you make it. Under no circumstance delete content unless you 100% sure.

[Using the admin area](../admin/using-admin.md)

## Accounts and roles

- [Password resets](./password-reset.md)
- [Deleting accounts](./deleting-accounts.md)

## Journal configuration

- [Journal publishing statuses](./journal-publishing-status.md)

## Issues, volumes and content

- [Setting up custom issue types](./custom-issue-type.md)
- [Article records](./article-author-records.md)

## Logs and troubleshooting

- [Reading log entries](./reading-log-entries.md)

## Reference

- [Reference](./reference.md)
