# PRD: Shared potion pile

> **Status:** Draft, queue item #218 · Source docs read: The Dungeon.md, Combat.md,
> Specialists.md (originals); EhrensDocs/The Dungeon.md, Combat.md, Equipment.md,
> Platform.md, Core Concept.md, Look and Feel.md, Open Questions.md (change notes)

## Problem

A team packs one count per potion kind on the Arrange step, but the game then shares the
count out over the members by their free slots, and in a fight each member drinks or uses
only what sits in their own slots. So a member who is low can't drink while another member
still holds three potions, and a fallen member's potions can't be used by anyone. The user,
2026-12-03 (queue item #218): "One shared pile no longer slotted item."

## Goal

Each raid carries one shared pile of potions, healing and the five buffs, that belongs to
the party as a whole. No member holds a potion. Every living member drinks from the pile,
every buff use comes out of it, the undrunk rest goes back to the stores when the raid
ends, and saves, old ones included, load with no potion made or lost.

**Citation keys.** *Heal* = EhrensDocs/The Dungeon.md, change "Healing potions are packed
at the start of a raid and come back at its end, for now". *Buff* = same file, "Buff
potions are packed for a dive and come back at its end, for now". *Loot* = same file, "For
now a dive drops ore, herb and healing potions, and gear on set floors". *Drink* =
EhrensDocs/Combat.md, "Drinking a potion is an order used at the next cooldown, for now".
*Use* = same file, "Using a buff potion mid-fight, for now". *Gear room* =
EhrensDocs/Equipment.md, the `## Assignment` change (lines 75–89). *Saving* =
EhrensDocs/Platform.md `## Saving`. *Mission* = EhrensDocs/Core Concept.md, played-mission
paragraphs (lines 283–302). *#218* = the user's 2026-12-03 words above. *D1–D7* = the
going-ahead defaults recorded on queue item #218 as questions to the user, cheap to change.

## Requirements

### The pile and its cap

1. A raid's potions are one pile per raid, a count for each of the six kinds (healing and
   the five buffs). No member holds a potion of any kind, on a raid or off it. (#218; D1)
2. The pile's cap is the sum of `SlotCapacity` over the picked members, a Porter's extra
   slots included, all six kinds counted together. There is no per-member limit. The cap
   is worked out in exactly one named rule so it can be changed in one place. (D1; the
   original The Dungeon.md `## Entering the Dungeon`, "Potions take up the party's carrying
   capacity")
3. The pile never holds more of a kind than the stores hold of it. (D1; *Heal*; *Buff*)

### Planning: the Potions pop-up

4. Picking a member adds one healing potion to the pile while the stores have one left and
   the pile is under its cap; buffs start at none. Applying a saved team does the same for
   each member in saved order. (*Heal*, "each member starts at one as they're picked";
   EhrensDocs/The Dungeon.md saved-teams change, "each member starts at one, as anyone
   picked does"; *Buff*, "Every kind starts at none")
5. In the pop-up, **+** on a kind adds one to the pile; it is refused, changing nothing, at
   the cap or when the stores have none of that kind left over. **−** takes one from the
   pile; refused at none. (D7)
6. The "n of max packed" chip shows the pile's total over max = the cap (requirement 2).
   The "Potions · n ›" button shows the same total. No text anywhere says potions are
   shared out by slots or held by a member. (D1; D7)
7. When the stores drop below the pile's count of a kind before the dive starts, that kind
   is brought down to the stores, as today. (*Heal*; *Buff*)

### Starting a raid

8. Going into a dive, or re-entering one, moves exactly the pile from the stores. Healing
   short of the plan goes in with what the stores hold; a plan asking for more of a buff
   kind than the stores hold is refused before anything is spent, as today. (*Heal*;
   *Buff*; Dive.cs `AsksForMoreBuffsThanHeld`)
9. A played mission's start packs a pile of one healing potion per member sent, capped by
   the stores, and no buffs. (D5; *Heal*; *Buff*, "a played mission packs no buffs")
10. A potion that drops as loot on a dive never joins the pile; it stays loot and can't be
    drunk on the dive it dropped on. (*Loot*)

### In battle

11. Any living party member, a specialist included, can be ordered to drink while the pile
    holds a healing potion. The drink takes one from the pile when it resolves. Every
    other rule of a drink order is unchanged: next cooldown, in place of the attack, the
    Mage field's hit first, a member it kills drinking nothing and the pile keeping the
    potion, the waiting-attack, free-attack and taunt rules, and orders not saved. (D3;
    *Drink*)
12. Ordering does not reserve a potion. When the pile's last healing potion is drunk, every
    drink order still standing ends, the same as an order ending when its member dies or
    the battle ends, and each of those members' next cooldown brings its attack as if no
    order had been given. (D3, which asks this PRD to settle it; *Drink*, "An order ends
    when..."; *Use*, "if the battle ends first, nothing is used")
13. Every drink button, the Cooks' and Porters' shared one included, shows the pile's
    healing count and is locked while the pile has none, as well as for today's other
    reasons (paused, fallen member). Each button fits the largest count it can show in
    that battle, which is the pile's healing count at the battle's start. (D3; *Drink*)
14. With Auto on, any living member below the 30% threshold has a drink ordered while the
    pile holds a healing potion, a Cook or Porter too. Auto still never takes an order
    back and still re-orders over the player's take-back. With two low at once, the one
    whose cooldown comes first drinks first, and the second drinks only if one is left —
    which requirement 12 already gives. (D3; *Drink*)
15. A buff use takes one of its kind from the pile. A buff kind can be used while the pile
    holds one that no pending use has spoken for; a fallen member no longer locks any
    potion away. Each buff button shows the pile's count of its kind, less pending uses.
    (D4; *Use*)

### Ending a raid

16. The room counted at a dive's end — for a fallen member's gear, then found gear, then
    loot — is the sum of the surviving members' `SlotCapacity`, with nothing subtracted
    for potions. (D2; *Gear room*; *Loot*) — **conflicts with the original; see Open
    Questions.**
17. When a raid ends, the pile's undrunk potions of every kind go back to the stores; one
    drunk or used stays gone. If the whole party falls on a dive, the pile is lost. (D2;
    *Heal*; *Buff*)

### Saving and loading

18. A saved dive holds its pile; members hold none. Loading carries the dive on with
    exactly the pile it was saved with. A buff use not yet applied when the game closed is
    not used, and its potion is still in the pile. (D6; *Saving*)
19. A played mission the game closed partway through still comes back with its undrunk
    potions in the stores and its drunk ones gone, though the battle itself isn't saved.
    How that is achieved is the implementer's choice. (*Saving*; *Mission*)
20. A save from before this change loads with no potion made or lost: each saved-dive
    member's healing and buff counts, after today's per-member repairs, are summed into the
    pile; anyone not on the saved dive has theirs put in the stores quietly, as today.
    (D6; *Saving*)
21. Repairs on load, restated against the pile, each reported: a count below none in the
    pile becomes none; a pile over its cap is cut to it, the extra going to the stores,
    buffs before any healing potion and the last kind the Alchemist's list names first.
    The cap a loaded dive's pile is judged against counts every member of the saved party,
    the fallen included, since a death mid-dive never shrinks the pile. (D6; *Saving*,
    "For now" list)

## Replaces

What existing code and tests assert that this PRD makes obsolete, for the test author:

- Sharing a kind over members by free slots — `TeamPotions.NextTaker`/`NextGiver`, per-
  member counts in `PartyPlan` (`TrySetPotions`, `TrySetBuffs`, `SlotsFree`) and their
  tests (TeamPotionsTests, CarryInSlotsPackingChoiceTests, Potions11PlanTests,
  BuffPotionCarryTests, DungeonBoardPartyTests in part).
- A member's own `Potion`/`Buffs` counts and `FreeSlots`, and packing into them
  (`Guild.PackPotions`/`PackBuffs` filling each member to their free slots) —
  CarryInSlotsCapacityTests, CarryInSlotsRaidTests, PotionHoldingTests.
- A drink or buff coming from the drinker's own or the first living holder's slots, and a
  fallen member's potions being unusable — PotionDrinkTests, AutoDrinkRuleTests,
  AutoDrinkBattleTests, BuffPotionUseTests, the drink-button count tests.
- The dive's-end room less the potions the survivors hold — FallenGearSlotsTests,
  DiveLootTests, GearFindDiveTests where they subtract potions.
- Per-member save repair ("potions cut to their N slots") — PotionSaveTests,
  BuffPotionSaveTests.

## Out of Scope

- Healing amounts, buff effects, prices, the 30% threshold, Auto using buffs.
- Loot drops, gold, and the order loot fills the room.
- The pop-up's layout and look beyond its numbers and wording above.
- Updating the change notes in EhrensDocs that still describe per-member counts; that is
  the harvest's job at close-out.

## Open Questions

- **Original vs. requirement 16.** The original The Dungeon.md `## The Dungeon` says "A
  potion takes 1 slot, and so does an item of loot — they cost the same, because if loot
  were free a party would simply fill every slot with potions. At one slot each, the
  choice is how many potions to pay for in treasure." D2 has potions take no room at the
  dive's end, so a full pile costs no loot room. The originals win on contradictions; the
  alternative is room = survivors' slots less the undrunk pile. Which?
- **Unpicking a member** (PRD author's proposal, not sourced): does it take one healing
  potion back off the pile, mirroring requirement 4, or leave the pile alone? And when it
  drops the cap below the pile, does the cut follow requirement 21's order (buffs first,
  last listed kind first, then healing)?
- During a raid, does each member drink only from the potions in their own slots, or does
  the party share them? (EhrensDocs/The Dungeon.md, "Questions on carrying" — answered by
  #218: shared.)
- Do potions and loot compete for slots during the dive, or only on the way out?
  (EhrensDocs/The Dungeon.md, "Questions on carrying"; D2's going-ahead answer is
  "neither", pending the first question above.)
