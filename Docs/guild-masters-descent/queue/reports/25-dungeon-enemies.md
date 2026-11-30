# #25 — What the dungeon's enemies are

> **Status:** Research report for queue item #25, 2026-11-28. One thing is left, and it
> waits on the user.

## Already recorded

- Enemies are monsters, built from the six combat types and working the same way as
  members (`Combat.md`, Enemies; `EhrensDocs/The Dungeon.md`).
- Their stats come from their share of the floor's power, spread by their type's
  weighting, with gear bought out of the same share (`The Dungeon.md`). This replaces the
  earlier "fixed numbers, no gear" answer, because the original docs win. Built in #188
  and the gear work that followed.
- For now every monster is level 1 and the dungeon's own rank
  (`EhrensDocs/The Dungeon.md`).

## What is left: the enemy types each set of floors can field

`The Dungeon.md` limits each set of four floors to a pool of types that grows by one a
set: 1 to 2 types on floors 1–4, 2 to 3 on floors 6–9, and so on up to all six from floor
26. The game has no such limit. `Dungeon.cs` draws every monster from all six types, and
`EhrensDocs/The Dungeon.md` records that as a "for now" default.

It is not built because the rule is incomplete. `The Dungeon.md`'s Open Questions leaves
open how a set's pool is chosen, and `Battle Test.md` says its nesting Test Dungeon "must
not be read as settling it". Under the Focus, a missing rule blocks the work.

## Options

- **Keep and add.** A deeper set keeps the types above it and adds new ones. The player
  learns a dungeon and builds a party that counters it.
- **Draw fresh.** Each set draws its own pool. A party that suits floors 1–4 may be wrong
  for floors 6–9.

Recommendation: keep and add. It matches the doc's "growing by one type per set".

When the pool is rolled matters little to the player, since types only show as each floor
is reached. Rolling it when the dungeon is created fits how the game already sets its
monsters.

## Open Questions

- Each set of floors has a pool of enemy types that can appear there, but nothing says how
  that pool is chosen — rolled when the dungeon is created, or when the party first
  reaches the set, and whether a deeper set keeps the shallower set's types or draws fresh
  ones.
