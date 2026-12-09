# finderkeepers-data (private)

Data for FinderKeepers. Keep this repo **private**.

| File | What it is |
|---|---|
| `planes.json` | The plane catalog: the 39 planes from the Timeline Notes, the same list as The Guild Console. FinderKeepers' own state for each plane (Heat, permit, Reputation, stops) lives in the save. |
| `cards.json` | The card catalog: Bloodline Innates and the Gear, Ghost, Contract and Ledger perks. |
| `locations.json` | Location cards (the stop types), which come from Contract and Perk Packs. |
| `items.json` | Every item she can steal, buy or take on consignment: the 60 entries from the Loot Catalog (56 for the pack, plus 4 vehicles). Each has a `description` (empty to start) for your own write-up; it shows in the tool's Stock detail panel and Collection, and the Collection can edit it for you. |
| `codenames.json` | 108 codenames for guild recruits. Add or remove names freely; a name already on the roster won't be rolled again. |
| `save.json` | Seb's save. Created and updated by the page. Don't edit it by hand while the page is open. |


After editing a file here, open the page → Settings → **Reload data**.

## Planes

```json
{ "id": "my-plane", "name": "My Plane", "permitTier": "established", "flavor": "One or two sentences." }
```

- `id` must be unique and must never change once that plane is in the save.
- `permitTier` sets what a selling permit costs there:
  - `home`: free, covered by her Krakoan registration. Only Sol Continuum.
  - `minor`: 100 Cr.
  - `established`: 250 Cr.
  - `major`: 500 Cr.
  - `restricted`: 1,000 Cr.

  The tiers here are build defaults, so change any of them freely.
- `home: true` marks where the train starts.

## Cards

```json
{ "id": "my-card", "name": "My Card", "pack": "Ghost", "rarity": "U",
  "effect": { "type": "coolBonus", "values": [2, 4, 6, 8, 10] }, "maxRank": 5,
  "text": "What it does.", "flavor": "A line of flavor." }
```

- `pack`: `Bloodline`, `Gear`, `Ghost`, `Contract` or `Ledger`. `rarity`: `C`, `U`, `R` or `M`.
- `effect.values` holds the card's value at ranks 1–5. The tool reads `effect.type`, so a new card works right away when it reuses a type:
  - `maxCharges`, `refill`, `invRows`, `memberCap`, `cachetteSlots`, `flatcarCap` and `coolBonus`;
  - `coolRate`, `startHeat` and `vehicleCool`;
  - `casingIntelChance` and `casingRevealChance` (percent per rank, rolled when she cases a stop);
  - `casingMin`, `travelMin`, `heatPerSnap`, `heatPerItem`, `heat%`, `sweetSpot%`, `strain%` and `coolSpeed%`;
  - `sellerOpen%`, `patience`, `haggleMin`, `returning%`, `blindLots`, `casingIntelChance`, `orderIntelChance`, `poolSize` and `heistSuccess%`.

  Any other type is shown but does nothing until the code knows it.
- `"retired": true` stops a card from dropping without removing it from her collection.

## Locations

```json
{ "id": "my-stop", "name": "My Stop", "rarity": "U", "security": { "min": "Adept", "max": "Expert" },
  "lockTypes": ["tumbler", "keypad"], "tagWeights": { "Art": 40, "Antique": 30 }, "theme": "Art, antiques", "flavor": "…", "maxRank": 5 }
```

The lock types on each Location are build defaults. The Dump Doc names only keypads (Corporate Tower) and rune seals (Wizard's Archive).

## Items

```json
{ "id": "silver-signet-ring", "name": "Silver Signet Ring", "tags": ["Jewelry"], "rarity": "C",
  "baseValue": 35, "size": "1x1", "flavor": "Someone's family crest. Not anymore." }
```

- `tags`: 1–3 of these: Jewelry, Art, Antique, Curio, Arcane, Tome, Tech, Data, Currency, Weapon, Armor, Tools, Regalia, Luxury or Vehicle. Each Location's `tagWeights` decides which tag a loot slot rolls.
- `size`: `"WxH"` in pack cells, before rotation. Vehicles have `"vehicle": true` and no size. They never drop at stops; they come from guild Vehicle jobs (milestone 7).
- A new item drops right away if a Location uses one of its tags.
