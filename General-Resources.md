# General Resources

Resource links appear on `/community-resources/general-resources`, grouped into fixed categories as link-out cards.

## Option A — via the content admin

1. Go to `/admin`, log in, click **General Resources** → **New General Resources**.
2. Fill in:
   - **Title** — required. The card's heading/link text.
   - **URL** — required. The external (or internal) link the card points to; opens in a new tab.
   - **Category** — required, pick from the dropdown (fixed list, see below).
   - **Order** — number controlling position within the category (lower first). Defaults to `0`.
   - **Description** — optional markdown body, shown under the title on the card.
3. Publish.

## Option B — direct markdown edit

Add a file to `src/content/resources/`:

```markdown
---
title: "El Paso County Office of Emergency Management"
url: "https://elpasoco.com/oem/"
category: "emergency-weather"
order: 10
---

County-level alerts, evacuation info, and emergency preparedness resources.
```

Description/body is optional — you can omit it entirely for a link-only card:

```markdown
---
title: "Falcon Fire Protection District"
url: "https://falconfire.com/"
category: "safety"
order: 20
---
```

Commit and push to `main`.

## Valid categories

The `category` value must be exactly one of these (case-sensitive, note these are the internal values, not the CMS dropdown's display labels):

| Value | Shown as |
|---|---|
| `emergency-weather` | Emergency & Weather |
| `safety` | Safety |
| `local-government` | Local Government |
| `community-social` | Community & Social |

Adding a new category requires a code change in two places (`categories` array in `src/pages/community-resources/general-resources.astro`, and the `category` field's `options` in `public/admin/config.yml`), same as FAQ categories — see [FAQ](FAQ#adding-a-new-category) for the pattern.

## Field reference

| Field | Required | Notes |
|---|---|---|
| `title` | yes | |
| `url` | yes | Must be a valid URL |
| `category` | yes | One of the four values above |
| `order` | no | Number, default `0` |
| body (markdown) | no | Short description shown on the card |

Schema source of truth: `src/content.config.ts` (`resources` collection).

## Gotcha: renaming a published resource's file

Sitewide search links to a specific card via `/community-resources/general-resources#resource-<filename-without-.md>`. Renaming the file after it's live breaks that specific deep link (the card itself still appears on the page fine).
