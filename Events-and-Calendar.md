# Events & Calendar

Events show up on the interactive calendar at `/events-calendar`. Clicking a day shows that day's events; sitewide search can also jump straight to a specific event.

## Option A — via the content admin

1. Go to `/admin`, log in, click **Events & Calendar** → **New Events & Calendar**.
2. Fill in:
   - **Title** — required.
   - **Start Date** — required.
   - **End Date (multi-day events)** — optional. Leave blank for single-day events; set it for anything spanning multiple days (the calendar shows the event on every day in the range).
   - **Time** — optional free text (e.g. `10:00 AM` or `10:00 AM – 2:00 PM`). Leave blank for all-day events — the calendar's "Download .ics" button treats a blank time as an all-day event.
   - **Location** — optional.
   - **Link URL** / **Link Label** — optional. Adds a "Learn more" (or custom label) link on the event's detail card, e.g. linking to an RSVP form or the hosting organization's page.
   - **Cover Image** / **Cover Image Alt Text** — optional, shown on the event's detail card.
   - **Details** — the markdown body shown when the event's card is expanded.
3. Publish.

## Option B — direct markdown edit

Add a file to `src/content/events/`, named `YYYY-MM-DD-short-slug.md` (the date should match the **start** date):

```markdown
---
title: "Fall Cleanup Weekend"
date: 2026-10-10
time: "9:00 AM – 12:00 PM"
location: "Meet at the entrance monument"
---

Bring gloves and trash bags — we'll cover the main road and common areas.
```

Multi-day example:

```yaml
date: 2026-11-20
endDate: 2026-11-22
```

With an external link:

```yaml
link: "https://forms.gle/example"
linkLabel: "RSVP"
```

Commit and push to `main`.

## Field reference

| Field | Required | Notes |
|---|---|---|
| `title` | yes | |
| `date` | yes | Start date, `YYYY-MM-DD` |
| `endDate` | no | For multi-day events; defaults to same as `date` |
| `time` | no | Free text; leave blank for all-day events |
| `location` | no | |
| `link` / `linkLabel` | no | External link shown on the event card |
| `coverImage` / `coverImageAlt` | no | Path under `src/assets/events/` |
| body (markdown) | yes | Shown when the event is expanded on the calendar |

Schema source of truth: `src/content.config.ts` (`events` collection).

## Gotcha: renaming a published event's file

The calendar and sitewide search link to specific events via `/events-calendar#event-<filename-without-.md>`. If you rename an event's file after it's been live, any bookmarked or search-indexed link to it will stop landing on that specific event (the calendar page itself still works fine — only the deep link breaks). Not a big deal for typical use, but worth knowing if you're renaming for tidiness rather than a real need.
