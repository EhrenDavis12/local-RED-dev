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

## Change: Every potion carries a rank, for now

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
a dive's plan each hold a count of every kind at every rank. A potion the Alchemist makes
carries an amount of its own too, inside its rank's band and fixed when it's made. A
potion keeps its rank, and its amount if it has one, wherever it goes — into a raid's
pile, back to the stores when the raid ends, and through a played mission. Any other
potion, one found on a dive included, has its amount rolled when it's used, never when
it's dropped or packed: a healing potion's as it's drunk, a buff's as its use takes
effect. The roll is a whole number from the bottom of its rank's band to the top, both
ends included, every one as likely, and the four stat buffs share the one buff band.
God's Wish carries a rank like any potion, and turns a number of Falses into Trues from
its rank's band, from 2 to 3 at F up to 8 to 10 at SSS: a table of its own rather than a
band that doubles, no rank worse than the one below it at either end. Wherever the game,
not the player, picks which potion of a kind to use — a drink, a buff use, the healing
potion a newly picked member adds to a dive's plan, or a played mission's packing — it
takes the lowest rank first. Within a rank it takes the potions with no amount of their
own first, then the made ones from the lowest amount up. A dive's plan holds counts only,
so packing one takes each rank's potions in that same order.
```

**Why:** The user, 2026-12-04, approving potion ranks: "If you have the docs to support
it yes!" `## The Alchemist` gives each rank a band and says a buff "raises its stat by a
number rolled" from it, and that the Alchemist's Intelligence and Luck place a potion
inside its band. So a potion the Alchemist makes carries the amount it was given, and any
other, with no Alchemist to place it, rolls across its rank's whole band. Counting potions
by kind and rank, a made potion's amount being fixed when it's made, any other's being
rolled as it's used, the roll's even odds, the lowest rank going first, and the order
within a rank are going-ahead defaults, not yet the user's word, cheap to change. When the
amount is set, which rank goes first and which potion goes first within a rank are
proposed as questions in "Questions on potion ranks". How a potion is made
is in "The Alchemist makes potions at home from gold and herb, for now". A dive drops F
potions alone, and a made potion takes its herb's rank, which is F while no guild rises
above it, so every potion in the game is F but one a second True lifts to E. God's Wish's
ends are the original's; the ranks between are placeholders, kept in the game's tuning
file with the others.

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
- When the party holds potions of one kind and rank, some with an amount of their own and
  some that roll, which is used first?
```

**Why:** All three have a default for now, in "Every potion carries a rank, for now": a
made potion's amount fixed when it's made, any other's rolled as it's used, the lowest
rank first, and within a rank the potions with no amount of their own first, then the made
ones from the lowest amount up. The pending changes to this list above are unchanged;
these go at the end of the list, after them.

## Change: The Alchemist and the Blacksmith are recruited from the start, for now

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

For now, until the guild has a rank in the game, the Alchemist and the Blacksmith can be
recruited from a new guild onward, offered on the recruiting board like any other type.

The guild can hold more than one of a specialist type.
```

**Why:** The user, queue item #230: the Alchemist is "recruited from the start until
guild ranks exist". Guild rank isn't built, so nothing is gated by it yet; once it is,
the Alchemist unlocks at D as the list says. It makes potions at home only, in "The
Alchemist makes potions at home from gold and herb, for now", so on a dive it fights as a
specialist and adds nothing else to a party. The Blacksmith being recruited the same way,
though it unlocks at D too, is a going-ahead default, not yet the user's word; what it
does is in "The Blacksmith makes weapons at home from gold and ore, for now". Their
starting stats are in Guild Members' change "Starting stats by type", and their art is in
Look and Feel.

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

## Change: The Alchemist makes potions at home from gold and herb, for now

> Proposed 2026-12-23 · for review

**Where:** `## The Alchemist`, last paragraph (new paragraphs after it)

**Now says:**

```
The Alchemist's Luck gets a check of its own, the same bag-pull check a crafted weapon
or piece of armour gets — see the Equipment doc for how a True and a second True raise
what gets brewed. Together with Intelligence, that's what places a potion inside its
band and raises it — the same shape as a crafter's main stat and Luck for gear.
```

**Proposed:**

```
The Alchemist's Luck gets a check of its own, the same bag-pull check a crafted weapon
or piece of armour gets — see the Equipment doc for how a True and a second True raise
what gets brewed. Together with Intelligence, that's what places a potion inside its
band and raises it — the same shape as a crafter's main stat and Luck for gear.

For now the Alchemist makes potions at home only, not at a rest area. The alchemist
building on the guild hall's map opens the Alchemist's page, where the player picks a
potion, the healing potion or any of the five buffs, and it's made from gold and herb out
of the guild's stores. Only the Alchemist makes potions, and the shop sells none; a dive
still drops them.

Each of the six kinds has a recipe of its own: which herb it takes, how many, and how much
gold. For now there is one kind of herb and all six recipes are the same, 2 herb and 10
gold whatever the herb's rank, placeholders to be balanced later. The herb that goes into
a potion is all of one rank, and that is the potion's rank.

For now the Alchemist works its station the way the Cook works the mead hall: the player
picks the one Alchemist assigned to it, and that Alchemist works it only while at home,
not while away on a dive or a mission. One who is away can be picked, and an injured one
at home still works. With no Alchemist working the station, no potion can be started. A
potion takes real time to make, on the same clock as missions, and carries on while the
game is closed: 5 minutes from F herb, doubling at each rank, both placeholders. One
potion is made at a time. Its gold and herb are paid when it starts, it can't be
cancelled, and it goes into the guild's stores by itself when it's done.

For now only time with an assigned Alchemist at home counts toward the potion. While its
Alchemist is away, or nobody is assigned, the potion stands still, keeps its progress, and
carries on with whichever Alchemist next works the station. When a sent mission ends
partway through a stretch of time, the part after it ended counts, so opening the game
often or once comes to the same — unlike the mead hall, which goes by who was home when
the stretch began. If the assigned Alchemist is dismissed or dies, the station is left
empty; the time up to a dismissal counts first.

For now the assigned Alchemist's Intelligence sets where in its rank's band a potion's
amount lands, God's Wish's band included: Intelligence / (Intelligence + 10) of the way
from the bottom to the top, to the nearest whole number, so an Intelligence of 10 lands
halfway. The 10 is a placeholder. Worn gear that raises Intelligence counts, unlike in the
Cook's mead hall heal. Then comes the Luck check, from the Alchemist's own Luck bag, the
one it fights with, and a Lucky Charm counts in it. A False leaves the amount where it is.
A True moves it half the remaining distance to the top of the band, rounded up, and a
second pull follows: a False holds it there, and a True takes it to the very top. If the
amount was at the top before the check, a second True makes the potion one rank higher
instead, at the top of that rank's band; at SSS it stays at the top. The rank and the
amount are fixed when the potion is started, so changing the Alchemist or its gear after
that changes neither, and the potion carries them until it's used.
```

**Why:** The user, 2026-12-23: the page "should be making potions and activated by the
alchemist building on the main page and in there, you need to use gold and herbs to create
potions", "they could just select which potion", "for now just set them all to the same
value same herb that's just for now" and "so now only the alchemist can create potions."
A recipe for each kind, kept in the game's tuning file, is the user's too: "do this in a
way that herbs could be different and the gold amounts could be different and the herb
amount can be different". The Alchemist making potions at every rank is also the user's,
2026-12-09: "I think its C.Both"; the shop's half of that answer gives way to this one.

The potion taking its herb's rank is a reading put to the user, not yet the user's word.
For the owner to reconcile: a crafted piece's class comes from its crafter's tier, in
Equipment's `## Quality`, and nothing says what sets a potion's rank. The rest are
going-ahead defaults, not yet the user's word and cheap to change, and they follow the
originals: one assigned Alchemist, working only at home, from Core Concept's
`## The Barracks and the Stations`, where the station is called the laboratory; the time a
potion takes from Equipment's `## Where Gear Comes From`, where a craft "takes real time
and runs on the same clock as missions"; and Intelligence, then the two pulls, from this
section and Equipment's `## Quality`. One potion at a time, paying when it starts, no
cancelling, a potion standing still while its Alchemist is away, and every figure here —
the recipe, the times and how Intelligence places the amount — are defaults no doc speaks
to. With these figures an F God's Wish is at its top from an Intelligence of 10, so it's
the potion a second True lifts a rank most easily. The original's "At a rest area, the
Alchemist can brew from what the party has gathered" stays as the longer-term design; it
isn't built. The defaults most likely to matter are proposed as questions in "Questions on
making potions".

## Change: Questions on making potions

> Proposed 2026-12-23 · for review

**Where:** `## Open Questions`, which now reads "None."

**Now says:**

```
None.
```

**Proposed:**

```
- Is a potion's rank the rank of the herb that went into it, or does the Alchemist's tier
  set it, the way a crafter's tier sets a piece's class? The default is the herb's.
- How long does a potion take to make, and can the Alchemist make more than one at a time?
  The default is minutes at a low rank, longer at a higher one, and one at a time.
- What happens to a potion being made when its Alchemist leaves on a dive or a mission, is
  dismissed or dies, or when the player assigns another?
- Does a potion made from a higher-rank herb cost more gold?
```

**Why:** All four have a default for now, in "The Alchemist makes potions at home from
gold and herb, for now": a potion being made stands still while its Alchemist is away or
the station is empty and carries on with the next one to work it, and a higher-rank herb
costs no more gold. None of the docs settles them. The pending changes to this list above
are unchanged; these go at the end of the list, after them.

## Change: The Blacksmith makes weapons at home from gold and ore, for now

> Proposed 2026-12-23 · for review

**Where:** `## The Blacksmith`, last paragraph (new paragraphs after it)

**Now says:**

```
The quality of the weapons the Blacksmith makes follows its tier — a grandmaster makes
better weapons than an apprentice.
```

**Proposed:**

```
The quality of the weapons the Blacksmith makes follows its tier — a grandmaster makes
better weapons than an apprentice.

For now the Blacksmith makes weapons at home only. The blacksmith forge on the guild
hall's map opens the Smithing page, where the player picks one of the six weapon kinds and
a rank of ore, and it's made from gold and ore out of the guild's stores. The Blacksmith
makes weapons only; armour stays the Armourer's. The shop sells weapons too, as it did.

Each of the six kinds has a recipe of its own: which ore it takes, how many, and how much
gold. For now there is one kind of ore and all six recipes are the same, placeholders to
be balanced later: 2 ore whatever its rank, and 40 gold for F ore, the gold doubling with
each rank as the shop's prices do. The ore that goes into a weapon is all of one rank. The
class and quality it comes out at are covered in the Equipment doc.

For now the Blacksmith works the forge by the same rules the Alchemist works its station:
one assigned Blacksmith, who can be picked while away but works only at home; one weapon
at a time, paid for when it starts, with no cancelling; and only time with an assigned
Blacksmith at home counting, so the weapon stands still the rest of the time and keeps its
progress. If the assigned Blacksmith is dismissed or dies, the station is left empty. A
weapon takes 5 minutes from F ore, doubling at each rank, both placeholders, and carries
on while the game is closed. It goes into the guild's stores by itself when it's done, at
full Durability, and from then on it's a weapon like any other. The forge and the
Alchemist's station run at the same time, and neither holds up the other.

For now a Blacksmith on a dive fights as a specialist and adds nothing else, with no
repairs in the field. Repairs at the guild hall need no Blacksmith.
```

**Why:** The user, 2026-12-23: "I do want to create an alchemist page and a smithing
page", with one herb and one ore for now. A recipe for each weapon, kept in the game's
tuning file, is the user's too: "do this in a way that herbs could be different and the
gold amounts could be different and the herb amount can be different but for now just set
them all to the same value". So is the shop still selling weapons: "Right now just leave
the shop alone ... Just let it stay as it is as we pull out these other pieces".

The rest are going-ahead defaults, not yet the user's word and cheap to change. 40 gold is
set against the shop, which pays 30 to 40 gold for an F weapon and charges 60 to 80: a
cheaper recipe would let the player make weapons and sell them at a profit forever, and at
40 making one is still cheaper than buying it. The gold doubles with the ore's rank for
the same reason, where a potion's, which can't be sold, stays the same. The station's
rules are in "The Alchemist makes potions at home from gold and herb, for now", and follow
Core Concept's `## The Barracks and the Stations`, where this station is called the
smithy. The time follows Equipment's `## Where Gear Comes From`: "a low-class piece takes
minutes, a high-class one takes hours". The original's field repair stays as the
longer-term design; it isn't built. The defaults most likely to matter are proposed as
questions in "Questions on making weapons".

## Change: Questions on making weapons

> Proposed 2026-12-23 · for review

**Where:** `## Open Questions`, which now reads "None."

**Now says:**

```
None.
```

**Proposed:**

```
- How much gold and ore does a weapon take, and how long does it take to make? The default
  is 2 ore, 40 gold and 5 minutes from F ore, the gold and the time doubling at each rank.
- Is a weapon's class the rank of the ore that went into it, or does the Blacksmith's tier
  set it? The default is the ore's rank, up to the class the tier makes at.
```

**Why:** Both have a default for now, in "The Blacksmith makes weapons at home from gold
and ore, for now" and Equipment's change "A made weapon's class is its ore's rank, up to
its Blacksmith's tier, for now". None of the docs settles them. The pending changes to
this list above are unchanged; these go at the end of the list, after them.
