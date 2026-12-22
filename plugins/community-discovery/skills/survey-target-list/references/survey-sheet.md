# Survey outreach: shared facts

Used by `survey-target-list`, `survey-outreach-drafts`, `survey-followup-check`. No ids here: look them up.

## Where things live

| What | How to find it |
|---|---|
| Survey | Opportunity tree MCP (`product-dashdoc` plugin): `list_questionnaires`, the one titled "Opportunity gap survey" |
| Personal link | `https://product.dashdoc.com/q/{invitation id}` |
| Tracking sheet | Drive search "Community survey: audience frame", or ask the PM once. Tabs `README` (audience method), `Contacts` |
| HubSpot BCC | Copy it from the BCC of the PM's latest sent survey email (it is personal to each sender) |

## `Contacts` columns

**Read the header row before every write.** The PM moves and adds columns; writing by position once erased data.

Layout in December 2026:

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
