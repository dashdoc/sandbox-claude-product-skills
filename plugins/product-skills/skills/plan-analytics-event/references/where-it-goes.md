# Where the event is read: Mixpanel, Screeb, Planhat

## Mixpanel
- Reads events and all their properties. This is the default.
- Two projects. **"Dashdoc TMS [Prod]"** has production data, EU and US. **"Dashdoc TMS [Staging / Dev]"** has
  everything else (preview, staging, demo, sandbox, training).
- Give an idea of the volume in the ticket. If you do not know, ask the data analyst.

## Screeb
- Can show a survey to users who did something. A rule on the event name alone is the simplest, so the name must
  already say what you target.
- **To check in Screeb before you promise it:** a rule with a time window ("twice in a month"). If it is not
  possible, use a Mixpanel cohort or a trait.

## Planhat
- Reads mainly the event **name**, not the properties. If customer success needs a variant, it can need its own event.
- Credits the event to **the company of the user who did the action**. When a partner acts for a customer, say in
  the ticket which company must count.
- Yes or no traits must be 1 or 0.
- Before you change an event that Planhat uses, ask customer success.

## Event or trait?
- **Event**: something that happened, at a time ("shared an invoice").
- **Trait**: what is true now ("is an admin"). Better to target by state. It can take up to a day to refresh.

## EU and US
- Both are in the same Mixpanel Prod project. The `environment` property tells them apart, but it has several
  spellings. US: `prod-us` and `PROD-US`. EU: `prod-eu`, `PROD-EU` and `PROD`. Always select every spelling.
- US numbers are small. Check that a survey or a target still reaches enough US users.
- If the feature is not available in the US, say it in the ticket.
