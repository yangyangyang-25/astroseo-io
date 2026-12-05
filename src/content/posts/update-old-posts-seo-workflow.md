---
title: "Update Old SEO Articles by Revalidating the Result"
description: "Refresh an article through intent review, fresh evidence, code verification, consolidation decisions, and post-release monitoring."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Content Workflow"
articleType: "tutorial"
tags: ["Content Workflow", "Technical SEO"]
draft: false
seoTitle: "Update Old SEO Articles by Revalidating the Result"
seoDescription: "Refresh an article through intent review, fresh evidence, code verification, consolidation decisions, and post-release monitoring."
---

Updating an old article is not the same as editing it. An edit changes wording; an update re-checks whether the article's central claim is still true, whether the commands still run, and whether the page still deserves its own URL. Those are different questions, and the second one sometimes has the answer "merge it."

This tutorial describes a refresh pass that starts with revalidation rather than rewriting, because rewriting first tends to preserve claims that should have been removed.

## Prerequisites

- An article with a `modDate` older than six months
- The ability to run the commands it contains
- The evidence directory for that article

## Start by re-running what the article claims

The fastest way to find out whether an article is stale is to execute its central example. Not read it — run it.

```bash
# Take the primary command from the article and run it in the current repository
npm run build && sed -n '1,40p' dist/_redirects
```

Three outcomes are possible, and each implies a different kind of update.

The command works and the output matches. The article's mechanics are sound; the refresh is about coverage and clarity, not correctness.

The command works and the output differs. Something changed in a dependency or a platform default. The article needs a new evidence capture and a sentence explaining the change.

The command fails. This is the most valuable outcome, because the article is currently teaching something that does not work. Fix the article before doing anything else.

Record which outcome you got. It determines the size of the update.

## Check the intent, not just the facts

A technically accurate article can still be wrong if the query it targets has changed shape. Look at the current results for the article's main phrase and ask whether the top pages are still tutorials, or whether the query has shifted toward comparison or troubleshooting.

If the intent moved and your article did not, the article is now answering a question people no longer ask in that form. Two options: reframe the article to the new intent, or keep it and write the missing page for the new intent, linking the two.

The wrong move is to append a section that addresses the new intent without changing the title and introduction. That produces a page that promises one thing and delivers two, and readers bounce.

## Refresh the evidence or remove the claim

An evidence image with a timestamp older than the platform it documents is a liability. If the article says "recorded on 2026-06-11" and the interface has changed since, the reader sees a screenshot that does not match their screen.

Either recapture the evidence under current conditions and update the caption, or remove the specific claim the evidence supported. Keeping an old screenshot and adding a note that it may be outdated is the worst option: it admits the page is unreliable without fixing it.

```bash
ls public/images/evidence/<slug>/
cat public/images/evidence/<slug>/source.txt
```

The `source.txt` should let you reproduce the capture exactly. If it does not, the evidence was never reproducible and the claim should be softened.

## Decide whether the URL should still exist

This is the step most refreshes skip. After revalidation, ask whether the article still has a distinct job. Signs that it does not:

- Its content is now a subset of a longer guide you published later.
- Its query is a variant of another article's query with no distinct reader need.
- Its evidence is thin and cannot be strengthened without access you do not have.

If any of those hold, the correct action is consolidation: move the useful parts into the stronger article, add a 301 from the old URL, and remove the page. Keeping a weak page because it already exists is how a site accumulates content that dilutes its own quality signals.

The redirect must point at a semantically relevant target, not the homepage. A 301 to the homepage tells a crawler the old topic no longer exists on the site, which is usually false.

## Update the metadata honestly

After changing the body, three metadata fields need attention.

`modDate` should reflect today, because the article did change. `description` may need rewriting if the article's scope shifted. And `seoTitle` should be re-checked against the new content — a title promising "complete guide" on a page that is now a focused tutorial is a mismatch.

Do not change `pubDate`. Backdating or forward-dating a publication date to look fresh is a signal manipulation that readers and crawlers both notice.

## Re-run the checks that gate publication

```bash
npm run audit:content
npm run build
grep -c "<loc>" dist/sitemap-0.xml
```

The audit catches structural regressions introduced during the edit: a dropped section, a broken internal link, a body that fell below the word floor. The sitemap count should be unchanged unless you consolidated or added a page.

If you consolidated, confirm the redirect resolves in one hop and that the old URL is no longer in the sitemap.

<figure class="evidence-figure"><img src="/images/evidence/update-old-posts-seo-workflow/evidence.png" alt="Astro build output and redirect rules after refreshing an article"><figcaption>Recorded build for this site. Rebuilding after a refresh is what proves the edited article still generates a valid route and that the redirect set still matches the retained article inventory.</figcaption></figure>

## Verification

Open the refreshed article and read the first two paragraphs. They should describe the problem the reader has now, not the problem the article was written for. Run the primary command again and confirm the output in the article matches what you just saw.

Then check the page in the sitemap, confirm its canonical is unchanged, and confirm its `modDate` is today while `pubDate` is the original date. If the article was consolidated, confirm the old URL returns a single 301 to the new one.

## Limitations and recommendation

Refreshing cannot rescue an article whose topic has no demand, and it cannot fix a page that was never distinct. The refresh is a maintenance pass, not a growth tactic; treating it as the latter produces articles that are updated every quarter and read once.

The recommendation is to refresh on a trigger rather than on a calendar. A platform change, a failing command, or a visible drop in impressions are all better triggers than "it has been a year." Calendar-driven refreshes tend to change dates without changing anything a reader would notice.

Continue with [turning a keyword into an evidence-ready brief](/blog/keyword-to-article-brief-workflow/) and [diagnosing a page that is not indexed](/blog/indexability-checklist-content-sites/).
