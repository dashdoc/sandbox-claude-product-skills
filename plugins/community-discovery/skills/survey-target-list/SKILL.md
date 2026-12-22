---
name: survey-target-list
description: Pick the next wave (default 30) of invitees for a survey, from its tracking sheet — one contact per parent group, checks that each person still seems to be there (Planhat, HubSpot, past bounces), drops people already contacted or in the interview pipeline, replaces bounced contacts, and moves the wave's rows in the sheet after confirmation. Use when the PM says "prepare the next survey wave", "next batch of 30", "who should get the survey next", "replace the bounced ones", or "survey-target-list". No drafts here (see survey-outreach-drafts).
---

# survey-target-list — Who gets the survey next?

Step 1 of the survey workflow: list (here) → drafts (`survey-outreach-drafts`) → sends, bounces, answers (`survey-followup-check`).

**First, ask the PM which survey** this is about, and its tracking sheet, unless they already named them in this conversation. Never assume it is the last one used.

Then read [references/survey-sheet.md](references/survey-sheet.md): where things live, columns, contact data rule.

## Step 1 — Where are we?

Read `README` (method, quotas) and `Contacts` including the header row. Report: invited per wave, delivered vs bounced, completed, backlog size per persona and language. Name the persona that is furthest from its quota.

## Step 2 — Pick candidates from `Backlog`

Priority:
1. People the PM names (move them up if already listed, never duplicate the row).
2. Replacements for bounced contacts, same company or group.
3. The persona furthest from its quota: best fit with the audience criteria in the sheet's `README` (job title, size, buying role).

Drop, and say why:
- already has a `First email date`, or in an earlier wave
- `Excluded (interview pipeline)`, or in the Notion Interview DB
- no email, generic mailbox (`exploitation@`, `contact@`, `compta@`), non-person name
- **same parent group as another pick.** One per group per wave, two across all waves. Group means the brand behind the entity, not the company record: check the email domain and known families (two domains of one parent company, business units of one industrial group, subsidiaries sharing a domain).

## Step 3 — Is the person still there?

One lookup per candidate, only for the wave:
- **Planhat** `list_model_records` `EndUser`, `{"email[equal to]": …}`, fields `lastActive`, `lastTouch`, `beats`, `position`, `archived`. One email can have several records (one per company): take the most recent.
- **HubSpot** `search_crm_objects` `CONTACT`, `email IN [...]`: `notes_last_contacted`, `jobtitle`.
- **Gmail** search by address: past bounce, "no longer here" auto-reply, refusal.

Neither tool has a "left the company" flag. **Suspect** = no product activity for 6 months (or none ever) AND no contact logged for 12 months. List suspects apart and ask; do not include them silently.

## Step 4 — Flags to raise

- Open sales or support topic in Gmail or HubSpot (quote pending, complaint): check with the account owner first.
- Asked once without answering: keep, mark for the "Je vous avais écrit" variant.
- Declined before: keep only if the PM insists; reply in the old thread.
- Non-French contact: language.

## Step 5 — Propose, then write

Table: name, company, group, persona, language, last activity, flags. Then what was dropped and why. After the PM's OK: set `Wave`, move the rows under the previous wave, add the reason in `Notes` for replacements. Then offer `survey-outreach-drafts`.
