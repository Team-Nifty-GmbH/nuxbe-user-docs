# Work Time Models

Manage work time models that define expected working hours per day and week for employees.

## Open Work Time Models

1. Navigate to **Settings > Human Resources > Work Time Models**.

   ![Work time models list](../screenshots/122-settings-work-time-models.png)

## Create a Work Time Model

1. Click **New**.
2. Configure the daily and weekly working hours.
3. Click **Save**.

## Automatic Breaks

Under **Automatic Breaks** you define break rules, for example the German working hours act:

| After hours | Break |
|---|---|
| 6 | 30 minutes |
| 9 | 45 minutes |

1. Click **Add break rule**.
2. Enter in **After Hours** the work time from which the rule applies. It applies once the work time exceeds this value.
3. Enter the break. With **Percentage of work time** the value is read as a percentage of the work time instead of a fixed number of minutes.
4. Click **Save**.

When an employee day is closed, nuxbe compares the stamped break with the rule. If it is shorter, only the missing minutes are deducted from the actual hours. Someone present for 10 hours with a stamped break of 15 minutes gets 30 minutes deducted. If the stamped break is long enough, nothing is deducted.

The deduction never pushes the work time below the threshold of a rule. After 6 hours 10 minutes without a break, 10 minutes are deducted and the day counts 6 hours.

The employee day shows the deducted value as **Automatically Deducted Break**. Without break rules the actual hours stay as stamped.

## Edit or Delete

- Click **Edit** to modify an existing model.
- Click **Delete** to remove a model.

## Related Topics

- [Working Hours](../7-human-resources/5-working-hours.md) - Track working hours
- [Settings](0-index.md) - Back to the settings overview
