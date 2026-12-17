# Job Application Tracker | Smartsheet

A practical SaaS project designed to track job applications, monitor deadlines, automate status updates and visualise application progress.

**Author:** Shamiso Chatora  
**Platform:** Smartsheet  
**Completed:** December 2026  
**Dataset:** 10 fictional job opportunities with placeholder URLs.

## Dashboard

![Completed dashboard](screenshots/dashboard.png)

The dashboard displays four key metrics and a horizontal bar chart showing the distribution of applications by their current status.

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

The tracker contains eight fields for managing job opportunities. Dropdown menus for status and priority ensure consistent data entry.

![Tracker](screenshots/application-tracker.png)

## 2. Formulas and conditional formatting

The following formula calculates the days remaining before each deadline, prevents negative values and returns a blank when no deadline is provided.

```text
=IF(ISBLANK([Application Deadline]@row), "", MAX(0, [Application Deadline]@row - TODAY()))
```

![Deadline formula](screenshots/deadline-formula.png)

Conditional formatting highlights approaching deadlines for applications marked Not Applied or Preparing.

| Days remaining | Formatting |
|---|---|
| 0–3 | Red |
| 4–7 | Amber |
| 8 or more | Default |

![Formatting configuration](screenshots/conditional-formatting.png)

## 3. Workflow automation

### Automatic closure

- **Trigger:** One day after the application deadline at midnight.
- **Conditions:** Status is Not Applied or Preparing AND the deadline has passed.
- **Action:** Change Status to Closed.

![Date trigger](screenshots/auto-close-trigger.png)

![Conditions and action](screenshots/auto-close-safeguard-action.png)

### Deadline reminder

- **Trigger:** Three days before the application deadline at 17:00.
- **Intended condition:** Status is Not Applied or Preparing.
- **Action:** Send an email reminder.

Email delivery was successfully tested.

![Saved workflows](screenshots/saved-workflows.png)

## 4. Cross-sheet reporting

The Dashboard Metrics sheet uses cross-sheet references and COUNTIF formulas to calculate application counts.

```text
=COUNTIF({Job Application Tracker-Company}, <> "")
=COUNTIF({Job Application Tracker-Status}, "Preparing")
=COUNTIF({Job Application Tracker-Status}, "Applied")
```

These calculations supply the dashboard metrics and status distribution chart.

![Dashboard metrics](screenshots/dashboard-metrics.png)

## 5. Troubleshooting and testing

During manual workflow testing, applications with future deadlines were incorrectly marked Closed.

The likely cause was manual execution bypassing the scheduled date trigger. An additional AND condition was introduced to ensure that the deadline had passed before updating the status.

Manual retesting was successful, with future applications remaining unchanged.

See [Testing Documentation](TESTING.md) for further details.

## Skills demonstrated

- SaaS configuration and data validation
- Formula development and conditional formatting
- Workflow automation and business logic
- Technical troubleshooting and functional testing
- Cross-sheet references and dashboard reporting

## Project scope

This independent learning project uses native Smartsheet functionality and fictional data. Manual workflow execution and email delivery were successfully tested. Scheduled execution, reminder filtering and live dashboard updates require further verification. The deadline formula was applied to existing sample rows.
