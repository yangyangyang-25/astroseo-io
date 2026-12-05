---
title: "Run a Technical SEO Audit on a Static Astro Site"
description: "Audit a built Astro site for intended URLs, metadata, evidence, internal links, trust pages, feeds, and redirects before deployment."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "troubleshooting"
tags: ["Technical SEO", "Diagnostics"]
draft: false
seoTitle: "Run a Technical SEO Audit on a Static Astro Site"
seoDescription: "Audit a built Astro site for intended URLs, metadata, evidence, internal links, trust pages, feeds, and redirects before deployment."
---

## The symptom

Nothing is obviously broken. The site builds, the pages render, and search performance is flat or declining. There is no error to chase, which is why this audit exists: it looks for the class of defect that never produces an error.

The audit runs against the built output rather than the source, because the built output is what a crawler receives.

## Audit the inventory first

Before checking quality, confirm that the set of URLs is what you intended. Most technical problems on content sites are inventory problems: pages that exist and should not, or pages that should exist and do not.

```bash
npm run build
find dist -name "index.html" | sed 's|dist||;s|index.html||' | sort > /tmp/routes.txt
wc -l /tmp/routes.txt
grep -c "<loc>" dist/sitemap-0.xml
```

Compare the two numbers. The sitemap should be a subset of the routes — every sitemap URL must exist, but not every route belongs in the sitemap. A sitemap larger than the route list means it is advertising URLs that will 404.

Then break the route list down by type:

```bash
grep -c "^/blog/[^/]*/$" /tmp/routes.txt
grep -c "^/tag/" /tmp/routes.txt
grep -c "^/category/" /tmp/routes.txt
```

If the tag count exceeds the article count, the taxonomy is producing more archive pages than content. That is an inventory defect, and no amount of metadata fixing compensates for it.

## Check metadata uniqueness across the corpus

Duplicate titles and descriptions are the most common invisible defect on generated sites, because each page looks fine in isolation.

```bash
grep -ho "<title>[^<]*</title>" dist/blog/*/index.html | sort | uniq -d
grep -ho 'name="description" content="[^"]*"' dist/blog/*/index.html | sort | uniq -d
```

Both should print nothing. A duplicate usually means a layout is falling back to the site title when the article's field is empty, which is a schema problem rather than a content problem.

Also check length. A title over roughly 60 characters will be truncated in results, and a description under 70 characters wastes the snippet.

```bash
grep -ho "<title>[^<]*</title>" dist/blog/*/index.html | awk '{ print length, $0 }' | sort -rn | head -5
```

## Verify canonical consistency

Every article's canonical must equal its sitemap entry and its own URL.

```bash
for f in dist/blog/*/index.html; do
  slug=$(basename $(dirname "$f"))
  canon=$(grep -o 'rel="canonical" href="[^"]*"' "$f" | sed 's/.*href="//;s/"//')
  case "$canon" in
    *"/blog/$slug/") ;;
    *) echo "MISMATCH $slug -> $canon" ;;
  esac
done
```

Anything printed is a page whose canonical points somewhere else. On a static site this is almost always a layout that receives the wrong prop.

## Check the trust pages and footer links

Search quality review looks at whether a site identifies itself. Four pages and one footer pattern cover the basics.

```bash
for p in about contact privacy terms disclaimer; do
  printf "%s " "$p"
  curl -s -o /dev/null -w "%{http_code}\n" "https://example.com/$p/"
done
```

All five should return 200, and each should be linked from the footer of every page. A trust page that exists but is unreachable from the footer is effectively absent.

## Audit internal link distribution

Orphan pages are invisible to this audit unless you count links.

```bash
for f in dist/blog/*/index.html; do
  slug=$(basename $(dirname "$f"))
  n=$(grep -rl "href=\"/blog/$slug/\"" dist --include="*.html" | grep -v "blog/$slug/" | wc -l)
  echo "$n $slug"
done | sort -n | head -10
```

The bottom of the list is your risk set. An article with zero inbound links depends entirely on archives for discovery.

## Check the feeds

```bash
grep -o '<item>' dist/rss.xml | wc -l
grep -o '<link>[^<]*</link>' dist/rss.xml | head -3
```

The item count should equal the published article count. The links should be absolute and use the production origin. A feed with relative links works in some readers and breaks in others.

## Check redirects for chains and dead targets

```bash
awk 'NF>=3 {print $1, $2}' public/_redirects | while read -r from to; do
  grep -q "^$to " public/_redirects && echo "CHAIN $from -> $to"
  [ -f "dist${to%/}/index.html" ] || echo "DEAD $from -> $to"
done
```

A chain adds a hop; a dead target converts a redirect into a 404. Both are worse than no redirect.

## Compare against the previous audit

A single audit produces a list. Two audits produce a trend, and the trend is what tells you whether the site is getting better or just changing.

Save the summary line from each run and diff it:

```bash
node scripts/content-audit.mjs > "work/content-audit/$(date +%F).json" 2>&1 || true
ls work/content-audit/
```

The numbers worth tracking are article count, tag count, minimum body words, and the count of blocking findings. A run where the article count rose while the tag count rose faster is a regression even if every individual page passes.

This is also how you catch slow drift that no single run flags: a minimum word count that falls by twenty words per month reaches the floor eventually, and by then the cause is months in the past.

## Read one page as a crawler would

Aggregate checks miss page-level defects. Pick one article and read its built HTML without rendering it: the head, the first screen of body text, and the links out.

```bash
sed -n '1,60p' dist/blog/astro-blog-seo-tutorial/index.html
```

What to look for: a title that describes the page rather than the site, a description that reads as a sentence, a canonical that matches the URL, one `h1` and no more, and body text that appears before any script tag. A page that requires JavaScript to show its first paragraph is a page a crawler may index as empty.

Doing this for one page per audit catches the layout-level mistakes that aggregate counts cannot see.

## Score the findings

A useful audit ends with a small number of decisions, not a list of observations.

| Finding | Severity | Action |
| --- | --- | --- |
| Sitemap URL returns 404 | Blocking | Fix the filter or the route |
| Duplicate title or description | Blocking | Fix the fallback |
| Canonical mismatch | Blocking | Fix the URL builder |
| Dead redirect target | Blocking | Retarget to an existing page |
| Tag pages exceed articles | High | Consolidate the taxonomy |
| Orphan article | Medium | Add two contextual links |
| Trust page missing from footer | Medium | Add the link |
| Title over 60 characters | Low | Shorten |

Blocking findings should fail the build. Everything below should produce a report that someone reads before the next content push.

<figure class="evidence-figure"><img src="/images/evidence/technical-seo-audit-static-site/evidence.png" alt="Build output and generated routes inspected during a technical SEO audit"><figcaption>Recorded audit run for this site. The audit reads the built directory rather than the source, so its findings describe what a crawler would actually receive.</figcaption></figure>

## Verification

Run the audit against a build you know is clean and confirm it reports zero blocking findings. Then introduce one defect deliberately — a duplicate description, or a redirect to a nonexistent slug — and confirm the audit catches it and exits non-zero.

Repeat the run after every content consolidation, not only after configuration changes. Removing articles is the operation most likely to create dead redirects and orphaned links.

## Limitations and recommendation

This audit covers structure, not substance. It cannot tell whether an article answers its query, whether the evidence supports the claim, or whether the page deserves to exist. Those require reading.

The recommendation is to automate the blocking checks and keep the report short enough that the medium and low findings are actually addressed. An audit that produces forty items is an audit that produces zero fixes.

Continue with [diagnosing a page that is not indexed](/blog/indexability-checklist-content-sites/) and [making content quality a CI gate](/blog/ci-build-checks-astro/).
