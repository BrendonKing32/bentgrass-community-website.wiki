# Community Gallery

Photos appear on `/community-gallery`, grouped into four fixed categories. As of this writing the gallery is empty — this collection exists but has no entries yet.

## Option A — via the content admin

1. Go to `/admin`, log in, click **Community Gallery** → **New Community Gallery**.
2. Fill in:
   - **Title / Caption** — required. Shown under the photo.
   - **Photo** — required. Upload the image; it's optimized automatically.
   - **Category** — required, pick from the dropdown (fixed list, see below).
   - **Date** — optional.
   - **Photo Credit** — optional, e.g. a neighbor's name if they took the photo.
3. Publish.

## Option B — direct markdown edit

Add a file to `src/content/gallery/`, and place the image under `src/assets/gallery/`:

```markdown
---
title: "Sunset over the pond"
image: "../../assets/gallery/pond-sunset.jpg"
category: "weather"
date: 2026-09-01
credit: "Jane D."
---
```

Commit and push to `main`.

## Valid categories

The `category` value must be exactly one of these (internal values, not the CMS dropdown's display labels):

| Value | Shown as |
|---|---|
| `events` | Local Events |
| `critters` | Local Critters |
| `weather` | Local Weather |
| `neighborhood` | Neighborhood |

Adding a new category requires a small code change (the `categories` array in `src/pages/community-gallery.astro` and the `category` field's `options` in `public/admin/config.yml`) — same pattern as [FAQ categories](FAQ#adding-a-new-category).

## Field reference

| Field | Required | Notes |
|---|---|---|
| `title` | yes | Shown as the photo's caption |
| `image` | yes | Path under `src/assets/gallery/` |
| `category` | yes | One of the four values above |
| `date` | no | |
| `credit` | no | |

There's no markdown body for this collection — no "Details" section, just the photo and its metadata.

Schema source of truth: `src/content.config.ts` (`gallery` collection).
