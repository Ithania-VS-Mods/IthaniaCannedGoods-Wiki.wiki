# Glass Jars

Jars mirror the can lifecycle but with different stations and a different sealing model. Preservation is tiered by which lid you use rather than a flat rate, and the cheapest entry point (wooden lid) lands around the same as a vanilla sealed crock.

## Crafting the two base jars

Two base types are crafted directly in the grid.

- **Plain Glass Jar** — Hammer + Chisel + Plain Glass Block → 4 Plain Glass Jars.
- **Quartz Glass Jar** — Hammer + Chisel + Quartz Glass Block → 4 Quartz Glass Jars.

*Jars per craft is configurable via ConfigLib.*

## All twelve color variants

The other ten colors come from barrel processing. Drop a Plain or Quartz jar into a sealed barrel with the right liquid and wait 48 hours.

| Variant | Base jar | Barrel contents (2 L) |
|---|---|---|
| **Plain** | crafted directly | — |
| **Quartz** | crafted directly | — |
| Red, Green, Blue, Violet, Orange, Pink, Yellow | Plain | matching dye |
| Vintage | Plain | diluted cassiterite |
| Brown | Plain | weak tannin |
| Smoky | Quartz | gray dye |

All variants function identically. The only difference is appearance.

## Lid tiers and preservation

The lid you use determines how well a Preserved Jar actually preserves.

| Lid | Spoilage multiplier |
|---|---|
| Wooden Lid | ~10x (comparable to a vanilla sealed crock) |
| Wooden Lid + Beeswax | ~12x |
| Metal Lid | ~15x |

Beeswax is applied as a secondary seal on top of a wooden lid. Full instructions below.

*All multipliers are configurable via ConfigLib.*

## Filled Jar

An Empty Jar run through the [[Canning Bench]] with valid ingredients. The jar now shows its stored contents. Still raw, still spoiling — the lid and the Canning Pot haven't happened yet.

## Applying and removing lids

Jar lids go on by hand, not through a station.

1. Place the Filled Jar on the ground.
2. Select the lid (Wooden or Metal) in your active hotbar slot.
3. Hold **Sneak + right-click** on the jar.

To swap a lid, hold Sneak + right-click with an **empty** hotbar slot active — that removes it, and you can apply a different lid the same way.

Once the lid's applied, right-click to pick the jar up.

## Sealed Jar

A Filled Jar with a lid on. Ready for the [[Canning Pot]]. Not yet preserved — the contents are still raw.

## Applying beeswax (wood lids only)

Only Wood-Preserved Jars can be waxed, and only after they've been processed in the Canning Pot. The pressure-cooker-style heat would melt the wax off a pre-processed jar, so the mod gates wax application to the preserved state.

1. Pick up the Preserved Jar with a wooden lid.
2. Place it back down.
3. With a Beeswax stack selected in your active hotbar, Sneak + right-click the jar.
4. The jar is now Sealed with Beeswax and gains the extra preservation tier.

Waxed jars show a visible beeswax dollop on top of the lid and a green "Sealed with Beeswax." line in the hover tooltip. Removing the lid clears the wax too — wax doesn't carry over between lid swaps.

## Preserved Jar

A Sealed Jar processed in the [[Canning Pot]] at 120°C or above for 90 seconds, with 1 liter of water per jar. Contents are now fully preserved at the multiplier matching the lid.

## Opened Jar

Preserved Jars cool down over time. Once the jar drops below **40°C**, you can open it by Sneak + right-clicking. No tool required — this is one of the biggest differences from cans, which need a [[Can Opener]].

Two ways to eat from an opened jar:

- **Direct eating** — select the Opened Jar in your hotbar and hold right-click.
- **Bowl eating** — place the jar down, right-click with a bowl in hand.

When the last serving's gone, the jar reverts to an Empty Jar.

## Rotten Jar (and why it's not fatal)

Unlike metal cans, a jar with rotten contents **can be cleaned and reused**.

1. If there's a lid on the jar, remove it first (Sneak + right-click with an empty hotbar slot).
2. Throw the jar into water.
3. The rotten contents wash out and you're left with a clean Empty Jar.

Do **not** do this to a hot jar. Cold water on a hot glass jar shatters it instantly.

## Hot jars

Preserved Jars come out of the Canning Pot hot, and they're the one container in this mod that can shatter outright. See [[Canning Tongs]] and [[Hot System]] for the full handling rules.
