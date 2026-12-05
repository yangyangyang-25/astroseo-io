---
title: "Publish from Obsidian to Astro Without Copying Private Notes"
description: "A controlled Markdown workflow that maps note properties into Astro frontmatter, validates output, and keeps private vault content outside the repository."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Content Workflow"
articleType: "tutorial"
tags: ["Content Workflow", "Astro"]
draft: false
seoTitle: "Publish from Obsidian to Astro Without Copying Private Notes"
seoDescription: "A controlled Markdown workflow that maps note properties into Astro frontmatter, validates output, and keeps private vault content outside the repository."
---

Writing in Obsidian and publishing to Astro is attractive because both use Markdown. The attraction fades the first time a private note, a personal to-do, or a screenshot of an internal dashboard ends up in a public repository because the export step copied a folder rather than a note.

The workflow that holds up treats the vault as the writing environment and the repository as a publishing target, with an explicit transformation between them. Only files that pass a publication check cross the boundary.

## Prerequisites

- An Obsidian vault with notes using properties
- An Astro repository with a post collection
- A script runner (Node or Python) and a shell

## Map properties to frontmatter deliberately

Obsidian properties and Astro frontmatter look similar and are not the same. Obsidian stores dates as `YYYY-MM-DD` strings, allows list properties, and does not validate anything. Astro's schema coerces dates, requires specific keys, and fails the build on a type mismatch.

Define the mapping once:

| Obsidian property | Astro field | Transform |
| --- | --- | --- |
| `title` | `title` | none |
| `summary` | `description` | none, length-checked |
| `created` | `pubDate` | parse as date |
| `updated` | `modDate` | parse as date, optional |
| `category` | `category` | must match the enum |
| `tags` | `tags` | split, lowercase, filter |
| `status` | `draft` | `published` becomes `false`, everything else `true` |

The `status` mapping is the publication gate. A note without `status: published` should never be copied, regardless of where it sits in the vault.

## Select files by property, not by folder

Copying a folder is the mistake that leaks private material. Selecting by property is the fix: the script reads every note, checks its frontmatter, and exports only the ones explicitly marked.

```js
// scripts/export-from-vault.mjs
import { readdir, readFile, writeFile, mkdir } from "node:fs/promises";
import path from "node:path";

const VAULT = process.env.VAULT_PATH;
const OUT = "src/content/posts";

const files = (await readdir(VAULT)).filter((f) => f.endsWith(".md"));
let exported = 0;

for (const file of files) {
  const raw = await readFile(path.join(VAULT, file), "utf8");
  const match = raw.match(/^---\n([\s\S]*?)\n---\n([\s\S]*)$/);
  if (!match) continue;
  const [, frontmatter, body] = match;
  if (!/^status:\s*published$/m.test(frontmatter)) continue;

  const slug = file.replace(/\.md$/, "");
  await mkdir(OUT, { recursive: true });
  await writeFile(path.join(OUT, `${slug}.md`), `---\n${mapFields(frontmatter)}\n---\n${body}`);
  exported += 1;
}

console.log(`exported ${exported} of ${files.length} notes`);
```

The count line matters more than it looks. If a vault with forty notes exports thirty-eight, two notes lost their publication flag and should be checked before the commit.

## Strip what should not be published

Obsidian-specific syntax has no meaning in Astro and sometimes leaks information. Three categories need handling.

Embedded notes (`![[Note Name]]`) must be resolved or removed; Astro will render them as literal text. Block references (`^block-id`) and internal links (`[[Note]]`) need conversion to plain text or to a published URL. And any `> [!private]` callout or note tagged `#private` should abort the export for that file rather than being stripped silently.

```js
const PRIVATE = /#private\b|\[!private\]/i;
if (PRIVATE.test(body)) {
  console.warn(`skipped private content: ${file}`);
  continue;
}
```

Failing loudly is the right behaviour here. A note that mentions a private tag is a note whose author was thinking about boundaries; exporting it with the tag removed defeats that intent.

## Keep images out of the vault path

Obsidian image links often point at vault-relative paths like `![[screenshot.png]]`, which resolve to an attachment folder that is not in the repository. Two options work: copy referenced images into `src/assets/` during export and rewrite the links, or keep published images in a dedicated folder that both the vault and the repository can read.

The first is more robust because the repository remains self-contained. The second is easier and breaks the moment someone moves the vault.

Whichever you choose, verify that no exported Markdown contains a link to a path outside the repository:

```bash
grep -rn "!\[\[" src/content/posts/ || echo "no wiki embeds"
grep -rn "file://" src/content/posts/ || echo "no absolute file links"
```

## Make the export idempotent

Running the export twice should produce the same files, not duplicates. That requires a stable slug rule and a decision about overwrites.

Deriving the slug from the filename is stable and readable. Overwriting on every run is correct for a one-way pipeline: the vault is the source of truth, and manual edits in the repository will be lost. If you need to edit in the repository, the pipeline is bidirectional and needs conflict handling — a much larger problem than this tutorial solves.

State the direction explicitly in the script's header comment, so the next person does not assume the opposite.

## Decide when the export runs

An export that runs manually will be forgotten, and an export that runs on every commit will import half-finished notes. The workable middle is to run it as an explicit step before a publishing session, and to commit the exported files separately from the vault changes.

Keeping the vault outside the repository is what makes this clean. If the vault lives inside the repo, a single `git add .` will commit private notes regardless of how careful the export script is. Put the vault path in an environment variable, not in a committed config file.

## Verify before committing

The export step is where a mistake becomes public. Three checks before the commit:

```bash
git status --short src/content/posts | wc -l
npm run audit:content
grep -rn "TODO\|FIXME\|draft:" src/content/posts | head
```

The first shows how many files changed; an unexpected number means the selection rule is wrong. The second runs the content audit, which will fail on missing fields or short bodies. The third catches notes that were exported with unfinished markers still in place.

<figure class="evidence-figure"><img src="/images/evidence/obsidian-to-astro-workflow/evidence.png" alt="Astro build output after importing Markdown posts from an Obsidian vault"><figcaption>Recorded build for this site. The build runs after the export, so schema violations introduced by the property mapping fail here rather than in production.</figcaption></figure>

## Verification

Run the export against a vault containing at least one unpublished note and one note tagged private. Confirm the exported count excludes both, and that `git status` shows only the expected files. Then build the site and confirm the new articles appear in the route list and in the feed.

Finally, open one exported article and check that its frontmatter contains every field the schema requires, with dates parsed rather than quoted as strings.

## Limitations and recommendation

This pipeline is one-directional by design. It does not support editing in the repository and syncing back, and it does not preserve Obsidian's graph or backlink structure beyond what you convert explicitly.

The recommendation is to keep the vault as a writing surface and treat the repository as the published artifact, with the export script as the only bridge. If you find yourself editing published articles directly in the repository, either accept that the vault copy is now stale, or stop exporting that file and manage it manually.

Continue with [turning a keyword into an evidence-ready brief](/blog/keyword-to-article-brief-workflow/) and [auditing Markdown links before deployment](/blog/markdown-link-audit-workflow/).
