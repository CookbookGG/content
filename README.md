# Cookbook content

You can add posts and edit guides from your browser. You don't need to install anything or use a terminal. You need a free GitHub account.

## How it works

Everything on the site is a text file in this repo. You change or add a file, GitHub opens a pull request, and once it's approved the site updates by itself.

- Guides are files in `cookbooks/`.
- Posts (the clips feed) are files in `posts/`.

## Add a post

1. Open the `posts` folder, then your cookbook's folder (for example `fox`).
2. Click **Add file**, then **Create new file**.
3. In the name box, type the file name. Use today's date and a short name:

   ```
   posts/fox/2026-12-08-ledge-dash-tip.md
   ```

   Lowercase letters, numbers and hyphens only. No spaces.

4. Paste this into the file and edit it:

   ```md
   ---
   date: 2026-12-08
   author: yourname
   tags: [neutral, ledge]
   ---
   Dash back to the ledge with your second jump saved.

   https://media.cookbook.gg/your-clip.mp4
   ```

5. Click **Commit changes**, choose **Create a new branch and start a pull request**, then click **Propose changes**.

Things to check:
- The date in the file name must match `date` in the file.
- `author` must exist in `authors.yaml`. If you're new, add yourself there first (see below).
- Tags are lowercase with hyphens: `edge-guard`, not `Edge Guard`.

## Add yourself as an author

Open `authors.yaml`, click the pencil icon, and add your entry in alphabetical order:

```yaml
yourname:
  name: yourname
  links:
    twitter: https://twitter.com/yourname
```

`links` is optional. Don't add Discord IDs or anything private.

## Edit a guide

1. Open the guide in `cookbooks/`, for example `cookbooks/fox/misc/chaingrab.md`.
2. Click the pencil icon.
3. Make your change and click **Commit changes**, then **Propose changes**.

## Add a guide

Create a new file the same way as a post, inside the cookbook folder you want:

```
cookbooks/fox/misc/my-new-guide.md
```

The file name becomes the page address, so this one lives at `/fox/misc/my-new-guide`. To control where it appears in the list, add an `order` number at the top. Lower numbers come first:

```md
---
order: 3
---
## My new guide

Text goes here.
```

## Writing format

The files use Markdown:

```md
## A heading

Normal text with **bold** and *italic*.

- A list item
- Another item

[Link text](https://example.com)
```

## Images and videos

Put the link on its own line with a blank line above and below.

Videos and YouTube links: paste the link by itself.

```md
https://media.cookbook.gg/your-clip.mp4
```

Images:

```md
![what the image shows](https://media.cookbook.gg/your-image.png)
```

Don't use Discord links. They expire.

## Edit a glossary

Each cookbook can have one glossary, the file `cookbooks/<cookbook>/glossary.yaml`. Every time a term from it appears in that cookbook's guides or posts, it becomes a link, and hovering it shows the definition. Open the file, click the pencil icon and add an entry:

```yaml
  - term: SH
    aliases: [short hop]
    definition: Short Hop
```

- Add only jargon that readers may not know. Every mention is linked.
- A definition is one short line of at most 280 characters. Put longer text in `body`.
- Plurals (`SHs`) are matched automatically. Use `caseSensitive: true` for acronyms that are also normal words, like `AI`.
- To stop terms being linked on one page or post, add `glossaryLinks: false` to its frontmatter.

The full list of fields is in [REFERENCE.md](REFERENCE.md#glossary).

## Edit resources

Each cookbook can list external links in `cookbooks/<cookbook>/resources.yaml`. Open the file, click the pencil icon and add an entry at the end:

```yaml
  - title: Cody Schwab on Patreon
    url: https://www.patreon.com/cw/CodySchwab
    description: Optional short text.
```

- The `url` must start with `https://` and appear only once.
- The `title` is at most 80 characters and the `description` at most 200.

The full list of fields is in [REFERENCE.md](REFERENCE.md#resources).

## After you submit

GitHub runs a check on your pull request. A green check means the files are valid. A red X means something needs fixing. Click **Details** to read the message, fix the file, and commit again.

Someone will review it and merge it. The site updates a few minutes later.

## Technical reference

Folder layout, every field, ordering rules and local development are in [REFERENCE.md](REFERENCE.md).

## Stuck?

Ask in the [Discord](https://discord.gg/JYbF6uY5cW), or open an issue in this repo and describe what you tried.
