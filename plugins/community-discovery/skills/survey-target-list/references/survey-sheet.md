# Survey outreach: shared facts

Used by `survey-target-list`, `survey-outreach-drafts`, `survey-followup-check`. No ids here: look them up.

## Ask first

**First, ask the PM which survey** this is about, and its tracking sheet, unless they already named them in this conversation. Never assume it is the last one used. To help them choose, show the titles from `list_questionnaires`.

## Where things live

| What | How to find it |
|---|---|
| Survey | Opportunity tree MCP (`product-dashdoc` plugin): the questionnaire the PM picked |
| Personal link | `https://product.dashdoc.com/q/{invitation id}` |
| Tracking sheet | The one the PM gives for this survey. Expected tabs: `README` (audience method), `Contacts` |
| HubSpot BCC | Copy it from the BCC of the PM's latest sent survey email (it is personal to each sender) |

## `Contacts` columns

**Read the header row before every write.** The PM moves and adds columns; writing by position once erased data.

Typical layout (another survey's sheet may differ):

| Col | Header | Col | Header |
|---|---|---|---|
| A | Wave | AA | Survey link |
| B | Email | AB | First email date (`YYYY-MM-DD`) |
| C, D | First name, Last name | AC | Channel (`Gmail <sender first name>`) |
| E | Company | AD | Reminder date |
| F | Language | AE | Status (`Bounced`) |
| G | Tu / Vous | AF | Replied? |
| H–K | Job title, Persona, Why this person, Buying role | AG | Survey completed? (`Yes (dd/mm)`) |
| L–Q | Frame list, Company pk, HubSpot, Moderation, Planhat, Country | AH | Notes |
| R–Z | Status, segment, why company, orders, carriers, users, origin, source, contact note | | |

`Wave` values: `Wave 0 (interviewed)`, `Wave 1`, `Wave 2`, …, `Backlog`, `No contact yet`, `Excluded (interview pipeline)`.
A new wave's rows are grouped right under the previous wave (`update_spreadsheet` + `moveDimension`).
To add rows use `insert_dimension` + `update_values`; `append_values` inserts at the top.

## Contact data rule (org policy)

- Names and emails only for the wave being sent (about 30). No bulk export from HubSpot, Planhat or Metabase.
- Wider than that: ask marketing (they can export more), or post the request in `#hubspot-data-request`, starting with `[Automated agent message]`, after the PM's OK.
