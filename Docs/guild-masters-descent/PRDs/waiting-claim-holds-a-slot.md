# PRD: A waiting claim holds a mission slot and can be abandoned

> **Status:** Draft, queue item #290 · Source docs read: The Dungeon, Core Concept, Combat,
> Equipment, Guild Members, Specialists, Individual Types, Battle Test (originals);
> EhrensDocs The Dungeon, Core Concept, Look and Feel, Open Questions; queue report
> `queue/reports/282-15-dec-doc-review.md`. Code checked on `src/guildmasters-descent` main.

## Problem

Today a claim mission waiting on the Mission Board costs the guild nothing: only crews out
count against the three mission slots (`Guild.Missions.cs:103`, `CrewsOut.cs:85`), and
nothing but winning takes a claim off the board, so claims pile up with no way to clear
one. The originals now say a claim holds a slot from the moment it appears, and the player
can give one up.

## Goal

Every waiting claim takes one of the guild's mission slots until it is won or abandoned;
a claim is played on its own slot; and the player can abandon a waiting claim, after a
confirm, which frees the slot and loses that dungeon for good.

## Requirements

Citations: **TD** = original `The Dungeon.md`, `## Finding Dungeons`; **TD-E** = EhrensDocs
`The Dungeon.md`, change "How a dungeon is found and claimed on the find route, for now",
Proposed, fourth paragraph; **CC** = original `Core Concept.md`, the missions section
(paragraphs "A few missions can run at once…" and "Every mission on the board can be
sent, or played…"); **LF** = EhrensDocs `Look and Feel.md`, "The Barracks" (Dismiss) and
"Soul gems on screen" (Crews out drawer). A line marked **Default** is this PRD's cheap
choice where the docs are silent; it may be changed without revisiting the PRD's rules.

### The slot rule

1. A claim mission takes one mission slot from the moment it appears on the board until
   it leaves it, by a win or by being abandoned. The slots in use are the missions out
   plus the claims on the board. (TD, paragraph "A claim mission holds one of the guild's
   mission slots…"; TD-E; CC "Anything the guild sends people out on takes one of those
   slots — a claim mission and a milestone quest included".)
2. A routine mission's Send and Play are both refused as "No free slot" when the slots in
   use, claims counted, are at or above the slot count. The board's rule that a full set
   of slots is the reason shown first (`MissionBoardView.Refuse`) counts claims the same
   way. (CC "Play is refused whenever Send would be, a free mission slot included"; rule 1.)
3. A claim's Play is never refused for want of a free slot: it is played on the slot it
   already holds, even when every other slot is taken. Every other refusal a claim's Play
   has today still applies, including "That claim's battle is already on". (TD-E "is
   played on that slot".)
4. Winning a claim frees its slot, since the claim leaves the board. A loss, stand-off,
   retreat or the game closing partway leaves the claim, and so its slot, as it was. (TD-E,
   last paragraph; TD "a claim mission lost stays where it is".)
5. On the find route a new claim always has a slot: the mission that finds it frees its own
   slot in the same step the claim appears (a sent mission ending on its timer or by
   Finish, or a played mission's won battle, which needed a free slot to begin). So from a
   board that is not over-full, the slots in use never exceed the slot count after any
   find, including several missions ending in one settle. This is a property the build
   must keep, not new behaviour. (Follows from CC "Play is refused whenever Send would be"
   and rule 1.)

### Abandoning a claim

6. While a claim waits, the player can abandon it, and only after confirming. A confirmed
   abandon takes the claim off the board and frees its slot at once; its found dungeon is
   deleted, nothing of it is kept, and it can never be found again. A later find always
   makes a new dungeon. (TD, paragraph "A claim mission holds…": "the slot comes back and
   that dungeon is lost for good. Abandoning asks for confirmation, since the dungeon
   cannot be found again"; TD-E.)
7. Declining the confirm changes nothing.
8. **Default:** Abandon is refused while that claim's battle is on; the claim is not
   "waiting" then. (TD-E "It stays on the board while its battle is on" and "abandon a
   waiting claim".)
9. Abandoning is the only way besides a win that a claim leaves the board; a restock still
   leaves every claim alone. (TD "a restock leaves it alone".)
10. An abandon changes nothing else: no gold, soul gems, members or reports change, the
    routine offers stay as they are, and the dungeons already held, and their "F-rank
    Dungeon 2" numbering, are untouched. A dungeon Id once given is not given again. (TD
    "lost for good"; EhrensDocs The Dungeon, change "Dungeons held are numbered by rank, for
    now", which numbers dungeons in the order the guild came to hold them.)

### On screen

11. **Default:** with a claim picked, an Abandon button (parchment, normal size) stands in
    Play's usual spot, left of the red Play that already stands in Send's spot. It is
    usable whatever members are picked.
12. **Default:** the confirm is a pop-up in the Barracks' Dismiss pattern (LF, "Dismiss asks
    first, and the question says letting a member go can't be undone"): title "Abandon this
    claim?", body "The F-rank dungeon is lost for good.\nYou get the mission slot back.\nAn
    abandoned claim can't be undone.", buttons Abandon (red) and Keep. The rank in the body
    is the claim's own.
13. **Default:** after an abandon the message line says "Abandoned: F-rank dungeon claim."
    and the picked mission moves the way it does today when the picked offer leaves the
    board (the first routine offer, else the first claim); the picks are cleared.
14. **Default:** the Crews out pill counts slots in use, claims included, and the Crews out
    drawer shows a card for each waiting claim after the crews out and before the free
    entries, reading "F-rank dungeon claim" and "Waiting on the board", with no Finish
    button (LF's Finish is for a crew's timer, which a claim does not have).

### Saves

15. No new saved field and no save-version change: the slots in use are read from what a
    save already holds, the running missions and the claim offers on the board
    (`MissionOffer.IsClaim`, `ClaimDungeonId`), each paired with a waiting dungeon in
    `Guild.FoundDungeons`. An abandon removes the claim and its waiting dungeon together, so
    the existing pairing check (`SaveManager.FindsAreMeaningful`) still passes on the next
    load. (Code; TD "lost for good".)
16. **Default:** an old save whose missions out plus claims exceed the slot count loads as it
    is, never rejected or repaired; routine sends and plays are refused until the count is
    under, its claims can still be played and abandoned, and the drawer lists every entry
    with no free card, as it already does for more crews than slots. (User: old saves don't
    need conversion.)

## Out of Scope

- A rank-up revealing a dungeon, and milestone quests: neither is built (guild rank does
  not rise yet). See Open Questions for the full-slots case the rank-up route will raise.
- Whether a dive takes a mission slot, and the slot count growing with guild rank.
- Where a claim sits on the board, what it fields and pays, the group it needs, and
  restock counts: all built and unchanged.

## Open Questions

- *Proposal, mine, not from the docs:* when a claim appears while every slot is taken, does
  it still appear and hold a slot over the count, or wait for one? Unreachable on the find
  route (rule 5) and in old saves only by rule 16; it will matter when a rank-up can reveal
  a dungeon. Going ahead with: it appears and the slots run over until one frees.
