# PRD: Dungeon floors field only their set's enemy types

> **Status:** Draft, queue item #291 · Source docs read: The Dungeon, Combat, Battle Test,
> Core Concept, Equipment, Guild Members, Specialists, Individual Types (originals);
> EhrensDocs The Dungeon, Combat, Open Questions, and the rest of EhrensDocs searched for
> enemy types and pools; queue reports #25 and #282.

## Problem

Every monster in every dungeon draws its type from all six combat types
(`Assets/Scripts/Core/Dungeon/Dungeon.cs:117`, in `DrawBattle`). So floor 1 can field all
six types, and descending changes nothing about the mix. The originals limit each set of
floors to a small pool of types, rolled per dungeon. The game has no such limit. This is the
last open part of queue item #25 (what the dungeon's enemies are).

## Goal

From now on every dungeon is made with one pool of enemy types per set of floors, sized by
the ladder in The Dungeon and drawn independently for each set. Every monster on a floor is
one of its set's types. Dungeons that already exist load and play exactly as they were made.

## Requirements

1. **Sets.** A fighting floor belongs to a set by its floor number. The sets are the floors
   between rest areas, rest areas skipped: 1–4, 6–9, 11–14, and so on. When a dungeon ends
   partway through a set (a found dungeon whose depth is not a multiple of 5), the floors it
   has of that set still make up a set and get a pool. *(The Dungeon, `## The Dungeon`: "The
   floors between rest areas group into sets of four…"; depth bands in `## Finding
   Dungeons`.)*

2. **Pool size.** A set's pool holds a number of types from the band for that set: floors
   1–4, 1 to 2; 6–9, 2 to 3; 11–14, 3 to 4; 16–19, 4 to 5; 21–24, 5 to 6. Every set from
   floor 26 down holds all six types and makes no roll. Within a band, each size is equally
   likely (**placeholder**, Open Question 1). *(The Dungeon, `## The Dungeon`: "Each set also
   has a limited pool of enemy types… growing by one type per set", and "The ladder stops at
   six because there are only six combat types.")*

3. **Pool members.** The types in a pool are distinct combat types, drawn from the six with
   every type equally likely (**placeholder**, Open Question 2). Each set draws its pool
   independently. A set's pool does not depend on any other set's: it can share some, all
   or none of the types of the set above. *(The Dungeon, `## The Dungeon`: "Each set draws its
   own types independently — a deeper set does not keep the types of the set above it";
   Combat, `## Enemies`: monsters are built from the same six combat types.)*

4. **Monsters use their set's pool.** The `Type` of every `MonsterSpot` on a fighting floor
   is a type in that floor's set's pool. This replaces the draw from all six at
   `Dungeon.cs:117`. Each monster draws its type from the pool on its own, every pool type
   equally likely (**placeholder**, Open Question 3). A floor or a set is not required to
   field every type in its pool: the pool is the types that *can* appear. A monster's gear
   still follows its type, as it does today. *(The Dungeon, `## The Dungeon`: "a limited pool
   of enemy types that can appear there"; EhrensDocs The Dungeon, "How a monster's gear is
   rolled and paid for, for now": "A monster's weapon is its type's weapon kind".)*

5. **Rolled when the dungeon is made, from the dungeon's own draws.** The pools are rolled
   inside `Dungeon.Create`, from the `IRng` it is given, so they cover the starting dungeon
   of a new guild (`Dungeon.CreateStarting`) and every found dungeon (`DungeonFinds.Make`).
   The same arguments still make the same dungeon, pools included. `Create`'s comment that
   lists the draw order names where the pool draws fall. One result to check: a claim
   mission fields the found dungeon's floor 1, battle 1, so its monsters come from set 1's
   pool. *(The Dungeon, `## The Dungeon`: "Each set's pool is rolled when the dungeon is
   created and is fixed for the dungeon's life"; EhrensDocs The Dungeon, "How a dungeon is
   found and claimed on the find route, for now": a found dungeon is made the moment it's
   found, every monster "drawn the way the starting dungeon's are and never drawn again",
   fixed by the mission's seed; the claim fields "floor 1, battle 1 as it was drawn".)*

6. **The pool is kept with the dungeon.** Each dungeon stores its pools, one per set, and
   saves them, so the pool stays fixed for the dungeon's life even if something later draws
   from it again. Nothing rolls a pool a second time. (Default chosen here: Open Question
   4.) *(The Dungeon, `## The Dungeon`: "fixed for the dungeon's life".)*

7. **Dungeons already made keep their monsters.** A dungeon from an older save loads with
   every floor, battle and monster exactly as saved. That covers held dungeons in
   `Guild.Dungeons` and found dungeons in `Guild.FoundDungeons`, including monsters whose
   types break the ladder. It has no pools, and nothing is drawn or replaced to give it
   any. Loading such a save never fails or refuses because pools are missing. *(EhrensDocs The
   Dungeon, "A floor's monsters are the same every dive, for now": "a dungeon from an older
   save keeps the monsters it was made with"; and "How a monster's gear is rolled and paid
   for, for now", Why: "a dungeon already made keeps its monsters and their gear".)*

## Out of Scope

- **Played ordinary missions.** `Dungeon.DrawMonsters` (used only by `PlayedMission.cs:144`)
  keeps drawing from all six types. The pools belong to a dungeon's sets of floors, and no
  doc limits a mission's types. (That method's comment, "Used by a dungeon's battles", is out
  of date.)
- **The Test Dungeon fixture** (`Core/Fixtures/TestDungeon.cs`). Its pools nest by design.
  Battle Test, `## The Test Dungeon`, says the nesting is "a property of this hand-set dungeon
  rather than an illustration of that rule".
- **The dungeon board.** `DungeonInfo` keeps listing the types of the monsters on reached
  floors. It does not show a set's pool.
- **Enemy rank.** An enemy one grade below the dungeon's rank (Combat, `## Enemies`) is a
  separate change. Every monster stays the dungeon's rank, per EhrensDocs The Dungeon.
- **Changing any dungeon already made** (requirement 7).

## Open Questions

The originals settle the ladder, when the pools are rolled, and that sets are independent.
They do not say the odds inside a roll. The four items below are defaults this PRD chose. All
are cheap to change and affect only dungeons made after a change. At close-out, the harvest
should record each one in EhrensDocs as a "for now" default for the owner to review.

1. **Placeholder.** Within a set's band (for example 1 to 2 types on floors 1–4), is each size
   equally likely, or does one size come up more often? Default: equally likely.
2. **Placeholder.** Is every combat type equally likely to be drawn into a pool, or are some
   types rarer? Default: equally likely, no type twice in one pool.
3. **Placeholder.** Within a pool, is every type equally likely for each monster, and must
   every type in a set's pool actually appear somewhere in that set? Default: equally likely
   per monster, and not every type has to appear.
4. **Default chosen here.** Is a dungeon's pool saved with it, or does it exist only while
   the dungeon's monsters are drawn? Default: saved (requirement 6). With every monster drawn
   at creation nothing reads the saved pool yet. It is kept because EhrensDocs still leaves
   open whether a floor's monsters are the same every dive or new each time, and a pool that
   was never saved cannot be recovered later.
