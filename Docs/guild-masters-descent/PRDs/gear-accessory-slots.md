# PRD: Gear accessory slots

> **Status:** Draft, queue item #216 · Source docs read: `EhrensDocs/Equipment.md` (all
> change notes), `EhrensDocs/Individual Types.md`, `EhrensDocs/Combat.md`,
> `EhrensDocs/The Dungeon.md`, `EhrensDocs/Look and Feel.md`, `EhrensDocs/Open Questions.md`,
> originals `Equipment.md`, `Individual Types.md`, `Guild Members.md`, `Battle Test.md`,
> `The Dungeon.md`, `Combat.md`, `Core Concept.md`, `Specialists.md`; source under
> `src/guildmasters-descent` on `queue/216-gear-accessory-slots`.

## Problem

Each diver wears exactly one armour kind fixed by their combat type, and only a Tank has a
second slot, for a shield. The user has replaced that: one weapon, still fixed by type, plus
three accessory slots, each able to hold any of eight armour types, worn by any combat type.
Today's game can't express that, and the Dorms member panel and gear picker are built
around the old weapon / armour / Tank-shield slots. The user has also approved five
accessories — three rings, an amulet and a charm — for the same slots, and none exists yet.

## Goal

Every diver carries one weapon slot and three accessory slots. Any of the eight armour types
or the five accessories can go in any accessory slot on any diver, duplicates included. Each
unbroken armour piece adds its defence, and one of them wears on each hit; each accessory adds
a fixed amount to one stat and never wears. Old saves load with their armour and shields
converted into the new types and slots. The Dorms shows and edits the new slots. A later
accessory can be added as new data, with no change to the save format.

## Sources and defaults

The user's answer is in `EhrensDocs/Equipment.md`, change "Each member carries one weapon and
three accessory slots" (cited **[Slots]** below), with "A broken piece adds nothing, and the
rest of what a member wears still counts" (**[Broken]**), "A dead member's gear takes a slot a
piece, for now" (**[Dead]**) and "A member's gear can't change during a dive, for now"
(**[Dive lock]**). Two further answers of 2026-12-03, relayed by the main loop and not yet
in the change notes: **[Accessories]** — "I can approve of these 5. and go ahead ask annie to
build it. do the same styleing as our potion icon. Build those at the same.", approving the
five accessories of R29 with their stats and class bonuses; and **[Wear]** — "One will
randomly ware down. not all 3." What those leave open, the docs ask in "Questions on armour
types and accessories"; the build goes ahead on these defaults instead.

- **Dn** — a going-ahead default the main loop chose for queue item #216 on 2026-12-03, **not
  the user's word**. Every figure it sets is a placeholder kept in the tuning file. D1–D10
  came with the dispatch; D11–D17 settle the PRD review's notes; D18–D25 came with the
  accessories and wear answers.
- **Pn** — a default this PRD proposed where neither the docs nor the main loop said; **not
  the user's word**. P1–P4 were accepted by the main loop on 2026-12-03 as going-ahead
  defaults; P5–P6 are proposed with the accessories amendment and not yet accepted.

## Requirements

### Slots and who wears what

1. A diver has one weapon slot and three accessory slots, numbered 1, 2, 3. The weapon slot
   holds only the diver's own type's weapon kind, as today. [Slots]
2. The eight armour types are Robes, Chainmail, Platemail, Rags, Leather armour, Shield, Tower
   shield and Boots, shown under exactly those names. They replace the six per-type armour
   kinds and the Tank-only shield slot; neither the old kinds nor the "Kite shield" are sold,
   dropped, rolled or shown any more. [Slots]
3. Any diver, of any combat type, can wear any armour type in any accessory slot. Two or three
   slots may hold pieces of the same type. One piece is never in two slots at once. A weapon
   never goes in an accessory slot, nor an armour piece in the weapon slot. [Slots] Slots keep
   their positions: taking a piece off slot 1 leaves slot 1 empty, and nothing shifts. [D13]
   Equipping always names the slot it fills — weapon, accessory 1, 2 or 3; the game never picks
   one. [D14]
4. Specialists still have no slots and carry nothing; their defence is Constitution alone.
   [Equipment.md `## Assignment`]
5. Every rule that today acts on a member's armour and shield acts on every accessory slot:
   equipping and taking off, the dive lock ([Dive lock]: no slot changes from the party going
   in until the dive ends; a member on a mission can still change), dismissal returning gear to
   the stores, selling ("Unequip first"), repair, the Dorms stores list putting what fits the
   selected diver first (now: their type's weapons and every armour piece and accessory), and the load-time
   slot checks. [Slots]
6. **Accessory-slot family.** Each kind belongs to one of two families: weapons (each owned by
   one combat type) and the accessory-slot family (wearable by any diver in any accessory
   slot). The eight armour types and the five accessories of R29 belong to the accessory-slot
   family. No slot, picker, stores, save or load rule names an individual kind; only the
   per-kind data (name, picture, bands or stat bonus, price, the conversion table, the
   drop/recruit/monster tables and Shields Up's exclusion) does. Adding a later accessory is a new
   kind in the family plus its data, with **no** save-format change and no save version bump
   for it. [Slots; D16 — the main loop's instruction, not the user's word]
6a. The eight armour types are appended after Shield4, and the five accessories after Boots;
    every existing kind keeps its saved value, so old saves still parse. Adding the five
    bumps the save version no further than R18's one step. The six old armour kinds and
    Shield1–Shield4 become retired values: they load and convert (R15), and are never sold,
    dropped, rolled or made. A later accessory is appended after the five the same way. [D11;
    D18]

### What a piece adds and how it wears

7. Each armour type has a Defence band and a Durability band, shaped like today's armour:
   the F-class Defence band doubles each class up, a piece rolls its span inside it by the
   existing span rule, and Durability is 60–120 at every class. F-class Defence bands, all
   placeholders in the tuning file: Rags 1–6, Robes 1–6, Leather armour 3–10, Boots 2–8,
   Chainmail 5–16, Platemail 6–18, Shield 4–12 (today's shield placeholder), Tower shield 5–16
   (4–12 plus a third, 5⅓–16, rounded down). Boots add defence like any other type. [D1]
8. On every strike and every field hit against a member, defence is Constitution (with help,
   buffs and worn accessories, R30) plus a fresh roll of every unbroken armour piece in their
   accessory slots. A broken or empty slot, or one holding an accessory, adds no roll and draws
   none; a member whose every armour piece is broken is down to Constitution. [D2; Broken;
   D19]
9. The defence rolls are drawn after the evasion and weapon rolls, slot 1 first, then 2, then
   3. (Today's order is armour then shield; a converted save keeps it, see R16.) [P1]
10. **Wear.** On each hit that lands on a member, wherever armour spends a use today
    (ordinary hits, specials' hits, the Mage's field, and hits whose damage defence took
    entirely), **one** of their worn armour pieces spends one use; the others don't wear on
    that hit. [Wear; Equipment.md `## Durability` and change "A hit that does nothing still
    wears gear"] The candidates are the armour pieces that were unbroken when the hit's
    defence was rolled — the same pieces R8 rolled for it; accessories are never candidates.
    [D25]
    - No candidate: nothing wears and nothing is drawn.
    - One candidate: it wears, with **no** draw. A member or monster wearing one armour piece
      therefore uses the battle's random numbers exactly as before this change (R23 depends on
      this).
    - Two or three: one draw from the battle's random numbers, a whole number from 0 to n−1
      at even odds over the n candidates taken in slot order (0 is the lowest-numbered slot).
      For a strike it is drawn after that strike's evasion pull(s), weapon roll and defence
      rolls (R9), and before any later roll of the same attack. For a field hit it is drawn
      right after that hit's defence rolls. [D25]

    A piece that breaks mid-attack adds nothing to later strikes. Shields Up spends nothing
    (R12). [D2; D25]
11. Defence changes apply to the whole sum as today: a Brute's hit on a Tank quarters the
    Tank's whole defence, every piece included. [D2]
12. **Shields Up.** The figure is the Tank's Constitution, with help (and worn accessories,
    R30), plus one roll of each unbroken worn armour piece that is **not** a Shield or Tower
    shield. The roll is not a hit and
    wears nothing; Shields Up spends no use of any piece. A Tank wearing only shields, or
    nothing, gets Constitution alone. Everything else about Shields Up is unchanged. [D3;
    EhrensDocs/Individual Types.md change "The Tank's taunt, Shields Up and bonus, for now"]
13. **The Mage's field** rolls every unbroken armour piece the victim wears and wears one of
    them, per R8–R10.
    [D3; EhrensDocs/Individual Types.md, the field's change]
14. Character art never changes with gear. The Tank is still drawn with its shield whatever,
    or whether, he wears one; no slot's contents reach the battle art. [EhrensDocs/Look and
    Feel.md "Gear and the art"]

### Old saves

15. Every saved piece converts as it loads — in the stores, held by members, a saved dive's
    found pieces, monsters' gear in saved dungeons, and each monster's gear copy in a battle in
    progress inside a saved dive (`BattleCombatantSave.Armour`). Conversion runs before
    **every** load check that looks at gear and can call a save corrupt — the guild's
    meaningfulness check, the dive's restore and the battle's restore (whose monster-gear
    soundness check, R20, sees only converted kinds) — not only before the slot checks of R17.
    Today's retired-shield conversion runs after the first of those, which is too late for
    this. A version-22 save taken mid-battle against an armoured monster loads, and the battle
    resumes with that monster in its converted armour. Kinds: Full armour → Platemail, Light armour →
    Chainmail, Leather → Leather armour, Robe → Robes, Tanned hide → Rags, Hooded armour →
    Leather armour, every shield (Shield1–Shield4) → Shield. Class, Defence span, durability and
    ID are unchanged, even where the span now lies outside the new type's band; nothing is
    clamped or rerolled. [D4]
16. A member's old armour goes into accessory slot 1 and their old shield into slot 2; slot 3
    is empty. Conversion happens before the load's slot checks, which then judge every slot by
    this PRD's rules. [D4; P2]
17. The load's slot checks: a slot pointing at a missing piece, a piece that doesn't fit the
    slot (R1, R3), or a specialist's slot is emptied and reported, as today. A piece claimed by
    two slots stays with the lower member ID, then the lower slot (weapon, 1, 2, 3). [P3,
    generalising today's rule] Each report line names the slot emptied, in the style "member 4
    accessory slot 2 emptied (piece 17)". [D17]
18. The save version rises by one. A save from any older version loads per R15–R16; a save
    newer than the game still loads as NewerVersion. [D4]

### Where pieces come from and go

19. **Shop.** Sells all eight armour types at class F, alongside the weapons and potions, and
    nothing of the old armour kinds. Prices, placeholders: Platemail 80, Chainmail 60, Rags 40,
    Leather armour 50, Robes 50, Shield 70 (each the price of the kind it converts from) [D6];
    Tower shield 90, Boots 50 [P4]. An armour row names no single combat type as who it is for
    (words left to the build). Selling back and its share are unchanged. [D6]
20. **Recruits, monsters, test teams.** Wherever the game today gives "the type's own armour
    kind", it gives the type's converted kind, in slot 1: Fighter → Chainmail, Brute → Rags,
    Tank → Platemail, Archer → Leather armour, Mage → Robes, Rogue → Leather armour. This covers
    a recruit arriving with armour, a monster's armour (a monster wears one piece only; its
    roll, slide and worth are unchanged), the Battle Test teams and the Demo Battle. [D7; D10]
    A saved monster's armour, after conversion, is sound only if it is its type's kind from
    this list; anything else fails the existing monster-gear soundness check. [D12]
21. **Dive finds.** A found piece is still a weapon or armour at even odds. A weapon is one of
    the six combat types' weapons at even odds, as today. An armour find is one of the six
    non-shield types — Robes, Chainmail, Platemail, Rags, Leather armour, Boots — at even odds,
    never a Shield or Tower shield. Rolling, class and sliding are unchanged. [D7]
22. **A dead member's gear** comes home weapon first, then accessory slots 1, 2, 3, each piece
    one slot, by the existing room and order rules. A party that all fell loses every piece in
    every slot. [D8; Dead]
23. With every piece converted per R15 and placed per R16/R20, the Test Battle's outcome for a
    given seed is the same as before this change. (A check on R7–R12 and R20, not a new rule.)

### Dorms

24. A diver's member panel shows the weapon card and three accessory-slot cards; a specialist's
    shows none, as today. The old armour and Tank-only shield cards are gone. [D9]
25. Tapping an accessory slot opens the gear picker on that slot. It lists every armour piece
    and every accessory in the stores held by no one, all eight armour types and five
    accessories, whatever the member's type. [D24] It keeps the
    #212 picker's behavior: Choose / Swap by whether the slot is filled, ×n grouping of
    identical pieces (pieces of different types never group), Broken pieces showing Repair
    first, and the Take off card on a filled slot. The weapon slot's picker is unchanged. [D9]
26. The picker's Def change rows count the whole defence: the After figure is Constitution
    (worn accessories included, R30) plus the working ranges of the member's other armour
    pieces plus the piece going in (or less the piece coming out). An empty slot, a broken
    piece or an accessory in another slot adds no range. [D9; D15]
27. Layout follows the existing UI kit; it is checked by looking, not asserted beyond R24–R26.
    [D9]

### Pictures

28. Each type wears an existing 128/64 icon under `Assets/Resources/Menus/icons`: Platemail
    `icon_chestplate`, Chainmail `icon_armour_light`, Rags `icon_armour_hide_v4b`, Leather
    armour `icon_armour_leather_v5`, Robes `icon_robe`, Shield `icon_kite_shield`, Boots
    `icon_boot`. Boots' picture is the approved I03 boot B1, removed from the game as unused by
    game commit 583745e; `icon_boot_128.png`, `icon_boot_64.png` and their `.meta` files are
    restored from `583745e^`. Tower shield draws the bright-yellow missing-art stand-in with its
    name on it, everywhere a piece's picture is drawn, and registers in the missing-art list.
    [D5, amended by the main loop 2026-12-03; EhrensDocs/Look and Feel.md `## Icons`]

### Accessories

29. There are five accessories, shown under exactly these names, each raising one stat:
    Ring of Might (Strength), Ring of Swiftness (Dexterity), Ring of Insight (Intelligence),
    Amulet of Vigour (Constitution), Lucky Charm (Luck). The raise is +2 at class F and
    doubles each class: E +4, D +8, C +16, B +32, A +64, S +128, SS +256, SSS +512. It is a
    fixed figure for the class, not a rolled range. Any diver can wear any of them in any
    accessory slot, two or three of the same included, as with armour (R3). [Accessories; D20
    for "fixed, not rolled"]
30. A worn accessory's raise counts wherever the game reads that member's stat, and buff
    potions add on top of it. In battle: the damage stat on every strike, special and the
    Mage's field figure; Constitution in defence (R8) and in Shields Up's figure (R12);
    Dexterity in the cooldown wait and the same-tick order; every stat the support ring's
    help reads; Luck in every Luck bag pull (evasion, the Rogue's second pull, and every
    other Luck check). Out of battle: maximum health, worked from Constitution as today
    (×10, ×12 for a Brute). It does not change the member's own base stats, which level-ups
    raise as before. Missions read no gear, so it never reaches a mission ([Dive lock]). A
    Luck bag already part-used is left as it is when Luck changes, as after a level-up. [D20]
31. Maximum health is worked out afresh whenever an accessory goes on or comes off, and on a
    level-up, from Constitution with worn accessories. Putting on an Amulet of Vigour raises
    maximum health but not current health, which regenerates as usual; taking one off lowers
    maximum health and caps current health at the new maximum. [P5]
32. An accessory has no Defence roll and no Durability. It never wears or breaks, is never a
    wear candidate (R10), never shows as damaged or broken, and offers no repair. [D19]
33. **Shop.** Sells all five at class F, 60 gold each, a placeholder in the tuning file. Its
    row names no single combat type as who it is for. Selling one back pays the usual share
    of its list price, never reduced for wear. [Accessories; D21]
34. Accessories are never dropped by dives, worn by monsters, carried by arriving recruits, or
    given to the Battle Test or Demo Battle teams. Specialists still carry nothing (R4). A dead
    member's accessories come home like any other piece, one slot each, in slot order (R22).
    [D22; D8]
35. **Dorms.** In the gear picker (R25), an accessory's card shows its stat change ("Str +2"
    style) where an armour card shows "Def a–b". The left panel shows a row for each stat the
    change touches — the accessory's stat, Def, or both when armour and an accessory swap —
    with After as that stat's total once the change is made. Identical accessories (same kind
    and class) group ×n. The member panel's stat lines show each stat with worn accessories
    included. [D24; P6 for the stat lines]
36. **Pictures.** Until annie's icons are approved, each accessory draws the bright-yellow
    missing-art stand-in with its name on it, everywhere a piece's picture is drawn, and is
    registered in the placeholder lists' missing-art list. annie makes the five in the potion
    icons' style and at their size; once approved they are in
    `../local-RED-dev/src/asset-animation-demo/local_runs/handoff/icons/gear/`, are copied into
    the game from there, and that folder is never written to. [Accessories; D23]

## Missing art

- Tower shield icon, 128 and 64 — the only missing armour picture.
- Ring of Might, Ring of Swiftness, Ring of Insight, Amulet of Vigour and Lucky Charm icons —
  annie, in the potion icons' style and size (R36). [Accessories]
- Any later accessory needs one too.

## Out of Scope

- Any accessory beyond the five of R29; R6 only keeps the door open.
- Balancing the armour types' bands or the prices beyond the placeholders in R7, R19 and R33.
- Character art and animation (R14).
- Crafting, field repair and the shop above class F — unchanged and unbuilt as before.
- Weapons, potions, missions and the dive's carrying rules beyond R22.
- Rewriting the original design docs: Individual Types' Brute "pushing the Tank's shield aside",
  Guild Members' type advantages from "how much defence each kind of armour adds", and Battle
  Test's tables naming the old kinds stay for the docs' owner to reconcile ([Slots], "Why").
- Superseded by this PRD, so tests asserting them are retired rather than kept: the Tank-only
  shield slot, a piece wearable only by its own type, the shop's old armour kinds and kite
  shield, the save conversion of retired shields to Shield1 (now straight to Shield), and
  armour and shield both wearing on the same hit (now one piece, R10).

## Open Questions

From `EhrensDocs/Equipment.md`, change "Questions on armour types and accessories":

- What does each of the eight armour types add — its Defence band at each class — and what do
  Boots give?

(Its other two entries, which accessories there are and how wear works across three pieces,
are answered by [Accessories] and [Wear].)

From `EhrensDocs/Equipment.md`, change "Questions on shields and potions", still bearing on
this:

- When a Tank has no shield equipped, can it still use Shields Up?
- When a Brute hits the Tank, should it halve the Tank's whole defence, armour and shield
  together, or ignore the shield's part completely and leave the armour's part whole?

From `EhrensDocs/The Dungeon.md`, change "Questions on the dive's defaults":

- When a member dies in the dungeon and the survivors don't have room for all of their gear,
  which pieces get left behind?
