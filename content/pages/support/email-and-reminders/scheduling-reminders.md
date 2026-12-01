# Scheduling reminders

Janeway allows you to schedule automated email reminders for review and revision assignments. These reminders help prompt reviewers and authors when deadlines are approaching or have passed.

Reminders are configured at the journal level and are sent automatically based on the due dates set by editors.

## Reminder types

Janeway supports three types of reminder emails:

- **Review (invited)**  
  Sent when a reviewer has been invited but has not yet accepted the review request.

- **Review (accepted)**  
  Sent when a reviewer has accepted a review request but has not yet submitted their review.

- **Revision**  
  Sent to authors who have an active revision request.

Review reminders are sent based on the _review assignment due date_ set by the editor. Revision reminders are sent based on the _revision due date_ set by the editor.

For all reminder types, you can choose to send reminders _before or after_ the due date.

Multiple reminders can be created for the same task (for example, one before and one after the due date).

## Configuring a reminder

Each reminder is defined using the following settings:

- Type  
  The reminder category: "Review (invited)", "Review (accepted)", or "Revision".

- Run type  
  Whether the reminder is sent before or after the assignment due date.

- Days  
  The number of days before or after the due date that the reminder is sent.

- Template name  
  The email template used for the reminder.  
  If the selected template does not exist, you will be prompted to create it.

  <!--TO DO: write a quick guide for how to do this with screenshots, as it trips people up -->

- Subject  
  The subject line of the reminder email.

## Reminder email templates

Reminder emails use standard email templates and have access to specific objects, depending on the reminder type:

- Review_assignment or revision (depending on which type of reminder)

- Journal  
  The journal sending the reminder.

- Article  
  The appropriate article.

The **Create reminder template** page (accessed by clicking the **Edit** button under **Template name** on the **Reminders** page) includes guidance and examples showing some of the variables available for use in reminder emails. This information and additional detail can also be found in [Email templates](./email-templates.md) and [Email template variables](./email-template-variables.md)

![The Reminders page, listing active reminders. In the template name-column, the edit icon next to a template name is highlighted.](../images/edit-template-name.png)

![The top of the Create Reminder Template page: a text editor, the Save Template button, and lists of template variables for review assignments and revision requests.](../images/create-reminder1.png)

![Example placeholders further down the Create Reminder Template page.](../images/create-reminder2.png)

## How reminders are sent

Once a reminder has been created, it is processed automatically by a scheduled background task (sometimes called a ['cron job'](https://en.wikipedia.org/wiki/Cron) ) on the server.

This task checks for review and revision assignments that match the reminder criteria and sends emails when appropriate.

> [!IMPORTANT]  
> Reminders are not sent if the reminder date has already passed. This means it is possible to accidentally create a reminder that never sends. To avoid this, set reminders for tomorrow or later.

> [!TIP]
> If automated reminders are not being sent, the most likely cause is that the scheduled background task (cron job) has not been set up correctly. You should contact your administrator, who can set up the call to the `send_reminders` management command.
