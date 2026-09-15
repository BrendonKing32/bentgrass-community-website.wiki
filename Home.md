# Content guides

Step-by-step instructions for adding and managing content on the Bent Grass Neighborhood site. These guides are for content editors — no coding knowledge required for the CMS path.

## The two ways to edit content

Every guide in this wiki covers both options:

**Option A — the content admin (recommended for most people).**
Go to `/admin` on the live site, log in with a GitHub account that has write access to this repo, and use the form UI. Saving creates a commit on `main` directly, which triggers an automatic rebuild and deploy — usually live within a minute or two. No git, no markdown syntax, no local setup needed.

**Option B — edit the markdown files directly.**
Every piece of content is a `.md` file under `src/content/<collection>/` with a frontmatter block (the `---`-fenced metadata at the top) and, for most collections, a markdown body underneath. Copy an existing file as a template, edit it, commit, and push to `main` — same automatic rebuild/deploy as Option A. This is the faster path if you're already comfortable with git, or if you need to do something the CMS form doesn't expose (bulk edits, moving files, etc.).

Both options write to the exact same files — there's no difference in the end result, just how you get there.

## What's a "content collection" vs. what isn't

Most of the site — News, Events, FAQ, Resources, Newsletters, Gallery, and the two district-info pages (WHMD/BGMD) — is driven by **content collections**: folders of markdown files under `src/content/`, validated against a schema in `src/content.config.ts`. Adding, editing, or deleting a file in one of these folders is enough to change what's on the site — no code changes required. Each collection has its own guide in this wiki.

A few pages are **not** content collections and can't be edited through `/admin` at all:
- The homepage, and the "Site Info" pages (Disclaimer, Privacy Policy, Neutrality Policy) are hand-written Astro page files under `src/pages/`. Changing their wording means editing that `.astro` file directly and is a developer task, not a content-editor one.
- The site's navigation menu, footer, and overall layout are likewise code, not content.

## Per-collection guides

| Guide | Covers | Shows up at |
|---|---|---|
| [News & Announcements](News-and-Announcements) | News & Announcements posts | `/news-announcements`, homepage preview |
| [Events & Calendar](Events-and-Calendar) | Calendar events | `/events-calendar` |
| [FAQ](FAQ) | FAQ questions & answers | `/faq` |
| [General Resources](General-Resources) | General Resources links | `/community-resources/general-resources` |
| [Monthly Newsletters](Monthly-Newsletters) | Monthly Newsletter archive entries | `/community-resources/monthly-newsletters` |
| [Community Gallery](Community-Gallery) | Community Gallery photos | `/community-gallery` |
| [District Info Pages](District-Info-Pages) | WHMD / BGMD district info pages | `/community-resources/whmd-information`, `/community-resources/bgmd-information` |

## Things that apply across every collection

- **Changes go live automatically.** Every commit to `main` (whether from the CMS or a manual push) triggers a Cloudflare Workers Build that rebuilds and redeploys the whole site — there's no separate "publish" step beyond saving/committing.
- **Dates** are plain `YYYY-MM-DD` in frontmatter (the CMS's date picker writes this for you).
- **Filenames become permanent IDs.** The filename (minus `.md`) is used as that entry's `id`, which is baked into things like FAQ anchor links (`/faq#faq-<id>`) and the sitewide search index. Renaming a file after it's been live for a while will break any links or bookmarks pointing at the old anchor — prefer leaving old filenames alone once published, even if you'd word the slug differently today.
- **Sitewide search picks up new content automatically** — nothing extra to do. The search index (`/search-index.json`) is rebuilt from the content collections on every deploy.
- Full technical background (schemas, build steps, deployment) lives in the main [README.md](https://github.com/BrendonKing32/bentgrass-community-website/blob/main/README.md) — these guides are the "how do I just add a thing" companion to it.
