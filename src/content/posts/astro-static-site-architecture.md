---
title: "Plan an Astro Static Site Architecture That Can Grow"
description: "A tested architecture for Astro content sites with stable routes, clear component boundaries, and deliberate hosting choices."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Astro Guides"
articleType: "pillar"
tags: ["Astro", "Deployment"]
draft: false
seoTitle: "Plan an Astro Static Site Architecture That Can Grow"
seoDescription: "A tested architecture for Astro content sites with stable routes, clear component boundaries, and deliberate hosting choices."
---

Most Astro content sites do not fail because the first version was wrong. They fail around the sixtieth article, when a folder convention that felt obvious at ten posts starts producing duplicate routes, tag pages nobody links to, and build output that no longer matches what the sitemap claims. The architecture decision that matters is not which framework you pick. It is whether routes, content, and configuration each have exactly one owner.

This guide describes the structure used by the sites in this project, why each boundary sits where it does, and which parts break first when the archive grows.

## Decide the rendering mode before the folder tree

Astro supports static output, server output, and per-route hybrid rendering. For a content publication the default should be static, and the reason is inspectability rather than speed. A static build produces files you can open, diff, and archive. When a canonical URL is wrong, you can prove it by reading `dist/blog/slug/index.html` instead of reasoning about a runtime response.

Choose `output: "static"` unless you have a concrete requirement that cannot be precomputed: authenticated pages, per-request personalization, or search that must query a live index. Everything else — category archives, tag pages, related-post lists, reading time, table of contents — can be computed at build time.

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import mdx from "@astrojs/mdx";
import sitemap from "@astrojs/sitemap";

export default defineConfig({
  site: "https://example.com",
  base: "/",
  output: "static",
  trailingSlash: "always",
  integrations: [mdx(), sitemap()]
});
```

`trailingSlash: "always"` is not cosmetic. It decides whether `/blog/post` and `/blog/post/` are the same URL. Pick one form, enforce it in the build, and make every internal link and canonical use it. A site that serves both forms splits its own signals and creates redirect work later.

## Give routes, content, and configuration one owner each

The failure mode in growing Astro sites is logic leaking into page files. A page that reads the filesystem directly, formats its own dates, builds its own canonical string, and filters drafts by hand will drift from every other page that does the same thing slightly differently.

The boundary that holds up:

- `src/pages/` contains route files only. They call helpers and render.
- `src/lib/` contains the rules: sorting, filtering, related posts, slug handling, URL construction.
- `src/content/` contains the schema and the Markdown.
- `src/config/site.ts` contains the single source of truth for the origin, navigation, categories, and policy dates.

With that split, a change to how canonicals are built is one edit in `lib`, not seven edits across page files.

```text
src/
  config/site.ts          # origin, nav, categories, policy dates
  content/
    config.ts             # zod schema for posts
    posts/*.md
  lib/
    content.ts            # sortPosts, isPublished, getRelatedPosts
    urls.ts               # canonical, breadcrumb, archive hrefs
  layouts/
    BaseLayout.astro
    PostLayout.astro
  components/
    Header.astro Footer.astro Seo.astro PostCard.astro
  pages/
    index.astro
    blog/index.astro
    blog/[slug].astro
    category/[category].astro
    tag/[tag].astro
    rss.xml.ts
```

## Make the content collection the only entrance to an article

A post should not be able to enter the build without passing schema validation. That is what the collection definition buys you: title length, description length, a required category drawn from a closed set, and an explicit publication flag.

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

Two details are doing quiet work here. `category: z.enum(siteConfig.categories)` means a typo in frontmatter fails the build instead of creating a one-article archive page. And `articleType` makes editorial intent machine-readable, so a lint step can hold pillar guides to a longer word floor than tutorials without maintaining a second list of slugs.

## Treat the origin as a variable, not a string you paste

Every absolute URL on the site — canonical, sitemap entries, RSS links, Open Graph images — derives from one value. When that value lives in three files, a domain migration becomes a search-and-replace exercise with a guaranteed miss.

Put it in `site.ts`, import it in `astro.config.mjs`, and build URLs through a helper:

```ts
// src/lib/urls.ts
import { siteConfig } from "../config/site";

export function canonical(path: string): string {
  const base = siteConfig.basePath.replace(/\/$/, "");
  const clean = path.startsWith("/") ? path : `/${path}`;
  return `${siteConfig.siteUrl}${base}${clean}`;
}
```

The `basePath` field matters for project sites hosted under a subdirectory, such as `https://user.github.io/repo/`. If you hardcode paths in components, assets and links break the first time the site moves from a subdirectory to a root domain. Keeping the prefix in one place makes that migration a config change.

## Know what breaks first as the archive grows

At 22 articles everything works. The pressure points appear in a predictable order, and each has a different fix.

| Growth stage | First failure | Structural cause | Fix |
| --- | --- | --- | --- |
| 40-60 posts | Tag archives outnumber articles | Every post invents its own tags | Cap the tag vocabulary and reuse it |
| 60-100 posts | Build time climbs past a minute | Image processing and per-page data loads | Cache transforms, limit related-post scans |
| 100-200 posts | Category pages become unreadable | No pagination on archives | Add paginated routes with stable page 1 |
| 200+ posts | Related posts feel random | Tag overlap alone is too weak a signal | Weight by category, then recency, then tags |

The tag problem deserves emphasis because it is self-inflicted and easy to measure. If a 22-article site has 46 tags, 41 of them appear on exactly one article. Each of those becomes an archive page with a single link, which is a thin page by any editorial standard. Counting single-use tags is a one-line check and belongs in the build, not in a quarterly review.

## Choose hosting against the deployment model, not the marketing page

A static Astro site can ship to Cloudflare Pages, GitHub Pages, Netlify, or an object bucket behind a CDN. The differences that actually bite are redirect support, header control, and build-time limits.

- Cloudflare Pages reads a `_redirects` file with status codes and supports `_headers` for cache and security policy.
- GitHub Pages has no first-class redirect file and no custom headers; redirects require meta refresh pages or a proxy in front.
- Object storage gives you full header control but no build pipeline, so CI becomes your responsibility.

If you plan to consolidate URLs — and any site that removes articles eventually does — redirect capability should be a selection criterion, not an afterthought. The mechanics of that file are covered in [deploying an Astro site to Cloudflare Pages](/blog/deploy-astro-to-cloudflare-pages/), and the subdirectory failure mode is covered in [base-path 404s on GitHub Pages](/blog/github-pages-base-path-guide/).

## A build you can inspect

The architecture is only real if the output proves it. After `npm run build`, three checks catch most structural mistakes:

```bash
npm run build
find dist -maxdepth 2 -type d | sort | head -40
grep -c "<loc>" dist/sitemap-0.xml
```

The first listing shows whether archives were generated where you expect. The sitemap count should equal published articles plus intended static pages plus archive pages you actually want indexed. If the number is much larger than your article count, you are probably generating single-use tag pages.

<figure class="evidence-figure"><img src="/images/evidence/astro-static-site-architecture/evidence.png" alt="Terminal output of an Astro production build listing generated routes and redirect rules"><figcaption>Recorded build for this site. The route list is the architecture's contract: every directory shown here is a route the site will serve, and anything absent will 404 regardless of what the sitemap claims.</figcaption></figure>

## Verification

Rebuild from a clean state and confirm four things before accepting an architecture change. First, `npm run build` exits zero with no schema warnings. Second, the generated `dist` tree contains one directory per intended route and no orphan archives. Third, the sitemap URL count matches your inventory of articles, static pages, and deliberate archive pages. Fourth, open one article, one category page, and one tag page in a browser and confirm the canonical tag, breadcrumb trail, and internal links all use the same origin and trailing-slash form.

If any of those disagree, fix the helper rather than the page. A page-level patch hides the inconsistency and guarantees it returns with the next route you add.

## Limitations and recommendation

Static architecture is the right default for a publication whose content changes on an editorial schedule. It is the wrong choice when you need per-user output, real-time search across a large corpus, or content that must reflect database state at request time; retrofitting those onto a static build costs more than starting with server output.

Two recommendations follow from the failure order above. Cap the tag vocabulary before you write the fortieth article, because retrofitting a taxonomy means editing every file and redirecting every retired archive. And keep the URL builder in one module from day one, because the cost of a single source of truth is one file, while the cost of scattered string concatenation is a domain migration you cannot fully verify.

For the next step in this sequence, continue with [building a blog with verifiable technical SEO](/blog/astro-blog-seo-tutorial/) and [validating content with collections](/blog/astro-content-collections-tutorial/).
