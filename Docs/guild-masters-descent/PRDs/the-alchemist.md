# PRD: The Alchemist

> **Status:** Draft · Source docs read: Specialists.md, Guild Members.md, Core Concept.md,
> Combat.md, Equipment.md, EhrensDocs/Specialists.md, EhrensDocs/Guild Members.md,
> EhrensDocs/Combat.md, EhrensDocs/Equipment.md, EhrensDocs/The Dungeon.md,
> EhrensDocs/Platform.md, EhrensDocs/Look and Feel.md, queue/reports/226-potions-in-the-originals.md.
> Queue item #230, approved by the user 2026-12-04: "If you have the docs to support it yes!"

## Problem

The docs name eight specialist types, and the game has two: the Cook and the Porter. The
Alchemist is the one the potions in the game belong to (Specialists.md `## The Alchemist`),
and the player cannot hire one.

## Goal

The Alchemist is a third specialist type. The recruiting board offers it, it can be hired,
saved and loaded, it levels by its own stat order and climbs the nine specialist tiers, it
shows in the Dorms with a card, and everywhere the game treats the Cook and the Porter as
specialists — party pick, battle, drinking, carrying, gear — it is treated the same way. It
has no ability yet: brewing is a later item.

## Requirements

**What it is**

1. The Alchemist is a specialist, not a diver, everywhere the game tells the two apart:
   it climbs tiers, Novice to Grandmaster SSS, never ranks; it is titled by its tier
   ("Novice Alchemist"); it carries no weapon, armour or accessory, so its defence is its
   Constitution alone; and it is hired at the Novice specialist price.
   *Specialists.md `## Tiers`, `## Equipment`; Guild Members.md `## Promotion`,
   `## Specialists`.*
2. On a level-up the Alchemist's stats rise by its own order, most to least likely:
   Intelligence, Luck, Dexterity, Constitution, Strength.
   *Guild Members.md `## Stat Weighting by Type`.*
3. A Novice Alchemist starts from a starting-stats line of its own, varied on the board
   the way every recruit's is. **The line is not in the docs** — see Open Questions.
   *EhrensDocs/Guild Members.md, "Starting stats by type".*
4. Promotion, experience and its K work exactly as for the Cook and the Porter: K from its
   tier, rung for rung, and the same level thresholds and gold.
   *Specialists.md `## Tiers`; EhrensDocs/Guild Members.md, "A specialist's K comes from
   its tier".*
5. The Alchemist has no ability. It adds nothing a Cook adds (no dive heal, no mead-hall
   heal) and nothing a Porter adds: it carries the base 5 slots any member carries, and
   raises the party's potion limit by the 1 every member adds, not a Porter's 10.
   *Specialists.md `## The Porter`, `## The Cook`; EhrensDocs/The Dungeon.md, the pile's
   limit (1 a member, plus 10 a Porter).*

**Recruiting**

6. The recruiting board can offer an Alchemist from a new guild onward, the same way it
   offers any other type, and hiring one works as hiring a Cook or a Porter does. The
   guild may hold more than one.
   *The user's brief for queue item #230 ("recruited from the start until guild ranks
   exist"); Core Concept.md `## The Recruiting Board`; Specialists.md `## Recruiting`.*

**Dorms and party**

7. The Alchemist appears in the Dorms with a card like the Cook's and the Porter's: its
   tier, its stats, and no gear to assign.
   *Core Concept.md `## The Dorms and the Stations`; Specialists.md `## Equipment`.*
8. It can be picked for a dive or sent on a mission like any specialist, and counts toward
   the 15-member party cap.
   *Core Concept.md `## The Party`; Guild Members.md `## Party Size`;
   EhrensDocs/Core Concept.md, who can go on a mission ("Divers and specialists can both
   go").*

**Battle**

9. In battle the Alchemist fights as a specialist: one weak close-range strike at a single
   target on the enemy front line, walking out to it and back as close-range fighters do;
   no special bar; a cooldown from the specialists' base. Its damage stat is Intelligence,
   the first of Strength, Dexterity and Intelligence in its order.
   *Combat.md `## Specialists in Combat`; EhrensDocs/Combat.md, "A specialist's cooldown,
   for now" and the close-range walk-out ("A close-range fighter walks out to its target");
   Guild Members.md `## Base Stats`.*
10. It has no skill button. It shares the one drink button the Cook and the Porter share,
    and Auto orders a drink for it below 30% health as it does for them.
    *EhrensDocs/Combat.md, drinking a healing potion (the drink buttons and Auto).*

**Art**

11. The game has no Alchemist art (nothing under the game's Assets; design 3 is approved
    only as a still in annie's checkout). Wherever the Alchemist is drawn — battle, Dorms
    portrait, party pick — it draws the missing-art stand-in, a bright yellow shape with
    its name on it, and is listed in the missing-art list. The build does not wait on art.
    *EhrensDocs/Look and Feel.md, "Designs approved as stills only" and "What the game
    carries" (the missing-art stand-in).*

**Save**

12. An Alchemist on the roster, on a dive or on the recruiting board saves and loads. A
    save from before the Alchemist loads with every member and candidate keeping its
    type. A save holding an Alchemist, opened by an older build, is reported as made by a
    newer version and left as it is, never as unreadable.
    *EhrensDocs/Platform.md, loading ("A save … made by a newer version of the game, is
    reported as such").*

**Shop**

13. Having an Alchemist changes nothing at the shop: it keeps selling every potion.
    *EhrensDocs/Equipment.md, the shop selling potions "for now"; queue item #230's brief.*

## Out of Scope

- **Brewing**, the laboratory station, and the Alchemist's Intelligence and Luck placing a
  potion in its band (Specialists.md `## The Alchemist`; Core Concept.md
  `## The Dorms and the Stations`). A later item, waiting on the recipe.
- **Gating the Alchemist at guild rank D.** Guild ranks are not built; that item applies
  Specialists.md `## Recruiting` when it lands.
- Bringing Alchemist design 3 into the game, and any animation for it.
- A sound of its own. Its strike uses whatever the sound map plays for a type with no cue.
- The other unbuilt specialists (Scout, Herbalist, Miner, Blacksmith, Armourer).

## Open Questions

- **The Alchemist's starting stats.** No doc gives a starting line for it; the table in
  EhrensDocs/Guild Members.md, "Starting stats by type", stops at the Cook and the Porter.
  *Proposal, mine, not the docs':* every one of the eight lines there runs 8, 7, 6, 5, 4
  down its type's stat order, so the Alchemist's would be Intelligence 8, Luck 7,
  Dexterity 6, Constitution 5, Strength 4 — Str / Dex / Con / Int / Luck = 4 / 6 / 5 / 8 / 7.
  A tuning placeholder, cheap to change. The build needs an answer before it starts.
- The cook and the porter aren't in the other dev's numbers. If the fighters' starting
  stats go up by 2, should the cook and porter go up by the same 2, or stay where they
  are? *(EhrensDocs/Guild Members.md; the Alchemist's line would follow the same answer.)*
- What base wait does a specialist's cooldown have? *(EhrensDocs/Combat.md; reaches the
  Alchemist as it does the Cook and the Porter.)*
