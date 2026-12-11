# PRD: Finding Dungeons — the find route

> **Status:** Draft · queue item #139 · Source docs read: The Dungeon.md, Core Concept.md,
> Combat.md (`## Enemies`), and EhrensDocs The Dungeon.md, Core Concept.md, Open
> Questions.md, plus a search of every other design doc for finding and claiming. The
> originals win on any contradiction. Code read: `Core/Guild/{Guild, Guild.Missions,
> MissionBoard, Missions, PlayedMission}.cs`, `Core/Dungeon/{Dungeon, Dive, DiveRules,
> DungeonInfo, GearFinds}.cs`, `Core/Menu/MissionText.cs`, `Core/Tuning/Tuning.cs`,
> `Game/Dungeon/DungeonBoardScreen.cs`.

Citation keys: **TD** = `The Dungeon.md`, **CC** = `Core Concept.md` (the originals);
**E-TD**, **E-CC**, **E-OQ** = the EhrensDocs files of the same names and `Open
Questions.md`. **Default** = a going-ahead default from the #139 brief or the
coordinator's answers on it, unanswered in the docs; each is repeated under Open Questions.

## Problem

The guild holds one dungeon, the F-rank one it starts with, and nothing in the game ever
gives it another. The originals say dungeons are found through the mission board and
claimed by playing a claim mission (TD `## Finding Dungeons`); none of that is built, and a
sent mission today never finds anything. The dungeon board also only ever shows the
guild's first dungeon (`DungeonBoardScreen.cs:110`), so a second one could not be entered
even if it existed. The dive assumes a dungeon ends on a rest area: clearing the bottom
floor of one that doesn't (`Dive.cs:627`) steps past its last floor.

## Goal

A sent mission that succeeds can find a dungeon. The find puts a claim mission on the
mission board and tells the player in the hall's notice. The player plays the claim mission
as a battle, as often as it takes; winning it adds the dungeon to the dungeon board, where
it can be chosen, planned for and dived like the starting one, to its own randomly rolled
depth, including a bottom floor that isn't a rest area.

## Requirements

### Finding

1. When a **sent** mission ends in success, it has a 1 in 100 chance of finding a dungeon.
   A sent mission that fails never finds one. *(TD `## Finding Dungeons` ¶3: "For now the
   chance is rolled on a mission that succeeds, so a mission that fails finds nothing.")*
2. A mission played as a battle never finds a dungeon, whether it is won or lost, and
   neither does a claim mission. *(Default; TD `## Open Questions` asks.)*
3. A found dungeon's rank is at or below the finding mission's rank and at or below the
   guild's rank. Every mission and the guild are F today (E-CC "Missions are in the first
   version"; `Guild.Rank`), so for now every found dungeon is F. *(TD `## Finding Dungeons`
   ¶2–3.) How the rank is picked when more than one qualifies is open.*
4. Whether a mission finds a dungeon, and everything about the dungeon it finds, cannot be
   changed by saving and loading, by how time away is counted, or by how often the game is
   opened while the mission is out. *(CC `## Missions`: the outcome "is fixed there, so
   nothing afterwards can change it"; E-CC "How time away is counted".)*
5. A found dungeon is made when it is found. Its depth is a whole number rolled from the
   band for its rank (TD `## Finding Dungeons`: F 5–15, adding 6 to each end per rank, to
   SSS 53–63), each depth in the band at even odds *(even odds: Default)*. Its
   floors, battles, monsters and their gear are drawn then, once, exactly the way the
   starting dungeon's are, at its own rank, and never redrawn. *(Default 1; E-TD "A floor's
   monsters are the same every dive, for now"; E-TD "How a floor's power becomes its
   enemies", "How a monster's gear is rolled".)* The starting dungeon keeps its tuned
   depth.
6. A found dungeon is not held until claimed: it is not on the dungeon board and cannot be
   planned for, entered or re-entered. *(TD `## Finding Dungeons` ¶3: "Finding it isn't
   claiming it.")*
7. Each find puts exactly one claim mission for that dungeon on the mission board. Any
   number of claim missions can wait at once, and a mission can find a dungeon while
   others wait. *(TD ¶3; Default 4.)*
8. The hall notice for a sent mission that found a dungeon says, besides its gold and
   experience, that a dungeon of rank *X* was found and a claim mission for it is waiting
   on the board. *(CC `## Missions`, the notice paragraph.)*
9. A found dungeon's depth is shown nowhere — not on the notice, the claim mission, or
   anywhere else — until it is claimed. *(TD ¶ "A dungeon's depth is random…": "it isn't
   known until the dungeon is claimed.")*

### The claim mission

10. A claim mission shows on the mission board as the claim for a dungeon of rank *X*. It
    can be played and never sent: Send is not offered for it, and a send of it is refused.
    *(TD `## Finding Dungeons` ¶5: "A claim mission is played rather than sent.")*
11. A restock never removes or replaces a claim mission. Restocks replace only the routine
    offers, and a waiting claim mission does not count toward how many routine offers the
    board is stocked with. *(TD ¶5: "a restock leaves it alone"; not counting toward the
    stock is a Default.)*
12. A claim mission needs exactly `Tuning.ClaimMissionMembersNeeded` members, a
    placeholder of 5 — more than any ordinary mission's 1–3 (`Tuning.MissionMembersMax`).
    *(TD ¶3–4: both routes meet at the same claim step, and that step "requires a big
    group"; the number is a Default.)* Playing a claim mission is refused for every reason
    playing any mission is — the wrong number of members, an unknown or repeated member,
    an injured member, one out on a mission, one in a dive that hasn't ended, or no free
    mission slot — and a refused play changes nothing. *(CC `## Missions`: "Play is refused
    whenever Send would be, a free mission slot included.")*
13. A waiting claim mission takes no mission slot: with claim missions waiting, sending or
    playing any other mission is refused only for the slots that missions actually out
    take. A claim mission needs a free slot to be played, and holds the guild's mission
    slots the same way a played mission's battle does today. *(CC `## Missions`: "a claim
    mission … included"; Default 5.)*
14. A claim mission has no hidden power and no variance; its battle alone decides it. It
    fields the monsters of the found dungeon's floor 1, battle 1, as they were drawn when
    the dungeon was found — the same count, cells, stats and gear — so every attempt meets
    the same enemies. *(Default 2; floor 1, battle 1 is a Default.)* The count is not
    re-sized for the claim group: a played mission sizes its monsters by its variance,
    which a claim mission does not have, and re-sizing would make it no longer the
    dungeon's own battle. Fighting it reveals nothing on the dungeon board.
15. Apart from requirements 10–17, a claim mission plays exactly as any played mission:
    placement, the potion pile, no timer, never among the missions out, no one dying,
    who is injured on each ending, kill experience, gear wear, and what closing the game
    mid-battle does to the members. *(CC `## Missions`, the played-mission paragraphs; E-CC
    "A mission can be played as a battle, for now".)* A won claim mission pays no gold; its
    kills pay experience as any battle's do. *(No gold: Default.)*
16. A claim mission that is lost, ends in a stand-off, is retreated from, or is cut off by
    the game closing mid-battle stays on the board exactly as it was and can be played
    again, as often as the guild needs. *(TD ¶5: "Nothing takes it off the board but
    winning it.")*
17. Winning a claim mission removes it from the board, and its dungeon joins the guild's
    held dungeons, unchanged from when it was found. *(TD ¶3.)*

### The claimed dungeon

18. A newly claimed dungeon has no floor reached, so the board shows none of its enemy
    types or floor layout until the party reaches each floor. Its depth is shown from the
    moment it is claimed, beside the deepest floor reached. *(TD `## The Dungeon Board`
    ¶2–3.)*
19. The dungeon board lets the player choose any dungeon the guild holds — the starting one
    and every claimed one — and view, plan for, enter and re-enter the one chosen. *(TD
    `## The Dungeon Board` ¶1: information on "each of the dungeons"; ¶3 "For each
    dungeon".)* Dungeons of one rank are numbered in the order the guild came to hold them,
    the starting dungeon first: the first keeps its plain name ("F-rank Dungeon") and each
    later one adds its number ("F-rank Dungeon 2"). *(Default; the docs name no dungeon.)*
20. A dive in a claimed dungeon follows every existing dive rule at that dungeon's own rank
    and depth: entry and teleport fees, re-entry at that dungeon's rest areas reached, its
    own deepest floor reached, a gear piece on its last floor, and the dungeon clear bonus
    on its deepest fighting floor. *(TD `## The Dungeon`, `## Entering the Dungeon`; E-TD
    "Where a party re-enters", "How a dive finds a weapon or armour piece".)*
21. In a dungeon whose depth is not a multiple of 5, winning every battle on its bottom
    floor ends the dive the way going home from a rest area does: everything found comes
    home as far as it fits, including what was found since the last rest area, and the
    clear bonus is paid as on any full clear. The party gets no heal on that floor
    *(Default)*. A dungeon whose depth is a multiple of 5 ends on a rest area
    and behaves as the starting dungeon does now. *(Default 3; E-OQ question 27, option A.)*

### Saving and tuning

22. Found dungeons waiting to be claimed, and their claim missions, are saved with the
    guild and survive saving, loading and time away. A save from before this feature needs
    no conversion: old saves don't matter for this project.
23. Every number this feature adds lives in the tuning file marked as a placeholder: the
    1 in 100 and the depth band by rank (both the originals' figures), and
    `ClaimMissionMembersNeeded`, 5.

## Out of Scope

- The rank-up route: guild rank does not rise (queue item #138, blocked), so nothing here
  reveals a dungeon on a rank-up.
- Milestone quests, buying a dungeon (E-OQ question 29), training missions, boss floors and
  the enemy-type ladder.
- Any change to the starting dungeon's depth or contents.

## Close-out note

At harvest, EhrensDocs `Core Concept.md`, change "Missions are in the first version, as
F-rank jobs that pay gold", says a mission that succeeds "never finds a dungeon". This
feature contradicts that, and the original (TD `## Finding Dungeons`) wins: the change note
needs revising when this PRD is harvested. Separately, the original TD's own open question
on when the 1 in 100 is rolled is half-answered by its prose ("For now the chance is rolled
on a mission that succeeds"); only the played-battle half is still open.

## Open Questions

From the design docs, worded as they word them, with what this PRD goes ahead with:

- Is the 1 in 100 chance of finding a dungeon rolled on every mission sent, only on one
  that succeeds, or on a mission played as a battle too? *(TD. Going ahead: a sent
  mission that succeeds only — requirements 1, 2.)*
- Does a claim mission have a hidden power of its own, the way other missions do, or does
  its battle decide it on its own? *(TD. Going ahead: none — requirement 14.)*
- Can a second dungeon be found while a claim mission is still waiting on the board?
  *(TD. Going ahead: yes — requirement 7.)*
- Does a claim mission take one of the guild's mission slots while it's only waiting on
  the board, or only while the group is out on it? *(TD. Going ahead: only while out on
  it — requirement 13.)*
- The bottom floor of a found dungeon: when the party clears the bottom floor of a dungeon
  that doesn't end on a rest area, what happens? *(E-OQ 27. Going ahead: option A, the dive
  ends and the party goes home with everything it carries — requirement 21.)*
- How big is a "big group" for a claim mission? *(E-OQ 25. Going ahead: exactly 5, a
  tuning placeholder — requirement 12.)*

Not asked in any doc; going ahead with a default:

- Does winning a claim mission pay gold? *(Going ahead: no — requirement 15.)*
- Which monsters does the claim battle field? *(Going ahead: the found dungeon's floor 1,
  battle 1, as drawn, the same every attempt — requirement 14.)*
- When more than one rank qualifies, how is a found dungeon's rank picked? *(Moot while
  everything is F — requirement 3.)*
- Is every depth in a rank's band equally likely? *(Going ahead: yes — requirement 5.)*
- Does the party get a heal on clearing a bottom floor that isn't a rest area? *(Going
  ahead: no — requirement 21.)*
- Do waiting claim missions count toward the board's stock of routine missions? *(Going
  ahead: no — requirement 11.)*
- How are two held dungeons of the same rank told apart on the dungeon board? *(Going
  ahead: numbered in the order held — requirement 19.)*
