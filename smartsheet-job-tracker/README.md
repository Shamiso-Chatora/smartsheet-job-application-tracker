# Job Application Tracker | Smartsheet

A hands-on SaaS configuration project that centralises job opportunities, flags approaching deadlines, automates routine status updates and presents application metrics in a dashboard.

**Author:** Shamiso Chatora  
**Platform:** Smartsheet (Business trial)  
**Completed:** December 2026  
**Data:** Ten fictional opportunities; application URLs are placeholders.

## Dashboard

![Completed dashboard](screenshots/dashboard.png)

The dashboard displays four KPIs and a horizontal bar chart of the seven mutually exclusive application statuses. The sample snapshot contains 10 opportunities, 3 awaiting application, 1 with the current status Applied, and 2 at Interview. Applied is a current-stage count, not a cumulative count of every submitted application.

## Solution architecture

```mermaid
flowchart LR
    A[Job Application Tracker] --> B[Dashboard Metrics]
    B --> C[Job Application Dashboard]
    A --> D[Deadline formatting]
    A --> E[Auto-close workflow]
    A --> F[Email reminder workflow]
    E -->|Update status| A
```

## 1. Tracker configuration

Eight fields capture company, job title, application deadline, status, priority, days remaining, notes and application link. Single-select status and priority fields standardise input. The tracker uses fictional records to exercise different workflow paths.

![Tracker](screenshots/application-tracker.png)

## 2. Formula and conditional formatting

The following row formula returns a blank for missing deadlines and prevents negative remaining-day values:

```text
=IF(ISBLANK([Application Deadline]@row), "", MAX(0, [Application Deadline]@row - TODAY()))
```

![Deadline formula](screenshots/deadline-formula.png)

Conditional formatting applies only to opportunities in Not Applied or Preparing status:

| Remaining days | Formatting |
|---|---|
| 0–3 | Red |
| 4–7 | Amber |
| 8 or more | Default |

![Formatting configuration](screenshots/conditional-formatting.png)

## 3. Workflow automation

### Automatic closure

- Trigger: one day after Application Deadline, at 00:00 Australia/NSW time.
- Conditions: Status is Not Applied or Preparing **AND** Application Deadline is in the past.
- Action: set Status to Closed.

![Date trigger](screenshots/auto-close-trigger.png)

![Conditions and action](screenshots/auto-close-safeguard-action.png)

### Deadline reminder

Configured to send an alert three days before Application Deadline at 17:00. The intended status filter limits reminders to Not Applied and Preparing opportunities. Email receipt was confirmed during testing; the supplied workflow overview shows the trigger and action, but not the reminder filter itself.

![Saved workflows](screenshots/saved-workflows.png)

## 4. Cross-sheet reporting

A separate Dashboard Metrics sheet aggregates counts using cross-sheet references. Examples:

```text
=COUNTIF({Job Application Tracker-Company}, <> "")
=COUNTIF({Job Application Tracker-Status}, "Preparing")
=COUNTIF({Job Application Tracker-Status}, "Applied")
```

The awaiting-application metric combines Not Applied and Preparing. Cross-sheet ranges are established using the reference selector in Smartsheet. Only the seven individual status rows are used for the bar chart, avoiding double counting aggregate KPIs.

![Dashboard metrics](screenshots/dashboard-metrics.png)

## 5. Troubleshooting highlight

During manual execution of the closure workflow, future-dated unsubmitted opportunities were incorrectly marked Closed. The initial workflow depended on the scheduled date trigger and did not independently validate the deadline in its condition block. The observed behaviour was consistent with manual execution bypassing the date trigger.

The corrective action was to add an AND condition requiring the application deadline to be in the past. A subsequent manual retest was reported successful. This safeguard also preserves application status for rows that do not meet the eligibility conditions.

See [testing documentation](TESTING.md) for observed results and remaining verification.

## Skills demonstrated

- SaaS workspace and schema configuration
- Dropdown validation and row-level formulas
- Conditional formatting and business rule implementation
- Date-based workflow configuration and email notifications
- Reproduction, diagnosis and correction of unintended automation behaviour
- Cross-sheet references, aggregate reporting and dashboard visualisation

## Scope and limitations

This is an independent learning project, not production Smartsheet administration or paid SaaS work. It uses native platform configuration rather than a custom-coded application. The screenshots document the configuration and sample results; the live workspace is not included in this repository. Scheduled midnight execution, scheduled reminder filtering and a deliberate dashboard status-change integration test have not been independently confirmed. The remaining-days formula was copied to the sample rows rather than established as a verified column formula; new rows and daily date refresh behaviour should be checked before operational use.
