# Names and values, for PMs

## Event name
- Lowercase words with spaces, object then past-tense verb: `trip created`, `invoice shared`, `custom role saved`.
- Use the word that users see in the app. If the screen says "view", write `view saved`, not `filter saved`.
- Decide if "saved" means new items only, or edits too. Write it in the ticket.

| Write | Do not write | Why |
|---|---|---|
| `invoice shared` | `Invoice Shared`, `invoice_shared` | One style makes events easy to find |
| `invoice shared` | `share invoice`, `click share button` | The name says what happened, not the button |
| `view saved` with `action` = `created` or `updated` | `view created` and `view updated` | Same moment, one event |

## Properties
- Lowercase words with spaces: `invoice id`, `is template`, `items count`, `movement type`.
- Each property must answer a question you wrote down. Aim for 8 or fewer.
- Always ask for `company id` (the company of the connected user) and `is staff` (so reports can leave out
  Dashdoc staff). The user is added automatically.
- **Mixpanel shares a property name across all events.** Before you use `source`, `action type`, `change type`
  or `page`, check in Lexicon what it already means. If the meaning differs, choose a more precise name.
- Do not ask for something you can work out from another property.

## Values
- Fixed list: lowercase words (`manual`, `add tags`). List every value in the ticket.
- Counts and amounts are numbers. An amount needs its currency as a second property.
- Yes or no: `true` or `false`. For a Planhat trait, use 1 or 0.
- Plan a value for "unknown". Without it, those users disappear from charts.
- Bulk action: one event with a count, not one event per item.
