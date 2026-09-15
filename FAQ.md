# FAQ

FAQ entries appear on `/faq`, grouped into fixed categories, as an accordion (click a question to expand its answer).

## Option A — via the content admin

1. Go to `/admin`, log in, click **FAQ** → **New FAQ**.
2. Fill in:
   - **Question** — required. This is both the entry's title and the accordion summary text.
   - **Category** — required, pick from the dropdown. This determines which section of `/faq` the question appears under. The categories are fixed (see below) — you can't add a new one from the CMS; that requires a code change (see "Adding a new category" below).
   - **Order** — a number controlling position within the category (lower numbers show first). Defaults to `0`; entries with the same order fall back to file order.
   - **Answer** — the markdown body, shown when the question is expanded.
3. Publish.

## Option B — direct markdown edit

Add a file to `src/content/faq/`. Filenames don't need to follow a strict pattern, but the existing convention is `NN-short-slug.md` (a two-digit prefix) purely for readability when browsing the folder — order on the actual page is controlled by the `order` field, not the filename.

```markdown
---
question: "Can I have chickens in Bent Grass?"
category: "Covenants & Property Rules"
order: 40
---

Check the current Bent Grass CC&Rs for livestock/poultry restrictions —
see the [BGMD Information](/community-resources/bgmd-information) page
for links to the recorded covenants.
```

Commit and push to `main`.

## Valid categories

Must match one of these exactly (case-sensitive) — anything else won't show up on the page since `/faq` only renders these nine categories, in this order:

- Getting Started
- Districts & Governance
- Covenants & Property Rules
- Property Use
- Property, Plots & Lot Info
- Home Warranty & Builder Resources
- Improvements
- Safety & Emergencies
- Community

### Adding a new category

This requires a small code change (not something the CMS or a markdown edit alone can do), since the category list is hardcoded in two places to keep them in a fixed display order:
1. Add the new category name to the `categoryOrder` array in `src/pages/faq.astro`.
2. Add the same name to the `category` field's `options` list in `public/admin/config.yml` (so CMS users can select it).

## Field reference

| Field | Required | Notes |
|---|---|---|
| `question` | yes | Also the accordion summary text |
| `category` | yes | Must exactly match one of the fixed categories above |
| `order` | no | Number, default `0`; lower shows first within its category |
| body (markdown) | yes | The answer, shown when expanded |

Schema source of truth: `src/content.config.ts` (`faq` collection).

## Gotcha: renaming a published question's file

Sitewide search and any shared link land on a specific question via `/faq#faq-<filename-without-.md>` (the page auto-opens that question and scrolls to it). Renaming the file after it's been live breaks that specific deep link — the question still shows up fine on `/faq`, it just won't auto-open from an old link/search result anymore.
