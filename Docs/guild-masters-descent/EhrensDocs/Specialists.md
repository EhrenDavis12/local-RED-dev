# Specialists — proposed changes

> **Status:** Change notes against `Specialists.md`, for its owner to review. The original
> is not edited.

## Change: Two Cooks heal twice as much, a dead Cook adds nothing, and a Cook's dive heal grows with its tier, for now

> Proposed 2026-11-13 · for review

**Where:** `## The Cook`

**Now says:**

```
The Cook heals a little between floors — another five per cent — and substantially more at
a rest area — a further fifteen per cent — on top of what the party gets anyway.
```

**Proposed:**

```
The Cook heals a little between floors — another five per cent — and substantially more at
a rest area — a further fifteen per cent — on top of what the party gets anyway.
For now two Cooks heal twice as much, a Cook who has died before the heal adds nothing,
and each living Cook's share goes to every living member, the Cook included. For now,
too, those are a Novice Cook's figures, and both grow by 1 percentage point, a
placeholder, for each tier the Cook has reached above Novice: an Apprentice adds 6%
between floors and 16% at a rest area, and so on up the tiers. Levels alone don't change
them. This is the heal on a dive only; the mead hall's heal is unchanged.
```

**Why:** Nothing says what a second Cook adds, or whether a Cook who dies on the floor
still heals; for now the answers are the defaults above. On growth, `## Tiers` says "For a
specialist, promotion makes the same ability stronger" without saying by how much.
Answered 2026-11-13: "it sounds like cook should get better by the percentage that they
heal by that sounds fair one percent additions maybe for now". Guild Members.md also says
a specialist's "specialty improves alongside" its levelling, and whether levels grow the
dive heal is not settled. That and what a second Cook adds are proposed as questions for
`## Open Questions`.

## Change: Questions on the Cook

> Proposed 2026-11-13 · for review

**Where:** `## Open Questions`, which now reads "None."

**Now says:**

```
None.
```

**Proposed:**

```
- Do two Cooks both heal?
- Should a Cook's heal on a dive also grow as the Cook levels up between promotions?
- Should gear that raises a Cook's stat make its mead hall heal bigger?
```

**Why:** None of the docs answers these. The Cook's heal on a dive is a default for now, in
"Two Cooks heal twice as much, a dead Cook adds nothing, and a Cook's dive heal grows with
its tier, for now", and so is its mead hall heal leaving out gear, in "The Cook's mead hall
heal leaves out gear, for now".

## Change: Every potion carries a rank, and its amount is rolled when it's used, for now

> Proposed 2026-12-04 · for review

**Where:** `## The Alchemist`, the paragraph "The band doubles at each rank, the same way
the buff band above it does." (a new paragraph after it)

**Now says:**

```
The band doubles at each rank, the same way the buff band above it does.
```

**Proposed:**

```
The band doubles at each rank, the same way the buff band above it does.

For now every potion carries a rank, F to SSS, the healing potion and all five buffs
alike, and the guild counts its potions by kind and rank: the stores, a raid's pile and
a dive's plan each hold a count of every kind at every rank, and two potions of one kind
and rank are the same. A potion keeps its rank wherever it goes — into a raid's pile,
back to the stores when the raid ends, and through a played mission. A potion's amount
is rolled when it's used, never when it's bought, dropped or packed: a healing potion's
as it's drunk, a buff's as its use takes effect. The roll is a whole number from the
bottom of its rank's band to the top, both ends included, every one as likely, and the
four stat buffs share the one buff band. God's Wish carries a rank like any potion, and
turns a number of Falses into Trues rolled in its rank's band, from 2 to 3 at F up to 8
to 10 at SSS: a table of its own rather than a band that doubles, no rank worse than the
one below it at either end. Wherever the game, not the player, picks which
potion of a kind to use — a drink, a buff use, the healing potion a newly picked member
adds to a dive's plan, or a played mission's packing — it takes the lowest rank first.
```

**Why:** The user, 2026-12-04, approving potion ranks: "If you have the docs to support
it yes!" `## The Alchemist` gives each rank a band and says a buff "raises its stat by a
number rolled" from it. Counting potions by kind and rank, rolling the amount as it's
used, the roll's even odds, and the lowest rank going first are going-ahead defaults,
cheap to change; the first two and the last are proposed as questions in "Questions on
potion ranks". The original also says the Alchemist's Intelligence and Luck place a
brewed potion inside its band, which a potion counted only by kind and rank can't hold,
so brewing will need a brewed potion to carry a figure of its own. Nothing brews yet:
a dive drops F, and the shop sells every rank up to the guild's, which is F while no
guild rises above it, so every potion in the game is F and rolls across the whole F band.
God's Wish's ends are the original's; the ranks between are placeholders, kept in the
game's tuning file with the others.

## Change: Questions on potion ranks

> Proposed 2026-12-04 · for review

**Where:** `## Open Questions`, which now reads "None."

**Now says:**

```
None.
```

**Proposed:**

```
- The Alchemist's Intelligence and Luck place a brewed potion inside its band. Is a
  potion's amount then fixed when it's brewed, so each potion carries its own figure, or
  rolled in its band each time it's used?
- When the party holds one kind of potion at more than one rank, which is used first —
  when a member drinks, a buff is used, or a raid packs a healing potion for each member:
  the lowest rank, the highest, or one the player picks?
```

**Why:** The game is built with a default for now on both, in "Every potion carries a
rank, and its amount is rolled when it's used, for now": the amount rolled as it's used,
and the lowest rank first. The pending changes to this list above are unchanged; these go
at the end of the list, after them.

## Change: The Alchemist is recruited from the start and has no ability yet, for now

> Proposed 2026-12-04 · for review

**Where:** `## Recruiting`, after the list of unlocks (a new paragraph before "The guild
can hold more than one of a specialist type.")

**Now says:**

```
- F — the Cook and the Porter
- E — the Scout, the Herbalist and the Miner
- D — the Armourer, the Alchemist and the Blacksmith

The guild can hold more than one of a specialist type.
```

**Proposed:**

```
- F — the Cook and the Porter
- E — the Scout, the Herbalist and the Miner
- D — the Armourer, the Alchemist and the Blacksmith

For now, until the guild has a rank in the game, the Alchemist can be recruited from a
new guild onward, offered on the recruiting board like any other type. For now, too, it
has no ability and brews nothing.

The guild can hold more than one of a specialist type.
```

**Why:** The user, queue item #230: the Alchemist is "recruited from the start until
guild ranks exist". Guild rank isn't built, so nothing is gated by it yet; once it is,
the Alchemist unlocks at D as the list says. Brewing is a later item, so for now the
Alchemist fights as a specialist and adds nothing else to a party. Its starting stats
are in Guild Members' change "Starting stats by type", and until it has art it draws the
missing-art stand-in, in Look and Feel.

## Change: The Cook's mead hall heal leaves out gear, for now

> Proposed 2026-12-05 · for review

**Where:** `## The Cook`, after the paragraph "Each heal also makes a Luck check" (a new
paragraph after it)

**Now says:**

```
Each heal also makes a Luck check, a pull from the Cook's own Luck bag — see the Combat
doc for how a Luck check and its bag of fifty work. A True fully heals that member and
costs no gold at all.
```

**Proposed:**

```
Each heal also makes a Luck check, a pull from the Cook's own Luck bag — see the Combat
doc for how a Luck check and its bag of fifty work. A True fully heals that member and
costs no gold at all.

For now the mead hall's heal is the Cook's highest stat without its gear: gear that
raises a stat doesn't make the Cook heal more. The heal's Luck check does count a Lucky
Charm, since it reads the Cook's Luck.
```

**Why:** The game is built this way (queue items #189 and #296). The original says a heal
is the Cook's own highest stat, but not whether gear that raises a stat counts. Leaving
gear out is a default the build chose, not yet the user's word, and it's proposed as a
question in "Questions on the Cook". It matters now that a Cook can wear a ring, the
amulet or the charm, in "A specialist wears only rings, the amulet and the charm, for
now". The Luck check counting a Lucky Charm follows Equipment's rule that an accessory's
raise counts wherever the game reads that stat.

## Change: A specialist wears only rings, the amulet and the charm, for now

> Proposed 2026-12-17 · for review

**Where:** `## Equipment`

**Now says:**

```
A specialist has no equipment — no weapon and no armour. So a specialist's defence comes
from Constitution alone.
```

**Proposed:**

```
A specialist has no weapon and no armour. So a specialist's defence comes from
Constitution alone.

For now a specialist has the three accessory slots a diver has, and they take only the
five accessories — the Ring of Might, the Ring of Swiftness, the Ring of Insight, the
Amulet of Vigour and the Lucky Charm — never an armour type, the shields and boots
included. A worn accessory works on a specialist the way it does on a diver, and an
Amulet of Vigour reaches a specialist's defence only through the Constitution it raises.
A specialist recruit arrives with nothing in its slots.
```

**Why:** The game is built this way (queue item #296). For the owner to reconcile: this
section says "A specialist has no equipment", and Equipment's `## Assignment` says the
same and then "A specialist has accessory slots, though." The proposal keeps "no weapon
and no armour" and gives the slots. What goes in them is a default the build chose, not
yet the user's word: of the two ways the originals read — rings, the amulet and the charm
only, or anything a diver can put in the slots, armour and shields included — the build
went ahead with the first, which keeps a specialist's defence on Constitution alone, and
it's proposed as a question in Open Questions. Everything else about the slots is the
diver's rule, in Equipment's `## Assignment` and its changes: they're changed in the
Barracks, locked for a dive, and a dead specialist's pieces come home a slot a piece. The
one exception is the Cook's mead hall heal, in "The Cook's mead hall heal leaves out
gear, for now".
