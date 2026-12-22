# Ticket template

Copy into the Linear ticket. Fill every line. Where you cannot, write "not known" and who can answer. The ticket,
the code and Mixpanel must use the same words.

---

## What we found first
Does the feature exist? Can a report or a table already answer? What would it miss? ("Nothing found" is fine.)

## Why
The decision this feeds, and who takes it. The success metric, agreed with <owner>, or "not agreed yet".

## The number we will see
For example "companies that exported at least twice in a month". Read in: Mixpanel / Screeb / Planhat.

## What counts
One sentence. Say if it is "who tried" or "what was done", and if the number must be exact.

## What does not count
Opening the screen, a failed action, a save that changes nothing, a copy made for someone else, ...

## Event and properties
New event, or a property on an existing one: <which>

**Event name:** `...`

| Property | What it tells us | Type | Values |
|---|---|---|---|
| `company id` | Company of the connected user | number | |
| `is staff` | Dashdoc staff, to leave out of reports | true / false | |

## Existing events checked
The closest ones, why they are not enough, and which one reports must use.

## Where it applies
Products and screens. EU, US or both. Expected volume per month.

## Open choices
What is still to decide, and by whom.

## Naming check
Confirmed by the data analyst on <date>. Changes: <none, or list>.

## Done when
- [ ] Event seen in "Dashdoc TMS [Staging / Dev]" with the properties above, before merge
- [ ] Event seen in "Dashdoc TMS [Prod]" after release (and US, if it applies)
- [ ] Lexicon updated for each new or changed event, property and trait
