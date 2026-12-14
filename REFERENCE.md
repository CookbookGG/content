# Content reference

Markdown and YAML for the cookbook site. Every push to `main` triggers a fresh static build.

## Layout and fields

```
cookbooks/<cookbook>/cookbook.yaml
cookbooks/<cookbook>/glossary.yaml                      (optional glossary, see Glossary)
cookbooks/<cookbook>/resources.yaml                     (optional resources, see Resources)
cookbooks/<cookbook>/<page>.md                          (page at the cookbook root, optional frontmatter)
cookbooks/<cookbook>/<folder>/                          (any directory is a folder)
cookbooks/<cookbook>/<folder>.yaml                      (optional, next to the folder directory)
cookbooks/<cookbook>/<folder>/<page>.md                 (pages and folders nest to any depth, up to 6 levels)
cookbooks/<cookbook>/<folder>/<subfolder>/<page>.md
redirects.yaml
authors.yaml                                             (post authors, see Posts)
posts/<cookbook>/<yyyy-mm-dd>-<slug>.md                 (posts, see Posts)
```

Nesting rules:
- Under `cookbooks/<cookbook>/`, every `.md` file at any depth is a page. Every directory is a folder that contains pages and/or more folders.
- Pages may sit directly at the cookbook root, mixed with folders.
- A page's URL is its path without `.md`: `cookbooks/fox/basics/shine/intro.md` is `/fox/basics/shine/intro`. A folder's URL, for example `/fox/basics/shine`, shows an overview of its contents.
- Nesting is limited to 6 levels below the cookbook (folders plus the page file).
- A folder and a page cannot share a name in the same directory (`shine/` and `shine.md` conflict). The root page names `cookbook`, `glossary` and `resources` are reserved.

Slugs (every folder and file name) are lowercase letters and digits separated by single hyphens: `^[a-z0-9]+(-[a-z0-9]+)*$`.

`cookbook.yaml`:
- `title` (required)
- `banner` (URL)
- `avatar` (URL; square icon shown in the sidebar rail, initials are shown when missing)
- `hidden` (boolean, default `false`; a hidden cookbook is built and reachable by direct URL but not listed in the sidebar rail, the sitemap, or the root redirect, and is marked `noindex`)
- `description` (max 300 characters)
- `guides`: list of `{ slug, title }` that sets the order and titles of the root-level items. Each `slug` is a root folder or a root page. The key keeps its original name so existing files stay valid.

Page frontmatter (an optional `---` block at the top of the page `.md`; every field optional; unknown fields are errors):
- `title`
- `order` (integer; lower comes first)
- `description` (max 160 characters)
- `authors` (list of strings)
- `updated` (`YYYY-MM-DD`)
- `draft` (`true` hides the page from the built site)
- `glossaryLinks` (`false` stops glossary terms from being linked on this page)

```md
---
order: 2
title: Shield pressure
---
Page text starts here.
```

The frontmatter is stripped before the page is rendered. A page without a frontmatter block, or with only one, is valid. Metadata for cookbooks and folders stays in `.yaml` files.

Folder `.yaml` (every field optional, named after the folder and placed next to it, for example `cookbooks/fox/basics.yaml` beside `cookbooks/fox/basics/`):
- `title` (default: the slug in title case)
- `order` (integer; lower comes first)
- `description` (max 160 characters)

Ordering inside any folder (and at the cookbook root):
1. Items listed in `guides` come first, in the listed order (root level only).
2. Then `order` ascending; items without `order` come after items with one.
3. Then folders before pages.
4. Then title alphabetical.

A listed `title` overrides the folder or page title for root-level items. `order` must be unique among siblings that set it.

`redirects.yaml` is a list of `{ from, to }` paths.

Unknown yaml and frontmatter fields are errors. A folder `.yaml` file needs a folder with the same name. A `.yaml` file next to a page `.md` is an error (`legacy-item-yaml`): move its fields into the page frontmatter.

## Media

- Put a media URL on its own line, with a blank line before and after.
- Images (`.gif .png .jpg .jpeg .webp .avif .svg`): `![description](url)`.
- Videos (`.mp4 .webm .mov`): the bare URL. They play muted and looping when scrolled into view.
- YouTube (`youtube.com/watch`, `youtu.be`, `shorts`): the bare URL. The site shows a thumbnail and loads the player only on click. `t=` and `list=` are kept.
- Several URLs on consecutive lines, with no blank line between them, are shown together as one group.
- Any other URL stays a link. Twitter, Twitch and streamable links are not embedded.
- Prefer `media.cookbook.gg`. Discord CDN links expire.
- A media failing to load shows a "Media unavailable" placeholder.
- `gif:` and `vid:` lines are rejected by the validator.

## Posts

Posts are short tagged notes (the clips feed of a cookbook). Guide pages and posts both use frontmatter inside the `.md` file; cookbook and folder metadata uses `.yaml`.

```
posts/<cookbook>/<yyyy-mm-dd>-<slug>.md
authors.yaml
```

File naming:
- One file per post, in `posts/<cookbook>/`. The cookbook needs a `cookbooks/<cookbook>/cookbook.yaml`.
- The name is the UTC day of the post, a hyphen and a slug (`^[a-z0-9]+(-[a-z0-9]+)*$`), for example `2023-07-23-1a9b375.md`. Imported posts use the last 7 hex characters of their legacy id as the slug.
- The day in the file name must equal the day of `date`.

Frontmatter (unknown fields are errors):
- `date` (required): `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SSZ`. It cannot be more than a day in the future.
- `author` (required): a key of `authors.yaml`.
- `tags`: up to 12 unique tags, default none.
- `draft` (boolean): `true` hides the post from the built site.
- `glossaryLinks` (boolean): `false` stops glossary terms from being linked in this post.
- `source` (optional, 1 to 120 characters, plain text): credit for the clip, shown small and muted under the post.

```md
---
date: 2023-07-23T14:30:12Z
author: geoux
tags: [neutral, falco]
---
"At this range Marth can dash forward nair ..." - Arc

https://media.cookbook.gg/60b13c7c3fa4f786fd2eb1d8/64bff36876487479d1a9b375.mp4
```

`authors.yaml` maps an author key (a slug) to a profile:
- `name` (required, 1 to 40 characters)
- `avatar` (optional https URL of a self-hosted image; initials are shown when missing)
- `links` (optional): `twitch`, `twitter`, `youtube`, `website`, each an https URL
- Privacy: never put a Discord id, an admin flag, a user id or a Discord CDN avatar URL here. Remove an author on request.

Tags are lowercase slugs: letters and digits separated by single hyphens (`edge-guard`, not `Edge Guard`). They display as `#edge-guard` and each one gets its own listing page.

Media lines follow the Media rules above: a URL on its own line, with a blank line around it. `gif:` and `vid:` lines are rejected. A post body cannot be empty, and two posts of the same cookbook cannot have the same text.

Order and pagination: posts are listed newest first by `date`, then by file name descending, 20 per page. The landing page of a cookbook with posts is its first page, `/<cookbook>/clips/<n>` the next ones. A cookbook without posts keeps redirecting to its first guide. The root name `clips` is reserved, so no root guide folder or page can be named `clips`.

Add a post:
1. Add the author to `authors.yaml` if they are new.
2. Create `posts/<cookbook>/<yyyy-mm-dd>-<slug>.md` with the frontmatter above and the body.
3. Run the validator (see Local development) before pushing.

## Glossary

A cookbook can have one glossary: `cookbooks/<cookbook>/glossary.yaml`, next to `cookbook.yaml`. It becomes the page `/<cookbook>/glossary`, and every occurrence of a term in that cookbook's guides and posts becomes a link to its entry. Hovering or focusing a link, or tapping it once on a touch screen, shows the definition. The root names `glossary` (folder or page) are reserved. Cookbooks without a `glossary.yaml` have no glossary page.

```yaml
intro: Keeping a list of definitions for things I say in the guide.
terms:
  - term: SH
    definition: Short Hop
  - term: Wiggle
    definition: You remain in a tumble animation even after exiting hitstun.
    body: |
      Longer text, shown only on the glossary page.
    see: [basics/how-to-land]
  - term: AI
    definition: Aerial Interrupt
    caseSensitive: true
```

Top-level fields (unknown fields are errors):
- `intro` (optional, 1 to 600 characters, markdown): shown above the list on the glossary page.
- `terms` (required, at least one entry).

Fields of each entry:
- `term` (required, 1 to 60 characters): the display name and the main form that is matched.
- `aliases` (optional, up to 12 unique strings): other spellings and abbreviations. Irregular plurals go here.
- `definition` (required, 1 to 280 characters, inline markdown): shown in the tooltip and as the first line on the glossary page. It must be one inline paragraph: no line breaks, no leading list, heading, quote or table marker, and not a bare URL.
- `body` (optional, markdown): longer text shown only on the glossary page.
- `see` (optional, up to 6): pages or folders of the same cookbook, written like `basics/how-to-land`. They show as "see also" links.
- `slug` (optional, lowercase slug): the anchor of the entry. It defaults to the slugified `term`. Set it when a term is renamed, so old links keep working. Anchors must be unique in the cookbook and cannot start with `letter-`.
- `caseSensitive` (boolean, default `false`): only match the exact spelling of the term and its aliases. Use it for acronyms that are ordinary words in lowercase (`AI`, `IG`, `NIL`).
- `link` (boolean, default `true`): `false` keeps the entry on the glossary page but never links it in the text.

Matching rules:
- Whole words only, ignoring case unless `caseSensitive` is set. The longest form wins (`short hop` before `hop`).
- Plurals are generated for the term and for every alias: `es` after a word ending in s, x, z, ch or sh, otherwise `s`.
- Every form (term, alias or generated plural) belongs to exactly one entry in a cookbook, ignoring case. The validator reports duplicates.
- Every occurrence is linked, in guide pages and posts. Text inside headings, links, code, media blocks, captions and image alt text is never linked.
- A term is never linked on the glossary page itself.
- Root-relative links (`/fox/basics/shine`) in `intro`, `definition` and `body`, and every `see` entry, must point to an existing cookbook, folder, page or glossary.

Opt-outs: `glossaryLinks: false` in the frontmatter of a page or post, and `link: false` on a term.

Guidelines: add cookbook jargon only (abbreviations and techniques), because every mention is linked. Keep definitions short, put the long explanation in `body`, and use `link: false` for common words that still deserve an entry. Terms that only make sense inside one page belong on that page, not in the glossary.

## Resources

A cookbook can list curated external links in `cookbooks/<cookbook>/resources.yaml`, next to `cookbook.yaml`. It becomes the page `/<cookbook>/resources` and a Resources tab in the cookbook sidebar. The root names `resources` (folder or page) are reserved. Cookbooks without a `resources.yaml` have no resources page.

```yaml
resources:
  - title: Cody Schwab on Patreon
    url: https://www.patreon.com/cw/CodySchwab
    description: Optional short text.
```

- `resources` (required, 1 to 50 entries): listed in file order.
- `title` (required, 1 to 80 characters).
- `url` (required): must start with `https://`. Each url may appear only once per file.
- `description` (optional, 1 to 200 characters): plain text shown under the title.

Adding a resource is one new entry of two or three lines.

## Local development

1. Clone this repo to `~/content`:
   ```
   git clone git@github.com:CookbookGG/content.git ~/content
   ```
2. Clone the web repo and run it against your clone:
   ```
   CONTENT_DIR=~/content pnpm dev
   ```
   Or put `CONTENT_DIR=~/content` in web's `.env.local` and run `pnpm dev`.
3. Edit `.md` and `.yaml` files and watch the browser reload. Validation errors show in the error overlay and clear once fixed.
4. Before pushing, validate (needs Node 22 and git):
   ```
   npx --yes github:CookbookGG/content-tools#v1 validate ~/content
   ```

### Add a page

Create `cookbooks/<cookbook>/<folders...>/<page>.md`, or `cookbooks/<cookbook>/<page>.md` for a root page. For a custom title, order, description, authors or date, add frontmatter at the top of the page.

### Add a folder

Create the directory `cookbooks/<cookbook>/<folder>/` (nest further as needed) with at least one page. For a custom title, order or description, add `<folder>.yaml` next to the directory. To control a root-level position, add `{ slug, title }` to `guides` in `cookbook.yaml`.

### Rename a slug

Run `git mv` on the folder (and its `.yaml`) or the `.md`, update `cookbook.yaml` if a listed root item was renamed, and add `{ from, to }` to `redirects.yaml` so old links keep working.
