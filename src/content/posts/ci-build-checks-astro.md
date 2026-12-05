---
title: "Make Astro Content Quality a CI Build Gate"
description: "Run tests, content auditing, type checks, and the production build in CI so invalid articles cannot become a deployment artifact."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "tutorial"
tags: ["Deployment", "Diagnostics"]
draft: false
seoTitle: "Make Astro Content Quality a CI Build Gate"
seoDescription: "Run tests, content auditing, type checks, and the production build in CI so invalid articles cannot become a deployment artifact."
---

A content audit that runs only when someone remembers to run it is documentation, not a gate. The difference shows up the first time an article ships with a missing description because the reviewer was in a hurry.

This tutorial wires four checks into a GitHub Actions workflow in the order that fails fastest: schema and type check, unit tests, content audit, then the production build. Each step is independently useful, and the ordering means a typo in frontmatter fails in seconds rather than after a full build.

## Prerequisites

- A repository with `npm run build`, `npm run check`, and a content audit script
- GitHub Actions enabled
- Node 20 or newer

Confirm the scripts exist locally before writing the workflow:

```bash
npm run check --silent && echo check-ok
npm run audit:content --silent; echo "audit exit: $?"
```

The audit should exit non-zero when it finds a violation. If it always exits zero, the workflow below will pass while checking nothing.

## Order the steps by time to failure

A pipeline that runs the slowest check first wastes the most time when something trivial is wrong. The order that works:

1. Install dependencies from the lockfile.
2. Type check with `astro check`.
3. Run unit tests for the audit logic itself.
4. Run the content audit against the repository.
5. Build the production output.

Steps two and three take seconds. The build takes tens of seconds to minutes depending on image processing. Putting the cheap checks first means a broken frontmatter field fails before any images are transformed.

```yaml
name: content-checks
on:
  push:
    branches: [main]
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run check
      - run: npm test
      - run: npm run audit:content
      - run: npm run build
```

`node-version-file` pointing at `.nvmrc` is what keeps CI and local builds on the same runtime. Hardcoding a version in the workflow creates a second source of truth that drifts the first time someone upgrades locally.

## Make the audit's failures readable

A CI failure is only useful if the log says what to fix. The audit script should print one line per violation with the file and the reason, and exit non-zero.

```js
// Shape of the output that works in a CI log
// src/content/posts/example.md: description is 12 characters, minimum 30
// src/content/posts/example.md: 640 body words is below the tutorial floor of 900
// taxonomy: 41 tags appear on a single article (limit 3)
```

Grouping by file rather than by rule matters when an article has several problems. A writer fixing one file should see everything wrong with that file in one place, not four separate runs of the pipeline.

The audit should also write a report artifact. When a build fails on a pull request, attaching the full report as an artifact saves the reviewer from scrolling a truncated log.

```yaml
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: content-audit
          path: work/content-audit/
```

## Separate blocking checks from advisory ones

Not every finding should block a deploy. A missing description is a defect; a category used by two articles is a judgment call. If everything blocks, the team learns to bypass the gate.

Two lists are enough: errors exit non-zero, warnings print and pass. The audit script already distinguishes them, so the workflow only needs to preserve the distinction in its output.

```bash
npm run audit:content || { echo "::error::content audit failed"; exit 1; }
```

Using the `::error::` annotation makes the failure appear on the pull request's file view rather than only in the log, which shortens the loop for whoever has to fix it.

## Do not run the deploy on a failed check

The most common wiring mistake is a deploy workflow that triggers on push independently of the check workflow. The result is a site that deploys while its verification job is still running, and occasionally deploys a commit that then fails verification.

The fix is a dependency between jobs, not a second trigger:

```yaml
  deploy:
    needs: verify
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
```

`needs: verify` means the deploy job does not start unless the verification job succeeded. That is the whole gate; everything else is reporting.

## Keep the workflow runnable locally

A CI script that only exists in YAML cannot be debugged without pushing. Mirror the steps in a `package.json` script so the same sequence runs on a laptop:

```json
{
  "scripts": {
    "verify": "npm run check && npm test && npm run audit:content && npm run build"
  }
}
```

The workflow then calls `npm run verify`, and the local and remote paths cannot diverge. When CI fails, the first question — "does this fail locally?" — has a one-command answer.

## Cache the right things

Caching `node_modules` saves a minute and occasionally serves a stale dependency tree. Caching the npm download cache and letting `npm ci` rebuild `node_modules` is the safer trade.

```yaml
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
```

The `cache: npm` option handles this correctly by keying on the lockfile hash. A manual cache keyed on `package.json` will miss a lockfile-only change, which is exactly the change that breaks a build.

<figure class="evidence-figure"><img src="/images/evidence/ci-build-checks-astro/evidence.png" alt="Astro build output showing content sync, route generation, and completed build steps"><figcaption>Recorded build for this site. The steps shown here are the same ones the CI job runs; a build that passes locally but fails in CI almost always differs in Node version or lockfile state.</figcaption></figure>

## Verification

Push a branch with a deliberate violation — a short description, or a body below the word floor — and confirm the workflow fails at the audit step rather than at the build. Then confirm the deploy job did not run.

Remove the violation and confirm the pipeline passes and deploys. Finally, check that the failing run produced the audit artifact, and that the artifact contains the same violations shown in the log.

If the pipeline passes with a known-bad article, the audit is not reading the file you think it is. Check the content directory path and the file extension filter before changing anything else.

## Limitations and recommendation

CI checks enforce what is mechanizable. They cannot tell whether an article is accurate, whether its example actually runs, or whether the claim matches the evidence. A site can pass every gate and still be wrong.

The recommendation is to keep the gate narrow and fast. Four steps that run in under two minutes will be kept; a fifteen-minute pipeline with twelve checks will be disabled the first time it blocks an urgent fix. Add a check when a specific defect has shipped twice, not in anticipation of every possible defect.

Continue with [deploying to Cloudflare Pages](/blog/deploy-astro-to-cloudflare-pages/) and [rolling back without losing the diagnosis](/blog/rollback-static-site-deployments/).
