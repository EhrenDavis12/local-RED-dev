# PRD: A Sent Mission Is Decided by Hidden Power, and Pays Experience

> **Status:** Draft, queue item #264 · Source docs read: Core Concept, Guild Members, The
> Dungeon, Equipment, Specialists (main docs); EhrensDocs Core Concept, Guild Members, The
> Dungeon, Equipment, Open Questions; queue/focus.md. Questions on the suggested power,
> the variance, accessories, broken gear and the notice settled by the user 2026-12-11.

## Problem

A sent mission succeeds or fails on a dice roll: each mission is secretly Easier, As stated
or Harder, and that sets a percent chance of failing. Who is sent does not matter at all.
Their stats, gear and numbers count for nothing. A sent mission also pays no experience.
The design docs now say a mission has a hidden power in stat points, that the team sent
is measured against it, and that a success pays experience as well as gold.

## Goal

Sending a mission compares the team's power to the mission's hidden power once, at send
time. A team at or above that power succeeds and a team below it fails, with no roll. A
success pays the mission's gold plus experience worked out from that hidden power, split
equally between everyone sent. The hall notice reports both. Played missions keep
working.

## Requirements

### The hidden power

1. Every mission on the board carries a hidden power, a whole number of stat points. It is
   fixed when the mission appears on the board, and a sent mission keeps it. The draw
   takes the variance's slot in `MissionBoard.RollOffer`'s draw order (members, length,
   pay, then hidden power), so the board stays reproducible from its seed.
   *(Core Concept, Missions ¶3)*
2. The hidden power is drawn above or below the mission's **suggested power**, the figure
   its stated rank suggests. The suggested power is a per-member figure times the members
   the mission needs: 30 at F, doubling at each rank the way an enemy's baseline cost
   does. The hidden power is a whole number of points, drawn evenly from 50% below the
   suggested power to 50% above it, both ends included. The 30 and the 50% are
   placeholders (R15).
   *(Core Concept, Missions ¶3; the per-member figure, the rank scaling and the spread are
   the user's word, 2026-12-11; baseline cost from The Dungeon, The Dungeon)*
3. Nothing on the board, in the picker, in the Crews out drawer or in the notice shows the
   hidden power or how far it sits from the rank. *(Core Concept, Missions ¶3: "the rank
   stays the only thing the player reads")*

### Team power and the outcome

4. A team's power is the sum, over every member sent, of:
   - the member's own Strength, Dexterity, Constitution, Intelligence and Luck, and
   - the worth of each piece in their weapon and accessory slots:
     - **Weapons and armour types, shields included.** A piece is worth the middle of its
       rolled range, with an exact half rounding up. This is the rule enemy gear already
       uses (`MonsterGear.Worth`).
     - **Rings, the amulet and the charm.** Each is worth the set amount it raises its
       stat by at its class (2 at F, doubling each class). A set amount is a range of one.
     - **Boots and any broken piece** are worth 0. Boots are an armour type in the code
       (`GearKinds.IsArmourType`) but still count 0. The game has no belt yet; a belt
       counts 0 once one exists.

   Specialists count the same way as divers.
   *(Core Concept, Missions ¶4; the rounding is EhrensDocs The Dungeon, "A piece's worth
   is the middle of its range after the slide, an exact half rounding up"; the
   accessories' amount is Equipment, What a Member Carries; boots, belts and broken
   pieces at 0 are the user's word, 2026-12-11)*
5. A team whose power is at or above the hidden power succeeds. Below it, the team fails.
   Equal counts as success. No random number takes part. `Tuning.MissionFailChancePercent`
   is deleted. *(Core Concept, Missions ¶4)*
6. Team power is read once, when the mission is sent, and the outcome and pay are fixed
   then. None of these change a mission already out:
   - putting gear on or taking it off a member who is away
   - saving and loading
   - how often or in how many pieces time is settled

   *(Core Concept, Missions ¶4; Equipment, Assignment ¶3)*

### What a sent mission pays

7. A success pays the mission's set gold, as today. It also pays experience equal to the
   hidden power counted as that many stat points of enemies at the mission's rank, then
   halved: `hidden power × kill value(rank) ÷ baseline cost(rank) ÷ 2`. At F that is one
   experience for every 60 points. *(Core Concept, Missions, "A mission that's sent pays";
   kill values from Guild Members, Levels and Experience; baseline cost from The Dungeon,
   The Dungeon)*
8. That experience is split equally between every member sent, and specialists count the
   same as divers. The split is exact and never rounded, held in the existing unit
   `Xp.SubUnitsPerXp`, which is not changed. In that unit a point of hidden power pays
   360,360 sub-units at F and 540,540 from E up. Both divide evenly by every mission size
   the board can offer (1 to `Tuning.MissionMembersMax`, now 3), at every rank. If save
   repair has dropped a member from a running mission, the experience is split over the
   members still on it, and nobody is paid if none remain.
   *(Core Concept, Missions; EhrensDocs Guild Members, "What a kill pays is exact and
   never rounded")*
9. A failure pays no gold and no experience, and every member sent comes home injured.
   The injury part is unchanged from today. *(Core Concept, Missions, "A mission that
   fails pays nothing")*
10. The experience is paid when the mission ends, at the same moment as the gold,
    including a mission that ends while the player is away. Level-ups and the level cap
    work as they do for any experience. The stats a level-up raises come out the same
    however the time was settled and however often the game was saved and loaded, so a
    reload cannot re-roll them. *(Core Concept, Time; Missions ¶4 and "has already paid";
    Guild Members, Promotion)*

### The hall notice

11. The notice line for a mission that succeeded reports the gold and the total
    experience the mission paid, rounded to the nearest tenth (50 points at F reads 0.8,
    and 0.95 reads 1.0). It does not report each member's share. The total is R7's
    figure, not what the members actually took in after any level cap. The line for a mission that failed reports who came
    home injured and reports no gold and no experience. Played missions stay out of the
    notice, as today. *(Core Concept, Missions, "The next time the hall is shown"; the
    total to one decimal place is the user's word, 2026-12-11)*

### Played missions

12. Easier / As stated / Harder is no longer drawn on its own. It is read off the hidden
    power:
    - **As stated:** within 10% of the suggested power either side, ends included.
    - **Easier:** below that band.
    - **Harder:** above that band.

    A played mission keeps choosing how many monsters it fields from that reading, as it
    does now (`Tuning.MissionMonstersBeyondMembers`). Its monsters are not built from the
    hidden power, and it pays no hidden-power experience: it pays its kills and its gold,
    as today. *(Core Concept, Missions, "That variance is a hidden power", "For now a
    played mission fields monsters" and "A mission that's played pays the fight in full";
    the reading and the 10% band are the user's word, 2026-12-11)*

### Saves

13. The save version goes up by one. A new save keeps each offer's hidden power. For each
    running mission it keeps whatever the mission needs to pay out exactly as it was sent:
    its outcome, its experience, and the seed its level-ups draw from at settle, all fixed
    at send. A result waiting for the notice (`MissionReport`) carries the experience paid
    as well as the gold.
    *(Core Concept, Missions ¶4)*
14. A save from version 28 or earlier loads with an unstocked mission board, which is
    stocked fresh the next time it is opened. Missions already running in it finish as
    they were drawn: a success pays its gold and no experience. *(The user's standing word,
    relayed in the brief: old saves don't matter, do what makes sense)*

### Tuning placeholders

15. These go in `Tuning.cs` with `[Placeholder]` and are listed for the user:
    - **Suggested power per member needed at F:** 30. The doubling by rank is a rule, not
      a placeholder.
    - **Spread:** 50% either side of the suggested power.
    - **As-stated band:** 10% either side of the suggested power.
    - **Removed:** `MissionFailChancePercent` and `MissionVarianceWeights`.

    *(The user's word, 2026-12-11; Focus, "A missing number gets a placeholder")*

## Out of Scope

- Played-mission drop-out and injury rules (#265), and the dungeon clear bonus (#266).
- Finding a dungeon on a mission, claim missions, and the notice's "found a dungeon" line.
  None of these is built yet.
- Items, materials or gear as mission rewards.
- The chance that a member below the mission's rank is killed. Every member and every
  mission is F in this version, so the case cannot happen.
- Mission ranks above F on the board, and changes to slots, board size, restock or length.
- Showing the player the team's power, or any hint of the hidden power.

## Open Questions

None of these blocks the build. They are the doc's own questions, which this PRD leaves
as the doc leaves them.

1. The stated rank is the only signal the player gets before sending a mission. Should the
   player see something of its hidden power instead? *(Core Concept)*
2. A mission needs exactly its stated number of members. Should it take at least that
   many instead? *(Core Concept)*
3. A failed mission pays nothing, and every member sent comes home injured. Should a
   failed mission pay something instead, or should only some members come home injured?
   *(Core Concept)*
