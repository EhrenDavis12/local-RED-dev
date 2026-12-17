# PRD: Soul gems finish an injury, a heal or a mission timer at once

> **Status:** Draft, queue item #288 · Source docs read: `Core Concept.md`, `Guild Members.md`
> (originals); `EhrensDocs/Core Concept.md`, `EhrensDocs/Look and Feel.md`,
> `EhrensDocs/Open Questions.md`; `queue/reports/282-15-dec-doc-review.md`. Code read:
> `Guild.cs`, `Guild.Missions.cs`, `Guild.MeadHall.cs`, `Member.cs`, `Tuning.cs`,
> `MemberSheet.cs`, `DormsText.cs`, `MissionCrewsDrawer.cs`.

## Problem

Soul gems pay only for rank-ups and gem hires. The player has no way to spend gems to cut
short the three waits the game makes them sit through: an injured member, a member short
of health after a dive, and a crew out on a sent mission.

## Goal

The player can pay soul gems to finish any one of those waits at once. The price is read
from the time left, it is paid in gems only, and finishing a wait gives exactly the result
the wait would have given at its natural end, only now.

Requirements marked **Default** are not in any doc. They follow the game's existing
patterns, are cheap to change, and are the build's choice until the user says otherwise.

## Requirements

### Rules

1. **Three waits, each finished on its own.** These waits can be finished for soul gems: a
   member's injury, a member's lost health (the "heal"), and a sent mission's timer. Each
   is a separate purchase. Finishing one never shortens another.
   *Core Concept `## The Economy` ("finishing a wait instantly: an injury, a heal, or a
   mission timer"); EhrensDocs Open Questions `### Soul gems and rank up`. That injury and
   lost health are separate: EhrensDocs Core Concept, "Lost health heals at home, for now"
   ("Lost health and an injury heal on their own counts, and neither pauses or speeds up
   the other").*

2. **Price (Default, placeholder).** 1 soul gem per started 10 minutes of the wait left,
   never less than 1. The same rate serves all three waits. It is one new `[Placeholder]`
   value in `Tuning.cs`, shaped like `HealGoldPerMinute` (a started block counts whole). The
   time left is:
   - injury: the injury's seconds remaining;
   - lost health: how long the free point-a-minute would take to bring the member to full,
     counting the part-minute they already carry. Never the mead hall's faster rate;
   - mission: the running mission's seconds remaining.

3. **Gems only, and nothing changes when the guild can't pay.** A finish takes soul gems
   and no gold. When the guild holds fewer gems than the price, the finish is refused and
   nothing changes.
   *Core Concept `## The Economy` ("a payment the guild can't cover doesn't happen —
   nothing changes").*

4. **Priced at the moment of the tap (Default).** A finish settles time first, the way the
   gold Heal does (`Guild.TryHeal`). The price is then read from what is really left. A
   wait that ran out during that settle is refused and nothing is charged.

5. **Finishing an injury** clears the injury. Health is left as it is.
   *Same source as 1.*

6. **Finishing a heal** brings the member to full health and clears the part-minute they
   carry. An injury is left as it is. It is refused for a member who has no health missing,
   and for a member in a dive or in a played mission whose battle isn't decided, because no
   healing wait runs for them then. A member out on a sent mission can be finished, because
   their healing keeps running.
   *EhrensDocs Core Concept, "Lost health heals at home, for now" ("Only time at home
   counts... A member out on a sent mission keeps healing").*

7. **Finishing a mission timer** ends the mission now, exactly as if its timer had reached
   zero now:
   - its outcome stays the one fixed when it was sent;
   - a success pays its gold and experience and rolls its dungeon find from its own seed;
   - a failure sends every member home injured for the full injury length, since no time
     has passed since the end;
   - the members and the slot are free at once;
   - the result reaches the hall notice the way any sent mission's does.

   Only a sent mission can be finished, because a played mission has no timer.
   *Core Concept `## Missions` ("The team's power is read as the mission is sent and the
   outcome is fixed there"; "A mission that fails pays nothing... every member sent comes
   home injured"; "A played mission has no timer"; the hall notice paragraph).*

8. **Gold stays as it is.** The gold Heal for an injury keeps its price and behaviour. Gems
   are a second way to pay for the same thing: one currency or the other, never both, the
   way a hire is paid. Nothing lets gold finish a mission timer.
   *Core Concept `## Missions` ("Gold only reaches the injury: a mission timer runs its
   full length whatever the player pays"); `## The Economy` ("Gold already speeds an
   injury, so gems are the faster version of a lever the game already has"); EhrensDocs
   Look and Feel `**Soul gems on screen.**` (pay one or the other, never both).*

### On screen

The exact layout belongs to `forge-ui-planner`. The decisions below are the ones it builds
around.

9. **Barracks card, injury.** While a member is injured, a gem-priced Heal stands with the
   existing gold Heal: the word "Heal", the gem's picture (the stand-in until one is
   approved) and the gem price. A success says "Healed: <title>." in the message lane,
   as the gold Heal does.
   *EhrensDocs Look and Feel `**The Barracks.**` (Heal, the lane's messages);
   `**Soul gems on screen.**` (wherever gold is shown for something, the gems are too, each
   count after the gem's picture). Pairing it with the gold Heal is the Default, following
   the recruiting board's gold-then-gems buttons.*

10. **Barracks card, lost health (Default).** While a member has health missing and can be
    finished (requirement 6), a button reads "Restore" with the gem's picture and price. A
    success says "Restored: <title>." in the lane. An injured member who is also hurt shows
    both buttons, the way an injured member at the cap shows both Heal and Rank up.

11. **Crews out drawer, mission (Default).** Each crew's card on the Mission Board's Crews
    out drawer carries a "Finish" button with the gem's picture and price. The price falls
    with the drawer's once-a-second tick. Once finished, the card gives way to a free slot.

12. **Short of gems.** A gem button the guild can't cover is dashed and its price is red.
    A tap on it says "Need N soul gems", where N is the price, and changes nothing. In the
    Barracks this shows in the message lane. On a crew card it shows on the card (Default).
    A shortfall is never shown before a tap.
    *EhrensDocs Look and Feel `**The Barracks.**` and `**Soul gems on screen.**` ("when the
    guild is short a tap says "Need 10 soul gems""; "A shortfall is never said before a
    tap"). The existing `DormsText.PromoteReason` gem wording.*

13. **No confirm step (Default).** A finish pays on the tap, the way a gem hire and a
    rank-up do.

## Out of Scope

- Buying soul gems with real money. It isn't built, and its price is an open question in
  the originals.
- Changing the gold Heal's price, or giving gold any new way to finish a wait.
- Finishing any other timer: a dive, the recruiting board's restock, the mission board's
  restock.
- Recalling a mission early without its result. A finish delivers the result. It is not a
  recall.
- Any change to saved data. Every price is worked out from state the save already holds.

## Open Questions

None from the design docs. Every choice they leave unsaid is marked **Default** above.
