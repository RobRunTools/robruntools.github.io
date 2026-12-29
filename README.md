# ROB RUN Tools

Calculators, an unlock tree and quick answers for ROB RUN. Fan-made, not affiliated with ROB RUN or Kefir.

**Site:** https://robruntools.github.io

| Page | What it does | Data |
|---|---|---|
| [Home](https://robruntools.github.io/) | Live wipe clock for your server (set from Server lifetime, the Federal raid in countdown, or the daily opening it joined) that copies to Discord with timestamps, shares as a link (`?wipe=`) and saves a calendar file with reminders; next fresh EU and East US servers; clan conflict timers; your cut and cash pile; an estimate of the jail time your stuff turns into at the raid; and jail time goals (servers to the next unlock, tattoo or Seasoned servers) | Kefir's Nov 4 schedule: EU 5 PM UTC, East US 8 PM New York time, wipe 7 days after opening. Sentence: community estimate of about 1 year per $500,000, 40% for property, 40-year cap per server since Dec 4. Conflicts, tattoo steps and Lenny's debt: `data/base.json` |
| [Split calculator](https://robruntools.github.io/split/) | Splits each run, tracks your cut, averages, best run, cash per hour, session length and past wipes. Stamps milestones and offers to file old runs when your server wipes | Saved in your browser |
| [Unlock tree](https://robruntools.github.io/upgrades/) | Larry's Shipments laid out like the game, with plan totals, copy for Discord and a share link (`?plan=`) | [robrungame.com planner](https://robrungame.com/planner/) (173 unlocks: Smoke Grenade removed Nov 17, Barbed Wire added Dec 18), rechecked Dec 22, 2026 |
| [Price check](https://robruntools.github.io/items/) | Fence prices for 396 items at your Notoriety level (1 to 5), haul builder, logs a haul as a run, shares a haul as a link (`?haul=`), marks and filters anything a collection set needs, `?q=` links straight to an item | [ROB RUN Wiki open data](https://robrunwiki.com/en/data/), game version 0.7.0, with game-client names from [robrun.info](https://robrun.info/en/items/) and Dec 18 additions (each item lists its source) |
| [Collection tables](https://robruntools.github.io/collections/) | All 34 sets, the 108 items to keep, crate payouts, a tracker for the sets your table is showing, copy for Discord | Set recipes by item ID from [robrun.info](https://robrun.info/en/guides/collections/), cross-checked with Timesaver, outputlag and robrunstatus.com, Dec 20, 2026 |
| [Base](https://robruntools.github.io/base/) | Decoder calculator (raiding: Decoders per tier, hacking time and the quickest mix from what you carry; defending: what raiders need and what your fuses cost) and a grow room calculator (per harvest, per hour, setup and payback). Both copy for Discord; bases share as a link (`?base=`) | `data/base.json`: building security, fuse and Decoder values that at least two of Timesaver, ZAP-Hosting, ROB RUN Wiki and KeenGamer agree on; grow room numbers from ROB RUN Wiki, robrunstatus.com and Timesaver; prices from `shipments.json`. Checked Dec 26, 2026 |
| [Gear](https://robruntools.github.io/gear/) | 46 guns in a sortable table with damage per second, a three-way head to head (`?w=` link), and 11 cars | `data/gear.json`: gun stats from [robrungame.com](https://robrungame.com/weapons/) (game data 0.7.0), spot-checked against ROB RUN Wiki; car handling from [ROB RUN Wiki](https://robrunwiki.com/en/vehicles/); prices from `shipments.json`. Checked Dec 26, 2026 |
| [FAQ](https://robruntools.github.io/faq/) | Wipes, cash, dying, selling, unlocks, base raids, cops, mail, patch log | Kefir's Steam, Discord, Telegram and X posts, checked Dec 29, 2026 |

Every page has a search (the Search button, or Ctrl/⌘ K) that covers items, unlocks, collection sets, FAQ answers and the tools themselves. Share links fill in a crewmate's page but never overwrite what you saved without asking: if you already have something, it offers Load it or Keep mine. The home page shows the latest patch from `data/meta.json`.

Plain HTML, CSS and JavaScript with no build step.

## How it's put together

- `assets/site.css`: colors (taken from the crew logo: navy, orange, mint), type, nav, panels, buttons, motion. Every page uses it.
- `assets/logo.png` and sizes: the crew logo, with `favicon-32.png`, `apple-touch-icon.png` and `og.png` for link previews in Discord.
- `assets/site.js`: shared behaviour (`window.RR`): site search (`RR.openFind`), the data-checked date and latest patch (`RR.meta()`), the wipe clock (`RR.wipe`, `RR.wipeClock`, with its share link and calendar file), copying (`RR.copy`) and full links (`RR.absUrl`), milestone stamps, the laundering-desk cash pile, the sliding nav highlight, the section jump bar, animated collapsibles, back-to-top, toasts and the money count-up. Respects reduced motion.
- `assets/fonts/`: self-hosted Big Shoulders Display and Instrument Sans (SIL OFL) and Permanent Marker (Apache 2.0).
- `assets/icons.js`: `window.RRI`, about 100 item and unlock icons drawn from scratch as SVG. `RRI.tile(id, category, rarity)` gives the rarity-tinted slot used on the price check, haul and collection pages.
- No game art is used: Kefir's EULA doesn't allow copying it without written permission. If Kefir says yes, art can replace the drawn icons in `icons.js`.
- Cache busting: every page loads the shared files with `?v=` set to the first 8 characters of the md5 of `site.css`, `site.js`, `icons.js` and the logo files: `cat assets/site.css assets/site.js assets/icons.js assets/logo*.png assets/favicon-32.png assets/apple-touch-icon.png | md5sum | cut -c1-8`. Change any of them and re-stamp all pages.

## Data

`data/shipments.json`, one entry per unlock:

```json
{ "id": "longhorn_wild", "name": "Longhorn Wild", "branch": "Vehicles", "tier": "III", "settlement": 3,
  "unlock": 500000, "buy": 4500000, "city": null, "jail": 0, "after": "royal_e", "url": "https://robrungame.com/items/longhorn-wild/" }
```

`after` is the id of the unlock that has to come first (`null` for the first one in a branch). `jail` is years of accumulated jail time.

`data/items.json`, one entry per item with a fence price:

```json
{ "name": "Gold Bar", "category": "Valuables", "rarity": "Legendary", "min": 52000, "max": 78000, "id": "gold_bar_1" }
```

`data/base.json`: `raid` (structures with base security and fuse slots, fuse and Decoder points, the bunker bonus, 12 seconds per Decoder), `grow` (tables, bushes, cycle time, upgrade speed-ups by shipment id, bag prices), `conflicts` (UTC times; East US districts run `usDistrictOffsetHours` later) and `authority` (tattoo steps, Seasoned servers, per-server cap, Lenny's debt). Prices and settlement levels are always looked up in `shipments.json` by id.

`data/gear.json`: `weapons` (per-bullet body and head damage, `pellets` for shotguns, rpm, mag, reload; unlock and price come from `shipments.json`, `value` only for guns outside the tree), `cars` (0-100 speed, acceleration and handling) and `trees` (the unlock lines used as filters). Damage per second is worked out on the page: body x pellets x rpm / 60, and with reloads, one mag's damage over the time to empty and reload it.

`data/meta.json`: `checked` (the date shown in every footer) and `latest` (the patch line on the home page). Update both whenever the data is rechecked.

Items price at Notoriety: `min` is Notoriety 1 and `max` is Notoriety 5. Fence items scale 1, 1.1, 1.2, 1.35, 1.5 and cargo 1, 1.05, 1.1, 1.15, 1.25 (from robrun.info).

`data/collections.json`: `tiers` (crate and payout per tab), `sets` (each with item ids and quantities) and `items` (game name, rarity, fence price, whether a shop sells it).

A note on names: ROB RUN Wiki's English names differ from the game's for a few item IDs (for example `alcohol_4` is the Happy Forester Bottle in game and Krystal Light Bottle on the wiki). The site uses the game's names and keeps the wiki name as `aka`, so search finds either.

Saved in the browser (same site, so the pages share them): `robrun-split-v1` (runs and goal), `robrun-collect-v1` (collection ticks and pinned sets), `robrun-sentence-v1` (sentence estimate inputs), `robrun-unlocks-v2` (plan and owned), `robrun-haul-v1` (haul: `{items, crew, lvl}`), `robrun-wipe-v1` (wipe clock: `{at, how, region}`; after the raid it asks you to set it for your new server), `robrun-base-v1` (Decoder calculator and grow room), `robrun-gear-v1` (gun filter, sort and head to head), `robrun-conflict-v1` (conflict timer region). The jail time goals live in `robrun-sentence-v1` next to the sentence inputs (`gNow`, `gPer`, `gGoal`, `gDebt`).
