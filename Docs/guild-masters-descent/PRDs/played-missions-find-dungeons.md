# PRD: Played missions can find a dungeon too

> **Status:** Draft (queue #289, size S) · Source docs read: The Dungeon.md
> (`## Finding Dungeons`), Core Concept.md (`## Missions`), EhrensDocs/The Dungeon.md
> (change "How a dungeon is found and claimed on the find route, for now"),
> EhrensDocs/Core Concept.md (changes "Missions are in the first version...", "A mission
> can be played as a battle, for now"), EhrensDocs/Open Questions.md ("Finding dungeons"),
> queue/reports/282-15-dec-doc-review.md

## Problem

Only a sent mission that succeeds rolls the dungeon-find chance (`Guild.EndMission` in
`Core/Guild/Guild.Missions.cs`). A mission played as a battle and won never finds a
dungeon (`PlayedMission.End` has no roll), so playing by hand is the worse choice for
exploration, which the originals say it must never be.

## Goal

A won played mission rolls the same 1-in-100 find a successful sent mission rolls, makes
the found dungeon and its claim mission the same way, and tells the player on its own
battle result. Losses, stand-offs, retreats and claim missions never roll.

## Requirements

1. **A won ordinary played mission rolls the find.** When a played mission that is not a
   claim mission ends in a win, it rolls the dungeon-find chance once. *The Dungeon.md,
   `## Finding Dungeons`, para 3 ("The chance is rolled on any mission that succeeds,
   whether it was sent or played out as a battle"); EhrensDocs/The Dungeon.md, "How a
   dungeon is found...", para 2.*

2. **Same chance, same tuning value.** The roll is the existing 1 in
   `Tuning.DungeonFindOneIn` (100) — no new or separate tuning value for played missions.
   *The Dungeon.md, `## Finding Dungeons`, para 3 ("a 1 in 100 chance of finding a dungeon
   on an ordinary mission").*

3. **Nothing but a win rolls.** A played mission that ends Lost, in a Stand-off, or
   Retreated never rolls and never finds a dungeon; nor does one cut short by the game
   closing. *The Dungeon.md, `## Finding Dungeons`, para 3 ("a mission that fails finds
   nothing"); Core Concept.md, `## Missions` ("A loss or a retreat pays nothing");
   EhrensDocs/Core Concept.md, "A mission can be played as a battle" ("A loss, a stand-off
   or a retreat pays nothing"; closed partway, "the mission is gone, unpaid").*

4. **A claim mission never rolls**, won or lost. Winning one claims its dungeon exactly as
   today and finds nothing further. *EhrensDocs/The Dungeon.md, "How a dungeon is
   found...", para 2 ("a claim mission never rolls it").*

5. **A find behaves exactly as a sent mission's does.** The found dungeon's rank is the
   lower of the mission's and the guild's; the whole dungeon is made the moment it is found
   and joins the waiting found dungeons; one claim mission goes on the board, after any
   claims already waiting and ahead of every routine offer. Reuse the sent path's find
   (`Guild.MakeFind`) so the two cannot drift. *EhrensDocs/The Dungeon.md, "How a dungeon
   is found...", paras 2–4; The Dungeon.md, `## Finding Dungeons`, paras 2–3.*

6. **What it finds is fixed when the battle begins.** Whether a played mission would find
   a dungeon if won, and the dungeon it would find, follow from the mission's own seed (the
   one `PlayedMission.TryBegin` is given), not from anything that happens in the battle —
   so a test can choose a seed that finds, then win. The roll uses its own stream so it
   never shifts the battle's rolls or the level-ups. *EhrensDocs/The Dungeon.md, "How a
   dungeon is found...", para 2 ("fixed as the mission is sent"), read for a played mission
   as "as its battle begins" — see Needs your call in the hand-back.*

7. **The player sees it on the battle's result, not the hall notice.** When a won played
   mission finds a dungeon, its Victory result says so alongside the gold: the found
   dungeon's rank and that its claim mission waits on the Mission Board — the same facts,
   and the same sentence, the hall notice gives for a sent mission's find
   (`MissionText.NoticeLines`). A played mission adds nothing to the hall's notice, find
   or not. A win that finds nothing shows the result exactly as today. *Core Concept.md,
   `## Missions` ("The battle's result says how it went, so the hall's notice adds
   nothing"; the notice reports "that the dungeon is there and a claim mission for it is
   waiting on the board"; "a mission played as a battle is reported by its own battle
   result instead").*

8. **Sent missions are unchanged.** The sent path's roll, its seed, and what it shows are
   untouched; existing find tests stay green. *The Dungeon.md, `## Finding Dungeons`.*

## Out of Scope

- Finding a dungeon on a guild rank-up (not built; guild rank doesn't rise yet).
- Claim missions' slot, abandonment, group size, or pay rules.
- Any change to how a sent mission rolls, or to the hall notice's wording.
- The played mission's pay, experience, injuries or the stand-off injury question.
- Editing the design docs; stale lines found are reported, not fixed here.

## Open Questions

None in the design docs bear on this feature.
