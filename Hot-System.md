# Hot System

When a can or glass jar finishes processing, the container itself is tracked as hot until it cools down over time. During that window, how you handle it matters — especially for glass jars, which can break.

## How it works

Containers leaving the [[Pressure Cooker]] or [[Canning Pot]] carry a temperature value that decays naturally. While the container is above certain thresholds, behavior changes:

- **Above ~250°C** (and down to ~40°C for jars): the container tooltip shows its current temperature, so you can tell at a glance whether it's safe to handle or open.
- **Jars above ~40°C**: can't be opened. The tooltip shows the temperature until it cools below the threshold.
- **Hot containers, any temperature**: trigger handling rules when you try to pick them up.

## Handling hot cans

Cans are forgiving. They don't shatter, and there's no permanent damage risk from heat. That said, it's still a good idea to have [[Canning Tongs]] equipped when pulling cans out of the Pressure Cooker — it's the "safe" option and it's what the rest of the system is built around.

## Handling hot glass jars

Jars are the one place this really matters. Summary:

| Equipped | Outcome on pickup |
|---|---|
| Nothing (bare hands) | 15% drop chance, then 15% shatter chance on the dropped jar |
| Vanilla Tongs | 15% slip → drop → shatter |
| Canning Tongs | Safe — no drop, no shatter |

Vanilla tongs are explicitly not a safe substitute. If you want jars to survive the cooldown window reliably, Canning Tongs are the only answer.

## Contact with water

Dropping or throwing a hot glass jar into water is a **guaranteed shatter**. No roll, no chance to recover. Thermal shock destroys the jar and the contents.

Stay clear of water when carrying hot jars. If you need to cool a batch down quickly, let time do the work.

## Cooling down

Containers cool naturally once away from the heat source. Once fully cooled:

- Jars drop below 40°C and can be [[Jar Opener|opened]].
- Cans return to normal handling.

If you don't have tongs and don't want to risk the hot-jar rules, waiting for the batch to cool is always an option.

## Workflow tips

- Keep your Canning Tongs on a dedicated hotkey or hotbar slot, not buried in a chest.
- Equip tongs *before* the Canning Pot finishes its 90-second timer, not while you're rushing to grab a jar mid-shatter-chance.
- For glass jars specifically, a spare pair of tongs near your cooker setup saves a lot of lost batches.

## Related

- [[Canning Tongs]] — the tool itself.
- [[Glass Jars]] — full jar lifecycle.
- [[Pressure Cooker]] and [[Canning Pot]] — where the heat comes from.
