# PRD: Mission pay follows hidden power, shown as a band, with extra members costing 5% each

> **Status:** Draft, queue item #285 · Source docs read: `Core Concept.md`, `The Dungeon.md`,
> `Guild Members.md`, `Specialists.md`, `Equipment.md`, `Combat.md`; change notes
> `EhrensDocs/Core Concept.md`, `EhrensDocs/The Dungeon.md`, `EhrensDocs/Open Questions.md`,
> `EhrensDocs/Equipment.md`, `EhrensDocs/Look and Feel.md`; `queue/reports/282-15-dec-doc-review.md`;
> `queue/focus.md`. Code read: `Core/Guild/Missions.cs`, `Guild.Missions.cs`, `MissionBoard.cs`,
> `PlayedMission.cs`, `Core/Menu/MissionText.cs`, `MissionPickRow.cs`, `Core/Tuning/Tuning.cs`,
> `Game/Menu/MissionBoardView.cs`, `Core/Save/SaveManager.cs`.

## Problem

A mission's gold today is drawn from a fixed table by member count (`Tuning.MissionPayGoldF`),
unrelated to how hard the mission is. The board shows that exact gold, which means nothing
about difficulty. A mission must be sent with exactly its stated number of members, so the
player can't trade some of the reward for a safer team. A claim mission likewise needs
exactly 5.

## Goal

A routine mission pays gold that follows from its hidden power. The board shows that gold as
rich, fair or poor beside the rank, never as a figure. Any mission takes at least its stated
number of members, and every extra member takes 5% off the gold. The hall notice and the
battle result still report the exact gold paid.

## Requirements

"Core Concept ¶N" means the paragraph of `Core Concept.md` `## Missions` that starts at
line N. "Hidden-power note" means the `EhrensDocs/Core Concept.md` change note "How a
mission's hidden power is drawn, and what a team's gear is worth". Requirements marked
**Default** are this PRD's cheap defaults, set at the caller's direction. Each one is
repeated under Open Questions.

### What a mission pays

1. A routine mission's gold is its hidden power times a gold-per-point figure, a whole number
   rounded down. That replaces the per-member pay table. The gold is fixed when the offer
   appears, because the hidden power is fixed then, and the offer keeps it.
   *Core Concept ¶89 ("the reward a mission pays tracks that hidden power — a harder mission
   pays better — rather than being set per mission"), ¶182 ("pays gold that follows from its
   hidden power, rather than a set figure"); hidden-power note ("fixed the moment it appears
   on the board").*
2. **Placeholder:** 1 gold per point of hidden power, kept in `Tuning.cs` and listed as a
   placeholder. The rank needs no factor of its own, since hidden power already doubles at
   each rank. At F this averages 30 / 60 / 90 gold for a 1 / 2 / 3-member mission, against
   today's table midpoints of 30 / 55 / 80. *`queue/focus.md` "Missing details"; Core
   Concept ¶201 (what a mission pays is a placeholder).*
3. That one figure is "the mission's own gold" whether the mission is sent or played.
   *Core Concept ¶177, ¶182.*
4. A claim mission still pays no gold when it is won. *`EhrensDocs/The Dungeon.md` "How a
   dungeon is found and claimed…" ("a win pays no gold").*

### What the board shows

5. Every routine offer shows a reward band in place of gold: **rich** when its hidden power
   reads harder, **fair** when it reads as stated, **poor** when it reads easier. The band is
   read the same way as the existing easier / as stated / harder variance, using the 10% band
   around the suggested power. The rank still shows beside it. *Core Concept ¶89 ("banded
   rather than exact: rich, fair or poor"; "the mission board shows both"); hidden-power
   note (the 10% reading); the band-to-variance mapping is the #285 brief's.*
6. No exact gold for an offer appears anywhere on the Mission Board: not on its cards, not on
   its stacked rows, and not in the member picker. *Core Concept ¶89 ("a group's power can't
   be checked against a precise figure before sending").*
7. A claim shows no band, because it has no hidden power and no pay. *`The Dungeon.md` `##
   Finding Dungeons`.*
8. **Default:** a mission that is out shows its band in the Crews out drawer, not its gold.
   Exact gold there would give away the hidden power, and with it whether the mission will
   succeed. *Default; see Open Questions.*
9. The hall notice for a sent mission that succeeded reports the exact gold actually paid,
   after the extras' cut. A played mission's battle result likewise shows the exact gold
   paid after the cut. *Core Concept ¶190 (the notice reports the gold paid), ¶167 ("The
   battle's result says how it went").*

### How many members go

10. Any mission, routine or claim, takes at least its stated number of members. Fewer is
    refused. Send and Play refuse the same picks, since Play is refused whenever Send would
    be. *Core Concept ¶107, ¶146; report #282 item 10.*
11. A claim mission takes at least 5 members. That figure is a placeholder.
    *`The Dungeon.md` `## Finding Dungeons` ("requires a big group");
    `EhrensDocs/The Dungeon.md` "How a dungeon is found and claimed…"; report #282 items 20
    and 29.*
12. **Default:** no mission takes more than 15 members, the party cap. A played mission
    couldn't place more anyway, because the battle grid holds 15 (`PartyPlan.MaxSize`).
    *Core Concept `## The Party` ("The maximum team is 15 members"); default, see Open
    Questions.*
13. The member picker lets the player pick past the stated count, up to the cap. The board
    and the picker say that the stated count is a minimum. *Core Concept ¶107.*

### The cut for extra members

14. Every member beyond the stated count takes 5% off the mission's gold. **Default
    stacking:** the cuts add up against the full figure, and the result rounds down to whole
    gold: paid = ⌊gold × (100 − 5 × extras) / 100⌋. With the cap of 15 the deepest possible
    cut is 70%, so a routine mission never pays 0. The 5% is the originals' own figure, not a
    placeholder. *Core Concept ¶107 ("every member beyond the stated number takes 5% off the
    gold the mission pays"); stacking and rounding are defaults, see Open Questions.*
15. **Default:** the cut applies to a played mission's own gold too. *Core Concept ¶107
    states the cut for missions generally; ¶177 says a played mission's own gold is "paid in
    full". This is a tension in the originals, see Open Questions.*
16. The cut comes off gold only. A sent mission's experience isn't cut: it is still split
    equally between every member sent, extras included. Kill experience on a played mission
    isn't cut either. *Core Concept ¶107 ("off the gold"), ¶182 (experience split between
    every member sent), ¶177.*
17. **Default:** once the player has picked more than the stated count, the picker shows the
    cut as a percentage, for example "−10% pay". It never shows gold. *Default; see Open
    Questions.*
18. A sent mission's pay is fixed when it is sent, with its cut. Saving and loading, how time
    away is counted, and a later change to the roster never change it. Today's load repair
    resets a running mission's stated count to the number of members on it
    (`SaveManager.cs:708`). With extras allowed, a mission carrying more members than stated
    is valid. The repair must not flag it, and must not change what the mission pays. *Core
    Concept ¶99 ("the outcome is fixed there, so nothing afterwards can change it … saving and
    loading"); hidden-power note ("a mission that's sent keeps it").*

### What doesn't change

19. Success is still decided by the power of every member sent, extras included. A played
    mission's monster count still goes by the stated count and its variance, never by how
    many members are sent. *Core Concept ¶99 (a team's power is every member's stats and
    gear), ¶153 ("one fewer than the members it needs…").*

### Saves

20. Old saves need no conversion. An offer or a running mission already in a save keeps the
    gold it carries, and is never shown as exact gold on the board. Offers under the new rule
    arrive with the next restock. *The user's standing word that old saves don't matter
    (#285 brief).*

## Out of Scope

- Items, materials and gear as mission rewards. Missions stay gold and experience for now
  (`EhrensDocs/Equipment.md` "For now a mission yields only gold…").
- Ranks above F, milestone quests and the promotion test. The pay rule covers every rank
  through hidden power, but only F offers exist.
- A played mission finding a dungeon, and a waiting claim holding a slot or being abandoned.
  Each is its own queue item (report #282, "Build items proposed").
- Members below half health being unavailable. Also its own queue item.
- Balancing the gold-per-point figure past the placeholder.

## Open Questions

- **Needs your call: does the 5% cut apply to a played mission's gold?** The originals say
  every extra member takes 5% off "the gold the mission pays" (Core Concept ¶107). They also
  say a played mission's own gold "is paid in full besides" its kills (¶177). The default
  (requirement 15) applies the cut, reading "in full" as "not reduced by the kills". Without
  the cut, a hand-played mission could take 15 members at no cost.
- **Default, cheap to change: how the cuts stack.** They add up against the full figure, so
  two extras take 10%. Multiplying them (0.95², 9.75%) is the alternative. The result rounds
  down to whole gold (requirement 14).
- **Default, cheap to change: the most members a mission takes.** The default is 15, the
  party cap and the battle grid (requirement 12). At F the roster of 10 binds first anyway.
- **Default, cheap to change: the Crews out drawer.** It shows the band, not the exact gold,
  for a mission that is out (requirement 8). Exact gold there would reveal the hidden power
  and so whether the mission will succeed. The originals don't cover anything after the
  board.
- **Default, cheap to change: the picker shows the cut.** Once extras are picked it shows
  the cut as a percentage, never gold (requirement 17). The originals say sending more
  "buys a better chance at the cost of the reward" but not how the player sees that cost.
- **Placeholders (numbers, not blocking):** 1 gold per point of hidden power
  (requirement 2), and at least 5 members for a claim (requirement 11). The 30-point
  suggested power, the 50% spread and the 10% as-stated band stay the placeholders the
  hidden-power note already names.
