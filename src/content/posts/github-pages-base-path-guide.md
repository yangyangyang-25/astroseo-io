---
title: "Fix Astro Base-Path 404s on GitHub Pages and Custom Domains"
description: "Diagnose broken assets and routes caused by project subpaths, root custom domains, and stale Astro base configuration."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "troubleshooting"
tags: ["GitHub Pages", "Diagnostics"]
draft: false
seoTitle: "Fix Astro Base-Path 404s on GitHub Pages and Custom Domains"
seoDescription: "Diagnose broken assets and routes caused by project subpaths, root custom domains, and stale Astro base configuration."
---

## The symptom

The homepage loads with no styling. Every image is a broken icon. Clicking any navigation link returns GitHub's 404 page. The Actions run is green and the deployment reports success.

This is the base-path failure, and it has exactly one cause: the HTML was generated with paths that do not match where the site is actually served. The build is correct; the configuration is not.

## Confirm the diagnosis in one request

Do not start by editing `astro.config.mjs`. Start by looking at what the page asks for.

```bash
curl -s https://username.github.io/repo-name/ | grep -o 'href="/[^"]*"' | head -5
```

If the output contains `href="/_astro/index.css"` while the site is served from `/repo-name/`, the asset path is root-relative and the browser is requesting it from the domain root. That is the whole bug.

The second confirmation is to request the asset at both paths:

```bash
curl -sI https://username.github.io/_astro/index.css | head -1
curl -sI https://username.github.io/repo-name/_astro/index.css | head -1
```

A 404 followed by a 200 proves the file exists and is being requested from the wrong place.

## Match the base to the actual serving path

Three configurations exist, and only one is correct at a time.

| Serving path | Repository name | `base` value |
| --- | --- | --- |
| `https://user.github.io/` | `user.github.io` | `/` |
| `https://user.github.io/repo/` | any other | `/repo` |
| `https://example.com/` | any, with custom domain | `/` |

```js
// Project site, no custom domain
export default defineConfig({
  site: "https://username.github.io",
  base: "/repo-name"
});
```

The most common error is leaving `base: "/repo-name"` in place after attaching a custom domain. The site is now served from the domain root, so the generated asset paths point one level too deep, and everything 404s in the opposite direction: the HTML requests `/repo-name/_astro/...` while the files are at `/_astro/...`.

The second most common error is the reverse: removing `base` while the site is still served from the repository subpath.

## Check the generated output, not the source config

The config can be right and the output wrong if a component hardcodes a path. Verify what the build actually emitted.

```bash
npm run build
grep -o 'src="/[^"]*"' dist/index.html | head -5
grep -o 'href="/[^"]*"' dist/index.html | head -5
```

Every path should begin with the configured base. If some do and some do not, the ones that do not are hardcoded in a component or in Markdown content.

The usual offenders are an image tag with a root-relative source in a Markdown file, a fetch call to a root-relative API path in a script, and a canonical built by string concatenation rather than from the config.

## Fix hardcoded paths at the source

For Astro components, `import.meta.env.BASE_URL` carries the configured base at build time.

```astro
---
const base = import.meta.env.BASE_URL.replace(/\/$/, "");
---
<img src={`${base}/images/evidence/example.png`} alt="Example artifact" />
```

For Markdown content, root-relative image paths are the trap. A post that writes `![alt](/images/foo.png)` will break under a subpath. Either move images into `src/assets` and import them, or prefix the path with the base at render time through a remark plugin.

For canonical and Open Graph URLs, build them from `siteConfig.siteUrl` plus the base, never from `Astro.url` alone — in a static build, `Astro.url` may not include the base depending on how the route was generated.

## Rebuild and verify every asset class

Fixing the config is not enough; four kinds of URL need separate confirmation.

```bash
npm run build
# 1. Stylesheet and script
grep -o 'href="[^"]*\.css"' dist/index.html
# 2. Images referenced from Markdown
grep -rho 'src="[^"]*"' dist/blog/*/index.html | head -5
# 3. Internal navigation
grep -o 'href="/[^"]*"' dist/index.html | sort -u | head -10
# 4. Canonical
grep -o 'rel="canonical" href="[^"]*"' dist/blog/*/index.html | head -2
```

All four should use the same prefix. A stylesheet that resolves and a canonical that does not is a partial fix, and partial fixes usually mean one component was patched rather than the config.

## Check the sitemap and feed for the same mismatch

Assets and navigation are the visible symptom; the sitemap and RSS feed carry the same bug in a form that is harder to see. If the sitemap lists URLs without the base prefix, a crawler is being told the articles live at a path that returns 404.

```bash
grep -o "<loc>[^<]*</loc>" dist/sitemap-0.xml | head -5
grep -o "<link>[^<]*</link>" dist/rss.xml | head -5
```

Both should show the production origin followed by the base path. A sitemap entry that starts with the domain root while the site is served from `/repo-name/` is the same configuration error, and it will keep producing 404 reports long after the visible styling is fixed.

This is why the check belongs in the deploy pipeline rather than in a browser tab: the visible page can look correct while the discovery files are wrong, and nothing in a manual review catches it.

## Clear the CDN before concluding it still fails

GitHub Pages serves through a CDN with its own cache lifetime. A fixed build can appear broken for several minutes after a successful deploy.

```bash
curl -sI https://username.github.io/repo-name/ | grep -iE "age|cache-control|etag"
```

An `age` header in the thousands means you are reading a cached response. Add a cache-busting query to confirm the new build exists:

```bash
curl -s "https://username.github.io/repo-name/?v=$(date +%s)" | grep -o 'href="/[^"]*"' | head -3
```

If the query-string version shows correct paths and the plain URL does not, the fix is deployed and the CDN is stale.

<figure class="evidence-figure"><img src="/images/evidence/github-pages-base-path-guide/evidence.png" alt="Astro build output showing generated asset and route paths"><figcaption>Recorded build for this site. Inspecting the generated paths is faster than guessing at the config: a path that starts at the domain root when the site is served from a subpath identifies the failure immediately.</figcaption></figure>

## Verification

After the fix, confirm four things in a fresh browser session with the cache disabled. The stylesheet loads and the page is visually correct. One image from an article loads. Navigation links resolve to pages that exist. The canonical URL matches the production origin including the base path.

Then check the sitemap: every URL in it should begin with the production origin and the correct base. A sitemap with root-relative entries while the site is served from a subpath is the same bug, one layer deeper.

## Limitations and recommendation

This failure has no server-side workaround on GitHub Pages. There are no response headers to rewrite, and no redirect engine to catch a wrong path. The only fix is generating correct paths.

The recommendation is to decide the final hosting shape before the first deploy, and to build every URL through one helper rather than typing paths into components. If a move from a subpath to a custom domain is unavoidable, treat it as a migration: rebuild, verify all four URL classes, and keep the old hostname serving redirects if you can.

Continue with [deploying Astro to GitHub Pages](/blog/deploy-astro-to-github-pages/) and [verifying sitemap, RSS, and canonical together](/blog/astro-sitemap-rss-canonical/).
