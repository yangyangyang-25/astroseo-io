---
title: "Validate Astro Content with Collections Before It Reaches Production"
description: "Use Astro content collections to reject incomplete frontmatter and keep every archive, feed, and article page consistent."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Astro Guides"
articleType: "tutorial"
tags: ["Astro", "Content Workflow"]
draft: false
seoTitle: "Validate Astro Content with Collections Before It Reaches Production"
seoDescription: "Use Astro content collections to reject incomplete frontmatter and keep every archive, feed, and article page consistent."
---

A missing `description` field does not break an Astro build. It produces an article with an empty meta description, which is invisible in local development and only shows up weeks later in a search console report. Content collections exist to turn that class of omission into a build error.

This tutorial sets up a validated post collection, adds a field that carries editorial intent, and verifies that invalid content actually fails the build instead of shipping.

## Prerequisites

- Astro 5 with the content layer enabled
- Posts stored as Markdown or MDX under `src/content/posts/`
- Node 20 or newer

Confirm the current state before changing anything:

```bash
ls src/content/posts | head
cat src/content/config.ts
```

If `src/content/config.ts` does not exist, create it; Astro will pick it up without registration in `astro.config.mjs`.

## Define the schema with closed sets

The schema is the contract. Every field you make required is a build failure waiting for the writer who forgets it, which is the point.

```ts
// src/content/config.ts
import { defineCollection, z } from "astro:content";
import { siteConfig } from "../config/site";

const posts = defineCollection({
  type: "content",
  schema: z.object({
    title: z.string().min(10),
    description: z.string().min(30),
    pubDate: z.coerce.date(),
    modDate: z.coerce.date().optional(),
    author: z.string().min(2),
    category: z.enum(siteConfig.categories),
    articleType: z.enum(["pillar", "tutorial", "troubleshooting"]),
    tags: z.array(z.string().min(2)).min(1),
    draft: z.boolean().default(false),
    seoTitle: z.string().optional(),
    seoDescription: z.string().optional()
  })
});

export const collections = { posts };
```

Four decisions in that block are worth defending.

`z.enum(siteConfig.categories)` closes the category list. A typo becomes a build failure rather than a one-article archive page that nobody notices. It also means adding a category is a deliberate edit to `site.ts`, reviewed like any other structural change.

`z.coerce.date()` accepts both `2026-06-07` and a full timestamp. Frontmatter written by hand and by Obsidian templates will disagree about format; coercion removes that argument.

`z.string().min(30)` on description is a weak quality gate but a real one. It catches the placeholder `TODO` and the accidental empty string, which are the two failures that actually occur.

`articleType` is the field most sites skip. Making it an enum lets a separate audit script apply different word floors to pillars and tutorials without maintaining a list of slugs in two places.

## Add a draft flag that the build respects

A `draft: false` default means an article is published unless it says otherwise. That is the right default for a small site: forgetting to flip a flag should publish, not silently hide.

The filter has to be applied everywhere the collection is read, which is the second half of the job:

```ts
// src/lib/content.ts
import type { CollectionEntry } from "astro:content";

export function isPublished(post: CollectionEntry<"posts">): boolean {
  return post.data.draft !== true;
}

export function sortPosts<T extends { data: { pubDate: Date } }>(posts: T[]): T[] {
  return [...posts].sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf());
}
```

Every page, the RSS route, the sitemap filter, and the related-post helper should call `isPublished`. A draft that leaks into the feed is worse than a draft that leaks into a category page, because feed readers cache it.

## Make schema changes survivable

Adding a required field is a breaking change for every existing file, and the build will tell you about all of them at once. That is unpleasant but correct: the alternative is a field that half the articles have.

The sequence that keeps this manageable is to add the field as optional, backfill it with a script, then tighten it to required in a second commit. The intermediate state builds, so you can verify the backfill before enforcing it.

```bash
# List files missing the field before tightening the schema
for f in src/content/posts/*.md; do
  grep -q "^articleType:" "$f" || echo "missing: $f"
done
```

Removing a field is the reverse problem: the schema stops validating it, but the frontmatter still contains it, which is harmless until someone copies an old file as a template. Clean the frontmatter in the same commit that removes the field from the schema, so the two never diverge.

## Verify that validation actually rejects bad content

A schema you have not tested is a schema you do not know. Break a field on purpose and confirm the build fails.

```bash
cp src/content/posts/astro-mdx-seo-workflow.md /tmp/backup.md
sed -i '' 's/^category: .*/category: "Not A Real Category"/' src/content/posts/astro-mdx-seo-workflow.md
npm run build
```

Expected result: the build exits non-zero and the error names the file and the field. The message is generated by Zod, so it reads like a schema error rather than a friendly editorial note — that is acceptable, because the failure is for you, not for the reader.

Restore the file and rebuild:

```bash
cp /tmp/backup.md src/content/posts/astro-mdx-seo-workflow.md
npm run build
```

If the invalid value built successfully, the collection is not being read through the schema. The usual cause is a file extension mismatch: `.md` files placed in a folder the collection does not cover, or a `type: "content"` collection pointed at a directory that does not exist.

## Check the reference between schema and routes

The schema only helps if routes consume it. A page that reads `post.data.description` without a fallback will render an empty attribute when the field is optional; a page that assumes `modDate` exists will crash on articles that never got one.

Grep for the optional fields before shipping:

```bash
grep -rn "modDate" src/ | head
grep -rn "seoTitle" src/ | head
```

Each hit should either guard the value or provide a fallback. The SEO component, for example, should use `seoTitle ?? title` rather than `seoTitle` alone.

<figure class="evidence-figure"><img src="/images/evidence/astro-content-collections-tutorial/evidence.png" alt="Astro build output showing content collection sync and generated article routes"><figcaption>Recorded build for this site. The content sync step runs before route generation, which is why a schema violation stops the build instead of producing a page with missing metadata.</figcaption></figure>

## Verification

Run the build and confirm the content sync step reports the expected article count. Then open one article and inspect the rendered head: title, description, canonical, and the article's own category link. Finally, confirm the audit script's article count matches the number of published files on disk.

A quick count comparison catches the most common drift:

```bash
ls src/content/posts/*.md | wc -l
grep -c "<loc>" dist/sitemap-0.xml
```

The two numbers will not be equal — the sitemap includes static and archive pages — but the article portion of the sitemap should match the file count exactly.

## Limitations and recommendation

Schema validation checks shape, not truth. It will accept a description that is thirty characters of nonsense, a category that is technically valid but wrong for the article, and a `pubDate` in the future. Those require editorial review.

The recommendation is to keep the schema strict and the field count small. Every optional field is a branch in every consumer, and every required field is a migration for existing content. Six to ten fields covers a technical blog; beyond that, the schema starts encoding presentation decisions that belong in components.

Continue with [generating category, tag, and pagination routes](/blog/astro-dynamic-routes-content/) and [verifying sitemap, RSS, and canonical together](/blog/astro-sitemap-rss-canonical/).
