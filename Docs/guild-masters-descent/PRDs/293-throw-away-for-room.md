# PRD: A full party can throw something away mid-dive to make room for a find

> **Status:** Draft, queue item #293 · Source docs read: `The Dungeon.md` (original),
> `EhrensDocs/The Dungeon.md`, `EhrensDocs/Equipment.md`, `EhrensDocs/Look and Feel.md`,
> `EhrensDocs/Open Questions.md`, `EhrensDocs/Combat.md`, `Specialists.md` (original),
> `queue/reports/282-15-dec-doc-review.md` items 15, 16, 22, 27. Code read on
> `src/guildmasters-descent`: `LootRules.cs`, `Dive.cs`, `DiveSave.cs`, `Member.cs`,
> `DiveScreen.cs`.

## Problem

Today the party's room is counted only once, when the dive ends. Every find goes straight
into what the party carries, however full it is, and at the end whatever doesn't fit is
silently dropped and named under "Left behind". The player never gets to decide what is
worth carrying: a good weapon piece can be lost to a pile of herbs, and the player only
finds out on the end page.

## Goal

When a cleared floor drops more than the party has room for, the dive stops and shows the
player what didn't fit, and the player can throw away things the party is already carrying
to take it, or leave it. What the party carries never grows past its room because of a
find. The end-of-dive count stays, only as the fallback for room that shrinks after a
member falls.

## Requirements

**What counts**

1. A find that takes room is one of the cleared floor's loot units (a healing potion, an
   ore or a herb, one slot each) or its weapon or armour piece (`Tuning.GearSlotsPerPiece`
   slots). Gold and soul gems take no room: they never trigger the choice, are never
   offered to throw, and always come home by their own rules.
   *Source:* `The Dungeon.md` `## The Dungeon`, the capacity paragraph ("A potion takes 1
   slot, and so does an item of loot") and the soul gem paragraph ("is never thrown over
   for a find"); `EhrensDocs/The Dungeon.md` "A party can turn back anywhere, and gold takes
   no slots for now" (second paragraph); "How a dive finds a weapon or armour piece, for
   now" ("It takes one slot").
2. Room is counted while the dive runs, not only at its end: the party's room is the slot
   capacity of its living members (a Porter's extra slots included), and what it carries
   is every loot unit and found piece it holds. A fallen member's slots add nothing.
   *Source:* `The Dungeon.md` `## The Dungeon` capacity paragraph; `Specialists.md`
   `## The Porter`; `EhrensDocs/The Dungeon.md` "A party can turn back anywhere..." ("Only
   the living carry"); `EhrensDocs/Equipment.md` "A dead member's gear takes a slot a piece,
   for now".

**The choice**

3. A find the party has no room for isn't lost: it is shown while the dive is running, and
   the party can throw something away to make room for it. When everything a floor drops
   fits, nothing is shown and the finds go in as they do today.
   *Source:* `The Dungeon.md` `## The Dungeon`, last bullet; `EhrensDocs/The Dungeon.md`
   "For now a dive drops ore, herb and healing potions, and gear on set floors" (second
   paragraph of Proposed) and "How a dive finds a weapon or armour piece, for now" ("A piece
   that doesn't fit isn't lost: the party can throw something away for it, chosen while the
   dive is running").
4. Throwing is optional: the player can leave a find that doesn't fit rather than throw
   anything for it. A find left this way is lost.
   *Source:* as 3 — "the party *can* throw something away".
5. The choice opens in a pop-up that only its own button closes; the dive cannot move on
   (Fight, Push on, Go home, Turn back) while it is open. The waiting choice is the dive's
   own state, not the screen's: while it waits, `Dive` refuses `BeginBattle`, `PushOn`,
   `GoHome` and `TurnBack`, and the dive screen reopens the pop-up whenever it is built
   with a choice waiting — after a load, or on coming back from Back.
   *Source:* `EhrensDocs/Look and Feel.md` `## Menus and the scroll`, "The menu screens"
   ("anything that changes the game or needs a choice opens in a pop-up that only its own
   button closes").
6. What can be thrown is whatever takes room: any loot unit or found piece the party
   carries, from this floor or an earlier one. Gold, soul gems, the raid's potion pile and
   the gear members are wearing take no room and cannot be thrown.
   *Source:* 1 and 2 above; `EhrensDocs/The Dungeon.md` "Healing potions are packed at the
   start of a raid..." (the pile is "one pile that belongs to the party as a whole" and
   takes none of the room — see Open Questions); `queue/reports/226` row 1 (the pile taking
   no slots is the user's answer of 2026-12-03).
7. Only the new finds must fit. The free room is the party's room less what it carries,
   never below 0, and the pop-up cannot be confirmed with more new finds taken than that
   free room plus whatever the player throws in the pop-up. The player is never made to
   throw things already carried just because the party is over its room after a fall,
   and leaving the offered finds always closes the pop-up. Overflow a fall caused is cut
   at the dive's end (requirement 12, D6).
   *Source:* 3 — the throw is what makes the room; the over-room case is D10.
8. A thrown thing is gone for good: it is not in the stores at the end and is not offered
   again.
   *Source:* 3 ("throw something away").

**When the floor is the dungeon's last**

9. Clearing the bottom fighting floor of a dungeon that doesn't end on a rest area still
   offers the choice, before the dive ends; the dive ends, and its end page shows, only once
   the choice is made, and what the party made room for comes home, subject to requirement
   12: with a member fallen, the end count still gives the fallen member's gear its room
   first.
   *Source:* 3; `EhrensDocs/The Dungeon.md` "A found dungeon's bottom floor ends the dive,
   for now" ("everything found comes home as far as it fits").

**Saving**

10. A dive saved while a choice is pending loads with the same finds pending and the same
    things carried; nothing is rolled a second time. The save also keeps everything thrown
    or left so far on the dive, so the end page's "Left behind" line (requirement 13) is
    right after a reload. The save version moves; saves from before it need no
    conversion.
    *Source:* `EhrensDocs/The Dungeon.md` "For now a dive drops ore..." ("from the dive's
    own saved rolls, so saving and loading can't roll them a second time") and "How a dive
    finds a weapon or armour piece, for now" (same rule for pieces).

**What stays**

11. Turning back between rest areas still loses everything found since the last rest area,
    finds the party made room for included; going home from a rest area brings home all it
    carries. A find taken from the pop-up on the floor just before a rest area counts as
    found before that rest area — the dive does not mark the rest area reached until the
    choice is made — so passing the rest area makes it safe like the floor's other finds.
    *Source:* `The Dungeon.md` `## The Dungeon` ("Retreating always costs the loot gathered
    since the last safe floor"); `EhrensDocs/The Dungeon.md` "How a dive finds a weapon or
    armour piece, for now".
12. The end-of-dive count stays as the fallback for room that shrank after a find — a
    member who falls takes their slots with them, and their own gear asks for room only as
    the dive ends. Its order is unchanged: fallen gear first, then found pieces deepest
    first, then loot (potions, ore, herb, higher rank first); what no longer fits is lost.
    *Source:* `EhrensDocs/The Dungeon.md` "How a dive finds a weapon or armour piece, for
    now" ("As the dive ends, the room the fallen members' gear leaves goes to the dropped
    pieces next, the deepest first, and the loot gets what's left"); `EhrensDocs/Equipment.md`
    "A dead member's gear takes a slot a piece, for now". Both orders, and when the fallen
    gear's room is counted, stay open — see Open Questions.
13. Anything found but not brought home — thrown, left in the pop-up, or cut at the end —
    is named in the end page's red "Left behind" line.
    *Source:* `EhrensDocs/The Dungeon.md` "How a dive finds a weapon or armour piece, for
    now" ("Anything found but lost is named under the list in red").

## Defaults taken

The docs are silent on these. Each is the cheapest reasonable reading, taken under the
standing yes on this work, and is cheap to change after a look.

- **D1 — When the choice shows.** On the dive screen, as soon as the battle screen hands
  back after a floor whose drops don't all fit: after the floor's victory pop-up, before
  the next floor's Fight or the rest area's choices. For the bottom floor, before the end
  page (requirement 9).
- **D2 — What fits goes in first.** Of a floor's finds, as many as fit go in by the
  end-of-dive order (requirement 12: the piece, then potions, ore, herb, higher rank
  first); the pop-up offers only the rest. The player may still throw any of the
  auto-taken ones, since they are now carried.
- **D3 — Granularity.** Loot is thrown and taken a unit at a time; a piece needs its full
  `GearSlotsPerPiece` slots free to be taken.
- **D4 — Which unit goes.** Throwing a unit of a kind and rank the party holds both from
  before and since the last rest area takes one found since the rest area first, so what is
  already safe stays safe.
- **D5 — Leaving with nothing thrown** leaves every offered find (requirement 4); one
  button does it.
- **D6 — A fall never opens the choice.** Room lost when a member falls is settled only at
  the dive's end (requirement 12), as today.
- **D7 — Auto dive waits.** With the dive screen's Auto on, Auto waits behind the pop-up as
  it does behind the Leave question (`DiveScreen.Tick`), and picks nothing for the player.
- **D8 — The victory pop-up is unchanged.** It still lists everything the floor dropped,
  whether or not it fits.
- **D9 — Layout.** The pop-up adds a dialog on the dive screen, so `forge-ui-planner` runs;
  it should show the free room against the room needed and keep the house pop-up style.
- **D10 — Over room after a fall.** When a fall has already put the party over its room
  (carrying 14 of 15, a 5-slot member falls, room is now 10, then 2 herbs drop), only the
  new finds must fit into the free room, which never goes below 0. The player may throw
  to make room for them but is never made to throw carried things to cure the fall's
  overflow; Leave always works, and the overflow is cut at the dive's end (requirement 12,
  D6). Requirement 7 says this. A going-ahead default, not yet the user's word.

## Where it lands in the code

- `Dive.WinBattle` (`Dive.cs:578-656`) adds the floor's loot and piece to what is carried
  unconditionally (609-621) and, on the bottom floor, calls `End` at once (635-639). Both
  change: finds past the room become pending, and the bottom floor's end waits on them.
- `Dive.End` (`Dive.cs:753-841`) counts room at 811-816 with `GearFinds.Keep` and
  `LootRules.Keep` (`LootRules.cs:29-53`); it stays as the fallback (requirement 12).
- Room is `Member.SlotCapacity` (`Member.cs:53`) summed over the living.
- `DiveSave` / `Dive.Capture` / `Dive.TryRestore` carry the pending finds and what has been
  thrown or left so far (requirement 10); the save version moves. `TryRestore` must accept a
  bottom-floor save taken while the choice waits, where `BattlesWonOnFloor` equals the
  floor's battle count.
- The rest-area arrival in `WinBattle` (`ArriveAtRestArea`, `Dive.cs:679-687`, which clears
  the since-rest-area marks) must wait until the choice is made (requirement 11).
- `DiveScreen` (`PlayBattle` 744-776, `BuildBottomRow` 615-656, `Tick` 215-246) opens the
  pop-up and holds Auto behind it.
- `DiveResult.LootFound` / `GearFound` must still include thrown and left finds, so the
  "Left behind" line names them (requirement 13).
- Existing tests that reach the end-of-dive cut through finds alone — e.g. `GearFindDiveTests`
  `R12_R13_R14_...WhatDoesNotFitIsLost` and `DiveLootTests`
  `R12a_WhenTheLootDoesNotAllFit_...` — now meet the pending choice first and need revisiting;
  ones that get there through a fall (`R14_WhenTheFallenGearFillsTheRoom_TheFindIsLost`) still
  hold.

## Out of Scope

- The potion pile taking room, or being thrown (it takes none, for now).
- Gold taking slots.
- Belts and the Herbalist's and Miner's restricted slots: neither is built.
- Changing the end-of-dive order, or counting a fallen member's gear when they fall.
- Throwing things away anywhere but the pop-up — no general "drop" button on the dive
  screen.
- Played missions: they yield gold only, so nothing there needs room.

## Open Questions

Asked in the design docs and left as they are; this PRD builds on each one's current
default.

- Do potions and loot compete for slots during the dive, or only on the way out?
  (`EhrensDocs/The Dungeon.md` "Questions on carrying". Default here: the pile takes no
  room, so it is never thrown for a find.)
- Is the room for a dead member's gear counted when the dive ends, or when the member
  falls? (`EhrensDocs/The Dungeon.md` "Questions on the dive's defaults". Default here: at
  the end, D6.)
- When the free slots at the end of a dive can't hold both, which comes home first: the
  loot, or a fallen member's gear? (`EhrensDocs/The Dungeon.md` "Questions on loot".)
- When the free slots at the end of a dive can't hold every dropped piece and the loot,
  which comes home first, and among dropped pieces, which one?
  (`EhrensDocs/The Dungeon.md` "Questions on gear finds". D2 borrows this order for
  what goes in first.)
- When the loot doesn't all fit on the way out, which is left behind?
  (`EhrensDocs/The Dungeon.md` "Questions on loot".)
- Does gold take up slots, or does it ride free, with slots holding only potions and items
  of loot? (`EhrensDocs/The Dungeon.md` "Questions on the dive's defaults";
  `EhrensDocs/Open Questions.md` Q4.)
