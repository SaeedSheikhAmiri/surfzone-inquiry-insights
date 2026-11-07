# Inquiry Insights — AI lead tracking for SurfZone Engineering

A read-only AI layer over a shared Gmail inbox (`contacts@`) that separates real
inquiries from vendor pitches, spam and existing project mail, records every lead,
keeps its stage up to date, and shows a live dashboard.

Built on **Google Apps Script + Gmail API (read-only) + Google Sheets + Gemini**.
The client opens one link, approves Google's read-only Gmail permission, presses
**Start**, and never sees the code, prompts or API keys.

> Confidential client work. This repository is private.

## Pipeline

1. **Find conversations** — searches the inbox for threads sent to `contacts@`.
2. **Rule-based pre-filter (no AI cost)** — skips company-started threads,
   newsletters/bulk mail, automated senders and conversations started before the
   chosen date. Squarespace form notifications are kept.
3. **Facts computed in code** — contact date, whether/when the company replied
   (first-reply hours), last activity, message count, attachments, email, phone.
4. **Privacy masking** — emails and phone numbers become `[email]` / `[phone]`
   before any text reaches the AI.
5. **AI classification** — one call per conversation, strict JSON: category
   (inquiry / active project / vendor / spam / other), client & company, source,
   project type, property address, stage (New inquiry, Waiting for information,
   Proposal sent, Approved, Scheduled, Completed, Lost), quoted fee, lost reason,
   verbatim evidence quote, one-line summary, confidence.
6. **Validation in code** — code overrides the AI where it can know the answer
   (e.g. no reply from the company ⇒ force *New inquiry*); low confidence ⇒
   **Needs review**.
7. **Stale rule** — an open inquiry with 30+ days of silence becomes *Lost*,
   with the reason ("No reply sent" vs "Never responded").
8. **Write results** to the client's sheet: **Leads** (with dropdowns), **Archive**,
   **Findings**.
9. **Live mode** — checks the inbox every 60 minutes, adds new conversations,
   updates moved leads in place, never overwrites the client's manual corrections.
10. **Resilience** — quota waits, operator pause switch, resumable across Apps
    Script's 6-minute limit.

## Dashboard

Headline numbers (inquiries, won, win rate, never-replied, median first reply),
funnel, sources with win rate, lost reasons, per-month won/not-won, reply speed vs
win rate, and a **Needs follow-up** list ordered by waiting time. Light/dark and
mobile. See `dashboard/index.html` and `demo/inquiry-insights-dashboard.mp4`.

## What is in this repository

| Path | What it is |
|---|---|
| `dashboard/index.html` | The dashboard web app as served by the Apps Script web app |
| `demo/inquiry-insights-dashboard.mp4` | Screen recording of the live dashboard |
| `docs/architecture.md` | Data model, stages, rules and operating notes |

**Not included:** the Apps Script project itself (`.gs` files). It lives in the
client's Google Cloud / Apps Script project and was not exported to this Mac.
The dashboard HTML is the front end of that same web app; the classification and
sync logic ran server-side in Apps Script.

## Status

- Deployed to the client in **September 2026**, tracking new inquiries from
  **1 October 2026** onward, as requested.
- Client correction is always preserved; the system is read-only on Gmail.

## Notes

- Read-only Gmail scope; no email is sent or modified.
- No client data, credentials or API keys are committed here.
