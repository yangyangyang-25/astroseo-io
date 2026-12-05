---
title: "Use an Astro Blog Post Template Without Producing Template Content"
description: "A reusable Astro article framework for metadata, evidence, code, callouts, tables, resources, author context, and editorial review."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Templates"
articleType: "pillar"
tags: ["Astro", "Content Workflow"]
draft: false
seoTitle: "Use an Astro Blog Post Template Without Producing Template Content"
seoDescription: "A reusable Astro article framework for metadata, evidence, code, callouts, tables, resources, author context, and editorial review."
---

A template is supposed to remove repetitive decisions. In practice, most content templates remove the decisions that make an article worth reading: they fix the section order, suggest the phrasing, and leave a writer filling slots. The result passes structural review and reads like every other page on the site.

The distinction that matters is between a structural template and a rhetorical one. A structural template defines where metadata lives, how evidence is marked up, and what a reviewer must be able to find. A rhetorical template defines what you say. The first is reusable; the second is the thing that makes content indistinguishable.

This guide describes the structural parts worth keeping in an Astro blog, and the specific traps that turn them into boilerplate.

## Separate the post's furniture from its argument

Every article on this site has the same furniture: a title, a description, an author, a date, a category, a type, and a set of tags. That furniture belongs in frontmatter and in a layout component, not in the prose.

The argument — the sequence of claims, examples, and conclusions — belongs to the writer and should not be templated. When a template prescribes "Introduction, Why It Matters, Implementation, Conclusion," it has started writing the argument.

```yaml
---
title: "Deploy and Verify an Astro Site on Cloudflare Pages"
description: "Build, deploy, preview, redirect, cache, and verify an Astro static site on Cloudflare Pages."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "pillar"
tags: ["Cloudflare Pages", "Deployment"]
draft: false
seoTitle: "Deploy and Verify an Astro Site on Cloudflare Pages"
seoDescription: "Build, deploy, preview, redirect, cache, and verify an Astro static site on Cloudflare Pages."
---
```

Two fields do more work than they look like they do. `articleType` carries an editorial contract — a pillar must cover a topic end to end, a troubleshooting page must open with a symptom — which a linter can enforce. `modDate` gives you an honest change history, which matters when a page makes a claim about a platform that changes.

## Keep exactly two sections mandatory, and choose them for reviewability

The audit rule on these sites requires `## Verification` and `## Limitations and recommendation`. Neither is decorative. The first forces the writer to state how a reader can confirm the result. The second forces a stated boundary, which is the section most likely to be missing from a draft that only wants to sound confident.

Everything else should be free. A tutorial might need Prerequisites and Rollback. A comparison might need a decision table. A troubleshooting page might need a symptom matrix. Prescribing all of those for every article is how you get sections that exist but say nothing.

The test for whether a section belongs in the mandatory set: would its absence be a factual defect, or merely a stylistic preference? Verification and limitations are the former. "Why this matters" is the latter, and it is also the section that most often gets filled with a sentence that could apply to any article on any site.

## Mark up evidence so it can be checked later

Evidence needs a consistent shape because a reader has to be able to tell it apart from illustration. On this site, evidence is a figure with an image, alt text that describes the artifact, and a caption that states when it was captured and what it proves.

```html
<figure class="evidence-figure">
  <img src="/images/evidence/deploy-astro-to-cloudflare-pages/evidence.png"
       alt="Terminal output of an Astro production build followed by generated redirect rules">
  <figcaption>Recorded build and redirect output. The build log confirms every route was generated; the redirect listing confirms the rules uploaded with the artifact.</figcaption>
</figure>
```

The caption is doing the real work. "Screenshot of the build" is not a caption; it is a label. A caption says what the artifact demonstrates and under what conditions, so a reader can decide whether their situation matches.

Store the source material next to the image. Each evidence directory here keeps `source.txt` with the exact command and `result.txt` with the captured output, so the image can be regenerated and the claim re-tested after a dependency upgrade.

## Use code blocks to show the smallest complete example

The most common template failure in technical writing is the fragment. A code block that shows three lines of a configuration file, without the surrounding context, teaches nothing and cannot be copied.

The rule that works: every code block should be complete enough to run or paste, and short enough to read in one screen. If it cannot satisfy both, split it into a minimal working version and a full-file listing in an appendix-style section.

```bash
# Run from the repository root, Node 22
npm run build && sed -n '1,40p' dist/_redirects
```

The comment above the command is part of the example. It states the working directory and the runtime, which are the two facts that make a failing command reproducible.

## Let tables carry decisions, not lists

Tables are overused for enumerations and underused for decisions. A table of six features with checkmarks communicates less than a paragraph. A table that maps a symptom to a cause to a fix is worth more than the prose around it.

| Symptom | Likely cause | Check |
| --- | --- | --- |
| Every article 404s after deploy | Base path mismatch | Compare `site` and `base` with the served path |
| Old URLs still resolve to old content | Stale deployment or missing redirect | Check deployment commit, then `_redirects` |
| Canonical points at preview host | Origin hardcoded at build time | Search the build output for the preview hostname |

If a table's rows could be reordered without changing the meaning, it is a list and probably belongs as bullets.

## Author context should be factual and short

An author box exists to answer "who wrote this and why should I trust it." It should state a name, a scope, and a testing policy. It should not invent credentials.

The About page on these sites states that tutorials are tested where practical and updated when material changes. That is a claim the evidence directories can support. It is deliberately narrower than "expert-reviewed" or "industry-leading," because those claims require proof that does not exist.

## The review checklist that catches template residue

Boilerplate is easier to detect than to avoid. Five checks catch most of it:

1. Search for sentences that name the slug or the title inside the prose. A sentence that only makes sense for this one article is fine; a sentence that substitutes the slug into a fixed frame is not.
2. Search for "this article will" and "in this guide we." Both usually introduce a summary of the outline rather than content.
3. Check that no two articles share a concluding paragraph structure. If they do, the conclusion is a template, not a conclusion.
4. Confirm every section has at least one specific noun — a command, a file, a status code, a number.
5. Read the first two paragraphs and ask whether they could open a different article on the same site. If yes, they are not doing their job.

A grep for repeated sentences across the corpus is a cheap version of check three:

```bash
grep -h "^[A-Z]" src/content/posts/*.md | sort | uniq -c | sort -rn | head -20
```

Lines that appear more than once across articles are the ones to rewrite.

<figure class="evidence-figure"><img src="/images/evidence/astro-blog-post-template/evidence.png" alt="Astro build output for a blog post template with generated article and archive routes"><figcaption>Recorded build for this template. The route list shows that the template's structure produces article pages, archives, and feeds from one content collection, which is what makes a structural template reusable.</figcaption></figure>

## Verification

After applying the template to a new article, run the content audit and read the result rather than skimming it. The audit checks required sections, internal links, evidence presence, alt text, and banned phrases. Then read the article's first two paragraphs and its conclusion aloud. If either could be swapped with another article's, the template has leaked into the prose.

Finally, confirm the rendered page: the evidence figure displays with its caption, code blocks are horizontally scrollable on a narrow viewport, and the table does not overflow.

## Limitations and recommendation

A structural template will not make a weak argument strong. It also will not catch factual errors, and it can create false confidence: a page that passes every structural check can still be wrong about how a platform behaves.

The recommendation is to keep the template small and enforce it with automation rather than with documentation. Every rule in a style guide that is not checked by a script decays within two months. Two mandatory sections, an evidence convention, and a banned-phrase list are enough; more rules produce compliance without improving the writing.

Continue with [planning an architecture that can grow](/blog/astro-static-site-architecture/) and [turning a keyword into an evidence-ready brief](/blog/keyword-to-article-brief-workflow/).
