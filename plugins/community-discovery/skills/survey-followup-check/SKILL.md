---
name: survey-followup-check
description: Log and watch the outreach of a survey — find which drafts were really sent, bounces and out-of-office replies, read survey progress in the opportunity tree, update the tracking sheet, and list who is due one reminder. Use when the PM says "I've sent the survey emails, update the listing", "who answered the survey", "any bounces", "who needs a survey reminder", or "survey-followup-check".
---

# survey-followup-check — Sent, bounced, started, completed

Step 3 of the survey workflow. Writes only the tracking sheet. Never sends, never creates drafts.

**First, ask the PM which survey** this is about, and its tracking sheet, unless they already named them in this conversation. Never assume it is the last one used.

Then read [the sheet facts](../survey-target-list/references/survey-sheet.md). **Read the header row before writing.**

## Step 1 — What was really sent

Gmail is the truth, not the draft batch: the PM often holds some back.
- Sent: `search_threads` `in:sent after:YYYY/MM/DD bcc:<HubSpot logging address>`
- Still unsent: `list_drafts` `newer_than:Nd`

## Step 2 — What came back

`after:YYYY/MM/DD (from:mailer-daemon OR from:postmaster OR subject:"automatique" OR subject:"Automatic reply" OR subject:"Undeliverable" OR subject:"Re: <subject of this survey's email>")`

| Signal | Sheet |
|---|---|
| `Message bloqué`, `Undeliverable`, `Returned mail` | `Status` = `Bounced`, reason in `Notes` |
| Auto-reply | keep the status, `Notes` = back date and backup contact |
| Human reply | `Replied?`, and show it to the PM |

A blocked domain (two bounces at the same company) means the address is not the problem: flag it, do not try a third person blindly.

## Step 3 — Sends

For each sent row: `First email date` = the Gmail send date, `Channel` = `Gmail <sender first name>`. For each unsent row of the wave: leave the date empty and write why in `Notes` (ask if unknown).

## Step 4 — Answers

`list_invitations`: `progress.page/pageCount/finished`. Fill `Survey completed?` = `Yes (dd/mm)` for finished ones. `get_results` or `get_answer` only if the PM asks for content.

## Step 5 — Reminders due

One reminder per person, ever. Due = delivered, 3+ business days, not completed, no reply, not away. Started but unfinished comes first (they know the survey). Skip holiday weeks. Set `Reminder date` when it is sent; draft it with `survey-outreach-drafts` (same link, reply in the thread).

## Step 6 — Report

Sent / held back / bounced / away / started / completed, then who is due. Offer `survey-target-list` to replace bounces.
