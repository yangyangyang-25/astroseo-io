---
title: "Rollback a Static Site Without Losing the Diagnosis"
description: "Recover from a bad content or configuration release, preserve evidence, and verify that the restored deployment is actually healthy."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Deployment"
articleType: "troubleshooting"
tags: ["Deployment", "Diagnostics"]
draft: false
seoTitle: "Rollback a Static Site Without Losing the Diagnosis"
seoDescription: "Recover from a bad content or configuration release, preserve evidence, and verify that the restored deployment is actually healthy."
---

## The symptom

A deploy went out and something is wrong: a layout is broken, a redirect loops, or an article that should exist returns 404. The pressure is to roll back immediately, which is correct — and the pressure also erases the evidence that would explain what happened.

Both goals are achievable. Capture first, roll back second, and the diagnosis survives.

## Capture the failing state in under a minute

Four commands preserve almost everything you need. Run them before touching the deployment.

```bash
# 1. What the site returns for the broken path
curl -sI https://example.com/blog/broken-path/ | head -20

# 2. What the page body actually contains
curl -s https://example.com/blog/broken-path/ | head -40 > /tmp/failing-body.html

# 3. The commit currently deployed
git log -1 --format='%H %ad %s' --date=iso

# 4. The build log for that commit, if CI kept it
ls -la work/content-audit/ 2>/dev/null
```

Write the four outputs into a single note with a timestamp. The value is not the files themselves but the fact that the failing response is documented while it still exists.

## Roll back by promoting, not by reverting

On a platform with deployment history — Cloudflare Pages, Netlify, Vercel — the fastest recovery is promoting the last known-good deployment. It is one action, it does not require a build, and it restores the exact bytes that were serving before.

Reverting the commit and redeploying is slower and changes the repository state, which makes the post-mortem harder: the code that caused the failure is now buried under a revert, and reproducing it requires reverting the revert.

```bash
# Cloudflare Pages: list recent deployments, then promote one
npx wrangler pages deployment list --project-name example
```

If the platform has no promotion mechanism, revert and redeploy, but tag the failing commit first so it can be checked out later.

```bash
git tag broken-release-2026-12-04
git revert --no-edit <commit>
```

## Verify the restored deployment is actually healthy

A rollback that restores a page returning 500 is not a rollback. Confirm the same four things you would check after a normal release.

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/blog/known-good-article/
curl -sI https://example.com/blog/old-slug/ | grep -iE "^(HTTP|location)"
curl -s https://example.com/sitemap-0.xml | grep -c "<loc>"
```

Status codes, redirect behavior, and sitemap count. If the count differs from the pre-release baseline, the rollback restored a different build than you think.

## Distinguish content failures from configuration failures

The rollback is the same; the follow-up is not.

A content failure — a bad article, a broken image reference, a malformed table — is fixed by editing the article and redeploying. It rarely justifies a hotfix process.

A configuration failure — a base path change, a redirect rule, a header policy — affects every page and usually requires a rebuild plus a verification pass across multiple URL classes. These are the failures worth adding a check for.

| Failure class | Blast radius | Fix | Preventive check |
| --- | --- | --- | --- |
| Article body | One URL | Edit and redeploy | Content audit in CI |
| Metadata | One URL, search snippet | Edit frontmatter | Schema validation |
| Redirect rule | One URL, possibly a chain | Edit `_redirects` | Redirect target check |
| Base path or origin | Every URL | Revert config, rebuild | Post-deploy canonical check |
| Header policy | Every URL | Revert `_headers` | Header assertion in smoke test |

## Decide who can roll back

On a platform with deployment history, anyone with project access can promote a previous deployment. That is convenient and worth a policy: a rollback changes what every visitor sees, and it should be announced in the same channel as a release.

The practical rule is that whoever notices the failure may roll back without asking, and must record what they captured. Waiting for approval during an outage costs more than an occasional unnecessary rollback, because an unnecessary rollback is reversible and an outage is not.

## Reproduce the failure before fixing it

The most common wasted effort after a rollback is a fix that addresses a guess. Reproduce first.

```bash
git checkout broken-release-2026-12-04
npm ci
npm run build
npx serve dist -l 4321
curl -sI http://localhost:4321/blog/broken-path/ | head -10
```

If the failure does not reproduce locally, the difference is environmental: a header set by the host, a redirect applied at the edge, or a cache serving an older artifact. That distinction changes the fix entirely.

## Write the post-mortem while the evidence is fresh

A rollback note written a week later is a reconstruction. Write it the same day, using the captured outputs, and keep it to five lines.

```markdown
- Released: 2026-12-04 14:20 UTC, commit 8520dcc
- Symptom: /blog/example/ returned 404, homepage rendered without styles
- Captured: response headers, page body, deploy commit, build log
- Cause: base path reverted to "/" while the site is served from /repo/
- Check added: assert every generated asset path starts with the base
```

The cause line is the one that matters. "Configuration changed" is not a cause; "base path reverted while the serving path stayed" is. The difference determines whether the new check is specific enough to catch the next occurrence.

## Add the check that would have caught it

Every rollback should produce exactly one new automated check, chosen by asking what a script could have asserted before the deploy.

A broken redirect: assert that every redirect target returns 200.
A wrong canonical: assert that every canonical equals its sitemap entry.
A missing page: assert that the route list contains every published slug.
A broken layout: assert that a known element appears in the built HTML.

```bash
# Example: assert every redirect target resolves in the build output
while read -r from to status; do
  [ -f "dist${to%/}/index.html" ] || echo "dead redirect: $from -> $to"
done < <(grep -v '^#' public/_redirects | awk 'NF>=3')
```

Adding more than one check per incident produces a test suite nobody maintains. One check per real failure keeps the gate small and each assertion justified by an incident.

<figure class="evidence-figure"><img src="/images/evidence/rollback-static-site-deployments/evidence.png" alt="Build output used to confirm a static site release before and after rollback"><figcaption>Recorded build for this site. Rebuilding the suspect commit locally is what separates a content defect from an environmental one; the output shown here is the artifact that either reproduces or does not.</figcaption></figure>

## Verification

After the rollback and the fix, confirm five things before promoting the new release. The previously failing URL returns the expected status. A redirect source resolves in one hop. The sitemap count matches the pre-incident baseline. The homepage renders with correct asset paths. And the new check you added fails when you deliberately reintroduce the defect.

That last step is the only proof that the gate works.

## Limitations and recommendation

Rollback restores availability, not correctness. A site can be serving a healthy version that is weeks out of date, and the content that was supposed to publish remains unpublished. Track the rollback as an open item, not a resolved one.

The recommendation is to capture evidence before promoting a rollback, even when the pressure is to act immediately. The four commands take under a minute, and without them the post-mortem becomes a reconstruction from memory.

Continue with [making content quality a CI gate](/blog/ci-build-checks-astro/) and [deploying and verifying on Cloudflare Pages](/blog/deploy-astro-to-cloudflare-pages/).
