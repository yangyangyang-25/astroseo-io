---
title: "Deploy and Verify an Astro Site on Cloudflare Pages"
description: "Build, deploy, preview, redirect, cache, and verify an Astro static site on Cloudflare Pages with production evidence."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "pillar"
tags: ["Cloudflare Pages", "Deployment", "Performance"]
draft: false
seoTitle: "Deploy and Verify an Astro Site on Cloudflare Pages"
seoDescription: "Build, deploy, preview, redirect, cache, and verify an Astro static site on Cloudflare Pages with production evidence."
---

A green deployment badge means the upload finished. It does not mean the public URL serves the commit you think it does, with the headers and redirects you configured. Those are separate facts, and each one needs its own check.

This guide walks through deploying an Astro static build to Cloudflare Pages, then verifying the four things that actually define a release: the served commit, the redirect rules, the response headers, and the canonical origin.

## Configure the build so the output is predictable

Cloudflare Pages runs a build command in a container and publishes a directory. Two settings decide whether that works: the command and the output directory. For Astro those are `npm run build` and `dist`.

The container's Node version is the most common silent failure. A build that works locally on Node 22 and fails in the container on Node 18 usually surfaces as an obscure syntax error inside a dependency, not as a clear version message. Pin it explicitly:

```text
# .nvmrc
22
```

Cloudflare Pages reads `.nvmrc` and `NODE_VERSION` from the environment. If the project uses a lockfile, the build should run `npm ci` rather than `npm install` so the dependency tree is reproducible.

```json
{
  "scripts": {
    "build": "astro build",
    "check": "astro check"
  }
}
```

Keep the build command narrow. Running `astro check` inside the deploy command is tempting, but it doubles build time and mixes two failure modes: a type error and a deploy failure look identical in the dashboard. Run the check as a separate CI step before deployment, or accept that the deploy pipeline only proves the site compiles.

## Understand what `_redirects` can and cannot do

Cloudflare Pages reads a plain `_redirects` file from the publish directory. Rules are evaluated in order, first match wins, and the file is limited to 2,000 static rules on the free plan with a per-rule limit of 1,000 characters.

The syntax is minimal:

```text
# public/_redirects
/blog/old-slug/   /blog/new-slug/   301
/legacy/*         /blog/:splat      301
/docs             https://docs.example.com/   302
```

Three rules of practice follow. Put specific rules before wildcards, because order matters. Use 301 for permanent consolidation and 302 for temporary moves. And never let a catch-all rewrite swallow your 404 page — a rule like `/* /index.html 200` turns every missing URL into a 200 response, which hides broken links from crawlers and from you.

Astro copies files from `public/` into `dist/` during the build, so `public/_redirects` becomes `dist/_redirects` automatically. That also means the file is part of the repository history, which is exactly what you want when auditing why an old URL still resolves.

## Set cache and security headers deliberately

`_headers` applies response headers by path pattern. The default behavior for a static site is usually acceptable for HTML and wrong for assets: hashed filenames can be cached forever, while HTML should revalidate so editorial corrections appear.

```text
# public/_headers
/*
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  X-Frame-Options: DENY

/_astro/*
  Cache-Control: public, max-age=31536000, immutable

/*.html
  Cache-Control: public, max-age=0, must-revalidate
```

The `immutable` directive is only safe because Astro emits content-hashed filenames under `/_astro/`. If you override that behavior with a fixed asset name, the long cache becomes a bug that survives deploys.

Be careful with `Strict-Transport-Security`. HSTS is remembered by browsers for the `max-age` you set, and a long max-age on a domain you later move off HTTPS is difficult to undo. Start with a short max-age, confirm the site works over HTTPS on every subdomain, then raise it.

## Treat build cache as a correctness risk, not only a speed feature

Cloudflare Pages caches dependencies between builds. That is usually welcome, and occasionally it produces a deploy that does not reflect the lockfile: a package resolves from cache while the registry has moved on, or a stale `node_modules` survives a major version bump.

The tell is a build that succeeds in the container and fails locally, or the reverse, immediately after a dependency change. When that happens, the fastest diagnosis is to compare the resolved versions rather than reading the error:

```bash
npm ls astro
cat package-lock.json | grep -A2 '"node_modules/astro"'
```

If the container resolved a different version than the lockfile specifies, the cache is the suspect. Clearing the build cache and redeploying is the fix; pinning the dependency range is the prevention.

Environment variables deserve the same suspicion. A variable set for the production environment but not for preview produces a site that builds correctly on the main branch and fails on every pull request, which reads like a code problem and is not.

## Verify the served commit, not the dashboard status

After a deploy, the dashboard shows a commit hash. Confirm the site serves that commit by checking something unique to it — a new article URL, a changed string, or a build timestamp rendered into the page.

```bash
curl -sI https://example.com/ | head -20
curl -s https://example.com/blog/new-slug/ | grep -o "<title>[^<]*</title>"
curl -sI https://example.com/blog/old-slug/ | grep -iE "^(HTTP|location)"
```

The first command shows status and headers, which is where a missing `_headers` rule becomes visible. The second confirms the content. The third proves the redirect chain is one hop and points at an existing target.

A redirect that resolves to a 404 is worse than no redirect: it tells a crawler the URL moved, then fails to deliver the destination. Check the target, not just the status code.

<figure class="evidence-figure"><img src="/images/evidence/deploy-astro-to-cloudflare-pages/evidence.png" alt="Terminal output of an Astro production build followed by the generated redirect rules"><figcaption>Recorded build and redirect output for this site. The build log confirms every route was generated, and the redirect listing confirms the rules that will be uploaded with the artifact.</figcaption></figure>

## Use preview deployments for content changes, not for layout surprises

Every branch and every pull request can produce a preview URL. The useful discipline is to treat preview as a content review environment: does the new article render, do its internal links resolve, does the evidence image load at mobile width.

Preview deployments are not a substitute for production checks, because headers and custom domains differ. A cookie flag or a canonical origin that looks right in preview can still be wrong in production if it was built from the preview hostname.

## Plan the custom domain before the first share

Adding a custom domain changes the canonical origin, and every absolute URL in the build follows it. If `site` in `astro.config.mjs` still points at the `*.pages.dev` hostname, the sitemap will advertise the wrong origin even though the site is served from the custom domain.

Change the origin in one place, rebuild, and confirm the sitemap and RSS use the new host:

```bash
npm run build
grep -o "https://[^<\"]*" dist/sitemap-0.xml | sort -u | head
```

If both the pages.dev hostname and the custom domain appear, something is still hardcoded.

## Rollback is a deploy, not a revert

Cloudflare Pages keeps deployment history. Rolling back means promoting a previous successful deployment, which is fast and does not require a new build. That is the right move for a bad release.

What it does not do is explain the failure. Before rolling back, capture the failing response — status, headers, and the specific URL — so the fix can be verified against the same evidence. The workflow for keeping that diagnosis is covered in [rolling back a static site without losing the diagnosis](/blog/rollback-static-site-deployments/).

## Verification

Treat a release as verified only when all five checks pass. The production URL returns 200 for the homepage and for a newly added article. The redirect source returns exactly one 301 to an existing target. Response headers include the cache policy you intended for HTML and for hashed assets. The sitemap and RSS reference the production origin, not the preview hostname. And the build log for the deployed commit matches the commit shown in the dashboard.

Record the outputs of these checks somewhere durable — a release note, an issue comment, or a saved text file. The value is not the record itself but the habit of comparing the next release against a known-good baseline.

## Limitations and recommendation

Cloudflare Pages is a strong fit for static Astro sites with modest redirect needs. It is a poor fit if you need server-side redirects driven by request data, because `_redirects` is static and evaluated before your code runs; that case needs a Worker or a proxy.

The recommendation is to automate the post-deploy checks rather than performing them by eye. A short script that fetches the homepage, one article, one redirect source, and the sitemap, then asserts status codes and origins, turns a five-minute manual ritual into a gate that cannot be skipped under deadline pressure.

Continue with [deploying the same build to GitHub Pages](/blog/deploy-astro-to-github-pages/) and [making content quality a CI gate](/blog/ci-build-checks-astro/).
