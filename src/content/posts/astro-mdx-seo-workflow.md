---
title: "Use MDX in Astro Without Hiding the Content"
description: "Add interactive or reusable MDX elements while preserving readable HTML, metadata, and a reliable static build."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Astro Guides"
articleType: "tutorial"
tags: ["Astro", "Content Workflow"]
draft: false
seoTitle: "Use MDX in Astro Without Hiding the Content"
seoDescription: "Add interactive or reusable MDX elements while preserving readable HTML, metadata, and a reliable static build."
---

MDX is useful for exactly two things: embedding a component that would be tedious to write as HTML, and reusing a component across articles so a fix propagates. It is harmful when it moves the article's substance out of Markdown and into a component, because the text then exists only inside a build artifact.

This tutorial adds MDX to an Astro blog, sets a boundary for what belongs in components, and verifies that the rendered HTML still contains the content a reader and a crawler need.

## Prerequisites

- Astro 5 with the MDX integration installed
- Existing Markdown posts that build successfully

```bash
npx astro add mdx
```

The integration registers `.mdx` in the content collection automatically if the collection's glob covers it. Confirm the extension is picked up before writing any MDX, or you will spend time debugging a file that was never collected.

## Decide what belongs in a component

The test is whether the component's content is about the article or about the presentation.

Belongs in a component: a callout box, a comparison table with a shared style, a code block with a copy button, an evidence figure with a caption convention.

Does not belong: the explanation of what a redirect does, a list of prerequisites, the conclusion. If a reader would want to quote it, it should be prose.

A component that contains an article's argument has three costs. It cannot be edited without a deploy of the component, it does not appear in a Markdown diff during review, and it is invisible to any tool that reads the Markdown source.

## Import components explicitly and keep the article readable

```mdx
---
title: "Verify Redirects After a Deploy"
description: "Check status codes and targets for every consolidated URL before promoting a release."
pubDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "tutorial"
tags: ["Deployment", "Diagnostics"]
---

import Callout from "../../components/Callout.astro";
import EvidenceFigure from "../../components/EvidenceFigure.astro";

A redirect that resolves to a 404 is worse than no redirect at all.

<Callout type="warning">
Check the target, not only the status code.
</Callout>

The rest of the article stays as ordinary Markdown, so the argument remains reviewable.
```

The import block is the only MDX-specific syntax in that example, and it is deliberately small. An article that is 80 percent components is a page component pretending to be content.

## Keep frontmatter identical to Markdown

MDX files in the same collection share the same schema, which is an advantage: no separate validation path, no second set of rules. Confirm it by breaking a field in an `.mdx` file and watching the build fail.

```bash
cp src/content/posts/example.mdx /tmp/example.mdx
sed -i '' 's/^articleType: .*/articleType: "unknown"/' src/content/posts/example.mdx
npm run build
```

If the build succeeds, the collection glob is not covering `.mdx`. The usual cause is a glob like `src/content/posts/*.md` that was written before MDX existed.

## Verify the rendered HTML, not the source

The risk with MDX is that content moves into a component and stops being present in the output in a readable form. The check is to render the page and inspect the HTML.

```bash
npm run build
grep -o "<p>[^<]\{40,\}" dist/blog/verify-redirects/index.html | head -5
```

If the article's key sentences are not in the HTML, something rendered client-side or inside a component that does not output its children. A static site should serve its content as HTML; an MDX component that requires JavaScript to display text is a regression, not a feature.

For components that genuinely need interactivity, keep the text outside the interactive part:

```astro
---
// src/components/Tabs.astro — content stays in the HTML, only visibility is scripted
const { labels } = Astro.props;
---
<div class="tabs" data-tabs>
  {labels.map((label) => (
    <section><h3>{label.title}</h3><div set:html={label.html} /></section>
  ))}
</div>
```

That pattern keeps every panel in the document and uses a small script to toggle classes. The content is indexable, and the page still works with JavaScript disabled.

## Make MDX reviewable in a diff

A Markdown article reviews well because the diff shows sentences being added and removed. An MDX article that imports three components and passes content through props does not: the diff shows a prop change, and the reviewer has to open the component to see what the page now says.

Two habits keep review possible. Pass content as children rather than as a prop, so the text stays in the article file. And avoid building strings by concatenation inside a component, because the resulting sentence never appears in any single file.

```mdx
<!-- Preferred: the sentence lives in the article -->
<Callout type="warning">
  A redirect that resolves to a 404 is worse than no redirect.
</Callout>

<!-- Avoid: the sentence is assembled from props and invisible in review -->
<Callout type="warning" title="Redirect risk" body="A redirect that resolves to a 404 is worse than no redirect." />
```

The second form is not wrong, but it hides the article's text in an attribute, where a Markdown diff and a spell checker will both miss it.

## Watch build time and bundle weight

Every MDX import is a module in the build graph. Ten shared components are fine; a component that imports a charting library pulls that library into the bundle for every article that uses it.

```bash
npm run build
du -sh dist/_astro/*.js | sort -h | tail -5
```

If a single page's JavaScript exceeds a few dozen kilobytes for a content site, the MDX component is probably doing something that belongs in a static image or a precomputed table.

<figure class="evidence-figure"><img src="/images/evidence/astro-mdx-seo-workflow/evidence.png" alt="Astro build output showing MDX content sync and generated article routes"><figcaption>Recorded build for this site. MDX files pass through the same content sync step as Markdown, which is why they share schema validation and appear in the same route list.</figcaption></figure>

## Verification

Build the site and confirm three things. The MDX article appears in the route list alongside Markdown articles. Its rendered HTML contains the article's key sentences, not a placeholder. And the page's JavaScript payload is comparable to a Markdown article's.

Then disable JavaScript in the browser and reload. The article should read completely; only the interactive affordance should be inert.

## Migrate back when the component stops earning its place

Components accumulate. A callout added for one article gets reused, then extended, then depended on. Six months later a page cannot be edited without understanding a component's prop contract.

The migration back to Markdown is mechanical: render the page, copy the resulting HTML structure into the article as plain elements, delete the import. It is worth doing when a component is used once, when its props are all strings, or when the only thing it adds is styling that a CSS class could provide.

## Limitations and recommendation

MDX increases the surface area of a content site. A broken component breaks the build for one article, and a component with a client script adds a runtime dependency to a page that would otherwise be pure HTML. For a site whose value is the writing, that is a real cost.

The recommendation is to use MDX sparingly and to keep the default authoring format Markdown. Add MDX when a specific component earns its place, and require that the component contain no article prose. If you find yourself writing paragraphs inside a `.astro` component, the content has moved to the wrong layer.

Continue with [auditing internal links](/blog/astro-internal-linking-guide/) and [measuring image output](/blog/astro-image-optimization-guide/).
