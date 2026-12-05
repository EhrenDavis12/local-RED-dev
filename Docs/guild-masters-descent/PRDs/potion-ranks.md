# PRD: Potion ranks

> **Status:** Draft, queue item #229 · Source docs read: Specialists, Combat, The Dungeon,
> Equipment, Core Concept, Guild Members, Individual Types, Battle Test (originals); EhrensDocs
> Equipment, The Dungeon, Combat, Core Concept, Platform, Look and Feel, Specialists, Open
> Questions; `queue/focus.md`; `queue/reports/226-potions-in-the-originals.md`.

## Problem

Every potion in the game is the same. A healing potion always heals 18 and a stat buff always
adds 3 (`Tuning.PotionHealPoints`, `Tuning.*Raise`). Nothing carries a rank, so the rank bands in
the originals (`Specialists.md` `## The Alchemist`) have nowhere to go. The Alchemist and
brewing will need them.

## Goal

Every potion carries a rank, F to SSS. When a potion is used, it heals or raises by an amount
rolled in its rank's band. The guild's stores, a raid's pile and the Potions pop-up count each
kind by rank. Shop potions stay F. Old saves load with every potion at F, and none is made or
lost.

Note for the build: nothing in this feature brings a potion above F into the game. The shop
sells F (requirement 10) and drops are F (requirement 11). So until the Alchemist exists, the player sees F potions
rolling 10–25 and 2–5 with a rank shown. Everything else is plumbing that the later items
need.

Sources cited as **#229** mean the user's approval of queue item #229 (2026-12-04): "every
potion carries a rank, and a potion of rank R heals or raises by an amount rolled in its band
(heal F 10–25, buff F 2–5, doubling each rank); the guild's stores, the raid's shared pile and
the Potions pop-up count each kind by rank. Shop potions stay F."

## Requirements

### Rank and band

1. Every potion carries a rank on the nine-rung F → SSS ladder. This covers the healing potion
   and all five buffs. Wherever potions are held, they are counted by kind **and** rank: the
   guild's stores, a dive's pile, a played mission's pile, and a dive plan's counts. Two
   potions of the same kind and rank are interchangeable. *(#229; `Specialists.md`
   `## The Alchemist`, "a band set by the potion's rank")*
2. A healing potion's band is F 10–25, and a buff's band is F 2–5. Each band doubles at every
   rank up to SSS, exactly as the tables in `Specialists.md` `## The Alchemist` list them. All
   four stat buffs (Wind Step, Dragon's Vein, Rock Skin, Ancient Gift) share the one buff band.
   *(`Specialists.md` `## The Alchemist`)*
3. God's Wish has a rank like every potion, but the rank changes nothing. At any rank it turns
   2 Falses into Trues, as it does today. *(`Specialists.md` `## The Alchemist`, "God's Wish
   has no band of its own — it turns 2 of the bag's Falses into Trues at any rank")*

### Rolling the amount

4. The amount is rolled when the potion is used, never when it is bought or dropped. A healing
   potion rolls when its drink is made. A buff rolls when its use takes effect and the potion
   leaves the pile. *(Follows from #229: if two potions of a kind and rank are interchangeable,
   neither can hold a figure of its own. It also matches gear, where a piece's band is fixed
   at creation and its damage is rolled at each strike, `Equipment.md` `## Quality`. See
   Needs-your-call in the report.)*
5. The roll is a whole number from the band's bottom to its top, both ends included, and every
   value is equally likely. *(Placeholder, the build's default and not the user's word; cheap
   to change. The rolls on gear ranges work the same way.)*
6. The roll comes from the battle's own rng. A battle that is saved and loaded therefore rolls
   the same amount it would have rolled without the reload. *(EhrensDocs `Platform.md`
   `## Saving`: "plays out exactly as it would have if the game had never closed, the same
   rolls and all")*
7. A healing roll is capped at the health the drinker is missing, as today. A drink at full
   health still uses up the potion and the attack. *(EhrensDocs `Combat.md`, change "Drinking
   a potion is an order used at the next cooldown, for now")*
8. A buff use rolls one number, and every living member it reaches gets that same raise. Using
   a buff of a kind that is already running replaces the running raise with the new roll, even
   when the new rank or roll is lower. *(`Specialists.md` `## The Alchemist`: "raises its stat
   by a number rolled" and "Using the same buff again replaces what's already running rather
   than adding to it")*
9. A running buff's rolled raise is what a saved battle holds, so a reload never rolls it
   again. As a save loads, that raise is not checked against the band. *(EhrensDocs
   `Platform.md` `## Saving`: "The save holds every buff running and what it raises" and "A
   saved battle is never judged against a placeholder number")*

### Where ranked potions come from

10. The shop sells every kind at F only, at today's prices. A bought potion rolls like any
    other F potion; it is no longer a fixed 18 or 3. *(#229; EhrensDocs `Equipment.md`, change
    "For now the shop sells healing potions and the five buffs". That change note still says
    the amounts are fixed; see the report.)*
11. A healing potion dropped on a dive is F whatever the dungeon's rank, "the same as a bought
    one". *(EhrensDocs `The Dungeon.md`, change "For now a dive drops ore, herb and healing
    potions, and gear on set floors")*

### The pile and planning

12. The pile's limit counts every potion as one, whatever its kind and rank: 1 for each
    member, plus 10 for each Porter. The over-limit warning ("<n> picked, can carry <m>") and
    the "n of max packed" chip count across every kind and rank. *(EhrensDocs `The Dungeon.md`,
    change "Healing potions are packed…", "every kind counted"; EhrensDocs `Look and Feel.md`,
    "The Potions pop-up")*
13. In the Potions pop-up the player sets a count for each kind at each rank, and sees how many
    of that kind and rank the stores hold. The planning rules that exist today now apply to
    each kind-and-rank count. The count can't be raised past what the stores hold of that kind
    and rank. While the pile is over its limit, a count can be lowered but not raised. A dive
    that asks for more of a kind and rank than the stores now hold is refused before anything
    is spent, except that healing potions short of the plan go in with what the stores hold.
    How the pop-up lays out ranks the stores don't hold is a matter of look: build it, run it,
    look at it. *(#229; EhrensDocs `The Dungeon.md`, changes "Healing potions are packed…" and
    "Buff potions are packed for a dive…")*
14. A potion keeps its rank on every move: from the stores into a pile, back to the stores when
    a raid ends, and into the stores in a played mission's save. *(EhrensDocs `The Dungeon.md`,
    change "Healing potions are packed…"; EhrensDocs `Core Concept.md`, the played-mission
    change)*

### Which rank the game picks

15. Sometimes the game, not the player, picks which potion of a kind gets used. When it does,
    it takes the **lowest** rank available first. That covers a drink, whether the player or
    Auto ordered it; a buff button press; the healing potion a newly picked member adds to the
    plan, including picks made through a saved team; and a played mission's packing.
    *(Placeholder, the build's default and not the user's word; cheap to change. It is an Open
    Question below. Today only F exists, so it has no visible effect yet.)*
16. The battle screen keeps one drink button per member and one button per buff kind, as today.
    Each count shows the kind's total across all ranks, less any uses still waiting. A buff's
    button appears while the pile holds that kind at any rank. *(EhrensDocs `Combat.md`,
    changes "Drinking a potion is an order…" and "Using a buff potion mid-fight, for now";
    counting across ranks is a placeholder and cheap to change)*

### Saves

17. A save made before ranks loads every potion as F: the stores, a saved dive's pile, and
    whatever the existing older-format migrations already fold into those two. No potion is
    made or lost. Every potion the game has ever sold or dropped was F, so nothing changes
    band. *(EhrensDocs `Platform.md` `## Saving`, "A save made by an older version still
    loads"; EhrensDocs `Equipment.md` and `The Dungeon.md` changes, every shop and dropped
    potion F)*
18. A save holding fewer than none of a kind and rank, or a rank that doesn't exist, is fixed as
    it loads: that count goes to none, and the save loads. *(Placeholder that mirrors the ore
    and herb rule in EhrensDocs `Platform.md`, "For now")*
19. A saved dive's pile over its limit is cut as it is today: buffs go back to the stores before
    any healing potion, and the last kind the Alchemist's list names goes first. Within a kind,
    the lower rank goes back first. *(EhrensDocs `Platform.md`, "For now"; the order within a
    kind is a placeholder that mirrors loot keeping "a higher rank before a lower one",
    EhrensDocs `The Dungeon.md`)*

### Tuning

20. The F band ends go in the tuning file as placeholders: healing 10 and 25, buff 2 and 5,
    plus the multiplier per rank, 2. Each is labelled as coming from `Specialists.md`. They
    replace `PotionHealPoints` and the four `*Raise` figures. *(`queue/focus.md`, Goal: "A
    missing number gets a placeholder … kept with every other placeholder in one tuning file";
    `Specialists.md` `## The Alchemist`)*

## Out of Scope

- The Alchemist, brewing, the laboratory, the Herbalist, and recipes.
- Any effect of the Alchemist's Intelligence or Luck on a potion: placing it in its band,
  raising it, or reaching God's Wish (the originals leave the last one open). When brewing
  places a potion inside its band, a potion counted only by kind and rank cannot hold that
  placement. The brewing item will have to decide how a brewed potion carries it.
- The shop selling any rank above F. Guild ranks, and any shop baseline that rises with them.
- Buffs dropping as loot, Auto using a buff, and potions in a sent (timed) mission.
- Shop tiles, the victory list and the stand-in art. Whether and how they show a rank or band
  is look-and-feel, built and looked at.

## Open Questions

Proposals of this PRD's, not yet in any design doc:

- When the pile holds a kind at more than one rank, which one does a drink, a buff button, Auto
  or a pick use: the lowest first (the current placeholder), the highest first, or one the
  player chooses?
- A healing potion that drops in a dungeon above F: is it still F, "the same as a bought one",
  or the dungeon's rank, the way ore and herb record theirs?
- Should the drink and buff buttons show a count per rank, or one total across ranks (the
  current placeholder)?
