---
title: "Audit Markdown Links Before an Astro Deployment"
description: "Check local targets, retained slugs, redirected URLs, and external-link intent without waiting for users or crawlers to find broken paths."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Content Workflow"
articleType: "troubleshooting"
tags: ["Content Workflow", "Diagnostics"]
draft: false
seoTitle: "Audit Markdown Links Before an Astro Deployment"
seoDescription: "Check local targets, retained slugs, redirected URLs, and external-link intent without waiting for users or crawlers to find broken paths."
---

## The symptom

The build passes. The site deploys. A week later someone reports that a link inside an article goes to a 404, and the link had been broken since the day it was written.

Markdown links are not validated by the Astro build. A path that does not exist is just a string; the build has no opinion about it. That makes broken links a class of defect that only a deliberate check catches.

## Separate the four kinds of link

Not every link fails the same way, and mixing them produces a check that is either too noisy or too weak.

| Kind | Example | Failure mode |
| --- | --- | --- |
| Internal article | `[x](/blog/slug/)` | 404 if slug changed |
| Internal asset | `![x](/images/foo.png)` | Broken image |
| Redirect source | `[x](/blog/old-slug/)` | Extra hop, or 404 if redirect missing |
| External | `[x](https://example.com)` | Dead domain, moved page |

Internal links can be checked exactly against the build tree. External links can only be checked by making requests, which is slower and rate-limited.

## Check internal links against the build, not the source

The build output is the authority. A link resolves if the corresponding file exists.

```bash
npm run build
grep -rho 'href="/[^"#]*"' dist --include="*.html" \
  | sed 's/href="//;s/"//' | sort -u > /tmp/internal.txt
wc -l /tmp/internal.txt
```

Then resolve each path:

```bash
while read -r p; do
  if [ -f "dist${p}index.html" ] || [ -f "dist$p" ] || [ -f "dist${p%/}/index.html" ]; then
    continue
  fi
  echo "MISSING $p"
done < /tmp/internal.txt
```

Three file forms are checked because a static site can serve `/about/` as `dist/about/index.html`, `/feed.xml` as a file, and `/blog/` as a directory index. A check that only looks for one form produces false positives.

## Treat links to redirect sources as warnings, not errors

A link to `/blog/old-slug/` resolves if a 301 exists. It works for a reader, at the cost of one round trip. It is a warning because the link should point at the final destination.

```bash
grep -o '^/[^ ]*' public/_redirects | sort > /tmp/redirect-sources.txt
comm -12 /tmp/internal.txt /tmp/redirect-sources.txt
```

Any output is an internal link pointing at a redirect source. Fix the link, not the redirect.

## Check image references separately

Images fail silently: the page renders with a broken icon and no build error. They also have a different path shape, so the anchor check will not catch them.

```bash
grep -rho 'src="/[^"]*"' dist --include="*.html" \
  | sed 's/src="//;s/"//' | sort -u | while read -r p; do
    [ -f "dist$p" ] || echo "MISSING IMAGE $p"
  done
```

If images live in `src/assets` and are imported, this check is unnecessary — the build fails on a missing import. It is essential for images referenced from `public/`.

## Handle external links without hammering servers

Checking external URLs requires requests, and a naive loop over two hundred links will get rate-limited or blocked.

```bash
cut -d' ' -f1 /tmp/internal.txt > /dev/null  # placeholder
grep -rho 'href="https\?://[^"]*"' dist --include="*.html" \
  | sed 's/href="//;s/"//' | sort -u > /tmp/external.txt
wc -l /tmp/external.txt
```

Three practices make this survivable. Check only `https` URLs you own or cite deliberately. Send a `HEAD` request first and fall back to `GET` only on 405. And sleep between requests.

```bash
while read -r url; do
  code=$(curl -s -o /dev/null -w "%{http_code}" -I --max-time 10 "$url")
  [ "$code" = "200" ] || echo "$code $url"
  sleep 1
done < /tmp/external.txt
```

Interpret the results carefully. A 403 from a site that blocks bots is not a broken link. A 429 is rate limiting. Only 404 and 410 indicate a link that should be replaced.

## Strip anchors and query strings before resolving

A link with a fragment or a query parameter points at the same document, and a naive resolver will report it as missing. Normalise before checking.

```bash
sed -i '' 's/[?#].*$//' /tmp/internal.txt
sort -u /tmp/internal.txt -o /tmp/internal.txt
```

The fragment still matters editorially — a link to `#verification` on a page that no longer has that heading lands at the top of the page — but it does not affect whether the file exists. Check fragments separately by confirming the anchor target appears in the destination HTML.

```bash
grep -o 'id="[^"]*"' dist/blog/slug/index.html | head -20
```

If the TOC and the headings are generated from the same source, this is usually correct by construction; if a heading was renamed, the anchor changed and the old link silently degrades to a top-of-page jump.

## Decide what to do with each failure

Not every broken link needs the same fix.

A broken internal link to an article that still exists under a different slug: add a redirect and update the link.

A broken internal link to an article that was removed: replace the link with one to the closest retained article, or remove the sentence.

A broken image: restore the asset or remove the figure.

A dead external link: replace with an archived copy if the content is essential, otherwise remove the link and keep the claim.

The wrong fix is to leave the broken link and add a redirect for a URL nobody should link to. Redirects are for old URLs that exist in the wild, not for typos in your own content.

## Run it in CI

A link audit that runs before deployment prevents the defect from shipping. The cost is a few seconds.

```yaml
      - run: npm run build
      - run: node scripts/link-audit.mjs
```

Keep the internal check as a hard failure and the external check as a separate, scheduled job. External links rot on someone else's schedule, and a deploy should not be blocked because a site you cited went down.

<figure class="evidence-figure"><img src="/images/evidence/markdown-link-audit-workflow/evidence.png" alt="Build output and link inventory used to audit Markdown references"><figcaption>Recorded build for this site. The link inventory is derived from the built HTML rather than the Markdown source, so it includes links generated by layouts and components as well as those written by hand.</figcaption></figure>

## Verification

Run the internal check and confirm it prints nothing. Run the redirect-source check and confirm it prints nothing. Then spot-check three links in a browser: one article link, one image, one external citation.

Finally, confirm the check fails when it should: temporarily change one link to a nonexistent slug, rebuild, and confirm the script reports it. A checker that has never failed is a checker you cannot trust.

## Limitations and recommendation

This catches links that do not resolve. It does not catch links that resolve to the wrong page, which is the more common editorial defect: a link to a related article that does not answer the question the sentence promised.

The recommendation is to automate the resolution check and review the relevance by hand. Resolution is mechanical and belongs in CI; relevance requires reading the destination, which is why the internal-link guidance for this site insists on placing links inside the argument rather than in a list at the end.

Continue with [auditing internal links across the site](/blog/astro-internal-linking-guide/) and [making content quality a CI gate](/blog/ci-build-checks-astro/).
