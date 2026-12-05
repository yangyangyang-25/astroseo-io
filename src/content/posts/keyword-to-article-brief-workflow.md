---
title: "Turn a Keyword into an Evidence-Ready Article Brief"
description: "Qualify search intent, define a distinct outcome, plan proof, and reject keywords that would produce another shallow page."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Content Workflow"
articleType: "pillar"
tags: ["Content Workflow", "Technical SEO"]
draft: false
seoTitle: "Turn a Keyword into an Evidence-Ready Article Brief"
seoDescription: "Qualify search intent, define a distinct outcome, plan proof, and reject keywords that would produce another shallow page."
---

A keyword list is not a content plan. The same phrase can justify a tutorial, a comparison, a troubleshooting page, or nothing at all, and the difference is not in the phrase — it is in whether you can produce something the existing results do not already contain.

The brief is where that decision gets made. A good brief answers four questions before drafting starts: who is stuck, what will they be able to do afterward, what evidence proves the claim, and what will this page say that the current top results do not.

## Qualify intent before writing a single heading

Search intent for technical queries usually falls into one of four shapes, and each demands a different document.

| Intent shape | Reader state | Document that fits | Wrong document |
| --- | --- | --- | --- |
| Task | Knows the goal, needs steps | Tutorial with commands and expected output | Conceptual overview |
| Diagnosis | Something is broken, cause unknown | Symptom table, decision tree, fixes | Feature announcement |
| Comparison | Choosing between options | Trade-off table with a recommendation | Tutorial for one option |
| Reference | Needs an exact value or signature | Precise table, minimal prose | Long narrative |

Misclassifying intent is the most expensive content mistake because it cannot be fixed by editing. A diagnosis query answered with a tutorial produces a page that ranks briefly on the keyword and then loses position when readers bounce back to the results.

Check the current results before deciding. If the top five are all step-by-step guides, a conceptual essay will not satisfy the query regardless of quality. If the top five are thin listicles, a genuine tutorial has room.

## Define the outcome as a state change

"We'll explain X" is not an outcome. An outcome is a before-and-after: the reader arrives with a specific broken state and leaves with a verified working state, or arrives undecided and leaves with a defensible choice.

Write it as a single sentence with a testable end condition:

> After this page, the reader can deploy an Astro build to Cloudflare Pages and prove the served commit, redirect behavior, and canonical origin match the intended release.

That sentence dictates the structure. It needs a build step, a deploy step, and a verification step. It does not need a history of static hosting or a comparison of six providers.

If you cannot write the sentence, the article is not ready to brief. That is a useful failure: it costs ten minutes instead of a wasted draft.

## Plan the evidence before the outline

Evidence is what separates a page from a paraphrase of documentation. For technical content it takes a small number of reliable forms: a command and its real output, a configuration file with the relevant lines, a screenshot of a dashboard state, or a measurement with its conditions stated.

Decide which form proves the central claim, and decide it now. If the claim is "this configuration removes the base-path 404," the evidence is a request against the broken URL and the same request after the fix. If the claim is "this image pipeline reduces transfer size," the evidence is a before-and-after file size with the same source image.

Plan the capture as part of the work:

- The exact command to run, including the working directory and the runtime version.
- The output to keep, trimmed to the lines that carry the claim.
- The conditions that make the result reproducible, such as cache state or viewport width.

An article that promises evidence and delivers a decorative screenshot is worse than one that makes a smaller claim honestly. The claim should shrink to match the proof, not the other way around.

## Map the internal links as part of the brief

Internal links are structural, not decorative. Each new article should have at least two outgoing links to related retained pages and, ideally, one incoming link from an existing page that covers the parent topic.

Do this in the brief because retrofitting links produces a list of keyword anchors appended to the conclusion. Useful links appear mid-argument, where a reader actually needs the adjacent concept.

A simple mapping table is enough:

| Link direction | Target | Why the reader needs it there |
| --- | --- | --- |
| Out | Deploy to Cloudflare Pages | The verification step assumes a deploy exists |
| Out | Base-path 404 diagnosis | The reader may be on a subdirectory host |
| In | Static site architecture | The parent guide should point here from its hosting section |

If a planned article has no valid inbound target, it probably duplicates an existing page. That is a signal to merge rather than publish.

## Reject keywords that cannot support a distinct page

Some keywords should not become articles. The most common reasons:

- **The intent is already fully covered** by a page you own. Another page splits the signal and creates cannibalization.
- **The query is a variant** of an existing phrase with no distinct reader need. "Astro sitemap" and "Astro sitemap.xml" are the same page.
- **You cannot produce evidence.** If the topic requires measurements or account access you do not have, the honest options are a shorter page with a smaller claim or no page.
- **The topic is a single fact.** A one-line answer belongs in an existing article's table, not in its own URL.

Rejecting a keyword is a decision worth recording. A brief that says "not publishing, covered by X" prevents the same keyword from being re-proposed next quarter.

## Write the brief in a fixed shape

A brief that varies in structure is hard to review. Use the same fields every time, and keep them short enough that a reviewer can disagree with a specific line.

```markdown
## Brief: <working title>
- Slug: <kebab-case, final>
- Intent: task | diagnosis | comparison | reference
- Reader state: <what is broken or undecided>
- End state: <testable outcome sentence>
- Primary evidence: <command + output, screenshot, or measurement>
- Secondary evidence: <one more proof or none>
- Internal links out: <two or more retained slugs>
- Internal link in: <existing page that should point here>
- Distinct claim: <what this says that top results do not>
- Out of scope: <explicit exclusions>
- Decision: publish | merge into <slug> | skip
```

The `Out of scope` field is the one most often skipped and most useful. It stops a tutorial from turning into a survey and gives a reviewer a legitimate reason to cut a section.

## Turn the brief into a structure

Once the outcome and evidence are fixed, the outline mostly writes itself. A structure that has held up across the technical articles in this project:

1. The concrete failure or decision, stated in the first two paragraphs.
2. The constraint that makes the problem non-obvious.
3. The implementation, with the smallest complete example.
4. What happened when it ran, including the part that did not work.
5. Verification the reader can repeat.
6. Limitations and an explicit recommendation.

Sections 4 and 6 are what most drafts omit, and they are the sections that make a page worth reading. A tutorial that only shows the happy path teaches a reader to follow steps, not to diagnose.

## Verification

A brief is ready when three tests pass. The outcome sentence names a state a reader could confirm without asking you. The evidence plan names a specific command, file, or measurement rather than a category of proof. And the link map contains at least two valid retained targets, verified to exist rather than assumed.

<figure class="evidence-figure"><img src="/images/evidence/keyword-to-article-brief-workflow/evidence.png" alt="Build output and content inventory reviewed while scoping an article brief"><figcaption>Recorded inventory for this site. Checking the existing article set before writing a brief is what prevents a new page from duplicating a slug that already covers the query.</figcaption></figure>

Review the brief against the current results for the query one more time before drafting. If the top results have changed since the brief was written, the distinct claim may no longer be distinct.

## Limitations and recommendation

This process is slower per article and produces fewer of them. That is the point: the alternative, publishing volume without evidence, creates pages that are expensive to maintain and difficult to defend when indexing is reviewed.

It is also not a guarantee. A well-briefed article can still fail to rank because the query is competitive or the site lacks authority. What the brief protects is the reader's time and your own: it prevents a week of drafting from ending in a page that duplicates what already exists.

Continue with [auditing Markdown links before deployment](/blog/markdown-link-audit-workflow/) and [updating old articles by revalidating results](/blog/update-old-posts-seo-workflow/).
