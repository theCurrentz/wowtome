# WoW Tome

The open Classic Era catalog: a Snapshot of game Entities and Loot edges, plus the public Query doors that expose it. This file is the glossary.

## Language

**WoW Tome**:
The project: public catalog, site, MCP, and collector addon for Classic Era.
_Avoid_: wcpindex, Wowhead clone, classicworld, planetwow

**Catalog**:
The versioned set of Entities and Loot edges that WoW Tome publishes.
_Avoid_: database (as the product name), dump, encyclopedia

**Snapshot**:
One frozen Catalog file for one Version, plus its manifest.
_Avoid_: database file, build artifact

**Distill**:
The offline join of client tables, world-SQL loot, and seed overlays that writes a Snapshot.
_Avoid_: ingest pipeline, ETL, scrape

**Entity**:
One named game object in a Snapshot, identified by `(type, id)` inside a Version.
_Avoid_: row, record, page (the HTML is not the Entity)

**Type token**:
The public `type` string in an Entity join key and URL (`item`, `npc`, `object`, and the rest of the encyclopedia list). Distill maps client names onto these tokens.
_Avoid_: creature, gameobject (as public type), table name, Wowhead type id

**Loot edge**:
A directed link from a source Entity to a destination Entity (usually an item) with a kind such as drop or vendor.
_Avoid_: drop, loot table (the SQL source is not the edge)

**Designed chance**:
The drop probability taken from world-SQL `ChanceOrQuestChance` after group resolve.
_Avoid_: true rate, Blizzard rate

**Seed chance**:
A percentage copied from a pinned third-party dump onto a Loot edge. Not live telemetry.
_Avoid_: Wowhead rate, observed rate

**Sample**:
One local opt-in record of a loot window: source Entity when the client has one, loot kind, item ids and counts, map id, normalized XY, client build, and UTC day.
_Avoid_: telemetry event, kill, ping

**Observed chance**:
A percentage computed from Samples on a Loot edge once trial counts meet the published N.
_Avoid_: live rate, real rate

**Version**:
A Catalog folder and URL prefix for one Classic flavor. This effort’s Version is `era`.
_Avoid_: expansion, patch, flavor (in URLs and join keys)

**Steward**:
The one GitHub account that merges PRs and hosts origin (`theCurrentz` until a second is named). The Steward does not claim ownership of the Catalog.
_Avoid_: owner, founder (as a legal role), council

**Query door**:
One public way to read the same Snapshot: GitHub file, CDN site, or read-only SQL MCP.
_Avoid_: API, REST, backend
