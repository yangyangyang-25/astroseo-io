---
title: "Deploy Astro to GitHub Pages with Actions and a Custom Domain"
description: "Configure an Astro production build, GitHub Pages workflow, custom domain, HTTPS, and post-deployment verification."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "tutorial"
tags: ["GitHub Pages", "Deployment"]
draft: false
seoTitle: "Deploy Astro to GitHub Pages with Actions and a Custom Domain"
seoDescription: "Configure an Astro production build, GitHub Pages workflow, custom domain, HTTPS, and post-deployment verification."
---

GitHub Pages is the cheapest place to host a static site and the most opinionated. It serves from a fixed branch or from an artifact, it does not let you set response headers, and it treats a project site and a user site as different URL shapes. Each of those constraints shows up as a 404 or a wrong asset path if you configure against assumptions instead of against the actual host.

This tutorial covers the artifact-based workflow, the base-path decision, the custom domain, and the post-deploy checks that catch the three failures GitHub Pages actually produces.

## Prerequisites

- An Astro project that builds locally
- A GitHub repository with Actions enabled
- Optional: a domain you control, with DNS access

## Decide the URL shape before writing the config

Two hosting shapes exist, and the difference determines `base`.

A user or organisation site is served at `https://username.github.io/` from a repository named `username.github.io`. The base path is `/`.

A project site is served at `https://username.github.io/repo-name/` from any other repository. The base path is `/repo-name/`.

```js
// astro.config.mjs — project site
export default defineConfig({
  site: "https://username.github.io",
  base: "/repo-name",
  trailingSlash: "always"
});
```

Getting this wrong produces the classic symptom: the homepage loads, every stylesheet and image 404s. The HTML was generated with root-relative asset paths, and the browser requests them from the domain root instead of the repository path.

With a custom domain attached, the base becomes `/` again even though the repository name does not change, because the site is now served from the domain root. That switch is the second most common cause of a broken deploy.

## Use the artifact workflow, not a gh-pages branch

The official Pages actions build an artifact and deploy it directly, which removes the commit-to-a-branch step and the associated history noise.

```yaml
name: deploy-pages
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

Three details are load-bearing. `permissions.pages: write` and `id-token: write` are required by the deploy action; without them the job fails with a permissions error that does not mention Pages. `actions/configure-pages@v5` injects the correct base path metadata, which matters for project sites. And the `environment` block is what surfaces the deployed URL in the Actions UI.

`concurrency` with `cancel-in-progress` prevents two pushes in quick succession from racing, which otherwise produces a deploy of the older commit.

## Set the repository Pages source to GitHub Actions

In the repository settings, Pages must be configured to deploy from GitHub Actions rather than from a branch. If it is still set to a branch, the artifact deploy succeeds and the site continues serving the old branch content, which looks like a caching problem and is not.

The tell: the Actions run is green, the deployment step reports a URL, and the site still shows old content. Check the Pages source before debugging the build.

## Attach the custom domain in the right order

The sequence that avoids downtime:

1. Add the domain in repository settings, Pages section. This writes a `CNAME` file into the published output.
2. Create the DNS records at your provider: four `A` records for the apex to GitHub's addresses, or a `CNAME` for `www` pointing at `username.github.io`.
3. Wait for the DNS check to pass, then enable HTTPS enforcement.

Reversing steps one and three produces a certificate that is requested for the wrong hostname and a browser warning that persists until the certificate is reissued.

```bash
# Confirm DNS before enabling HTTPS
dig +short example.com A
dig +short www.example.com CNAME
```

If the apex records point at a CDN proxy rather than directly at GitHub, the certificate challenge can fail. Proxying is compatible once the certificate is issued; it is a poor choice during issuance.

## Verify what the host actually serves

GitHub Pages caches aggressively and invalidates on its own schedule. After a deploy, confirm the served content matches the deployed artifact rather than assuming it does.

```bash
curl -sI https://example.com/ | head -12
curl -s https://example.com/blog/new-article/ | grep -o "<title>[^<]*</title>"
curl -sI https://example.com/blog/old-article/ | head -5
```

The first shows status and cache headers. The second confirms the content. The third reveals the redirect situation, which on GitHub Pages is usually a 404 rather than a 301 because there is no `_redirects` support.

That last point deserves emphasis: GitHub Pages does not read a redirects file. Consolidating URLs requires either meta-refresh HTML pages at the old paths or a proxy in front. If your content plan includes removing articles, this is a hosting decision, not a detail.

## Keep the build output free of host-specific paths

Because the base path differs between a project site and a custom domain, any absolute URL hardcoded in a component will break in one of the two configurations. Build URLs from `import.meta.env.BASE_URL` or from a single helper that reads the config.

```astro
---
const base = import.meta.env.BASE_URL.replace(/\/$/, "");
---
<img src={`${base}/images/evidence/example.png`} alt="Example artifact" />
```

That pattern survives a move from `username.github.io/repo/` to `example.com/` without editing components.

<figure class="evidence-figure"><img src="/images/evidence/deploy-astro-to-github-pages/evidence.png" alt="Astro build output showing generated routes before a GitHub Pages deployment"><figcaption>Recorded build for this site. The route list is generated before the Pages workflow uploads the artifact, so a missing route here will be missing in production regardless of the deployment status.</figcaption></figure>

## Verification

After the first successful deploy, confirm five things. The homepage returns 200 and its stylesheet loads. One article returns 200 with the expected title. The canonical URL uses the custom domain, not the `github.io` hostname. `https://` is enforced and the certificate is valid for both apex and `www` if both are configured. And a deliberate 404 path returns the custom 404 page rather than a GitHub error page.

Then check the sitemap: every URL in it should resolve on the custom domain. A sitemap listing `github.io` URLs while the site is served from a custom domain is a canonical mismatch that will slow indexing.

## Limitations and recommendation

GitHub Pages is a good fit for a static site with a stable URL structure and no need for response headers. It is a poor fit for a site that consolidates content regularly, because redirects require workarounds, and for any site that needs `Content-Security-Policy` or custom cache-control.

The recommendation is to decide the final domain before the first indexed page. Moving from a project site to a custom domain is a migration, not a setting: every canonical, sitemap entry, and internal absolute URL changes at once, and the old hostname keeps serving unless you add redirects you cannot configure natively.

Continue with [fixing base-path 404s](/blog/github-pages-base-path-guide/) and [making content quality a CI gate](/blog/ci-build-checks-astro/).
