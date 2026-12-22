---
name: plan-analytics-event
description: Plan a product analytics event (Mixpanel, Screeb, Planhat) as a PM, without writing code — from a product question to a Linear ticket a developer can build, then the check in Mixpanel and the Lexicon description after release. Use whenever a PM or designer says things like "track this action", "add tracking for [feature]", "add an event", "is X tracked?", "which events do we have for X?", "what should we measure in Mixpanel", "send this to Planhat", "target users in Screeb by what they did", or when a success metric is "pending instrumentation". The build itself is done with the `add-analytics-event` skill in the dashdoc repo.
---

# plan-analytics-event: plan an event, hand it over, check it

Turn a product question into an event that is seen in Mixpanel with a description. You do the plan and the
final check. A developer, or Claude in the dashdoc repo, does the build.

| Step | Who | Result |
|---|---|---|
| 1. Question and what exists | PM | We know if a new event is needed |
| 2. Plan | PM, then the data analyst | A Linear ticket with confirmed names |
| 3. Build | Developer, with `add-analytics-event` in the dashdoc repo | A PR |
| 4. Check and Lexicon | PM | The event is live and described |

**Words used here.** Every event goes to **Segment**, which forwards it. **Mixpanel** is where we analyse
events. **Lexicon** is Mixpanel's list of descriptions. **Live Events** is its real-time feed. **Screeb** runs
in-app surveys. **Planhat** is the customer success tool. A **property** is a detail sent with an event. A
**trait** is a fact about a user or company now (their role, their plan).

---

## Step 1: start from the question

Ask in one short message what you do not already know:

1. **Which decision does this feed, and which number do you want to see?** "Companies that export at least twice
   a month" is clear. "How much do they export" is not.
2. **Who owns that decision**, and did they agree on the success metric? If not, settle it first
   (`/shaping-success` can help).
3. **Where will the data be used?** A Mixpanel report, a Screeb survey or Planhat. They do not read events the
   same way: see `references/where-it-goes.md`.

**Then check that a new event is needed:**

- **Does the feature exist today?** Check the app, or ask the team.
- **Can existing data answer it?** A Metabase question or a report may be enough. Say what it would miss: for
  example, copies made by a sharing feature look like the user's own saves.
- **Does an event already cover it?** With the Mixpanel tools connected, search events and properties by
  keyword in the project "Dashdoc TMS [Prod]". Without them, search Lexicon by hand, or ask the data analyst.
  If you have the dashdoc repo, search the code too.

If the user only asked "is X tracked?", answer and stop here.

**New event, or a property on an existing one?**

- **Add a property** when it is the same moment with a variant (which button, which method, which page).
- **Add an event** when it is a different action, or when the tool that reads it cannot read properties (Planhat).
- If a new event overlaps an old one, say which one reports must use, and whether both fire together.
- For a family of actions (moved, assigned, exported), design one shape for all of them.

## Step 2: write the plan

Fill `references/ticket-template.md`. Use `references/naming.md` for names and values.

Four things to settle, because they cause most of the back and forth later:

- **What counts**, in one sentence: "A user exports invoices and the export starts."
- **What does not count**: opening the screen, a failed action, a save that changes nothing, a copy made for
  someone else.
- **"Who tried" or "what was done"?** A click and a finished job are two different numbers. Choose one.
- **Must the number be exact?** Events sent by the browser can be lost (ad blockers). Say it in the ticket if
  every action must be counted. The developer chooses how.

**Show the plan and wait for an OK.** Then:

1. Send the event names and properties to the data analyst, Adam Nowicki, for a naming and overlap check.
   Draft the message and let the user send it. **The build does not start until the names are confirmed.**
2. Create the Linear ticket in the team that owns the feature, after a yes. Write the date of the naming check.

## Step 3: hand over the build

Give the ticket to a developer. In the dashdoc repo, the prompt is:

> Build the analytics event in <ticket id> with the add-analytics-event skill.

If the developer finds that a name, a property or the firing moment must change, the ticket changes too. The
ticket, the code and Mixpanel must use the same words.

## Step 4: check the event and describe it

1. **Before merge.** Ask for the `preview` label on the PR: it builds a preview app and posts its link in the PR.
   Do the action there, or on staging. Open **Live Events** in the Mixpanel project **"Dashdoc TMS [Staging /
   Dev]"**, filter on the event name, and compare each property with the ticket.
2. **After release.** Look for the event in **Live Events** of **"Dashdoc TMS [Prod]"**. If the feature exists in
   the US, check the US too (`references/where-it-goes.md`).
3. **Update Lexicon**, in the Prod project, for each new or changed event, event property and trait. For an
   event: one sentence on when it fires, its main properties, the ticket. Never overwrite the description of a
   property that other events use.
4. If Screeb or Planhat uses it, check that it arrives there. Planhat can take a day.
5. Close the ticket only when Lexicon is up to date. `/release-success-dashboard` can then build the report.

---

## Rules

- Never rename a live event: its history splits and saved reports break. Choose the name once.
- No customer names, emails, phone numbers or typed text in an event or a trait.
- Never invent a volume or a baseline. Write "not known" and say who can find it.
- Ask before you create a ticket, send a message or edit Lexicon.
