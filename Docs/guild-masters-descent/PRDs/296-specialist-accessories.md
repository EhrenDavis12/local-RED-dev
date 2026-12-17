# PRD: Specialists get the three accessory slots

> **Status:** Draft, queue item #296 · Source docs read: `Specialists.md`, `Equipment.md`,
> `Guild Members.md` (originals); EhrensDocs `Specialists.md`, `Equipment.md`,
> `Guild Members.md`, `Combat.md`, `Core Concept.md`, `The Dungeon.md`, `Look and Feel.md`,
> `Platform.md`; queue report `queue/reports/282-15-dec-doc-review.md` (item 33, question 3)

## Problem

A specialist (Cook, Porter, Alchemist) can't wear anything. The Barracks shows
"Specialists carry no gear" where a diver's item cards are, every equip is refused, and
loading a save strips anything found on a specialist. The originals now give specialists
accessory slots.

## Goal

Each specialist has the three accessory slots a diver has. The slots take rings, the
amulet and the charm, and nothing else: no weapon, no armour, no shield, no boots. A worn
piece works on a specialist the way it works on a diver, and the Barracks shows the three
slots where a diver's accessory cards are.

## Requirements

**What goes in the slots**

1. A specialist has three accessory slots, the same three a diver has, and no weapon
   slot. — `Equipment.md` `## Assignment` ("A specialist has accessory slots, though");
   report #282, question 3, option (a), which the user settled for this build (#296).
2. Only the five stat accessories go in a specialist's slot: Ring of Might, Ring of
   Swiftness, Ring of Insight, Amulet of Vigour and Lucky Charm. A weapon never goes on a
   specialist, and neither does any of the eight armour types, in any slot. Boots and both
   shields count as armour here, because the game treats them as armour types. Two or
   three slots can hold the same accessory, as on a diver. A specialist's picker lists
   only pieces that fit. Divers' slots don't change. — `Specialists.md` `## Equipment` and
   `Equipment.md` `## Assignment` ("no weapon and no armour"); EhrensDocs `Equipment.md`
   "Each member carries one weapon and three accessory slots" (the armour types and the
   five accessories); report #282, question 3 (a).
3. Hiring a specialist still gives no gear. — EhrensDocs `Equipment.md` "Each member
   carries one weapon and three accessory slots", Why ("a recruit never arrives with an
   accessory").

**What a worn piece does**

4. A specialist's defence is its Constitution alone. An Amulet of Vigour reaches that
   defence only through the Constitution it raises. No worn piece adds defence to a
   specialist. — `Specialists.md` `## Equipment`; `Equipment.md` `## What a Member
   Carries` ("an Amulet of Vigour reaches a member's defence through the Constitution it
   raises").
5. A specialist's accessory raise counts wherever the game reads that stat, the same as a
   diver's. In a fight that includes a played mission's battle, and it also counts in the
   specialist's maximum health. A buff adds on top. The raise never changes the
   specialist's own stat, and the exception is requirement 6. — `Equipment.md`
   `## What a Member Carries`; EhrensDocs `Platform.md` `## Saving` ("a member's with what
   any accessory they wear adds").
6. A Cook's mead hall heal is still its highest stat *without* gear. The heal's Luck check
   does count a Lucky Charm, because that check reads Luck. — EhrensDocs `Specialists.md`
   "The Cook's mead hall heal leaves out gear, for now"; `Equipment.md` `## What a Member
   Carries` ("counts wherever the game reads that stat").
7. A sent mission's team power counts a specialist's worn accessories at their set raise,
   the same as a diver's. — EhrensDocs `Core Concept.md` "How a mission's hidden power is
   drawn, and what a team's gear is worth" ("specialists counted the same as divers").

**Putting on, taking off, losing**

8. A specialist's slots follow the diver rules. They are changed in the Barracks from the
   stores, and the slots are locked from the moment the specialist's party goes into a
   dive until that dive ends. They can still be changed while the specialist is out on a
   mission. — `Equipment.md` `## Assignment`.
9. A piece a specialist wears is equipped for every other rule too, so the Shop's Sell
   side doesn't list it. — EhrensDocs `Look and Feel.md` `## Menus and the scroll`, "The
   Shop".
10. When a specialist dies on a dive, its worn accessories come home, or are lost, by the
    rule for any dead member's gear: one slot a piece, slot 1 first, and everything is lost
    if the whole party falls. — `Equipment.md` `## Assignment`; EhrensDocs `Equipment.md`
    "A dead member's gear takes a slot a piece, for now".

**Save**

11. When a save loads, a stat accessory in a specialist's accessory slot stays where it
    is. A weapon or any armour type on a specialist is fixed as the save loads: the piece
    comes off and goes back to the stores, held by no one, and the save loads. The existing
    fix-ups apply to specialists the same way, including a piece on two members staying
    with the one hired first, and a piece in two slots staying in the first. — EhrensDocs
    `Platform.md` `## Saving`, "For now" list ("a weapon or armour on a specialist").

**Barracks**

12. A specialist's card has no weapon card. Its three accessory cards stand where a
    diver's accessory cards are, and the "Specialists carry no gear" inset is gone. Each
    card shows what a diver's does: the piece's picture, class letter and name, or a dashed
    "Empty". A tap opens its picker, and while the specialist is on a dive the cards show
    the diver's locked state. — EhrensDocs `Look and Feel.md` `## Menus and the scroll`,
    "The Barracks".

## Out of Scope

- A weapon, armour, a shield or boots on a specialist (report #282, question 3: option (b)
  was not chosen).
- Belts. No belt exists in the game, and the amount a belt adds is still open in
  `Equipment.md` `## Open Questions`.
- Any shop buy-and-equip flow. None exists: a bought piece goes to the stores.
- Changing a diver's slots, or what any accessory raises.
- Specialist types the game doesn't have yet (Scout, Herbalist, Miner, Blacksmith,
  Armourer).

## Open Questions

- Should gear that raises a Cook's stat make its mead hall heal bigger? (EhrensDocs
  `Specialists.md` "Questions on the Cook".) Until now no Cook could wear gear, so the
  "leaves out gear" default had no effect. This feature is what makes it matter.
  Requirement 6 builds the default.
- *Proposal, the PRD author's own:* the recruiting board's detail for a specialist
  candidate also says "Specialists carry no gear", and no doc covers it. Default: drop the
  line and show three empty accessory slots, as the Barracks does.
- *Proposal, the PRD author's own:* should the save version go up, so that an older build
  reports a newer save rather than loading it and stripping a specialist's accessories?
  Default: yes.
