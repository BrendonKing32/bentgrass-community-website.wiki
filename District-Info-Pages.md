# District info pages (WHMD / BGMD)

This collection only has two entries — `whmd` (Woodmen Hills Metropolitan District info, at `/community-resources/whmd-information`) and `bgmd` (Bent Grass Metropolitan District info, at `/community-resources/bgmd-information`) — and it's not meant to grow beyond that. Each has its own real page in `src/pages/community-resources/`, which reads that one entry directly.

Because of that, this collection behaves a little differently from the others:

- **You can't create a new one from the CMS.** The CMS config marks this collection `create: false` — you can only edit the two existing entries, not add a third. A genuinely new standalone info page would need a new page file under `src/pages/` in addition to a new content file, which is a developer task.
- **You can still edit the existing two** through the CMS or directly.

## Option A — via the content admin

1. Go to `/admin`, log in, click **District Info Pages** in the sidebar.
2. Open **WHMD Information** or **BGMD Information**.
3. Edit the **Title** and/or **Body** (the full markdown content of the page — headings, links, lists, etc., all in one field).
4. Publish.

## Option B — direct markdown edit

Edit `src/content/pages/whmd.md` or `src/content/pages/bgmd.md` directly:

```markdown
---
title: "BGMD Information"
---

The **Bent Grass Metropolitan District** serves as local governance for the
neighborhood...

## Primary Responsibilities

...
```

The whole page body is just markdown — use `##` for section headings (matches the existing style on both pages), `-`/`1.` for lists, `[text](url)` for links, `**bold**` for emphasis.

Commit and push to `main`.

## Field reference

| Field | Required | Notes |
|---|---|---|
| `title` | yes | |
| body (markdown) | yes | The entire page content |

Schema source of truth: `src/content.config.ts` (`pages` collection).
