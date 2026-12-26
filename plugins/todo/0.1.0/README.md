[Chinese](README.zh.md) | English

# Todo & Reminders

Capture tasks quickly in XTools, organize them into active, today, and completed lists, and receive local one-time reminders while XTools is running.

## What you get

- Fast todo entry from the launcher with an optional reminder parsed from natural text.
- Active, Today, and Completed tabs with counts and title filtering.
- Complete, edit, delete, restore, snooze, and close reminder actions.
- Local persistence with backup recovery, read-only protection for damaged data, and catch-up for missed reminders after restart.

## Command

Run **Todo List** with `todo`, `tasks`, `reminder`, `task`, `待办`, `提醒`, `待办事项`, `任务`, or `清单`. Text after the trigger prefills a draft, but the task is saved only after you click **Add** or press **Enter** in the title field.

## Draft examples

- `todo Buy milk` opens a draft titled `Buy milk`.
- `tasks Report @18:30` opens a draft with the next local 18:30 reminder.
- `reminder Renew @2027-06-01 09:00` sets an explicit local reminder date and time.
- `todo Stretch @+15m` sets a reminder 15 minutes after saving.
- `待办 开会 @明天 09:00` uses the Chinese tomorrow token; this also works when typed in the launcher.
- `todo Email a@b.com` keeps the email address in the title because reminder tokens must be separated by whitespace and start with `@`.

## Reminder syntax

Append a reminder token at the end of the title, separated by a space:

| Token | Meaning |
| --- | --- |
| `@HH:mm` | Next occurrence of that local time; if the time has already passed today, it moves to tomorrow. |
| `@+Nm` | Relative reminder from 1 to 10080 minutes after saving, such as `@+15m`. |
| `@今天 HH:mm` | Today at the given local 24-hour time; past times are rejected. |
| `@明天 HH:mm` | Tomorrow at the given local 24-hour time. |
| `@YYYY-MM-DD HH:mm` | Explicit local date and time; must be in the future. |

Times use the 24-hour `HH:mm` format. Past dates, invalid times, and daylight-saving gaps are rejected with a clear message until corrected. A reminder is optional; leave date and time empty to save a plain task.

## Todo panel

- Switch between **Active**, **Today**, and **Completed**; each tab shows its count.
- Use the top row to add a task with an optional local date and time, or remove the reminder fields to save a plain task.
- Filter the list by task title and use **Reload** to reread stored data.
- Each task can be completed, edited, deleted, restored from Completed, and managed with its reminder.
- Deleting a task requires a second confirmation to prevent accidental loss.
- Editing an existing task uses the same validation rules for title, date, and time.

## Reminders

- When a task is due, a reminder card appears in the lower-right corner, stays on top, and does not take keyboard focus.
- The card offers **Complete**, **In 10 minutes**, and **Close**:
  - **Complete** marks the task completed.
  - **In 10 minutes** snoozes it for 10 minutes from the current time and clears the notified marker.
  - **Close** only marks the reminder as seen; it does not complete the task.
- Missed one-time reminders are combined and shown again after the plugin loads next time.
- Reminders work only while XTools is running and this plugin is enabled.

## Data and privacy

- Tasks and reminder times are stored locally in the plugin data directory; times are stored as UTC instants.
- The plugin keeps a backup of the previous task data and uses it to recover automatically when the main data file is damaged.
- If no valid backup exists, or the data file comes from a newer version, the plugin enters read-only mode instead of overwriting your data.
- The plugin has no cloud sync and does not access the network.

## Notes and limits

- Reminders are one-time only: there are no recurring reminders, automatic loop timers, system scheduled tasks, or background services.
- A reminder happens only while XTools is running; if it closes before the due time, the reminder is delivered after the next load.
- Closing a reminder card does not complete its task; the task remains in the list.
- No command has a default global hotkey; assign one in XTools if needed.
