# Preservation Summary

Quick reference for every preservation tier the mod adds. All values are multipliers applied to the base spoil rate — higher is better.

## Container tiers

| Container / State | Multiplier | Notes |
|---|---|---|
| Vanilla sealed crock | ~10x | Base game baseline for comparison |
| Wooden-lid Preserved Jar | ~10x | Comparable to a sealed crock |
| Wooden-lid Preserved Jar + Beeswax | ~12x | Beeswax applied after canning |
| Metal-lid Preserved Jar | ~15x | Highest for glass |
| Preserved Can | ~25x | Highest in the mod |

## Stacking bonuses

Some bonuses stack on top of the container multiplier.

| Bonus | Effect |
|---|---|
| Beeswax on a wooden lid | +2x (10x → 12x) |
| Canned Spam | 1.5x on top of container multiplier |

## Once opened

**Every multiplier above stops applying the moment a container is opened.** Opened Cans and Opened Jars spoil at normal rates. Plan around that — don't open a can of preserved meal unless you're going to eat or transfer it soon.

## Configurability

All multipliers are configurable via ConfigLib. Server owners can tune the full preservation curve to match their own balance. The specific config keys are in the mod's `modconfig.json` — see the config file or the ConfigLib-patches entries for each value.

## Side-by-side: when to use which track

- **Absolute longevity, travel rations, long expeditions** — Preserved Cans (~25x).
- **Variety, visual distinction, faster pipeline setup** — [[Glass Jars]] with the lid of your choice.
- **Cheapest preservation available to you right now** — Wooden-lid Preserved Jar (~10x) if you're not yet set up for tinning.
- **Middle ground** — Metal-lid Preserved Jars (~15x) sit between wooden-lid jars and preserved cans.

## Related

- [[Metal Cans]] — can lifecycle and preservation details.
- [[Glass Jars]] — jar lifecycle including beeswax application.
- [[Recipe Additions]] — Spam and the 1.5x bonus.
