# News & Announcements

News posts appear on `/news-announcements` (newest first) and the most recent ones preview on the homepage.

## Option A — via the content admin

1. Go to `/admin` and log in with GitHub.
2. Click **News & Announcements** in the sidebar, then **New News & Announcements**.
3. Fill in:
   - **Title** — required.
   - **Date** — required. Controls sort order (newest first) and the date shown on the card.
   - **Summary** — optional, but recommended. This is the short blurb shown in the homepage preview card; if left blank, the homepage preview will show nothing under the title.
   - **Cover Image** — optional. Shows as a thumbnail on the card. Upload a `.jpg`/`.png`; it's optimized automatically.
   - **Cover Image Alt Text** — optional but recommended whenever you add a cover image, for screen readers.
   - **Body** — the full write-up, shown on the full `/news-announcements` page (not on the homepage preview).
4. Click **Publish** (or **Save** then **Publish**, depending on your CMS settings). This commits directly to `main` and the site rebuilds automatically.

To edit or delete an existing post, open it from the **News & Announcements** list, make your changes (or use the CMS's delete option), and publish.

## Option B — direct markdown edit

Add a new file to `src/content/news/`, named `YYYY-MM-DD-short-slug.md` (matches the CMS's own naming convention, and keeps posts sorting sensibly in the file browser):

```markdown
---
title: "Fall Cleanup Weekend Recap"
date: 2026-10-12
summary: "Neighbors turned out for our biggest cleanup yet."
---

The full write-up goes here as regular markdown — paragraphs, **bold**,
[links](https://example.com), lists, etc.
```

`coverImage` / `coverImageAlt` are optional — add them if you have a photo:

```yaml
coverImage: "../../assets/news/fall-cleanup.jpg"
coverImageAlt: "Volunteers picking up litter along the entrance road"
```
Place the image file under `src/assets/news/` (matches the CMS's upload location for this collection).

Commit and push to `main` to publish.

## Field reference

| Field | Required | Notes |
|---|---|---|
| `title` | yes | |
| `date` | yes | `YYYY-MM-DD` |
| `summary` | no | Shown only on the homepage preview card |
| `coverImage` | no | Path to an image under `src/assets/news/` |
| `coverImageAlt` | no | Alt text; add whenever `coverImage` is set |
| body (markdown under the frontmatter) | yes | Shown on the full news page |

Schema source of truth: `src/content.config.ts` (`news` collection).
