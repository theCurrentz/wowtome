# One item page and chrome

Ticket: https://github.com/theCurrentz/wowtome/issues/18  
Depends on: [URL scheme](https://github.com/theCurrentz/wowtome/issues/5), [Project shape](https://github.com/theCurrentz/wowtome/issues/8), [CDN and cache](https://github.com/theCurrentz/wowtome/issues/9), [Encyclopedia URL type list](https://github.com/theCurrentz/wowtome/issues/17), [Blizzard IP](https://github.com/theCurrentz/wowtome/issues/10), [Official icon and map image URLs](https://github.com/theCurrentz/wowtome/issues/21), [Drop-rate precedence](https://github.com/theCurrentz/wowtome/issues/4), [Public host and brand](https://github.com/theCurrentz/wowtome/issues/20), [Static catalog now, D1 later](https://github.com/theCurrentz/wowtome/issues/2).

This file is the locked page spec. The GitHub ticket holds the same Answer.

## Question

How should one item page and chrome look and behave (cache-friendly, exquisite, no ads, Classic Era on the first screen)?

## Answer

One column. Few regions. High craft. Pre-rendered HTML. No ads. Classic Era is visible in the first viewport with JavaScript off.

The prototype Entity is item `19019` (Thunderfury). The URL is `/{version}/{type}/{id}` plus optional slug: `/era/item/19019`. Chrome is shared for every encyclopedia Type. This ticket does not design list doors, search, or other Types.

### Layout

Single column. Max measure 42rem. Centered. No Wowhead three-column grid. No tab strip. No sidebar.

Document order:

1. Header (chrome)
2. Identity (name, Version, type line, icon or text fallback)
3. Facts (bind, unique, slot, damage, stats — Snapshot fields as HTML)
4. Sources (Loot edges as one table)
5. Footer (chrome)

Identity plus the affiliation line plus “Classic Era” must fit a 360×640 first viewport. Facts and Sources may sit below the fold.

### First screen

The first viewport states, in this order:

- Site name **WoW Tome** (text, not a Blizzard mark or game logo)
- Version **Classic Era** (words, not only `/era` in the URL)
- One line: not affiliated with Blizzard Entertainment
- Entity name as `h1`, quality as text and as color
- Item id as muted text
- Type line: quality, bind or unique if present, slot or subclass (example: `Legendary Unique One-hand Sword`)

The HTML `title` is `{Name} — Classic Era — WoW Tome`. The tab shows Era without a click.

### Chrome

**Header (one row):** wordmark “WoW Tome” links to `/era`. Version text “Classic Era” is visible on the right. No flavor picker. No login. No language control. No search field (search is still fog). No hamburger. No Blizzard art.

**Nav:** none in the header. Twelve Type tokens in the footer as text links to `/{version}/{type}` ([Encyclopedia URL type list](https://github.com/theCurrentz/wowtome/issues/17)). That is the encyclopedia door, not a mega-menu.

**Footer:** nominative “World of Warcraft® Classic Era”. Affiliation line again. Blizzard copyright notice. Link to the GitHub Snapshot Query door. Site code is GPL-3. No donate block. No social widgets. No ad slots.

**Skip link** to `main` is the first focusable control.

### Drop rates

Follow [Drop-rate precedence](https://github.com/theCurrentz/wowtome/issues/4), not the short SQL note in [Snapshot schema](https://github.com/theCurrentz/wowtome/issues/6).

One table. Caption: `Sources`. Columns: Source (link to the other Entity), Kind (drop, vendor, object, …), Chance.

Each row shows **one** primary percentage and its glossary label:

| N (Observed trials) | Primary | Secondary |
| --- | --- | --- |
| none, or N below 100 | Seed if present, else Designed | none |
| N from 100 to 999 | Observed, with n | Seed, muted, if present |
| N 1000 or more | Observed, with n | none (Seed replaced) |

Write `4.1% Observed (n=412)`. Write `3.9% Seed`. Write `Designed` when that is the primary (vendor often `100% Designed`). Write an em dash when no chance exists. Do not write `0%` for a missing rate. Do not crawl Wowhead. Do not show three rates as equals.

Kind is a column, not a second widget. Vendor buy and quest reward stay Designed then Seed ([Addon events, privacy, consent](https://github.com/theCurrentz/wowtome/issues/16)).

### Icons

[Official icon and map image URLs](https://github.com/theCurrentz/wowtome/issues/21): Snapshot stores the icon **name** as text. Do not ship `.blp` files or `wow.zamimg.com`.

The page is complete without a bitmap. The name and facts do not depend on an image.

If Distill has a current Item Media URL (JPEG on `render.worldofwarcraft.com`, refresh ≤ 30 days): one `<img>` hotlink, `alt` = item name, width and height set (56×56 CSS px is enough). Bytes stay on Blizzard’s render host, not in Pages and not in the Snapshot.

If there is no media URL: a square with the quality color and the icon file name as text (or the first letter if the name is long). No blank hole.

Do not call Battle.net from the browser. Do not put an access token in HTML. Spell icons and maps are out of scope on this item page.

### Classic Era and no ads

“Classic Era” appears in the header, in `title`, and in the identity block. `/` still redirects to `/era` ([URL scheme](https://github.com/theCurrentz/wowtome/issues/5)).

Zero ad slots. Zero trackers. Zero donate asks. Steward pays ([Who pays with no ads](https://github.com/theCurrentz/wowtome/issues/15)).

### HTML vs enhancement

**HTML + CSS (required, cacheable, JS off):** chrome, identity, facts, sources, notices, quality color classes, links to other Entities, canonical URL.

**Not in v1 HTML:** tabs, hover-only tooltips, comments, comparison drawers, cookie banners, analytics.

**Enhancement (later, optional):** D1 live Observed counters may replace the static Observed cell ([Static catalog now, D1 later](https://github.com/theCurrentz/wowtome/issues/2)). Search is fog. Until those doors exist, Distill bakes Observed into the page.

No Worker on the HTML request ([CDN and cache](https://github.com/theCurrentz/wowtome/issues/9)). Cookies off. Personalization off. `Cache-Control` on HTML as in that ticket.

### Typography and color (spec, not pixels)

Two families, both system: UI sans `ui-sans-serif, system-ui, sans-serif`; Entity name serif `ui-serif, Georgia, "Times New Roman", serif`. No Friz Quadrata. No client UI font. No webfont on the prototype (keeps TTFB and privacy).

Canvas: near-black, not client parchment. Body text off-white. Muted secondary text. One catalog accent for links and the Version word (ink gold, not Blizzard blue, not Wowhead orange). No Blizzard logos. No gold border art from the client.

Quality color is a CSS custom property per quality token. Pair every color with the quality word in the type line. In-game quality hues are nominative (Poor through Legendary). Uncommon green on small text must still meet WCAG 2.2 AA; darken the green if it fails.

Focus: a 2px visible outline. Target size ≥ 24px for chrome links. `prefers-reduced-motion`: no required motion. Dark default. Light theme is out of this ticket.

### Accessibility

`lang="en"`. Landmarks: `header`, `main`, `footer`. One `h1`. Sources use a real `table` with `th` and a caption. Links have text, not icon-only. Quality is not color-only. Images have `alt`. All facts are available without hover. Keyboard order matches document order.

### What one prototype page must prove

1. `/era/item/19019` (optional slug) with **Classic Era** in the first viewport and in `title`.
2. Header and footer with no ads and with the affiliation line on the first screen.
3. Identity, facts, and sources readable with JavaScript disabled.
4. Loot rows that show Observed / Seed / Designed with the N gates above.
5. Icon media hotlink **and** icon text fallback (two states).
6. Fully static HTML+CSS: no cookies, no Worker, cache headers legal for Pages.
7. Quality as word plus color.
8. At least one link to another Type (`npc` or `object` source).

It does not prove search, locales, D1, list doors, map art, comments, or accounts.

## Later throwaway prototype

Use **Astro**, one page, throwaway branch `prototype/item-page`. Astro matches the likely SSG: HTML-first, zero JS by default, Cloudflare Pages without Functions ([CDN and cache](https://github.com/theCurrentz/wowtome/issues/9)). Do not use a lone hand-written HTML file (it would not prove routing or hashed CSS). Do not use Next.js (SSR/Functions fight “no Worker on HTML”).

Hardcode Entity `19019` and three Loot edges that cover Observed, Seed, and Designed. Switch icon state with `?icon=media` and `?icon=text`. No Snapshot. No Battle.net client. `pnpm astro dev` (or the repo task runner once it exists) is enough to run. Capture on that branch; do not merge to main.

This ticket does not lock the production SSG. That choice stays fog until a dedicated decision.
