# Cookbook content

Markdown and YAML for the cookbook site. Every push to `main` triggers a fresh static build.

## Layout and fields

```
cookbooks/<cookbook>/cookbook.yaml
cookbooks/<cookbook>/<guide>/<section>.md
cookbooks/<cookbook>/<guide>/<section>.yaml   (optional, next to the .md)
redirects.yaml
```

Slugs (folder and file names) are lowercase letters and digits separated by single hyphens: `^[a-z0-9]+(-[a-z0-9]+)*$`.

`cookbook.yaml`:
- `title` (required)
- `banner` (URL)
- `avatar` (URL; square icon shown in the sidebar rail, initials are shown when missing)
- `hidden` (boolean, default `false`; a hidden cookbook is built and reachable by direct URL but not listed in the sidebar rail, the sitemap, or the root redirect, and is marked `noindex`)
- `description` (max 300 characters)
- `guides`: list of `{ slug, title }`

Listed guides come first, in the listed order. Guide folders not listed are appended alphabetically.

Section `.yaml` (every field optional):
- `title`
- `order` (integer; lower comes first)
- `description` (max 160 characters)
- `authors` (list of strings)
- `updated` (`YYYY-MM-DD`)
- `draft` (`true` hides the section from the built site)

`redirects.yaml` is a list of `{ from, to }` paths.

Unknown yaml fields are errors. A section yaml needs a matching `.md` next to it.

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

### Add a section

Create `cookbooks/<cookbook>/<guide>/<section>.md`. For a custom title, order, description, authors or date, add `<section>.yaml` beside it.

### Add a guide

Create the folder `cookbooks/<cookbook>/<guide>/` with at least one section, then add `{ slug, title }` to `guides` in `cookbook.yaml` to control its position.

### Rename a slug

Run `git mv` on the folder or the `.md` and its `.yaml`, update `cookbook.yaml` if a guide was renamed, and add `{ from, to }` to `redirects.yaml` so old links keep working.
