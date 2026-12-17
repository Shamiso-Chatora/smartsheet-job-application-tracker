# Testing and Troubleshooting

**Test date:** 17 December 2026  
**Environment:** Smartsheet Business trial, using 10 fictional job applications.

## 1. Functional testing

| Feature tested | Expected result | Actual result |
|---|---|---|
| Deadline calculation | A deadline two days away shows 2; expired deadlines show 0. | Passed |
| Urgent deadlines | Unsubmitted applications with 0–3 days remaining are highlighted red. | Passed for 2 and 3 days |
| Approaching deadlines | Unsubmitted applications with 4–7 days remaining are highlighted amber. | Passed at 7 days |
| Status filtering | Interview and closed applications are not highlighted. | Passed |
| Automatic closure | Only expired, unsubmitted applications become Closed. | Failed initially; passed on manual retest after the fix below |
| Email reminder | A reminder email is received. | Passed; email receipt confirmed |
| Cross-sheet calculations | Status counts match the 10 sample applications. | Passed |
| Dashboard chart | Displays the seven application statuses without duplicate totals. | Passed |

## 2. Troubleshooting: premature application closure

**Problem:** Running the closure workflow manually also closed applications with future deadlines.

**Likely cause:** Manual execution bypassed the scheduled date trigger. The workflow checked application status but did not independently check whether the deadline had passed.

**Fix:** Added an AND condition requiring both of the following:

- Status is Not Applied or Preparing.
- Application Deadline is in the past.

**Retest:** Restored the affected sample records and ran the workflow again. The retest was reported successful: expired eligible applications closed, while future applications remained open.

![Corrected workflow](screenshots/auto-close-safeguard-action.png)

## 3. Other issues resolved

| Problem | Solution |
|---|---|
| Cross-sheet COUNTA formula returned an error. | Used COUNTIF to count nonblank company records. |
| Status formulas failed initially. | Established the Status reference through the reference selector and entered formulas individually. |
| Chart included totals and blank rows. | Restricted the chart source to the seven individual status rows. |

## 4. Remaining verification

Manual tests and sample results are documented above. The following checks have not been confirmed:

- Scheduled midnight closure and scheduled reminder filtering.
- Dashboard updates following a deliberate status change.
- Blank and same-day deadline cases, daily date refresh and formula propagation to new rows.
