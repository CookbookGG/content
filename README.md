# Cookbook content

Markdown and YAML for the cookbook site. Every push to `main` triggers a fresh static build.

## Layout and fields

```
cookbooks/<cookbook>/cookbook.yaml
cookbooks/<cookbook>/<page>.md                          (page at the cookbook root)
cookbooks/<cookbook>/<page>.yaml                        (optional, next to the .md)
cookbooks/<cookbook>/<folder>/                          (any directory is a folder)
cookbooks/<cookbook>/<folder>.yaml                      (optional, next to the folder directory)
cookbooks/<cookbook>/<folder>/<page>.md                 (pages and folders nest to any depth, up to 6 levels)
cookbooks/<cookbook>/<folder>/<subfolder>/<page>.md
redirects.yaml
```

Nesting rules:
- Under `cookbooks/<cookbook>/`, every `.md` file at any depth is a page. Every directory is a folder that contains pages and/or more folders.
- Pages may sit directly at the cookbook root, mixed with folders.
- A page's URL is its path without `.md`: `cookbooks/fox/basics/shine/intro.md` is `/fox/basics/shine/intro`. A folder's URL, for example `/fox/basics/shine`, shows an overview of its contents.
- Nesting is limited to 6 levels below the cookbook (folders plus the page file).
- A folder and a page cannot share a name in the same directory (`shine/` and `shine.md` conflict). The root page name `cookbook` is reserved.

Slugs (every folder and file name) are lowercase letters and digits separated by single hyphens: `^[a-z0-9]+(-[a-z0-9]+)*$`.

`cookbook.yaml`:
- `title` (required)
- `banner` (URL)
- `avatar` (URL; square icon shown in the sidebar rail, initials are shown when missing)
- `hidden` (boolean, default `false`; a hidden cookbook is built and reachable by direct URL but not listed in the sidebar rail, the sitemap, or the root redirect, and is marked `noindex`)
- `description` (max 300 characters)
- `guides`: list of `{ slug, title }` that sets the order and titles of the root-level items. Each `slug` is a root folder or a root page. The key keeps its original name so existing files stay valid.

Page `.yaml` (every field optional):
- `title`
- `order` (integer; lower comes first)
- `description` (max 160 characters)
- `authors` (list of strings)
- `updated` (`YYYY-MM-DD`)
- `draft` (`true` hides the page from the built site)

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

Unknown yaml fields are errors. A `.yaml` file needs a sibling `.md` page or a folder with the same name.

## Media

- Put a media URL on its own line, with a blank line before and after.
- Images (`.gif .png .jpg .jpeg .webp .avif .svg`): `![description](url)`.
- Videos (`.mp4 .webm .mov`): the bare URL. They play muted and looping when scrolled into view.
- YouTube (`youtube.com/watch`, `youtu.be`, `shorts`): the bare URL. The site shows a thumbnail and loads the player only on click. `t=` and `list=` are kept.
- Several URLs on consecutive lines, with no blank line between them, are shown together as one group.
- Any other URL stays a link. Twitter, Twitch and streamable links are not embedded.
- Prefer `media.cookbook.gg`. Discord CDN links expire.
- A media failing to load shows a "Media unavailable" placeholder.
- `gif:`, `vid:` and `tweet:` lines are rejected by the validator.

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

Create `cookbooks/<cookbook>/<folders...>/<page>.md`, or `cookbooks/<cookbook>/<page>.md` for a root page. For a custom title, order, description, authors or date, add `<page>.yaml` beside it.

### Add a folder

Create the directory `cookbooks/<cookbook>/<folder>/` (nest further as needed) with at least one page. For a custom title, order or description, add `<folder>.yaml` next to the directory. To control a root-level position, add `{ slug, title }` to `guides` in `cookbook.yaml`.

### Rename a slug

Run `git mv` on the folder or the `.md` and its `.yaml`, update `cookbook.yaml` if a listed root item was renamed, and add `{ from, to }` to `redirects.yaml` so old links keep working.
