# PRD: The Smithing Page

> **Status:** Draft · Queue item #316 · Source docs read: Specialists, Equipment, Core
> Concept, Guild Members (originals); Specialists, Equipment, Guild Members, Look and Feel,
> Core Concept, Platform, Open Questions (`EhrensDocs/`)

Citations: **Forge** = `EhrensDocs/Specialists.md` "The Blacksmith makes weapons at home from
gold and ore, for now". **Station** = the same file, "The Alchemist makes potions at home from
gold and herb, for now", whose station rules Forge takes on. **Class** =
`EhrensDocs/Equipment.md` "A made weapon's class is its ore's rank, up to its Blacksmith's
tier, for now". **Quality** = original `Equipment.md` "Quality". **D1** to **D14** are the
Defaults below.

## Problem

There is no Blacksmith to hire, the ore a dive brings back has no use but selling, and the
blacksmith forge on the hall map answers no tap.

## Goal

The guild can hire a Blacksmith, and the forge opens a page where the player assigns one and
has it make any of the six weapons from gold and ore, in real time. A made weapon is an
ordinary piece of gear, as good as its ore, its maker and the maker's luck.

## Requirements

### The page

1. Tapping the blacksmith forge on the hall map opens the Smithing page, and Back returns to
   the hall. The armory still answers no tap. (Forge; Look and Feel, "Map")
2. The page reuses the Alchemist's page's parts and look. The Alchemist's page, its rules and
   its potions behave exactly as before. (Look and Feel, "Map")
3. The page lists the guild's Blacksmiths. The player assigns one, changes it for another, or
   empties the station; each of these brings the guild's time up to now first. A Blacksmith who
   is away can be assigned. With none hired, the page says so and says to hire one at the
   Recruiting Board. (Forge; Station; original Core Concept, "The Barracks and the Stations")
4. The player picks one of the six weapon kinds and, when the stores hold ore of more than one
   rank, which rank to use. (Forge; D9)
5. For the pick, the page shows the gold and ore needed beside what the stores hold, the damage
   band for that kind at the ore's class, and how long it takes. (Forge; D10)
6. When the weapon can't be started, the page gives one plain reason, the first that applies:
   no Blacksmith at the station, the Blacksmith is away, a weapon is already being made, the
   ore's rank is above the Blacksmith's tier, not enough gold, not enough ore of that rank.
   (Forge; Class; D7)
7. While a weapon is being made, the page shows its kind, its ore's rank and the time left. The
   time counts down, and the finish shows, with no tap. If the time is standing still, the page
   says why. (Forge; Station)
8. The page never shows or hints at the damage range, the Durability or a raised class before
   the weapon is done. If it finishes while the page is open, the page then shows the weapon's
   class, damage range and Durability. (Class; D11)

### Making a weapon

9. Each of the six kinds has its own recipe in Tuning: ore kind, ore count, gold at F. Changing
   one recipe changes that kind's page figures, check and cost, and nothing else: no other
   kind, no other code, no save. A test proves it with one recipe altered in all three fields.
   (Forge)
10. The gold and the time double with each rank of ore; the ore count doesn't. (Forge; D1, D2)
11. Starting brings the guild's time up to now, checks requirement 6, then takes the gold and
    ore together. A refusal takes nothing and draws nothing, from the generator or from a Luck
    bag. (Forge; D3)
12. The ore of one weapon is all one rank, and ore of two ranks never adds up to one recipe.
    That rank is the weapon's class, unless requirement 14 raises it. A Blacksmith's tier is
    the highest rank of ore it can use, rung for rung: Novice F, Apprentice E, up to
    Grandmaster SSS. (Class)
13. The range's width and the Durability are drawn as `GearPiece.Roll` draws them, within the
    same limits. The place isn't drawn: effective Strength sets it, by D4. (Class)
14. Then the Blacksmith's own Luck bag is pulled, at effective Luck, with the generator attached
    through the guild's `AttachRng`. The pulls move the range and never touch its width or the
    Durability. (Class; Quality)
    - False: the range stays, and there is no second pull.
    - True: it rises by half the distance left to its highest place, rounded up, and a second
      pull follows. False holds it there; True takes it to the highest place.
    - Only if the range was at its highest place *before the first pull*, a second True makes
      the weapon one class higher, at the top of that class's band, even past the Blacksmith's
      tier. At SSS it stays at the top of SSS's band.
15. A raised weapon keeps its width, which is always under a quarter of its new band. Nothing
    may refuse, widen or repair a weapon for that, and tests of a weapon's limits must allow it.
    (Class)
16. Requirements 13 and 14 hold for all six kinds at all nine classes, in whole-number maths
    that can't overflow at any Strength. (Class; D4)
17. The class, range and Durability are fixed at the start and saved. Reloading, changing the
    Blacksmith, its gear or its level, or losing it, changes none of them. (Class; Platform,
    "Saving")

### Time and the station

18. The time runs on the guild's one clock, open or closed. (Forge; `EhrensDocs/Core Concept.md`
    "How time away is counted")
19. Only time an assigned Blacksmith is at home counts. A sent mission that ends partway through
    a stretch of time counts the part after it ended, so opening the game often or once gives
    the same time left. The weapon's time must be counted before ended missions are removed from
    the guild, or the time away would count as time at home. (Forge; Station)
20. The forge and the Alchemist's station run at once and apart: neither one's maker, progress
    or finish affects the other's. (Forge; Station; D5)
21. When the time runs out, the weapon joins the stores by itself and the station is free. Time
    past the finish still counts in full for everything else the guild's clock drives. (Forge)
22. Dismissing a Blacksmith brings time up to now first, then empties the station if it was the
    one assigned. One who dies on a dive leaves the station empty too. (Forge; Station)

### The finished weapon

23. It is an ordinary `GearPiece` at full Durability, held by no one. The Barracks, the shop's
    Sell, repair, battles and saves treat it as any other weapon of its kind and class. (Forge;
    original Equipment, "Assignment")
24. It takes its piece Id from the guild's one counter as it finishes, not as it starts, so it
    never shares one with a piece bought, found or hired during the wait. (D6)

### The Blacksmith

25. The Blacksmith is a new member type, appended at the **end** of `MemberType`, because saves
    store the number. (Forge; Platform, "Saving")
26. The recruiting board offers it from a new guild onward, at the same odds as every other type
    and at a specialist's gold and soul gem prices. The guild can hold more than one.
    (`EhrensDocs/Specialists.md` "The Alchemist and the Blacksmith are recruited from the start,
    for now")
27. It starts at Strength 8, Dexterity 5, Constitution 6, Intelligence 4, Luck 7. Its level-ups
    favour Strength, then Luck, Constitution, Dexterity, Intelligence. (`EhrensDocs/Guild
    Members.md` "Starting stats by type"; original Guild Members, "Stat Weighting by Type")
28. It is a specialist: no weapon and no armour, and the three accessory slots every specialist
    has. In a party it fights as the other specialists do and adds nothing else: no field
    repair. (Forge; `EhrensDocs/Specialists.md` "A specialist wears only rings, the amulet and
    the charm, for now")
29. It works everywhere the Alchemist does: recruiting, the Barracks, team picking and
    arranging, dives, sent and played missions, battles and the Test Arena. Every place that
    names `MemberType.Alchemist` is checked, and those that lay out by type are measured for it.
    (Forge; D12)

### Its art

30. In menus and round icons it is drawn with its relaxed still. In battle its ready still
    stands for the idle and every move with no sheet. Both are copied unchanged, as
    `ready.png` and `relaxed.png` in `Assets/Resources/Characters/Blacksmith/`, from
    `KA_v1_ready.png` and `K0v1_relaxed.png` in
    `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/blacksmith/basekey_v1/keys/`.
    (Look and Feel, "Characters and animations")
31. Its hurt and its attack play annie's approved sheets, `hit.png` and `attack.png`, moved with
    their `.meta` from `Assets/Art/Characters/Blacksmith/` to the same Resources folder. Frames,
    speed, cells, feet and the attack's contact frame are those in the staged `*.sheet.json`.
    The attack is drawn at 0.77, so he keeps his size and his place on the ground between the
    still, the hurt and the attack. (Look and Feel, "Characters and animations"; the staged
    README; D13)
32. He dissolves when he dies. Every move with no sheet but the idle, his run and death among
    them, is reported as missing art, as the Alchemist's are. (Look and Feel, "Characters and
    animations")

### Saving

33. The save version becomes 36. It holds the assigned Blacksmith and the weapon being made
    (kind, ore's rank, class, range, Durability, time left). It doesn't hold the recipe.
    (Platform, "Saving")
34. An older save loads with nobody assigned and no weapon being made, and reports no repair for
    it. The serializer turns a missing object into a default one, so "none being made" must be
    saved explicitly; otherwise an old save would load holding a finished two-handed sword. A
    version 35 save keeps its Alchemist, its potion being made and its potions' amounts.
    (Platform, "Saving")
35. Damaged values are repaired and the save loads. Each is reported unless it says quietly.
    (Platform, "Saving", for the approach; the rules are D14)
    - The assigned member isn't a Blacksmith on the roster: the station is emptied, quietly.
    - The weapon being made has a kind that isn't one of the six weapons, an ore rank or class
      that doesn't exist, or a class that is neither its ore's nor the next one up: it is
      dropped, with no refund.
    - Its range reaches outside its class's band: it is cut to the part inside. If fewer than 2
      whole figures are left, as with a range whose bottom is above its top, the weapon is
      dropped, with no refund. A narrow range is not damage (requirement 15).
    - Its Durability is outside its kind's band: it is brought to the nearest end.
    - Its time left is below zero: zero. Above its ore rank's full time: that full time.

### Tests and lists this changes

36. These change because the behaviour they pin has changed:
    - the hall and navigation tests that expect the forge to do nothing; the armory's stay;
    - the save version, and the test that the member type after the Alchemist is unreadable;
    - tests that count nine member types or list the specialists;
    - tests pinned to a seed's recruits, since the board now draws from ten types;
    - the test that the Blacksmith's attack is staged and drawn by nothing, which now checks the
      moved sheets. The staged README stops calling them unused.
37. `Lists/placeholders.md` and `Lists/missing-art.md` are regenerated, and
    `Assets/Resources/Characters/STAND-INS.md` gains the Blacksmith's two stills and two sheets.

## Defaults

Not the user's word. All cheap to change; the figures are in Tuning with `[Placeholder]`. D1 to
D5 and D8 are also in the change notes. The rest were set by the task or in writing this PRD.

- **D1. Recipe:** 2 ore and 40 gold at F for every kind.
- **D2. Time:** 5 minutes from F ore, doubling each rank. A raised class adds no gold or time.
- **D3. Paid and fixed at the start:** gold, ore, effective Strength and the Luck pulls.
- **D4. Place in the band:** the range's bottom is the band's bottom + travel × Strength /
  (Strength + 5), rounded to the nearest whole number, half up. The travel is how many steps the
  range can move: the band's figures less the range's. The 5 is a placeholder. Example, an F
  knife (2 to 12) whose range is drawn 4 figures wide, at Strength 8: travel 7, 7 × 8 / 13 =
  4.3, so 4 steps up, 6 to 9. One True makes it 8 to 11, and two make it 9 to 12. A range starts
  at its highest place only from a Strength of 10 × travel − 5, which is 55 for the widest F
  knife, the lowest of any kind, so tests of requirement 14's class rise must set Strength that
  high.
- **D5. Station:** with its Blacksmith away, or nobody assigned, the weapon stands still, keeps
  its progress, and carries on with whichever Blacksmith next works the station. An injured one
  at home still works. It can't be cancelled. One weapon at a time.
- **D6. Piece Id:** as requirement 24 says.
- **D7. Order of reasons:** as requirement 6 lists them.
- **D8. Class:** the ore's rank, capped by the tier.
- **D9. Ore rank first shown:** the lowest the stores hold, or F with none. Ore above the
  Blacksmith's tier can be picked, and gets the reason in requirement 6.
- **D10. Before it's made:** the damage band only, with no Durability band. The page is titled
  "Smithing".
- **D11. Seeing the result:** it stays until the next tap. A weapon that finished earlier gets
  no message.
- **D12. Sounds and hit effects:** the same as the Alchemist's.
- **D13. Hand-off notes:** the two `*.sheet.json` files stay out of Resources.
- **D14. Damaged saves:** the rules in requirement 35.

## Out of Scope

- Armour and the armory's page; the Armourer.
- Field repair on a dive, and any change to repair at the guild hall.
- Soul gems to finish a weapon; cancelling, queueing or making several.
- Any change to the shop, which still sells weapons, or to what a dive drops.
- A notice in the hall when a weapon is done.
- The Blacksmith's idle, run and death art.
- The page's layout, which is the UI planner's.

## Follow-ups

## Open Questions

- `EhrensDocs/Open Questions.md` 69, **What a weapon costs and how long it takes**: "Fine?
  (Cheap to change.)", unanswered. Built as D1 and D2.
- `EhrensDocs/Open Questions.md` 70, **What sets a weapon's class**: "Going ahead with A",
  unanswered. Built as D8.
- "How much gold and ore does a weapon take, and how long does it take to make?" Built as D1
  and D2.
- "Is a weapon's class the rank of the ore that went into it, or does the Blacksmith's tier set
  it?" Built as the ore's, up to the class the tier makes at.
