# Changelog

All notable changes are listed here. The version format follows [Semantic Versioning](https://semver.org/).

## [0.1.11] — Manifest install/update fix + Foundry v14

Fixes issue #2 ("Module JSON error").

- **Module installs and updates again.** The `pf2e` entry in `relationships.systems` declared `"type": "requires"`, but Foundry only accepts a package *type* there — `"world"`, `"system"` or `"module"`. The invalid value failed manifest validation and blocked installation and updates. Corrected to `"type": "system"`.
- **Verified for Foundry VTT v14.** Bumped `compatibility.verified` from `13` to `14`, so v14 no longer flags the module as untested. (`minimum` stays `13`, `maximum` stays `14`.)

## [0.1.10] — Per-character discounts actually work now

Fixes the two bugs from issue #1 ("Per Character Discounts buggy").

- **Discounts/surcharges now affect prices.** Until now the per-character discount was stored but never applied to anything — the price logic accepted a buyer but no caller ever passed one. A favored character now sees, is checked against, and is charged the discounted buy price (and gets a matching better/worse sell price), consistently across the item list, item details, compare view, daily offers, the cart, single-item buy, and the GM-relay path. Values stay clamped to −100 %…+100 %, so a discount can never make an item "unaffordable no matter how many coins you have."
- **Add / change / remove now persists.** Saving the per-character list used a recursive flag-merge (and, briefly, the deprecated `==` force-replace), so removed characters lingered and edited percentages reverted after Save. The map is now cleared and rewritten (delete-then-set), which is reliable on Foundry v13 and v14.

## [0.1.9] — Settings dialog scroll fix, take 2

The previous fix didn't take because Foundry V13's DialogV2 footer sits inside `.window-content` and the per-rule flex hierarchy needed `!important` to stick. New approach:

- `.window-content` now uses `overflow-y: auto` directly with `max-height: calc(90vh - 60px)`.
- Foundry's button footer (`footer.form-footer` / `footer.dialog-buttons` / inline `<footer>` inside `.window-content`) is forced to `position: sticky; bottom: 0` with a parchment background + gold top-border. Save and Cancel stay pinned at the bottom of the dialog while the rest of the form scrolls behind.

## [0.1.8] — Settings dialog stays scrollable

- Cap merchant Settings dialog at 90vh and let the inner form scroll instead of growing past the viewport. The Save / Cancel buttons now stay reachable even when the merchant has greeting sounds, rarity discounts, refused rarities, AND character discounts all configured at the same time.

## [0.1.7] — Refuse-to-buy-by-rarity

- New per-merchant setting: pick which item rarities the merchant **refuses to buy** from players. Default = accept everything; check Rare / Unique to make this merchant a common-goods-only dealer.
- In the Sell-to-Merchant dialog, refused-rarity items render grayed out with a red "refused" tag and a disabled "Refused" button instead of the usual "Sell" — players see why they can't unload it.
- Same check enforced on both the direct sell path and the GM-relay sell path in `gm-ops.js`, plus the drag-drop-onto-merchant flow. UI bypass can't sneak a sale through.

## [0.1.6] — Reset-filters button

- New "Reset filters" button in the merchant window's filter bar (left of the chevron toggle). One click clears search, rarity, level range, sort, affordable-only, wishlist-only, and every advanced dropdown (usage, group, bulk, magical). The current category stays selected so you don't get bumped back to "all items" — the rest is wiped.

## [0.1.5] — Category tiles back to plain palette

- Removed the circular halo / ring behind category icons (introduced in v0.1.2).
- Removed the per-category color tinting; back to the uniform red palette.
- Kept the on-hover glow — now radiates from the icon itself via `text-shadow` instead of a ring backdrop.

## [0.1.4] — Revert to original category icons

Reverts the icon swaps from v0.1.2 + v0.1.3 because the originals fit the room better:

- Ammunition: `fa-feather-pointed` → `fa-bolt-lightning`
- Container: `fa-box-archive` → `fa-suitcase`
- Armor: `fa-vest` → `fa-shirt`
- Equipment: `fa-cubes-stacked` → `fa-screwdriver-wrench`

The per-category color theming and the soft halo behind each icon from v0.1.2 are kept.

## [0.1.3] — More fantasy-themed category icons

- **Armor** now uses `fa-vest` (body-armor shape) instead of `fa-shirt` (which read as a modern T-shirt).
- **Equipment** now uses `fa-cubes-stacked` (a pile of crates / adventurer's gear) instead of `fa-screwdriver-wrench` (which read as a modern hardware-store toolkit).
- Same icon set is now applied consistently in the merchant window, the random-stock dialog, and the compendium import dialog (was out of sync between the three).

## [0.1.2] — Prettier category tiles

- Each category tile now has its own thematic color (gold for treasure, green for consumables, brown for armor and containers, steel-blue for shields, etc.) — instant visual recognition.
- Soft circular halo behind every icon with a per-category tint; hover ramps the glow and scales the icon, no more uniform red wall.
- Ammunition icon swapped from a lightning bolt (`fa-bolt-lightning`) to a feathered shaft (`fa-feather-pointed`) — less ambiguous when the same word means both electric and projectile.
- Container icon swapped from a modern suitcase to a chest archive (`fa-box-archive`) to fit the fantasy vibe.

## [0.1.1] — Display tweaks

- `formatCopper` collapses platinum into gold for display (`10 pp` → `100 gp`, `10 pp 5 gp` → `105 gp`). PF2e tables reckon in gp regardless of magnitude; pp is mostly a book-side shorthand. sp + cp keep their own denominations. Input fields that let GMs type prices in pp/gp/sp/cp are unaffected — only the rendered total changes.

## [0.1.0] — Initial public release

The first publicly available build of **PF2e Merchant**. Bundles everything below.

### Shop window
- Click-a-tile shop launch via Tile HUD's Link Merchant button.
- Per-tile rectangular click area editor (visual drag handles) — only the visible character triggers the shop.
- Optional alpha-channel hit mask (Monk's-ATT-style) for PNG/WEBP tiles with transparency.
- Cinematic parchment frame: draggable header, bottom-right resize grip, popout into a separate OS-level browser window.
- Container-query responsive layout adapts the inner layout to the frame width — not just the viewport — so resize, popout and side-panel use all work.
- Body scrolls on short viewports while the header (close button + ornaments) stays pinned.

### Merchant management
- Bulk import from any Item compendium with rich filters (search, rarity, level, pack, usage, group, bulk, magical, traits, max-price) and per-item quantity ranges with apply-to-all.
- Weighted random stock generator (category chips + rarity weights + level range + count + min/max qty) with loading overlay, progress bar and auto-pick for PF2E ChoiceSet prompts that pop up during creation.
- Per-merchant settings: greeting sounds (multiple, played at random on open), markup multiplier, buy-back rate, per-rarity discounts, per-character discounts via dropdown.
- GM portrait mirror toggle saved on the actor.
- Per-merchant daily offers with discount badges, jump-to-row from the under-portrait card list.

### Player experience
- Categories grid → filtered items list with collapsible advanced filters.
- "You already own this" badge using compendium-source / name+type identity matching.
- Cart with typeable quantity inputs, atomic checkout, total stays right-aligned so the +/- buttons don't jump.
- Wishlist + 2/3-item compare modal.
- Per-character vault (private stash).
- Service tab with dedicated SRD-preset browser dialog (search, subcategory chips, multi-select).

### History & accounting
- Per-merchant transaction log persisted to actor flags.
- GM-only history dialog with totals, search, buy/sell filter, character + relative timestamp, item icons.
- Player buys via GM-relay (no merchant ownership) are logged server-side, cart checkouts are batched in a single update so nothing races.

### Localization
- English + German strings.

### Compatibility
- Foundry VTT v13 (verified) and v14.
- Pathfinder 2e system (v6.0.0+).
- Optional integration with Foundry's FilePicker for audio + icon selection.
