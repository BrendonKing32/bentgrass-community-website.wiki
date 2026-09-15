# Monthly Newsletters

The newsletter archive at `/community-resources/monthly-newsletters` is just a list of links to newsletter issues hosted on Buttondown, grouped by year — not the newsletters themselves. Sending an issue happens entirely in the [Buttondown dashboard](https://buttondown.com/) (see the main [README.md, "Newsletter (Buttondown)"](https://github.com/BrendonKing32/bentgrass-community-website/blob/main/README.md#newsletter-buttondown)); this collection only controls what shows up in the on-site archive list afterward.

## Option A — via the content admin

1. Send/publish the issue in Buttondown first, and copy its public archive URL.
2. Go to `/admin`, log in, click **Monthly Newsletters** → **New Monthly Newsletters**.
3. Fill in:
   - **Title** — e.g. `"October 2026 Monthly Newsletter"`.
   - **Date** — the issue's send date.
   - **Newsletter URL** — the Buttondown archive link for that issue.
4. Publish.

## Option B — direct markdown edit

Add a file to `src/content/newsletters/`, named `YYYY-MM-newsletter.md`:

```markdown
---
title: "October 2026 Monthly Newsletter"
date: 2026-10-01
url: "https://buttondown.com/bentgrassneighborhood/archive/october-2026-newsletter/"
---
```

There's no markdown body for this collection — the entry is just a title/date/link. Commit and push to `main`.

## Field reference

| Field | Required | Notes |
|---|---|---|
| `title` | yes | |
| `date` | yes | Used for sort order and the year grouping on the page |
| `url` | no | The Buttondown archive link; if omitted the entry still lists but has nothing to link to |

Schema source of truth: `src/content.config.ts` (`newsletters` collection).
