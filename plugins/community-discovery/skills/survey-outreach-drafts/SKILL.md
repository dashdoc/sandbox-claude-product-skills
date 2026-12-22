---
name: survey-outreach-drafts
description: Create the Gmail DRAFTS for a wave of a survey — declare each person in the opportunity tree to get a personal link, write the link in the tracking sheet, draft one email per contact in their language with the link as plain text (so Gmail does not wrap it in a google.com redirect), HubSpot BCC and signature, then verify every draft. Never sends. Use when the PM says "draft the survey emails", "emails for Wave 3", "create the survey links", "survey-outreach-drafts", or after survey-target-list.
---

# survey-outreach-drafts — One link and one draft per person, never sent

Step 2 of the survey workflow. **Only creates drafts.** The PM sends.

**First, ask the PM which survey** this is about, and its tracking sheet, unless they already named them in this conversation. Never assume it is the last one used.

Then read [the sheet facts](../survey-target-list/references/survey-sheet.md) and [the templates](references/email-templates.md).

## Step 1 — Batch

Rows of the wave with no `First email date`. Check `list_drafts` and `in:sent` per address: never a second draft for the same person.

## Step 2 — Personal links

1. `list_invitations` first: reuse the link if the email is already invited.
2. `create_invitations` for the rest: `{email, name: first name, company, language: fr|en|es|nl, phone: ""}`. It sends nothing. Use a clean company name (no internal codes or site numbers): the form shows it.
3. `list_invitations` again, map by email, check there is one distinct id per person.
4. Write each link in the `Survey link` column.

## Step 3 — Drafts

`create_draft` per contact:
- `to`, `subject`, `bcc`: the HubSpot logging address (see the sheet facts)
- **`htmlBody`, not `body`**, with `includeSignature: true`
- body wrapped in `<div dir="auto">…</div>`, `<br><br>` between paragraphs
- **the link split by empty spans**, or the connector rewrites it into `google.com/url?q=…`:

```
https:<span></span>//product<span></span>.dashdoc<span></span>.com/q/TOKEN
```

- Follow-up in an old thread: add `replyToMessageId`.
- Do not use `update_draft` on these: it drops the signature. Create a new one; delete the old only with the PM's OK.

## Step 4 — Verify all of them

`list_drafts` (full view), parse the saved file with `python3 -I`. Each draft must have: its own token and no other, no `google.com/url` before the signature, the signature, the BCC. Report the count checked and every failure.

## Step 5 — Report

Table: contact, company, language, variant, flags. Say nothing was sent. Once the PM has sent, run `survey-followup-check` to log it.
