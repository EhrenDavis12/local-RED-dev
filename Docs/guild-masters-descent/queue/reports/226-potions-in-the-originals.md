# #226 — Potions in the other developer's docs, against the game

> **Status:** Research report for queue item #226, 2026-12-04. Parks on three questions and
> four proposals for the user's yes.

## Pulled: nothing new

`git fetch` on the root repo finds nothing newer than what is checked out. The other
developer's last edits are 25 Nov (Equipment: what the shop pays for gear), merged on
30 Nov, and none of those touch potions. The potion material they wrote is from 23 Nov —
the Alchemist section of `Specialists.md` — and the game was built against it in #152 and
#196. So "the potions are in the docs" is true, and most of it is already in the game.

## What the originals say, and what the game has

| The originals say | Game today | Gap |
|---|---|---|
| Two kinds: healing, and five buffs — Wind Step (Dex), Dragon's Vein (Str), Rock Skin (Con, defence only, never health), Ancient Gift (Int), God's Wish (2 Falses become Trues for that battle) (`Specialists.md` 122–138) | All six kinds exist (`BuffStock.cs`, `Guild.Potions.cs`) | none |
| A buff is used by the player, costs no member an attack, reaches the whole party; all five can run at once; the same buff again replaces, never stacks (139–145) | Built in #196 (`Battle.Buffs.cs`) | none |
| A member drinks a healing potion on its cooldown, instead of attacking (`Combat.md` 169) | Built (`DrinkButton.cs`, `Battle.cs`) | none |
| Potions are packed at the start of a raid and take carrying capacity, 1 slot each (`The Dungeon.md` 163, 204) | Packed at the start (#218), but take **no** slots — one shared pile capped at 1 a member + 10 a Porter | **Deliberate:** the user's answer of 2026-12-03 and #224. Contradicts the originals; already a change note in EhrensDocs `Equipment.md` |
| A potion has a **rank**, F to SSS. Buff band F 2–5, doubling each rank; healing band F 10–25, doubling (146–175) | Every potion is F and fixed: heal 18, each buff +3 (`Tuning.cs` 194–206) | **Ranks and rolled amounts are not built** |
| The **Alchemist** makes potions; unlocks at guild rank D (`Specialists.md` 14, 122) | No Alchemist (`MemberType.cs` has only six fighters, Cook, Porter). Guild ranks not built either (#138 blocked) | **Not built** |
| The Alchemist **brews at a rest area** from what the party has gathered (123–124); the guild hall has a **laboratory** station for the Alchemist (`Core Concept.md` 37) | No brewing. Herbs already drop and are stored by kind and rank (`Guild.Materials.cs`) | **Not built**; no recipe in the docs |
| A potion's strength scales with the Alchemist's **Intelligence**, and a **Luck** bag check places and can raise it, like a crafter's main stat and Luck for gear (177–183) | No crafting of any kind in the game (no Blacksmith, Armourer) | **Not built** |
| The **Herbalist** (rank E) increases herb yield and carries extra herb-only slots (87–96) | No Herbalist | **Not built** — feeds brewing |
| Prices | Not in the originals | Shop prices 20 / 30 / 40 are the user's placeholders (EhrensDocs `Equipment.md` 412) |

## What the originals leave unsaid (each needs the user)

1. **The recipe.** "Brews from what the party has gathered" — but nothing says which
   herbs, how many, or what rank, make which potion. Brewing cannot be built without it.
2. **Where brewing happens.** The Alchemist section says at a rest area; Core Concept
   gives the Alchemist a laboratory in the guild hall, which suggests home brewing too.
3. **The Alchemist before guild ranks.** The Alchemist unlocks at guild rank D, and guild
   ranks are not in the game yet (#138 is blocked on questions).
4. Already an open question in the originals, left there: whether the Alchemist's
   Intelligence and Luck reach God's Wish.

## Proposed build items

In order — each builds on the one before.

- PROPOSAL: Potion ranks — every potion carries a rank, and a potion of rank R heals or
  raises by an amount rolled in its band (heal F 10–25, buff F 2–5, doubling a rank); the
  stores, the raid's pile and the Potions pop-up count each kind by rank. Shop potions stay
  F. [prd] [M] — a save-format and battle-math change.
- PROPOSAL: The Alchemist — a new specialist that can be recruited (from the start until
  guild ranks exist, then from rank D), with the nine tiers, its own stat order
  (Intelligence, Luck, Dexterity, Constitution, Strength) and a dorm card. [prd] [M] —
  new member type in the save.
- PROPOSAL: Brewing — an Alchemist in the party brews at a rest area (and/or at its
  laboratory at home) from stored herbs, by the recipe the user sets; Intelligence and a
  Luck-bag check place the potion in its rank's band and can raise it. [prd] [L] — needs
  the recipe answer first.
- PROPOSAL: The Herbalist — a rank-E specialist with herb-only slots growing 5 a tier and
  a higher herb yield on dives. [prd] [M] — can wait until brewing exists.

## Recommendation

Say yes to potion ranks and the Alchemist now — neither needs an answer the docs lack —
and answer the recipe question before brewing is queued. Keep the shared pile as it is:
it overrides the originals' 1-slot rule on purpose, and that is already noted for the
other developer.
