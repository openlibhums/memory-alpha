# Emails and reminders on Janeway

Janeway uses email to support many key editorial and publishing workflows, including reviewer invitations, decision notifications, revision requests, publication alerts, and automated reminders.

This section explains:

- [How to check what emails were sent and when](./email-logs.md).
- [How to customize email content through templates](./email-templates.md) and [how to work with email template variables](./email-template-variables.md).
- [How to set up automated reminders](./scheduling-reminders.md).
- [How to set up publication notifications](./publication-notifications.md).
- [How to set the reply-to address, from-address and a journal-wide email signature](./email-settings.md).

The pages to control these are found through the **Manager dashboard**, under **Cache, cron and emails**.

![The Manager dashboard, with the Cache, cron & emails panel highlighted. The panel has buttons for Clear cache, Scheduled reminders, Email templates and Publication notifications.](../images/cache-cron-emails.png)

## How email works in Janeway (at a glance)

- Emails are sent automatically or manually as part of article workflows.
- All outgoing emails related to an article are logged.
- Depending on your email service, delivery status information is available through the email log as well.
- Some emails (such as reminders and notifications) are sent automatically based on dates or events.
- Email content can be customized per journal using templates.

> [!NOTE]
> Due to GDPR restrictions, Janeway does not offer any options for email campaigns.

## Common questions

- _“A reviewer says they didn't get the email — what should I do?”_  
   Start with email logs to confirm whether the email was sent and, if necessary, resend it. See [Email logs](./email-logs.md) for more information.

- _“I want to change the wording of reminder emails.”_  
   Edit the relevant template under [Email templates](./email-templates.md). Use information in [Email template variables](./email-template-variables.md) to insert information safely.

- _“Why didn't a reminder email send?”_  
   Check scheduling reminders and confirm that due dates were set correctly. If reminders still do not send, contact your system administrator. See [Scheduling reminders](./scheduling-reminders.md) for more information.

- _“Can readers (un)subscribe to/from publication notifications?”_  
   Yes. Readers manage their notification preferences via their profile page. See [Publication notifications](./publication-notifications.md) for more information.

If something is unclear or you are unsure whether a change is safe to make, contact your system administrator.
