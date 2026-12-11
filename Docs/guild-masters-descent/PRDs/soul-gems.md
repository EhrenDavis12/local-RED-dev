# PRD: Soul Gems

> **Status:** Draft · Source docs read: `Core Concept.md`, `Guild Members.md`,
> `The Dungeon.md` (whole); `Specialists.md`, `Equipment.md`, `Combat.md`,
> `Individual Types.md`, `Battle Test.md` (searched for gems and currency: none);
> EhrensDocs `Open Questions.md` ("Soul gems and rank up"), `Core Concept.md`,
> `Guild Members.md`, `The Dungeon.md`, `Look and Feel.md` (`## Icons`); `queue/focus.md`.
> Code read on `queue/263-soul-gems`: `Guild.cs`, `Tuning.cs`, `Xp.cs`, `Dive.cs`,
> `LootRules.cs`, `Loot.cs`, `ResultSpec.cs`, `DiveText.cs`, `DormsText.cs`,
> `RecruitText.cs`, `GuildHallScreen.cs`, `DiveScreen.cs`, `RecruitingBoard.cs`,
> `SaveManager.cs`.

Citations: **CC** = `Core Concept.md`, **GM** = `Guild Members.md`, **TD** =
`The Dungeon.md` (the other dev's originals, which win on any contradiction). **E/…** =
a change note in `EhrensDocs/`.

## Problem

The guild has one currency, gold. The design docs give it a second, soul gems, that
drop in deeper dungeons and pay for the higher rank-ups and higher-rank recruits. The
game has no gem count, no gem drop, and no gem price anywhere.

## Goal

The guild holds a saved soul gem count that never goes below zero. A dungeon of D rank
or deeper drops gems as the docs set out, and they come home by the same rule as the
loot, except that they take no slots. A promotion from D up, and a hire at C rank or
Adept tier and up, costs gems as well as gold, and is paid in full or not at all. The
player can see what they hold and what each thing costs.

**What the player can reach today does not matter.** Today the guild never rises above
F. The only dungeon is F rank. Every candidate is F or Novice, and no member can be
promoted past E (`Guild.TopRung = 1`). So in today's game no gem ever drops and no gem
price is ever charged. The rules are built anyway, and they take effect as soon as a
D-rank dungeon, a member at D, or a C-rank candidate exists.

## Requirements

### The count

1. The guild holds a soul gem count beside its gold, saved with the guild. A new guild
   starts with **0**, kept in the tuning file as a placeholder (no doc gives a starting
   figure). *CC `## The Economy`.*
2. The count never goes below zero. Some payments cost both gold and gems. If the guild
   is short of either, nothing is paid and nothing happens: no gold, no gems, no
   promotion, no hire. *CC `## The Economy` ("a payment the guild can't cover doesn't
   happen — nothing changes").*

### Drops

3. When a floor is cleared in a dungeon of rank **D or deeper**, each enemy on the floor
   gets its own **one-in-ten** chance to drop **one** soul gem. The gem roll is separate
   from the one-in-four loot roll, so one enemy can drop a gem and loot, a gem alone,
   or loot alone. The gems drop with the floor's gold and loot, and only once every
   battle on the floor is won. *TD `## The Dungeon`, the drop list; timing per E/The
   Dungeon "For now a dive drops ore, herb and healing potions, and gear on set floors".*
4. An **F-rank or E-rank dungeon drops no gems at all.** A dive in such a dungeon is
   otherwise unchanged by this feature: the same seed gives the same gold, loot and gear
   finds as before. *TD `## The Dungeon` ("drops none at all").*
5. The 10% chance, the 1 gem a drop, and D as the lowest rank that drops gems all go
   in the tuning file. The first two are the docs' "for now" figures. *TD
   `## The Dungeon`; TD `## Open Questions`.*
6. Gem rolls come from the dive's own saved stream, so saving and loading never rolls a
   floor's gems twice. *E/The Dungeon "For now a dive drops ore, herb…" ("from the
   dive's own saved rolls").*
7. A saved dive in progress keeps two counts: the gems found on the dive, and the gems
   found since the last rest area. A load resumes with both. If a saved dive holds gem
   counts that cannot be true (one is negative, or the since-the-rest-area count is
   larger than the whole), the save is refused the same way a dive with impossible gold
   counts is refused today. *CC `## Time` (a dive "picks up again right where it left
   off"); the refusal follows the existing gold check in `Dive.cs`.*

### Bringing gems home

8. Gems take no carrying slots. Carrying capacity never limits how many come home, and
   they never take room from loot, found gear or a fallen member's gear. *TD
   `## The Dungeon`, capacity paragraph.*
9. When the dive ends, the guild's count rises by the gems the party brings out:
   - **Going home from a rest area** brings every gem found on the dive.
   - **Turning back between rest areas** (including a battle that ends in a stand-off)
     loses the gems found since the last rest area. The rest come home.
   - **A party with no one left alive** brings no gems out.

   Arriving at a rest area makes the gems found so far safe, just as it does for gold
   and loot. *TD `## The Dungeon` ("turning back between rest areas loses the gems found
   since the last rest area, as it loses the loot"); E/The Dungeon "A party can turn
   back anywhere, and gold takes no slots for now" (the stand-off, and that only the
   living bring anything out).*

### Spending: rank up

10. The tuning file holds each promotion's price in gold and in soul gems, indexed by
    the rung the member is on when they pay. One table serves both ladders. Each
    specialist tier sits on the same rung as the matching rank, so Journeyman to Adept
    costs what D to C costs.

    | Paid at | Gold | Soul gems |
    |---|---|---|
    | F / Novice | 50 | 0 |
    | E / Apprentice | 100 | 0 |
    | D / Journeyman | 500 | 10 |
    | C / Adept | 2,500 | 20 |
    | B / Master | 12,500 | 40 |
    | A / Grandmaster | 62,500 | 80 |
    | S / Grandmaster S | 312,500 | 160 |
    | SS / Grandmaster SS | 1,562,500 | 320 |

    The rows from C up are the docs' own placeholders and are marked that way in the
    tuning file. *GM `## Promotion`.*
11. A promotion whose price includes gems is refused when the guild holds fewer gems
    than the price. The refusal is its own outcome, separate from not having enough
    gold. When the guild is short of both, gold is reported first, the same order a
    repair uses today (gold, then ore). A promotion that goes ahead takes the gold and
    the gems together. *GM `## Promotion`; CC `## The Economy`.*
12. The first two promotions cost gold only, exactly as they do now. *GM `## Promotion`.*

    > Today no member can stand on rung 2 (D) or above, so the tests can check
    > requirements 10–11 through the price table and the check's order of refusals, but
    > cannot yet pay a promotion with gems end to end. Open Question 1 decides whether
    > that changes here.

### Spending: recruiting

13. Hiring a candidate costs soul gems as well as its gold. The gem price depends on the
    candidate's rank or tier and goes in the tuning file:

    | Rank / tier | Soul gems |
    |---|---|
    | F, E, D / Novice, Apprentice, Journeyman | 0 |
    | C / Adept | 10 |
    | B / Master | 20 |
    | A / Grandmaster | 40 |
    | S / Grandmaster S | 80 |
    | SS / Grandmaster SS | 160 |
    | SSS / Grandmaster SSS | 320 |

    *CC `## The Recruiting Board`.*
14. A hire's **gold** price stays what the game charges now, the existing per-diver and
    per-specialist placeholders, at every rank. *CC `## Open Questions` (no doc gives a
    figure).*
15. A hire the guild cannot pay for in gems is refused with its own outcome. The
    refusals that exist now keep their order, and the gem check comes after the gold
    check. *CC `## The Economy`.*

### Dismissal

16. Dismissing a member refunds no gems. The dismiss pop-up says that the gold and the
    soul gems spent on the member are lost. *CC `## The Recruiting Board` ("The gold and
    the soul gems spent recruiting and promoting that member are lost").*

### What the player sees

17. Wherever the game already shows gold for an event, it shows the gems for that same
    event. *The docs set the rules above but name no screen. This list is this PRD's
    reading and is flagged for review; placement is the UI brief's.*
    - The guild hall: the guild's gem count, beside its gold.
    - The Barracks: a promotion's price names its gems whenever they are above zero. A
      promotion refused for gems says it was the gems, not the gold.
    - The recruiting board: a candidate's price names its gems whenever they are above
      zero. A hire refused for gems says it was the gems.
    - The dive screen: the gems found so far, where it shows the gold found.
    - A floor's victory list: the gems the floor dropped.
    - The dive result: the gems brought home.
    - The Leave pop-up: gems are named among what stays behind whenever any were found
      since the last rest area.

    Two layout limits already apply, and the UI brief must respect them:
    - The victory pop-up draws at most five rows (`ResultSpec.ForWin`). Gold, ore, herb,
      a potion and a found piece can already fill all five.
    - The dive result panel holds four rows at most. *E/The Dungeon "How a dive finds a
      weapon or armour piece, for now" ("the panel stays at four rows").*
18. The soul gem has no approved picture. Everywhere a gem is drawn, the game draws the
    missing-art stand-in, a bright yellow shape labelled "Soul gem", and the stand-in
    goes on the missing-assets list. *E/Look and Feel `## Icons`; `queue/focus.md` Goal,
    "Art"; E/Open Questions 56.*

## Out of Scope

- **Buying gems with real money.** This was left out by the user's brief. The docs
  settle that gems can be bought (CC `## The Economy`), but the price and whether a
  bought gem is the same as a found one are still open (E/Open Questions 51, 52).
- **Gems from missions** of any kind (sent, played or claim). CC `## The Economy` names
  only two sources: dungeons and real money.
- **Making any of this reachable.** This feature does not raise the guild above F, add a
  D-rank dungeon, or offer candidates above F or Novice. Whether the promotion ladder
  opens past E is Open Question 1.
- **Spending gems on anything else** (CC `## Open Questions`; E/Open Questions 48).
- **A hire's gold price by rank** (CC `## Open Questions`; E/Open Questions 55).
- **The gem's picture** (E/Open Questions 56).
- **Converting old saves.** A save made before this feature loads with 0 gems.

## Open Questions

1. **decide: the rank ladder.** `queue/focus.md` "Not included" keeps "the rank ladder
   past the first promotion" out of the first version. The game enforces this: no member
   can be promoted past E, so the E to D price of 100 gold is in the table but can never
   be paid. Gems are first spent on D to C. Should this feature open the ladder (all
   eight promotions, through SS to SSS) so a gem rank-up can actually happen? Or should
   it build the gem prices into the table and leave them unreachable until the ladder
   opens? Only the end-to-end promotion tests depend on the answer (see the note under
   requirement 12). Everything else builds either way.
2. Do the expanded rank-up costs stand — 2,500 gold and 20 soul gems from C to B, the
   gold multiplying by five and the gems doubling from there to 1,562,500 gold and 320
   soul gems from SS to SSS? *(GM; built as placeholders.)*
3. Can soul gems be spent on anything beyond raising a member's rank and hiring one?
   *(CC)*
4. At what rank should a recruit start costing soul gems? The figures start them at C,
   the rank the first gem-costing promotion reaches. *(CC; built at C.)*
5. Should a recruit's soul gem cost match what promoting into that rank costs, or should
   hiring be dearer, since a member raised up through the ranks ends up stronger than one
   hired at that rank? *(CC; built as matching.)*
6. What does recruiting cost in gold, at any rank? No doc says. *(CC; current
   placeholders kept.)*
7. The one-in-ten soul gem roll is its own, separate from the one-in-four for materials
   and an item, so an enemy can drop a gem and materials both, or a gem and nothing else.
   Should the two instead share the one roll, so a gem comes in place of ore, a herb or a
   potion? *(TD; built separate.)*
8. A soul gem drop is one gem whatever the dungeon's rank and however deep the floor.
   Should a drop scale with either instead, the way an enemy's cost and a floor's gold do?
   *(TD; built as one.)*
9. The soul gem's picture: bring the violet crystal back for them, draw something new,
   or leave them as the yellow stand-in? *(E/Open Questions 56; built as the stand-in.)*
