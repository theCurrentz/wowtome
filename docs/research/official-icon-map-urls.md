# Official icon and map URLs

Ticket: https://github.com/theCurrentz/wowtome/issues/21  
Depends on: https://github.com/theCurrentz/wowtome/issues/10 (`docs/research/blizzard-ip.md` on branch `research/blizzard-ip`)  
Observed: 18 August 2026.

This note is not legal advice. Blizzard may change or revoke APIs and fan licenses at any time.

## Question

Issue 10 forbids shipping client icons and maps in the Snapshot. What first-party URLs or APIs (if any) may a free fan site use to **display** item and spell icons and maps, and what is the fallback if none exist?

Third-party hosts such as `wow.zamimg.com` are out of scope as a Blizzard license.

## Answer (gist)

**Item icons:** Yes, through the Battle.net Game Data API. For Classic Era, call Item Media with namespace `static-classic1x-{region}`. Use the JPEG URL in the JSON `assets` list (host `render.worldofwarcraft.com`). That image is API Data. Keep the API Terms: registered Application, free to players, 30-day TTL, Blizzard as source, no Blizzard mark in the site title or URL.

**Spell icons:** No Classic Era spell-media API in Blizzard’s published Classic endpoint list. Do not invent a spell URL.

**Zone and minimap art:** No first-party map-tile API or documented map JPEG path for Classic Era. FAQ “maps” means player-made editor maps, not World of Warcraft zone bitmaps.

**Fallback:** Display unaltered in-game screenshots under the Legal FAQ fan-site license. Keep notices. Do not put `.blp` icons or minimap tiles in the Snapshot. Store only identifiers (item id, spell id, icon file name, map id, XY). `wow.zamimg.com` is not first-party.

---

## 1. Item icons (first-party)

### API (Blizzard owns this)

Register an OAuth client on the Battle.net Developer Portal. Use the client-credentials token. Rate limit: 36,000 calls per hour. [API]

Classic Era static namespace is `static-classic1x-{region}` (`us`, `eu`, `kr`, `tw`, `cn`). Progression Classic uses `static-classic-{region}`. Blizzard staff stated this when Era and Progression split. [ERA]

Item Media path (same path as the 2019 Classic launch list):

```
GET https://{region}.api.blizzard.com/data/wow/media/item/{itemId}?namespace=static-classic1x-{region}&locale=en_US
Authorization: Bearer {access_token}
```

Blizzard staff listed `/data/wow/media/item/{id}` for Classic at launch (then with `static-classic-{region}`). [CLASSIC2019]

The JSON is not an image. It lists assets. Retail-shaped examples on Blizzard’s API forums look like:

- `key`: `icon`
- `value`: `https://render-us.worldofwarcraft.com/icons/56/{iconName}.jpg`

[FORUM-CORB] [FORUM-CLASS]

On 18 August 2026, `https://render-us.worldofwarcraft.com/icons/56/inv_sword_39.jpg` returned HTTP 302 to `https://render.worldofwarcraft.com/us/icons/56/inv_sword_39.jpg` (JPEG 200, `access-control-allow-origin: *` on the 302). That host is first-party (`worldofwarcraft.com`). Guessing icon names without a media document is not the documented API.

Do not put the `us.api.blizzard.com/.../media/item/...` URL in an `<img src>`. That URL returns JSON. [FORUM-CORB]

### License for display

Item Media JSON and the linked render JPEG are “Data” under the Developer API Terms. [API]

Rules that bind a Catalog Query door:

- Register the Application. Do not use the key for an unregistered app.
- Distribute Data to end users for personal use through that Application only.
- Do not charge for API features. Do not sell, license, or transfer the Data.
- Keep Data dynamically available. Maximum 30-day TTL on Data from the APIs.
- Name Blizzard as the source. Do not imply endorsement.
- The Application must not put a Blizzard trademark in its title or URL (issue 10 already flags `wowtome.com`).
- On termination, delete copies of the Data.

A Snapshot that stores JPEG bytes or frozen media JSON past 30 days does not match [API]. Hotlink or re-resolve the media document on a 30-day (or shorter) refresh. Do not treat render JPEGs as GPL-3 project files.

### What this is not

The old Community (Armory) API is retired. Historical `media.blizzard.com` icon templates appear in old Diablo III developer docs, not as the current WoW Game Data media host. [D3-IO] A TLS HEAD to `https://media.blizzard.com/wow/icons/56/inv_sword_39.jpg` on 18 August 2026 failed (exit 60). Do not plan on that host.

---

## 2. Spell icons (no Classic Era first-party media API)

Blizzard’s 2019 Classic Game Data list includes playable race, playable class (media), power type, item (media), item class, creature (display media), creature type, creature family (media), and guild crest (media). It does not include spell or spell media. [CLASSIC2019]

A 2020 Blizzard patch-note post added profession and recipe media for **Battle for Azeroth**, and said those notes **do not** describe the Classic API. [PATCH2020]

Retail Game Data has spell search and spell media. This research found no Blizzard staff post that adds those endpoints to Classic Era (`static-classic1x`). A community reply on Blizzard’s forum said the spell API is not supported on Classic; that reply is not a Blizzard contract. [FORUM-SPELL]

Implication: the site may show a spell’s icon only if another **Classic Era** media document returns that JPEG (for example an item that uses the same icon file), or via the screenshot fallback in section 4. Do not scrape `wow.zamimg.com`.

---

## 3. Maps (no first-party tile API)

### What “maps” means in Blizzard policy

Legal FAQ “home-made maps” and Trademark Guidelines “Custom Maps” mean player-made Warcraft / StarCraft editor maps. They are not World of Warcraft zone or minimap bitmaps. [FAQ] [TMG]

Issue 10: client world-map and minimap art is visual game content. The Catalog must not copy those files into the Snapshot. [IP10]

### Game Data API

[CLASSIC2019] does not list map, zone, or map-media endpoints.

Unauthenticated `GET https://us.api.blizzard.com/data/wow/map/index?namespace=static-classic1x-us` returned HTTP 404 from Blizzard on 18 August 2026 (no token). That is not proof a tokened call would work. It is proof there is no public anonymous map index.

Guessed JPEG `https://render.worldofwarcraft.com/us/zones/elwynn.jpg` returned HTTP 403.

No Blizzard-owned document found that publishes a Classic Era zone-tile URL template for fan sites.

### Official marketing pages

`worldofwarcraft.com` and `us.battle.net/wow` show current retail marketing art. That is not a documented Classic Era in-game map CDN, and it is not a per-map-id tile set.

---

## 4. Fallback if the API does not cover the art

Use the Legal FAQ fan-site license. [FAQ]

Blizzard grants a personal, non-exclusive, non-transferable, non-assignable license to use and display, for home, noncommercial and personal use only, one copy of material from blizzard.com, including images from the software (this FAQ also covers in-game screenshots). Keep all copyright and other notices. Do not sublicense. Title does not transfer. Do not alter, disassemble, decompile, reverse engineer, or otherwise modify the content. Blizzard may revoke the license at any time. Do not put the material on sites with hacks, cheats, or other content Blizzard finds objectionable.

Practical Catalog split:

| Need | First-party display path |
| --- | --- |
| Item icon | Item Media → render JPEG, under [API] |
| Spell icon | No Classic Era media API. Screenshot of the spell in the game UI, under [FAQ], or skip the image |
| Zone / minimap | No tile API. Screenshot of the in-game map, under [FAQ], or skip the image and keep map id + XY as numbers |
| Icon file name in Snapshot | Identifier only (text), not the bitmap |

Do not treat Wowhead / `wow.zamimg.com` as a Blizzard-licensed substitute.

---

## 5. Classic Era specifics

| Topic | Fact | Source |
| --- | --- | --- |
| Era namespace | `static-classic1x-{region}`, `dynamic-classic1x-{region}` | [ERA] |
| Progression namespace | `static-classic-{region}` (today also used for later Classic progressions; check current portal if Distill ever leaves Era) | [ERA] [FORUM-ITEM2026] |
| Item Media | Documented for Classic in 2019; use Era namespace for Version `era` | [CLASSIC2019] |
| Spell Media | Not in the Classic list | [CLASSIC2019] |
| Map tiles | Not in the Classic list | [CLASSIC2019] |
| Portal HTML | `develop.battle.net` and `community.developer.battle.net` Game Data pages did not yield readable endpoint text without the live portal app (18 August 2026). Staff forum posts are the durable first-party text. | Fetch of those URLs |

---

## What this note does not decide

- Whether the Steward registers a Battle.net API client.
- Host and brand (issue 10).
- Locale strings or music.

## Sources

| Id | Owner | URL |
| --- | --- | --- |
| API | Blizzard Developer API Terms of Use (1 October 2019) | https://www.blizzard.com/en-us/legal/a2989b50-5f16-43b1-abec-2ae17cc09dd6/blizzard-developer-api-terms-of-use |
| FAQ | Blizzard Legal FAQ (fan sites, screenshots) | https://www.blizzard.com/en-us/legal/c1ae32ac-7ff9-4ac3-a03b-fc04b8697010/blizzard-legal-faq |
| TMG | Blizzard Entertainment Trademark Usage Guidelines | https://www.blizzard.com/en-us/legal/38fd0408-8431-469a-99bc-2cd9eb9462c8/blizzard-entertainment-trademark-usage-guidelines |
| CLASSIC2019 | Blizzard staff (Veltarii), Classic Game Data endpoints | https://us.forums.blizzard.com/en/blizzard/t/world-of-warcraft-classic-api-endpoints/346 |
| ERA | Blizzard staff (Korakk), Classic Era namespaces | https://us.forums.blizzard.com/en/blizzard/t/wow-classic-era-realm-apis/16812 |
| PATCH2020 | Blizzard staff (Araspir): BFA notes; not Classic | https://us.forums.blizzard.com/en/blizzard/t/world-of-warcraft-api-patch-notes-20200414/5680 |
| FORUM-CORB | Blizzard API forum (how to use media `assets[].value`) | https://us.forums.blizzard.com/en/blizzard/t/wow-api-corb-error-for-nesting-api-call/16101 |
| FORUM-CLASS | Blizzard API forum, example `render-us.worldofwarcraft.com/icons/56/` | https://us.forums.blizzard.com/en/blizzard/t/playable-class-media-issues/4971 |
| FORUM-SPELL | Forum thread (Classic spell search; community claim of no Classic spell API) | https://us.forums.blizzard.com/en/blizzard/t/media-search-finding-spell-icons/16683 |
| FORUM-ITEM2026 | Forum: Classic item docs vs Era namespace | https://us.forums.blizzard.com/en/blizzard/t/wow-classic-datawowitemitemid-results-in/56949 |
| D3-IO | Archived Battle.net IO docs (`media.blizzard.com` for Diablo III icons) | https://web.archive.org/web/20160701000000/https://dev.battle.net/io-docs |
| PORTAL | Current Game Data portal (JS app; not a stable text spec) | https://develop.battle.net/documentation/world-of-warcraft/game-data-apis |
| PORTAL-C | Classic Game Data portal path | https://community.developer.battle.net/documentation/world-of-warcraft-classic/game-data-apis |
| IP10 | wowtome issue 10 research | `docs/research/blizzard-ip.md` on `research/blizzard-ip` |

Live checks on 18 August 2026: `render-us.worldofwarcraft.com` 302 → `render.worldofwarcraft.com` JPEG 200; `media.blizzard.com` TLS fail; unauthenticated map index 404; guessed zone JPEG 403.
