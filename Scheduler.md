# Scheduler

The Scheduler lets you run requests, collections, workflows, and browser tests automatically on a recurring schedule — cron or fixed interval — without leaving the app.

## Opening the Scheduler

Click the **Scheduler** icon (clock) in the sidebar.

## Creating a Job

1. Click **+ New Job**
2. Give it a name
3. Pick a **Target Type** and select the target item
4. Set the trigger — cron expression or fixed interval
5. Optionally pick an environment for variable resolution
6. Click **Save**

## Target Types

| Target Type | Description |
|-------------|-------------|
| **Request** | Runs a single saved HTTP request |
| **Collection** | Runs all requests in a collection |
| **Workflow** | Executes a saved visual workflow |
| **Browser Test** | Runs a saved Web Intelligence browser test |

## Trigger Types

### Fixed Interval

Repeat every N minutes, hours, or days:

```
Every 30 minutes
Every 2 hours
Every 1 day
```

### Cron Expression

Full 5-field cron syntax:

```
*/15 * * * *        every 15 minutes
0 9 * * 1-5         weekdays at 9am
0 0 * * *           daily at midnight
```

Click **AI Cron Helper** to describe the schedule in plain English and have the AI write the expression for you.

## Run History

Every job run is logged:

- Status (passed / failed / error)
- Start time and duration
- Response or test result summary

Click any run in the history list to see the full output. Failed runs include the error message and (for browser tests) a screenshot.

## Notifications

Enable **Notify on failure** on any job to receive a desktop notification when the job fails. You can also configure a **Slack webhook URL** on the job to post a summary message to a Slack channel on every run, or only on failure.

## Enabling / Disabling

Toggle the **Active** switch on any job to pause or resume it without deleting. Disabled jobs are grayed out in the sidebar but their history is preserved.

## Timezone

Jobs run in your system timezone. The next run time is displayed in your local timezone in the job row.

## See also

- [Browser Automation](Browser-Automation) — create browser tests to schedule
- [Visual Workflows](Visual-Workflows) — create workflows to schedule
