# PRD: God's Wish converts a rolled number of Falses, by rank

> **Status:** Draft · queue item #294 · Source docs read: `Specialists.md`,
> `EhrensDocs/Specialists.md`, `EhrensDocs/Combat.md`, `EhrensDocs/Equipment.md`,
> `EhrensDocs/Platform.md`, `EhrensDocs/Open Questions.md`; context from
> `queue/reports/282-15-dec-doc-review.md` (items 8, 9, 25, 26, and the build item "God's
> Wish converts more Falses at higher ranks")

## Problem

A God's Wish converts exactly 2 Falses into Trues in each reached member's Luck bag, at
every rank (`Battle.Buffs.cs:15`, `WishFalses = 2`). An SSS God's Wish does no more than an
F one, and the shop's detail row says "Up to 2" for every rank. The originals now give God's
Wish a band of its own that rises with rank.

## Goal

Each God's Wish use rolls one number from its potion rank's God's Wish band, and every
reached member's bag converts that many Falses (or as many as it has). Everything else about
the wish stays as built: converted Trues are spent first, turn back when the battle ends, and
a second wish turns back the first's leftovers before converting.

## Requirements

1. **The band table.** God's Wish has one band per potion rank, separate from the stat-buff
   band. Use this table, a **placeholder default** (it is not settled; it is one table,
   cheap to change, and belongs with the other placeholder tuning figures):

   | Rank | F | E | D | C | B | A | S | SS | SSS |
   |---|---|---|---|---|---|---|---|---|---|
   | Converts | 2–3 | 3–4 | 3–5 | 4–5 | 5–6 | 6–7 | 6–8 | 7–9 | 8–10 |

   The ends match the docs exactly; the in-between rows are this PRD's choice, built so each
   rank is at least as good as the one below at both ends and better at one, with the mean
   rising 0.5–1 per rank. Source for the shape: `Specialists.md` `## The Alchemist`
   ("roughly 2 to 3 at F, rising about one at each rank to roughly 8 to 10 at SSS"; "grows
   slowly by rank rather than doubling").
2. **Rolled once per use, as it takes effect.** When a God's Wish use is applied, the battle
   rolls one whole number from the bottom to the top of the band for the rank of the potion
   that use takes (lowest rank held, as today), both ends included, each equally likely.
   Source: `EhrensDocs/Specialists.md` "Every potion carries a rank, and its amount is
   rolled when it's used, for now"; `EhrensDocs/Combat.md` "A God's Wish's Trues are drawn
   first..." ("rolled once for the use").
3. **One roll for everyone it reaches.** Every living member the use reaches converts
   against the same roll; members are not rolled separately. Source: `EhrensDocs/Combat.md`
   "A God's Wish's Trues are drawn first..." ("rolled once for the use").
4. **A bag short of Falses converts what it has.** A member whose bag has fewer Falses left
   than the roll converts all of them; the bag's token count never changes. Source: same
   note ("a bag with fewer Falses left than the roll converts what it has, and the bag holds
   as many tokens as before").
5. **A second wish replaces, never stacks.** A God's Wish used while one is running first
   turns the first's unspent converted Trues back into Falses, then rolls and converts
   afresh, even when the new roll is lower. A bag never holds more converted Trues than the
   latest wish's roll. Source: same note ("turns back what's left of the first before
   converting afresh, so a bag never holds more converted Trues than one wish's roll");
   `Specialists.md` `## The Alchemist` ("Using the same buff again replaces what's already
   running").
6. **The shop shows the band.** The shop's God's Wish detail row ("Falses to Trues") shows
   the rank's band in the same form the stat buffs' rows show theirs (e.g. "2–3" at F),
   replacing "Up to 2". Source: `EhrensDocs/Equipment.md` "For now the shop sells every
   potion..." (a shop potion rolls its amount in its rank's band); band from requirement 1.
7. **Loading a saved battle's converted Trues.** A saved member's unspent converted count
   that can't be true is still repaired, not refused, but the cap is no longer 2: it is held
   between 0 and the smaller of **the top of the highest rank's band (10 with the table
   above)** and the Trues left in that bag. **This cap is this PRD's proposed default, not a
   doc decision** — see Open Questions. Source for repair-not-refuse:
   `EhrensDocs/Platform.md` (the save fix-ups list, "a member's unspent God's Wish Trues are
   held between none and the smaller of 2 and the Trues left in their bag"), whose "2" was
   the old fixed count.

Existing tests that assert a fixed 2 at every rank (e.g. `BuffPotionGodsWishTests.cs`,
`BuffPotionSaveTests.cs`, the shop sheet tests) encode the rule this PRD replaces.

## Out of Scope

- The Alchemist's Intelligence and Luck placing a brewed God's Wish inside its band
  (`Specialists.md` `## The Alchemist`). Nothing brews yet; every wish rolls across its
  rank's whole band (`EhrensDocs/Specialists.md`, Why of "Every potion carries a rank...").
- Which True a draw spends — converted first stays as built (`EhrensDocs/Open
  Questions.md` Q32 is still open; do not change it).
- The battle notice and flash for a wish ("Luck ▲", no number) — unchanged; showing the roll
  on screen is not asked for.
- Prices, which ranks the shop sells, and the stat-buff and healing bands.

## Open Questions

- **Save cap for converted Trues (this PRD's proposal, not the docs').** `EhrensDocs/
  Platform.md` caps a loaded member's unspent converted Trues at "the smaller of 2 and the
  Trues left in their bag", and 2 no longer means anything once the count is rolled. The
  save does not record the running wish's rank or roll (the wish's saved raise is always 0).
  Proposed: cap at the top of the highest rank's band (requirement 7). The alternative is
  to save the wish's roll and cap at that, which needs a save-format change.
- From `EhrensDocs/Combat.md` "Questions on buff potions", unchanged by this PRD: "After God's
  Wish, a member's bag holds its own Trues and the converted ones. When a True is drawn,
  which is spent — a converted one first, or either at random?"
- From `EhrensDocs/Specialists.md` "Questions on potion ranks", unchanged by this PRD: "The
  Alchemist's Intelligence and Luck place a brewed potion inside its band. Is a potion's
  amount then fixed when it's brewed, so each potion carries its own figure, or rolled in
  its band each time it's used?"
