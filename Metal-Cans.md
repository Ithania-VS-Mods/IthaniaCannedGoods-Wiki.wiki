# Metal Cans

Cans move through six named states from forging to consumption. Each state represents a real step — until a can has been pressure processed, the contents inside are still raw and will spoil.

This page walks through the full lifecycle in order. For the stations and tools involved, see the individual pages linked along the way.

## Steel Can

Forged at the anvil using 2 steel ingots. One smithing recipe produces 8 Steel Cans. This is just the structural container; it has no food-safe coating yet and can't be used at the bench.

## Empty Can

Before it can hold food, a Steel Can has to go through the [[Tinning Process]] — a sealed barrel filled with diluted cassiterite. Each can needs 1 liter of solution and 24 in-game hours. Once the process finishes, the Steel Can becomes an Empty Can and is ready for the [[Canning Bench]].

*The amount of cassiterite per can is configurable via ConfigLib.*

## Filled Can

An Empty Can filled at the Canning Bench. The can now shows its stored ingredients, but the contents are still raw and will continue to spoil. Sealing comes next.

## Sealed Can

A Filled Can that's been sealed at the [[Canning Press]] with a Canning Lid. Sealing is required before pressure processing, but on its own it doesn't preserve anything — the contents are still raw and will still rot if you sit on them too long. Think of sealing as the step that lets preservation begin, not the preservation itself.

## Preserved Can

A Sealed Can run through the [[Pressure Cooker]] for 90 seconds at 250°C or above, with the required water present. Once processing finishes, the can becomes a Preserved Can and the contents are fully cooked and locked in.

Preserved Cans bring spoilage down to roughly **25x** the normal rate — more than double what vanilla sealed crocks (~10x) achieve. Great for long-term storage and travel.

*The 25x multiplier is configurable via ConfigLib.*

## Opened Can

A Preserved Can opened with a [[Can Opener]]. Two ways to eat from one:

- **Direct eating** — select the opened can in your hotbar and hold right-click. Works like eating from a bowl, except you eat from the can itself.
- **Bowl eating** — place the opened can on the ground, a table, or a shelf, then right-click it with a bowl in hand to pull a serving out, same as you would with a crock.

When the last serving is gone, the can automatically reverts to an Empty Can ready to be filled again.

**The 25x bonus only applies while the can is sealed.** Once open, the meal spoils at normal rates, so eat or transfer it reasonably quickly.

## Rotten Can

Filled Cans and Sealed Cans are not preserved. If you leave either state too long, the contents spoil and contaminate the container, producing a Rotten Can. Contamination is permanent — a Rotten Can can't be cleaned out and reused. Break it down for steel bits or discard it.

This is one of the key differences between cans and [[Glass Jars]] — jars can be washed out and reused after spoilage. Metal cans cannot.

## Hot cans

Preserved Cans come out of the Pressure Cooker at high temperature. Use [[Canning Tongs]] to handle them safely. Cans don't shatter like jars, but the [[Hot System]] still applies.




<img width="480" height="270" alt="canthrow" src="https://github.com/user-attachments/assets/549e20e1-ef33-42c8-a028-8e466c278dc6" />

