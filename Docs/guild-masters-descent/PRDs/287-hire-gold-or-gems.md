# PRD: Hire with gold or soul gems

> **Status:** Draft · queue #287 · Source docs read: Core Concept.md, Guild Members.md,
> Specialists.md (originals); EhrensDocs/Look and Feel.md, EhrensDocs/Open Questions.md,
> EhrensDocs/Core Concept.md; background queue/reports/282-15-dec-doc-review.md (items 31,
> 32, build row "Hiring: pay gold or soul gems"). Code read on src/guildmasters-descent:
> `Guild.cs` (`CheckHire`, `TryHire`), `Tuning.cs` (`RecruitSoulGemCosts`), `RecruitSheet.cs`,
> `RecruitText.cs`, `RecruitingBoardScreen.cs`, `RecruitingBoard.cs`.

## Problem

A hire takes the gold price and the soul gem price together, with gems from C rank up
(`Guild.cs:284-285,304`; `Tuning.cs:111`). The player can't choose to pay in gems instead
of gold, and from C a guild short of gems can't hire at all, though the originals say gems
are never required to hire. Every candidate the board offers today is F or Novice
(`RecruitingBoard.cs:14,94`), whose gem price is 0, so no gem price is ever shown.

## Goal

Each candidate carries a gold price and a soul gem price, both shown, and the player hires
by paying one of them, never both. A guild that can cover either price can hire; one that
can't cover the price it chose is told so, after the roster check, and nothing changes.

## Requirements

1. **One currency per hire, chosen by the player.** A hire is paid either with the
   candidate's gold price or with its soul gem price, as the player picks for that hire. A
   gold hire takes only gold; a gem hire takes only soul gems. — Core Concept, `## The
   Recruiting Board` ("A recruit has a gold price and a soul gem price, and the player
   chooses which to pay"); EhrensDocs/Look and Feel, `**Soul gems on screen.**` ("the
   player pays one or the other, never both").
2. **Gems are never required, at any rank or tier.** A guild holding the gold price hires
   with gold however few gems it has, and a guild holding the gem price hires with gems
   however little gold it has. — Core Concept, `## The Recruiting Board` ("Soul gems are
   never required to hire ... there's no rank at which hiring starts costing gems") and
   `## The Economy` ("never required there, but available as the player's choice at any
   rank").
3. **Every rank and tier has both prices.** The gold prices stay as they are (100 for a
   diver, 80 for a specialist, `Tuning.cs:144,147`). Every rung F/Novice to SSS/Grandmaster
   SSS has a soul gem price above 0. — Core Concept, `## The Recruiting Board` (both
   prices, any rank). *Above 0 is this PRD's reading: a price of 0 would make the gem hire
   free.*
4. **F to D gem prices are placeholders in the tuning file.** The F/Novice, E/Apprentice
   and D/Journeyman entries of the recruit gem table get non-zero values marked
   `[Placeholder]`; C and up keep today's placeholders (10, 20, 40, 80, 160, 320). Going-ahead
   figures, *proposed by this PRD, cheap to change*: **F 2, E 3, D 5** (halving back from
   C's 10, rounded up). — Caller brief; the originals give no figure (Core Concept
   `## Open Questions` leaves recruiting costs open).
5. **Refusal order, and a refusal changes nothing.** A hire is checked in this order: the
   candidate is still on the board; the roster has room; the guild holds the price in the
   chosen currency. The first failure is the one reported, so a full roster is reported
   whichever currency was chosen. A refused hire spends nothing and changes nothing. —
   EhrensDocs/Look and Feel, `**Soul gems on screen.**` ("checked after the roster"); Core
   Concept, `## The Economy` ("a payment the guild can't cover doesn't happen — nothing
   changes").
6. **Shortfall wording.** Short of gold for a gold hire: "Not enough gold." then
   "Need <gold price>.". Short of gems for a gem hire: "Not enough soul gems." then
   "Need <gem price>.". The number is the price, not the amount missing, as today
   (`RecruitText.cs:22-27`). Being short in the currency *not* chosen is never reported. —
   EhrensDocs/Look and Feel, `**Soul gems on screen.**` ("a hire the guild can't cover in
   the currency chosen says so, as "Not enough soul gems." and "Need 10."").
7. **Both prices are shown.** A candidate's row on the list ends with its gold price, then
   its gem price; the selected candidate's detail shows both. — EhrensDocs/Look and Feel,
   `**Soul gems on screen.**`.
8. **The choice on the detail — placeholder control.** *The docs settle that the player
   chooses, not the control. Going-ahead default, cheap to change:* the hire cell holds two
   pay buttons in place of today's one, a gold one and a gem one, each carrying its
   currency's icon and price as today's Hire button does. A button whose currency the guild
   can't cover is drawn dashed with its price red, and a tap on it plays the error sound and
   puts that currency's shortfall lines (requirement 6) in the note spot, changing nothing —
   the Barracks' pattern (EhrensDocs/Look and Feel, `**The Barracks.**`: "the button is
   dashed, each number the guild is short of is red, and a tap says why"). A full roster
   keeps today's behaviour: both buttons off and the roster note shown.

## Out of Scope

- What recruiting costs in gold — still open (Open Questions below).
- Buying soul gems with real money, and gems finishing an injury, heal or mission timer
  (its own build item in the #282 report).
- Rank-up prices, and anything else gems pay for.
- Candidates above F/Novice: the board still offers only rung 0; the C-and-up gem table is
  untouched beyond requirement 3.
- Any refund on dismissal, and the stuck-guild rule (EhrensDocs/Core Concept, "A guild
  with no members and no way to hire gets nothing, for now").
- Save conversion: nothing about the chosen currency is saved, and old saves don't matter
  (the user).

## Open Questions

- What does recruiting cost in gold, at any rank? No doc says. (Core Concept,
  `## Open Questions`; EhrensDocs/Open Questions Q55 — going ahead with 100 for a diver and
  80 for a specialist.)
- *Proposed by this PRD:* are F 2, E 3, D 5 soul gems the right placeholder gem prices for
  an F, E and D hire? (Cheap to change: tuning values.)
- *Proposed by this PRD:* should a specialist's gem price differ from a diver's at the
  same rung, the way its gold price does (80 vs 100)? Going ahead with one gem table by
  rung for both, as today.
- *Proposed by this PRD:* is two pay buttons on the detail the control wanted, and should a
  button the guild can't cover say why on a tap (the Barracks' way) rather than up front?
  Going ahead with requirement 8.
