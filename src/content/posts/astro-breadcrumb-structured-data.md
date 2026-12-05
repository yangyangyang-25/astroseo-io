---
title: "Breadcrumb Structured Data in Astro"
description: "Add BreadcrumbList markup that matches the visible trail: the required fields, the position rule that breaks most implementations, and how to test the result."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Structured Data", "Astro"]
draft: false
seoTitle: "Breadcrumb Structured Data in Astro"
seoDescription: "Add BreadcrumbList markup that matches the visible trail: the required fields, the position rule that breaks most implementations, and how to test the result."
---

```bash
grep -n "breadcrumb\|Breadcrumb" src/components/Breadcrumbs.astro | head -4
```

<figure class="evidence-figure"><img src="/images/evidence/astro-breadcrumb-structured-data/evidence.png" alt="Terminal output locating breadcrumb markup in the source tree" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Markup that appears on one template and not another is the usual reason a breadcrumb trail renders without structured data.</figcaption></figure>

Breadcrumb markup is one of the few structured data types that a small site can implement completely. It has three required fields, no ambiguity about nesting, and a direct visible counterpart that a reviewer can compare against.

It is also one of the most commonly invalid, because the position numbering is easy to get wrong and the last item is easy to omit.

## What the markup claims

A `BreadcrumbList` is an ordered list of `ListItem` entries. Each entry has a `position`, a `name`, and an `item` URL.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Blog", "item": "https://example.com/blog/" },
    { "@type": "ListItem", "position": 3, "name": "Article title", "item": "https://example.com/blog/article/" }
  ]
}
```

The claim is a hierarchy, not a navigation menu. Search engines use it to replace the URL in a result with a readable path, which is the entire benefit: a result that reads `example.com › Blog › Article title` is easier to parse than a raw URL.

## Position starts at one and has no gaps

`position` is one-based and sequential. The first item is `1`, the second `2`, and so on. A list that starts at `0`, skips a number, or repeats one is invalid.

The error is common because loops in templates often start at zero. A `map((item, index) => ...)` produces `0, 1, 2`, and the markup is rejected while looking plausible.

The fix is to add one inside the map, and to keep the numbering in the same place as the list generation so the two cannot drift.

## The last item is the current page

The final entry should be the page itself, with its own URL and name. That is what makes the trail end at the reader's location rather than one step above it.

Some implementations omit the `item` on the last entry, on the theory that the current page does not need a link. That produces an item with a name and no URL, which is valid in the vocabulary but produces inconsistent rendering across tools.

The simplest rule is to include the URL for every item, including the last. A self-referencing breadcrumb is not a mistake; it is the shape the documentation describes.

## Generate it from the same data as the visible trail

The most reliable implementation builds the JSON-LD and the rendered breadcrumb from one array. Two separate sources is how the markup ends up claiming a hierarchy the page does not show.

In Astro, a layout can accept a `breadcrumbs` prop, render the visible trail from it, and serialise the same array into a script tag. One array, two outputs, no drift.

```astro
---
const { breadcrumbs } = Astro.props;
const jsonLd = {
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  itemListElement: breadcrumbs.map((crumb, i) => ({
    "@type": "ListItem",
    position: i + 1,
    name: crumb.label,
    item: new URL(crumb.href, Astro.site).href,
  })),
};
---
<script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />
```

`set:html` is required; a plain expression would escape the JSON into text. The `Astro.site` base makes the URLs absolute, which the vocabulary expects.

## Where the markup belongs in the layout

The script tag can live in the post layout, in a shared SEO component, or in the page itself. The choice matters for maintenance rather than for validity.

Putting it in the layout means every route that uses the layout gets the markup whether or not it renders a visible trail. That produces pages whose structured data claims a hierarchy the page does not show, which is worse than no markup at all.

Putting it in a component that receives the trail as a prop keeps the two together: the component renders the visible list and the script from the same array, and a route that does not pass the prop emits neither.

The page-level approach is the most explicit and the easiest to forget when a new template is added. It works for a site with three templates and breaks at ten.

A workable rule: the breadcrumb component owns both outputs, and a route either uses it or has no breadcrumb at all. That makes the presence of the visible trail and the presence of the markup the same decision.

## Match the visible trail, not the URL structure

The breadcrumb does not have to mirror the path. A post at `/blog/category/article/` can show `Home › Blog › Article` if the category page is not a real destination.

What it must do is match what the visitor sees. If the markup says three levels and the page shows two, the structured data is describing a different page.

That matters for review: a reviewer opens the page, reads the visible trail, and compares. A mismatch is treated as misleading markup rather than as a harmless simplification.

## Test the rendered output, not the template

The markup only counts if it survives to the response. A layout that renders the script inside a conditional, or a component that is imported but not used on the route, produces nothing.

Two checks are enough. Fetch the page and confirm the `application/ld+json` block contains `BreadcrumbList`. And run the URL through a structured data validator, which reports position gaps and missing fields that a visual check misses.

```bash
curl -s https://example.com/blog/example/ | grep -o '"@type":"BreadcrumbList"' | head -1
```

An empty result means the block is missing, escaped, or rendered as text. All three look identical in a browser.

## Verification

Check four things after adding the markup.

The block appears once per page, not twice from a layout and a component. Positions start at one and have no gaps. Every item names an absolute URL. And the visible trail matches the markup item for item.

```bash
curl -s https://example.com/blog/example/ | grep -c 'ListItem'
```

A count that does not match the number of visible crumbs is the fastest signal that the two are generated from different data.

## Limitations and recommendation

This guide covers `BreadcrumbList` for a static Astro site. It does not cover `SiteNavigationElement`, which describes menus rather than hierarchy, or the display rules each search engine applies before showing a breadcrumb in a result.

The recommendation is to generate both outputs from one array, number from one, and include the current page as the last item. Then verify on the rendered page rather than in the template.

Continue with [schema markup for a static blog](/blog/schema-markup-static-blog/) and the [internal linking guide](/blog/astro-internal-linking-guide/).
