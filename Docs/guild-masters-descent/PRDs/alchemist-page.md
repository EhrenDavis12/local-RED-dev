# PRD: The Alchemist's Page

> **Status:** Reviewed · Queue item #315 · Source docs read: Specialists, Equipment, Core
> Concept (originals); Specialists, Equipment, Look and Feel, Combat, Core Concept, Platform,
> Open Questions (`EhrensDocs/`)

Citations: **Make** = `EhrensDocs/Specialists.md` "The Alchemist makes potions at home from
gold and herb, for now". **Rank** = the same file, "Every potion carries a rank, for now".
**Shop** = `EhrensDocs/Equipment.md` "The shop sells no potions". **D1** to **D13** are the
Defaults below.

## Problem

Potions are bought from the shop, and the Alchemist can be hired but does nothing at home.
The herb a dive brings back has no use but selling, and the alchemist building on the hall map
answers no tap.

## Goal

The alchemist building opens a page where the player assigns an Alchemist and has it make any
of the six potions from the guild's gold and herb, in real time. A made potion carries an
amount fixed by its maker, and keeps it until it's used. The shop sells no potions.

## Requirements

### The page

1. Tapping the alchemist building on the hall map opens the Alchemist's page, and Back returns
   to the hall. The armory and the forge still answer no tap. (Make; Look and Feel, map)
2. The page lists the guild's Alchemists. The player assigns one, changes it for another, or
   empties the station; each of these brings the guild's time up to now first. An Alchemist who
   is away can be assigned. With none hired, the page says so and says to hire one at the
   Recruiting Board. (Make; original Core Concept "The Barracks and the Stations"; D5)
3. The player picks any of the six potions and, when the stores hold herb of more than one
   rank, which rank to use. (Make)
4. For the pick, the page shows the herb and gold needed beside what the stores hold, what the
   potion does, the band for that rank, and how long it takes. (Make; Rank)
5. When the potion can't be started, the page gives one plain reason, the first that applies:
   no Alchemist at the station, the Alchemist is away, a potion is already being made, not
   enough gold, not enough herb of that rank. (Make; D10)
6. While a potion is being made, the page shows its kind, its herb's rank and the time left.
   The time counts down, and the finish shows, with no tap. If the time is standing still, the
   page says why. (Make; D5)
7. The page never shows or hints at the amount, or at a raised rank, before the potion is done.
   (D3)

### Making a potion

8. Each kind has its own recipe in Tuning: herb kind, herb count, gold. Changing one recipe
   changes that kind's page figures, check and cost, and nothing else: no other kind, no other
   code, no save. A test proves it with one recipe altered in all three fields. (Make)
9. Starting brings the guild's time up to now, checks requirement 5, then takes the gold and
   herb together. A refusal takes nothing. (Make; D3)
10. The herb of one potion is all one rank, and herb of two ranks never adds up to one recipe.
    That rank is the potion's rank, unless requirement 12 raises it. (Make)
11. The assigned Alchemist's effective Intelligence sets the amount's place in the band by D4.
    God's Wish uses its own band. (Make)
12. Then the Alchemist's own Luck bag is pulled, with the generator attached through the
    guild's `AttachRng`, as the mead hall does. (Make; original Equipment "Quality"; D4)
    - False: the amount stays, and there is no second pull.
    - True: it rises by half the distance left to the top, rounded up, and a second pull
      follows. False holds it there; True takes it to the top.
    - Only if the amount was at the top *before the first pull*, a second True makes the potion
      one rank higher, at that rank's top. At SSS it stays at SSS's top.
13. The final rank and amount are fixed at the start and saved. Reloading, changing the
    Alchemist, its gear or its level, or losing it, changes neither. (Make; D3)
14. The time runs on the guild's one clock, open or closed. (Make; `EhrensDocs/Core Concept.md`
    "How time away is counted")
15. Only time an assigned Alchemist is at home counts. A sent mission that ends partway through
    a stretch of time counts the part after it ended, so opening the game often or once gives
    the same time left. The potion's time must be counted before ended missions are removed from
    the guild, or the time away would count as time at home. This differs from the mead hall,
    which reads who is home once, at the start of the stretch. (Make; D5)
16. When the time runs out, one potion joins the stores by itself and the station is free. Time
    past the finish still counts in full for everything else the guild's clock drives. (Make;
    D6)
17. Dismissing an Alchemist brings time up to now first, then empties the station if it was the
    one assigned. One who dies on a dive leaves the station empty too. (D5)

### A made potion's amount

18. A made potion heals, raises its stat, or converts Falses by its own amount, with no roll.
    Healing is still capped at maximum health, and a wish at the Falses left in the bag. Every
    other potion, found ones included, still rolls when used. (Rank; `EhrensDocs/Combat.md`
    "Drinking a potion…", "Using a buff potion…", "A God's Wish's Trues…")
19. Wherever the game picks the potion, lowest rank goes first; within a rank, potions with no
    amount go first, then made ones from the lowest amount up. (Rank; D7)
20. Each made potion keeps its amount through all of these (Rank; D8):
    - packing into a dive or a played mission, and the return to the stores at its end;
    - a save and load, in the stores and in a saved dive's pile;
    - a save made during a played mission, which writes the undrunk potions into the stores and
      leaves the live stores and pile exactly as they were;
    - the cut of an over-full saved pile on load, whose extras go to the stores.
21. A party that falls loses its made potions with the rest of its pile, and none of their
    amounts stays behind for a later potion. (`EhrensDocs/The Dungeon.md` "Healing potions are
    packed at the start of a raid…")
22. Every count includes made potions and looks as it does now. Remembered picks, saved teams
    and party plans hold counts by kind and rank only, never amounts. (Rank; D8)

### The shop

23. Buy has no Potions category, and the guild offers no way to buy a potion. The potion prices
    go with it. (Shop; Look and Feel, "The Shop")
24. Nothing else in the shop changes. Sell still lists Potions, at 0, with "Potions can't be
    sold back". (Shop; Look and Feel, "The Shop")

### Saving

25. The save version becomes 35. It holds the assigned Alchemist, the potion being made (kind,
    herb's rank, final rank and amount, time left) and every made potion's amount. It doesn't
    hold the recipe. (D3, D8)
26. An older save loads with no potion being made, nobody assigned and no made amounts, and
    reports no repair. The serializer turns a missing object into a default one, so "none being
    made" must be saved explicitly; otherwise an old save would load holding a finished F
    healing potion. (D8; Platform, "Saving")
27. Damaged values are repaired and the save loads. Each is reported unless it says quietly.
    (Platform, "Saving", for the approach; the rules are D13)
    - The assigned member isn't an Alchemist on the roster: the station is emptied, quietly.
    - Amounts in a remembered pick or a saved team: dropped, quietly.
    - The potion being made has a kind or rank that doesn't exist, or a final rank that is
      neither its herb's nor the next one up: it is dropped, with no refund.
    - Its time left is below zero: zero. Above its herb rank's full time: that full time.
    - An amount below 1, in the stores, a pile or the potion being made: the potion is kept
      with no amount of its own. Above the kind's SSS top: brought down to it.
    - An amount for a kind or rank that doesn't exist: dropped.
    - More amounts than potions of that kind and rank: the count stands, and the lowest extra
      amounts are dropped.

### Tests this changes

28. Tests that buy potions from the shop go, or stock the stores directly. So do the hall and
    navigation tests that expect the alchemist building to do nothing. Tests and editor tools
    that reach a Buy category row by its enum number break once Potions leaves Buy; the Sell
    rows keep their numbers.

## Defaults

Not the user's word. All cheap to change; the figures are in Tuning with `[Placeholder]`.
D1 to D8 came with the task. D9 to D13 were added in writing this PRD.

- **D1. Recipe:** 2 herb and 10 gold for every kind, at every herb rank.
- **D2. Time:** 5 minutes for F herb, doubling each rank. A raised rank adds no time.
- **D3. Paid and fixed at the start:** gold, herb, effective Intelligence and the Luck pulls.
- **D4. Place in the band:** min + (max − min) × Int / (Int + 10), rounded to the nearest whole
  number, half up; the 10 is a placeholder. The pulls use effective Luck, as the mead hall
  does. At Intelligence 8, an F healing potion (10 to 25) is 17, or 21 after one True, or 25
  after two. An F God's Wish (2 to 3) is at its top from Intelligence 10, so requirement 12's
  rank rise is tested with the real figures.
- **D5. Station:** with its Alchemist away, or nobody assigned, the potion stands still, keeps
  its progress, and carries on with whichever Alchemist next works the station. It can't be
  cancelled. An injured or hurt Alchemist at home still works, as the Cook does.
- **D6. Finish:** into the stores by itself. One potion at a time.
- **D7. Order in a rank:** no amount first, then lowest amount up.
- **D8. Amounts travel; counts don't change:** as requirements 20 and 22 say.
- **D9. Herb rank first shown:** the lowest the stores hold, or F with none.
- **D10. Order of reasons:** as requirement 5 lists them, gold before herb as a repair does.
- **D11. Seeing the amount:** if the potion finishes while the page is open, the page says what
  was made, its rank and its amount. One that finished earlier gets no message.
- **D12. Cut on load:** within a kind and rank, the cut follows D7's order.
- **D13. Damaged saves:** the rules in requirement 27.

## Out of Scope

- Brewing at a rest area; soul gems to finish a potion; cancelling, queueing or making several.
- The armory's and the forge's pages.
- Showing made amounts in the stores, the Potions pop-up or the battle screen.
- A notice in the hall when a potion is done.
- What a dive drops, and any other change to the shop.
- The page's layout, which is the UI planner's.

## Follow-ups

## Open Questions

- `EhrensDocs/Open Questions.md` 67, **How the Alchemist works**, and 68, **How strong a made
  potion is**: both "Fine? (Cheap to change.)", unanswered.
- "Is a potion's rank the rank of the herb that went into it, or does the Alchemist's tier set
  it, the way a crafter's tier sets a piece's class?" Built as the herb's.
- "What happens to a potion being made when its Alchemist leaves on a dive or a mission, is
  dismissed or dies, or when the player assigns another?" Built as D5.
- "Does a potion made from a higher-rank herb cost more gold?" Built as no (D1).
- "When the party holds potions of one kind and rank, some with an amount of their own and some
  that roll, which is used first?" Built as D7.
