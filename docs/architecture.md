# Architecture & operating notes

## Components

- **Gmail (read-only)** — source of conversations addressed to `contacts@surfzoneengineering.com`.
- **Apps Script web app** — serves the dashboard and runs the sync/classification jobs.
- **Google Sheet** in the client's Drive — tabs: **Leads**, **Archive**, **Findings**.
- **Gemini API** — one classification call per new or changed conversation.

## Lead stages

`New inquiry · Waiting for information · Proposal sent · Approved · Scheduled · Completed · Lost`

The stage list is stored in a named range in the client workbook; the Leads tab has
data-validation dropdowns backed by it, so the client can correct any row.

## Rules (code overrides AI)

| Situation | Result |
|---|---|
| Company never replied | Force **New inquiry** |
| Open inquiry, no activity > 30 days | **Lost**, reason `No reply sent` if company never answered, else `Never responded` |
| Confidence below threshold | Flag **Needs review** |
| Client edited a row manually | Never overwritten by a later sync |
| Thread read but no new messages | Skipped, no AI call |

## Cost & resilience

- Rule-based pre-filter removes newsletters, vendor mail and automated senders
  before any AI call.
- Free-tier quota exhaustion pauses the run and resumes automatically.
- Operator pause switch stops all work without involving the client.
- Work is checkpointed so a run can continue across Apps Script's 6-minute limit.

## Privacy

Email addresses and phone numbers are masked before text leaves Apps Script.
Gmail access is read-only; the system never sends, labels or deletes mail.
