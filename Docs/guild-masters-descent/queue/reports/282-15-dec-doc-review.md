# #282 — The other developer's 15 Dec doc edits, against EhrensDocs and the game

> **Status:** Research report for queue item #282, 2026-12-16. Covers root commit abff7e3
> (royda, 2026-12-15), which settled most open questions in seven original docs. Game
> checked on `main` = `queue/build` (identical trees, 484bc96c). Three questions wait on
> the user; everything else has a default.

## What changed in the originals

One commit, seven docs: Battle Test, Combat, Core Concept, Equipment, Guild Members,
Specialists, The Dungeon. Combat, The Dungeon, Guild Members, Specialists and Battle Test
now end their Open Questions with "None." About thirty settled rules; the ones that matter
to the game are below.

## Already in the game

| Rule in the originals | Evidence |
|---|---|
| Speed up only, never slower; speed changes only how fast the fight is drawn | `Resources/Menus/battle_hud/layout.json:742-746` (x1, x2, x3); `BattleClock.cs:61` scales frame time only |
| Nothing the player does moves into a pause | `BattleScreen.cs:686,742,1055,1073` refuse drink, buff, move and focus while paused (but pause is dev-build only, see build items) |
| Moving a member costs nothing | `Battle.cs:176-189` |
| A member standing in a field takes the field's damage when it drinks | `Battle.cs:615-633` |
| Help on a Constitution primary reaches defence, not health; Tank health 80 | `Combatant.cs:67` health from the member's own Constitution; `TestBattleTests.cs:80-83` asserts 80 |
| Battle test on the five-wide grid, the six in the middle three columns | `TestBattle.cs:30-37` (columns 1-3) |
| Rank-up costs C to B and up: 2,500 / 20 ... 1,562,500 / 320 | `Tuning.cs:105,108` |
| A member out on a mission can't be promoted or dismissed | `Guild.cs:422,586` |
| A failed mission pays no gold and no experience; all sent come home injured | `Guild.Missions.cs:182-205` |
| A claim mission has no hidden power, and claims accumulate | `Missions.cs:56-62`; `Guild.Missions.cs:223-225` inserts after waiting claims |
| One gear piece drops on a qualifying floor, whatever the depth | `Dive.cs:607-613` |
| The gem roll is separate from the one-in-four | `Dive.cs:616-618`, `SoulGemRules.cs:21` |
| The Barracks shows a piece's exact range and exact durability | `GearRow.cs:68-72` (the picker's stat line) |
| A bought gem and a found gem are one balance | only one `SoulGems` count exists; buying isn't built |

Stale comments only, no behaviour change needed: `TestBattle.cs:25-27` and
`TestBattleTests.cs:25-26,300` still call the three-wide field and the Tank's health open
questions; `Tuning.cs:104,107` still call the C-and-up rank-up costs placeholders. Whoever
next touches those files can fix them.

## EhrensDocs fixes needed

The originals win; none of the fixes below touches the five user-held wins (attack turns,
axe and warhammer, exact recruit stats, armour in any free slot, rank-badge placement).

**One general fix first.** Every change note whose "Now says" quotes an Open Questions
entry the originals deleted, or whose "Proposed" list repeats one, needs re-anchoring:
"Now says" becomes `None.` (the original's list now reads "None.") and the deleted entry
is removed from the "Proposed" list. Affected: Combat notes anchored on "The enemy grid
holds fifteen" (lines 267, 455, 488, 613, 857) and on the far-range entry (1347); every
Dungeon note anchored on "How far can a training mission level a member?" (735 onward,
incl. 831, 867, 905, 930, 963) and on the no-room entry (1042) and the claim-slot entry
(1217); Specialists' two notes anchored on the God's Wish entry (41, 116). Likewise every
note anchored on the old Player Input paragraph "The fight never pauses..." (Combat 106,
650, 684, 1241) needs its "Now says" replaced with the original's new paragraph, "The
player can pause a fight. Pausing is a breather, not a planning screen: ...".

### Combat.md

1. Delete the whole note **"Changing formation mid-battle is free"** (line 6) and
   **"Formation-cost question answered"** (60): the original now says "Moving a member
   costs nothing."
2. Delete the whole note **"Status line on formation cost and speed"** (31): the
   original's status now settles pausing, speed, the full grid and the field.
3. **"The fight pauses only in a development build"** (650) — depends on the user's pause
   question. On the default (players can pause), replace the Proposed block with the
   original's pause paragraph plus: "The pause opens a pop-up to resume it or, on a dive
   or a played mission, quit; quitting is a retreat." and rewrite Why to: "The original
   lets the player pause. The pop-up and quitting from it are the game's." If the user
   keeps pause dev-only, the note stays but its Why must say it departs from the
   original.
4. **"The fight can be sped up, and only shows sooner"** (684): Proposed keeps the
   original's speed paragraph and adds only "The speeds are x1, x2 and x3: the same ticks
   and the same rolls, so the same taps at the same moments of the fight give the same
   result." Why becomes: "The original settles speed-up-only and drawing-only; x1 to x3
   is the user's, 2026-11-16."
5. Delete the whole note **"Speed question answered"** (718).
6. **"Drinking a potion is an order..."** (899), Why, line 973-974: quote "The field's hit
   coming first is the default the build goes ahead with on the original's open question,
   which stays open." → "The field's hit coming first is the original's: a member standing
   in a field takes the field's damage when it drinks."
7. **"A tie for least health, and how the rows share the eighty"** (1197), Why, line
   1238-1239: quote "The original's own question on the far-range weight is unchanged and
   stays open." → "The original settles the far-range weight: each row further back counts
   double."
8. **"A God's Wish's Trues..."** (1307), Proposed, line 1327-1328: quote "A God's Wish
   turns up to 2 of the Falses left in each reached member's bag into Trues: a bag with
   fewer than 2 Falses left converts what it has" → "A God's Wish turns a number of the
   Falses left in each reached member's bag into Trues, rolled once for the use from its
   potion's band in the Specialists doc: a bag with fewer Falses left than the roll
   converts what it has". Line 1333-1334: "so a bag never holds more than 2 converted
   Trues" → "so a bag never holds more converted Trues than one wish's roll". Why, line
   1337: "says God's Wish turns 2 Falses into Trues" → "says God's Wish turns some Falses
   into Trues, from a band of its own"; line 1340: "what a bag with fewer than 2 Falses
   left does" → "what a bag with fewer Falses left than the roll does".
9. **"Questions on buff potions"** (1347), line 1374: "up to 2 converted ones" → "the
   converted ones".

### Core Concept.md

10. **"Missions are in the first version..."** (68), line 93: quote "For now a mission
    needs exactly its stated number of members, no more and no fewer." → "A mission takes
    at least its stated number of members; every member beyond it takes 5% off the gold
    the mission pays." Lines 98-100: "and one that's sent can also find a dungeon" → "and
    one that succeeds, sent or played, can also find a dungeon".
11. **"Questions on missions' defaults"** (130): delete the bullets "On a failed mission,
    are all the members injured or only some, and is any gold paid?", "Does a mission need
    exactly its stated number of members, or at least that many?" and "While a member is
    out on a mission, can the player change their gear, promote them or dismiss them?" —
    the original answers all three.
12. **"A mission can be played as a battle, for now"** (215): line 238-239 "so for now a
    played mission can't be played again, won or lost" → "so a played mission can't be
    played again, won or lost — a claim mission is the one exception"; line 243 "For now a
    played mission fields monsters" → "A played mission fields monsters"; line 246 delete
    "The counts are placeholders."; line 260 "For now a played mission has no timer" → "A
    played mission has no timer". Why, line 284-285: delete "Having no timer departs from
    the original's "Missions are timed", so it stays a question."
13. **"Questions on played missions"** (293): delete the bullets on resolving at the
    battle's end vs the timer, drinking potions, the monster count, replaying after a loss,
    and needing a free slot — the original answers each. Replace the retreat/stand-off
    bullet with: "- When a played mission ends in a stand-off, are the members injured as
    on a loss, or do they come home fine with no pay? The default is injured."
14. **"Lost health heals at home, for now"** (375), line 413-415: quote "For now lost
    health holds no one back: a member short of health isn't injured, and can still be
    sent on a dive or a mission or picked into a saved team." → "A member at half health or
    above can still be sent on a dive or a mission; below half they are unavailable, the
    way an injured member is, and the player is warned when a member they are sending is
    hurt but still eligible." Why, line 429-430: "Whether a member short of health may be
    sent stays a question, as the original's `## Open Questions` already asks it." → "The
    half-health line is the original's."

### The Dungeon.md

15. **"For now a dive drops ore, herb and healing potions..."** (30), line 49-51: "half
    the time one healing potion, F rank whatever the dungeon's rank, the same as a bought
    one, and otherwise one ore or one herb, at even odds" → "one time in four one healing
    potion, F rank whatever the dungeon's rank, the same as a bought one, and the other
    three times one ore or one herb, at even odds". Lines 57-66 (room counted only as the
    dive ends, the rest lost): rewrite to "A find the party has no room for isn't lost:
    the find is shown while the dive is running and the party can throw something away to
    make room for it." Why, line 77-79: "Half the drops being an item is the user's
    placeholder for the original's open question on how often a drop is one rather than
    the other." → "One drop in four being an item is the original's."
16. **"How a dive finds a weapon or armour piece, for now"** (85), line 109: "For now one
    piece drops" → "One piece drops"; line 127-128: "Nothing can be thrown away to make
    room, so a piece that doesn't fit is lost." → "A piece that doesn't fit isn't lost: the
    party can throw something away for it, chosen while the dive is running." Why, line
    148-151: "Two of these are its own open questions — ... and no throwing away." → "The
    original settles two of these: one piece drops, and a full party can throw something
    away to make room for a find."
17. **"Soul gems drop with the floor's gold, for now"** (157), Proposed, line 178-181:
    "For now the gem roll is its own" → "The gem roll is its own"; "and for now a drop is
    one gem, whatever the dungeon's rank and however deep the floor" → "and a drop scales
    with the dungeon's rank, not the floor's depth: one gem at D, two at C, three at B,
    four at A, five at S, six at SS, seven at SSS".
18. **"How a floor's power becomes its enemies, for now"** (463), line 522-523: delete "For
    now there's no enemy-type ladder: every floor draws each monster's type from all six
    combat types." and in Why (531) delete "and having no type ladder yet". Why, line
    538-540: "and Combat's `## Open Questions` still asks whether the enemies keep coming
    once the grid of fifteen fills, though this doc caps a battle at fifteen." → "and
    Combat's `## Enemies` now has the enemies keep coming once the grid of fifteen fills,
    though The Dungeon's own count caps a battle at fifteen."
19. **"The guild keeps three saved teams"** (1001), line 1025-1026: "still in the guild,
    not injured and not out on a mission" → "still in the guild, not injured, not below
    half health and not out on a mission".
20. **"How a dungeon is found and claimed..."** (1072), line 1098-1099: "For now the
    chance is rolled only on a mission that's sent and succeeds. A mission played as a
    battle never finds a dungeon, won or lost, and neither does a claim mission." → "The
    chance is rolled on any ordinary mission that succeeds, sent or played as a battle; a
    mission that fails finds nothing, and a claim mission never rolls it." Line 1113-1115:
    "For now the big group it needs is exactly 5 members, a placeholder. While it only
    waits it takes no mission slot, and it needs a free one to be played, as any played
    mission does." → "For now the big group it needs is at least 5 members, a placeholder.
    It holds one of the guild's mission slots from the moment it appears on the board, and
    is played on that slot. The player can abandon a waiting claim, after confirming: the
    slot comes back and that dungeon is lost for good." Line 1118: "For now a claim mission
    has no hidden power" → "A claim mission has no hidden power".
21. **"Questions on finding and claiming a dungeon"** (1217): the claim-slot question is
    answered — re-anchor per the general fix.
22. **"Questions on gear finds"** (963), Why, line 997-998: "The original's own questions
    on how many pieces drop and on throwing something away are unchanged." → "The original
    settles how many pieces drop and that a full party can throw something away."

### Guild Members.md

23. **"Health counts a member's own Constitution..."** (200), line 228: "For now health
    counts a member's own Constitution" → "Health counts a member's own Constitution"; Why,
    line 242-244: "Help raises the receiver's primary stat, and nothing says whether that
    reaches health; nor does" → "Help not reaching health is the original's. Nothing says"
    and "Both are proposed as questions" → "That is proposed as a question".
24. **"Questions on health"** (253): delete the first bullet ("Help raises the receiver's
    primary stat, and the Tank's is Constitution. Does that help raise the Tank's health
    too, or only its defence?").

### Specialists.md

25. **"Every potion carries a rank..."** (73), line 99-100: "God's Wish carries a rank like
    any potion, and at any rank it turns 2 Falses into Trues." → "God's Wish carries a
    rank like any potion, and turns a number of Falses into Trues rolled in its rank's
    band, from roughly 2 to 3 at F up to roughly 8 to 10 at SSS."
26. **"Questions on the Cook"** (41) and **"Questions on potion ranks"** (116): remove the
    God's Wish bullet from each Proposed list; re-anchor per the general fix.

### Open Questions.md

27. Delete questions **40, 44, 47, 48, 49, 50, 52, 53, 54, 57, 58, 59, 60, 61** — the
    originals now answer each (one piece; throw away allowed; the rank-up ladder stands;
    gems also finish waits; gems scale by rank; the roll is its own; one gem currency;
    hiring never requires gems; played missions roll the find; claims have no power; claims
    accumulate; a waiting claim holds a slot; the board shows a banded reward).
28. Q9, line 38-39: "half the time a healing potion like the shop's, otherwise one ore or
    one herb" → "one time in four a healing potion like the shop's, otherwise one ore or
    one herb".
29. Q25, line 140-141: "exactly 5 members, no more and no fewer, a placeholder" → "at least
    5 members, a placeholder".
30. Q30, line 174-175: "(God's Wish turns 2 Falses into Trues)" → "(God's Wish turns 2 or
    3 Falses into Trues at F, more at higher ranks)". Q32, line 186-187: "up to 2 extra
    ones" → "extra ones".
31. Soul gems intro, line 298: "they're spent on promoting a member and on hiring one at
    the higher ranks" → "they're spent on promoting a member, on hiring one when the player
    chooses gems over gold, and on finishing an injury, a heal or a mission timer at once".
    Q55, line 364: "with the gem figures above on top" → "or a gem price instead, as the
    player chooses".

### Look and Feel.md and Platform.md

32. Look and Feel, line 467-470: "the detail shows both above Hire, the gems only when the
    hire costs any; a hire short of gems says "Not enough soul gems." and "Need 10.",
    checked after the roster and the gold." → "the detail shows both, and the player pays
    one or the other, never both; a hire the guild can't cover in the currency chosen says
    so, as "Not enough soul gems." and "Need 10.", checked after the roster."
33. Look and Feel, line 444-445: "A specialist has no item cards, only an inset in their
    place saying "Specialists carry no gear"." → "A specialist has no weapon card; its
    three accessory cards stand where a diver's are." Platform, line 130: "gear on a
    specialist" → "a weapon or armour on a specialist". (Both depend on the specialist
    question below; this wording is the default.)

## Build items proposed

None duplicates a live queue item. Each finished item can answer an old blocker: the type
pools answer #25's last question, and the throw-away item answers part of #27.

| Title | Tag | Brief |
|---|---|---|
| Missions: pay follows hidden power, the board shows rich / fair / poor, extra members cost 5% each | [prd] [M] | Originals: gold follows the hidden power, the board shows rank plus a banded reward (rich, fair, poor), and a mission takes at least its stated members, each extra taking 5% off the gold. Today pay is a set table (`Tuning.cs:183`), the board shows exact gold (`MissionText.cs:35,40`) and the count must be exact (`Guild.Missions.cs:97`). Default: harder / as stated / easier read as rich / fair / poor; a claim takes at least 5. |
| Members below half health can't be sent; warn when sending a hurt member | [prd] [S] | Originals: below half health a member is unavailable for a dive or a mission, like an injured one, and the player is warned when sending one who is hurt but eligible. Today only injury blocks (`Guild.Missions.cs:100`, `PartyPlan.cs:31,231`). Saved teams follow. |
| Hiring: pay gold or soul gems, the player's choice | [prd] [S] | Originals: a recruit has a gold price and a gem price and the player picks one; gems are never required. Today a hire takes gold and gems together, gems from C (`Guild.cs:282-284,304`; `Tuning.cs:111`). The F-to-D gem price is a placeholder. |
| Soul gems finish an injury, a heal or a mission timer at once | [prd] [M] | Originals: gems can finish an injury, a heal or a mission's timer instantly. Today gems pay only for rank-ups and hires (`Guild.cs:304,443`). The gem amounts are placeholders. |
| Played missions can find a dungeon | [prd] [S] | Originals: the 1-in-100 find rolls on any ordinary mission that succeeds, sent or played. Today only a sent mission rolls it (`Guild.Missions.cs:200`); `PlayedMission.cs` never does. |
| A waiting claim mission holds a mission slot and can be abandoned | [prd] [M] | Originals: a claim holds a slot from the moment it appears; the player can abandon it, after confirming, to get the slot back and lose that dungeon for good. Today only running missions count against slots (`Guild.Missions.cs:102`) and nothing can remove a claim. |
| Dungeon floors field only their set's enemy types | [prd] [M] | Originals: each set of floors has a pool (1-2 types on floors 1-4, growing one a set), rolled when the dungeon is made, each set drawn on its own. Today every monster's type is drawn from all six (`Dungeon.cs:117`). Dungeons already made keep their monsters. |
| Loot: one drop in four is an item; soul gem drops scale with rank | [look] [S] | Originals: of the one-in-four drops, three in four are materials and one is an item; a gem drop is one at D up to seven at SSS. Today an item is half the drops (`Tuning.cs:282`) and a drop is always one gem (`Tuning.cs:291`). Tuning and tests only. |
| A full party can throw something away for a find, mid-dive | [prd] [L] | Originals: a find with no room isn't lost; it's shown while the dive runs and the party can throw something away for it. Today room is counted only as the dive ends and the rest is lost (`LootRules.cs:29-31`, `Dive.cs:804-809`). Needs room counted during the dive. |
| God's Wish converts more Falses at higher ranks | [prd] [S] | Originals: God's Wish has a band, about 2-3 at F rising about one a rank to 8-10 at SSS. Today it always converts 2 (`Battle.Buffs.cs:15`). The in-between figures are placeholders. |
| Battle pause for every player | [look] [S] | Only if the user agrees (first question below). Today Pause exists only in development builds (`BattleScreen.cs:291-299`); the rest of the rule already holds. |
| Specialists get the three accessory slots | [prd] [M] | Originals: a specialist has no weapon or armour but does have accessory slots. Today a specialist carries no gear (`Guild.cs:547,641`), and a save fix-up strips it. What goes in the slots waits on the third question. |

Left out on purpose: training missions with no cap (training is out of the first version);
boots that shorten a cooldown, now with the floor clause (the game keeps boots as armour,
the user's call of 2026-12-03 and part of "keep what we have" on armour, and the amount is
still open); belts (amount still open); endless enemies (waits on the second question).

## Still open in the originals

| Open question | What the game uses today |
|---|---|
| What changes at each rank from F to SSS? | Roster 10 and 3 mission slots at F only (`Tuning.cs:84,162`); nothing changes above F |
| What does a soul gem cost in real money, and are gems sold in bundles? | Nothing: buying gems isn't built |
| What does recruiting cost in gold? | 100 for a diver, 80 for a specialist (`Tuning.cs:144,147`) |
| How much material goes into crafting and repair? | Repair: gold by condition plus 1 ore for a Broken piece (`Tuning.cs:216-228`); no crafting |
| How much a belt adds to carrying, and how much boots take off a cooldown | No belts; boots are armour with a defence band (`Tuning.cs:344`) |
| The individual types' stats | Starting stats table (`Tuning.cs:87-96`) |
| Whether the six type advantages are worth the same | Equal, as built |

## Needs the user's call

1. **Can players pause a fight?** You made pause a developer-only button on 24 Nov, because
   the other dev's docs said the fight never stops. His docs now say the player can pause:
   the fight freezes and you can look, but nothing can be done until you resume. Options:
   (a) give everyone a Pause button in the released game; (b) keep it developer-only.
   Default (a), since his docs win. It's a one-switch change either way.
2. **Do enemies keep coming once their side is full?** The other dev's two docs now
   disagree. One says when 15 enemies fill their side, more walk in as the front ones die,
   so a deep floor wears down your potions and gear. The other says a fight never has more
   than 15, and a deep floor makes those 15 tougher instead. The game does the second.
   Options: (a) keep it, and ask him which he meant; (b) build the walk-in. Default (a).
   Building (b) later is a medium job (how floors are made, and the battle).
3. **What can a specialist wear?** His docs now give specialists (Cook, Porter, Alchemist)
   the three accessory slots, while still saying they wear no armour. Options: (a) rings,
   the amulet and the charm only, so their defence still comes from Constitution alone;
   (b) anything a diver can put in those slots, armour and shields included, extending your
   "any member wears any armour" call to them. Default (a). Cheap to change.

## Open Questions

- Should the three questions above go to the user at the desk as written?
