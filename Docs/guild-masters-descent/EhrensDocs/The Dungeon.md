# The Dungeon — proposed changes

> **Status:** Change notes against `The Dungeon.md`, for its owner to review. The original
> is not edited.

## Change: A guild starts off with a single F-rank dungeon

> Proposed 2026-11-11 · for review

**Where:** `## Finding Dungeons`, first paragraph

**Now says:**

```
Dungeons are found through the mission board. The missions that find a dungeon are the
challenge the player works against.
```

**Proposed:**

```
A guild starts off with a single F-rank dungeon. Every other dungeon is found through the
mission board. The missions that find a dungeon are the challenge the player works
against.
```

**Why:** Answered: a guild starts off with a single F-rank dungeon. "Dungeons are found
through the mission board" said every dungeon is found, and the starting one isn't.

## Change: For now a dive drops ore, herb and healing potions, and gear on set floors

> Proposed 2026-11-25 · for review

**Where:** `## The Dungeon`, the paragraph beginning "Dungeon diving yields materials or items"

**Now says:**

```
Dungeon diving yields materials or items, and the floor itself pays gold. A dive can also
drop a weapon or a piece of armour on certain floors.
```

**Proposed:**

```
Dungeon diving yields materials or items, and the floor itself pays gold. A dive can also
drop a weapon or a piece of armour on certain floors. For now the materials and items are
ore, herb and the healing potion. When a floor is cleared, each enemy on it has its own
one-in-four chance to drop something: half the time one healing potion, F rank whatever
the dungeon's rank, the same as a bought one, and otherwise one ore or one herb, at even
odds. The loot drops with the
floor's gold, and only once every battle on the floor is won, so a floor the party leaves
early drops nothing, and neither does a rest area. A floor's drops are rolled again each
time it is cleared, from the dive's own saved rolls, so saving and loading can't roll them
a second time. Each unit of ore or herb records the rank of the dungeon it came from.

Each unit of loot takes one slot. Until the dive ends the loot is the party's as a whole,
never one member's: nothing limits what the party gathers on the way down, and a potion
that drops can't be drunk on the dive it dropped on. The room is counted once, as the
dive ends — the slots of the members still alive, a Porter's extra ones too, the potions
for now taking none of it — and a fallen member's gear takes its share first, then any
weapon or armour the dive found. The loot fills what's left in this order, and the rest
is lost: healing potions, then ore, then herb, and within a kind a higher rank before a
lower one. Going home at a rest area brings everything that fits. Turning back between
rest areas, a stand-off included, loses the loot found since the last rest area, and the
rest comes home if it fits. A party with no one left alive brings nothing out. What comes
home goes into the guild's stores: ore and herb counted by kind and rank, and a dropped
potion with the bought ones.
```

**Why:** The game is built this way. The paragraph and the list after it name materials,
items and dropped gear as what a dive yields, but not which materials and items there
are, when they drop, or how they're carried. Ore and herb are the original's two
materials, and one enemy in four, the same for every rank and floor, is its drop rate.
Losing what was found since the last rest area on turning back is the original's
"Retreating always costs the loot gathered since the last safe floor". Half the drops
being an item is the user's placeholder for the original's open question on how often a
drop is one rather than the other. The rest are defaults the build chose, not yet the
user's word: counting the room as the dive ends, with the potions taking none of it, is asked in "Questions on carrying", a
found piece coming home before loot in "Questions on gear finds", and the others in
"Questions on loot". How a dropped weapon or armour piece is found and carried is the
next change, "How a dive finds a weapon or armour piece, for now".

## Change: How a dive finds a weapon or armour piece, for now

> Proposed 2026-11-25 · for review

**Where:** `## The Dungeon`, the list after the paragraph beginning "Dungeon diving yields
materials or items", its last two bullets (new paragraphs after the list)

**Now says:**

```
- A weapon or a piece of armour drops on the last fighting floor before each rest area,
  and on the dungeon's last floor.
- A drop the party has no room for is lost, the same way a dead member's gear is lost
  when there's no capacity left for it.
```

**Proposed:**

```
- A weapon or a piece of armour drops on the last fighting floor before each rest area,
  and on the dungeon's last floor.
- A drop the party has no room for is lost, the same way a dead member's gear is lost
  when there's no capacity left for it.

For now one piece drops on each of those floors, however deep, and a floor that is both
drops one. A rest area is never fought, so it drops nothing, even as the dungeon's last
floor: the starting dungeon, ten floors with rest areas on 5 and 10, drops a piece on
floors 4 and 9. The piece drops with the floor's gold and loot, and only once every
battle on the floor is won. A floor cleared again on a later dive drops a piece again,
from the dive's own saved rolls, so saving and loading can't roll it a second time, and
a piece keeps the figures it dropped with.

The piece is a weapon or an armour piece at even odds. A weapon is one of the six combat
types' weapons, and an armour piece one of the six armour types that aren't shields —
Robes, Chainmail, Platemail, Rags, Leather armour and Boots — each at even odds. A piece
is never a Shield, a Tower shield or an accessory. Its class and how it's rolled are in
Equipment's change "For now a mission yields only gold, and a dropped piece is the
dungeon's rank".

Until the dive ends a dropped piece is the party's as a whole, like the loot: it isn't in
the stores and can't be put on. It takes one slot. As the dive ends, the room the fallen
members' gear leaves goes to the dropped pieces next, the deepest first, and the loot
gets what's left. Nothing can be thrown away to make room, so a piece that doesn't fit
is lost. Going home at a rest area brings every piece that fits; turning back between
rest areas, a stand-off included, loses the pieces found since the last rest area, and
the rest come home if they fit. A party with no one left alive brings none out. A piece
that comes home goes into the guild's stores, held by no one.

The victory list after the floor shows the piece with the gold and loot. When a dive
found a piece, the panel at the end of the dive adds one row, "Gear home", giving the
pieces brought home of those found, such as "1 of 2", and nothing more. It is one row,
not two, because the dive screen's left column is a fixed height: a fifth row squeezes
the message under it until a two-line message overflows, so the panel stays at four
rows.
```

**Why:** The game is built this way. The original says where a weapon or a piece of
armour drops and that a drop with no room is lost, but not how many pieces drop, which
it is, whose kind, how it's carried home or what it comes before. Two of these are its
own open questions — how many pieces drop there, and whether a full party can throw
something away to make room for a find — and the game goes ahead with one piece, and no
throwing away. The rest are defaults the build chose, not yet the user's word: a weapon
or armour at even odds and never a shield or an accessory, a weapon of any of the six
types and armour of the six armour types that aren't shields, the pieces coming home
after the fallen gear and before the loot with the deepest first, and a floor cleared
again dropping again. They're proposed as questions in "Questions on gear finds".

## Change: How a floor's gold count is drawn, for now

> Proposed 2026-11-25 · for review

**Where:** `## The Dungeon`, the list after the paragraph beginning "Dungeon diving yields
materials or items", the bullet beginning "Gold comes by the floor"

**Now says:**

```
- Gold comes by the floor rather than by the enemy. A floor pays a count drawn from its
  enemy count less two up to its enemy count, and each one in that count is worth 1 gold
  in an F-rank dungeon, doubling each rank — a floor of fifteen enemies pays 13 to 15
  gold.
```

**Proposed:**

```
- Gold comes by the floor rather than by the enemy. A floor pays a count drawn from its
  enemy count less two up to its enemy count, and each one in that count is worth 1 gold
  in an F-rank dungeon, doubling each rank — a floor of fifteen enemies pays 13 to 15
  gold. For now every whole number in that range is as likely as any other, and the
  range never starts below 0, so a floor of one enemy pays 0 or 1 gold and a floor of
  two pays 0 to 2. A floor's gold is drawn again each time it is cleared, from the
  dive's own saved rolls, the same as its loot, so saving and loading can't draw it a
  second time.
```

**Why:** The game is built this way. The original gives the range and what each one in
the count is worth, but not the odds inside the range, what a floor of fewer than two
enemies pays, or whether a floor cleared again on a later dive draws its gold again or
keeps a figure fixed when the dungeon is made, as its monsters are. All three are
defaults the build chose, not yet the user's word, and are proposed as questions in
"Questions on dungeon gold and fees".

## Change: A floor is a series of battles that scrolls right into the next

> Proposed 2026-11-11 · for review

**Where:** `## The Dungeon`, second paragraph, its first sentence (the paragraph beginning
"Each floor has 1–3 battles.")

**Now says:**

```
Each floor has 1–3 battles.
```

**Proposed:**

```
Each floor is a series of battles, 1–3 of them. At the end of a battle the screen scrolls
right into the next battle, with no result screen and nothing to click in between: a
floor's battles play straight through, back to back. How many a floor has is rolled for
each fighting floor when the dungeon is created, 1, 2 or 3 at equal odds, the starting
dungeon too. After the last one comes victory, dropping loot: the floor's gold drops as
one lump at the end of the floor, and only once every battle on that floor is won — if a
floor has 3 battles, the party needs to beat all 3.
```

**Why:** Answered: each floor is a series of battles, and at the end of a battle the
screen scrolls right into the next one, then victory, dropping loot. Answered too: loot
at the end of the floor — if 3 battles on that floor then they need to beat all 3. "Each
floor has 1–3 battles" gave the count but not how one battle leads into the next, or
where the loot drops. The original's 1–3 holds for the starting dungeon too, since the
new docs win where they and an earlier answer disagree; the equal odds are a default the
build chose, not yet the user's word. What the board's floor layout shows, whether a
party picks a route, and what makes a boss floor are not settled by this. The rest of the
paragraph, on rest areas and retreating, is the next change. Answered 2026-11-14, too: "you enter a level and the
level should go through" — a floor's battles play back to back, with no screen after
each one showing what was gained and waiting for a click on Continue.

## Change: A party can turn back anywhere, and gold takes no slots for now

> Proposed 2026-11-11 · for review

**Where:** `## The Dungeon`, second paragraph, from "Every 5th floor is a safe rest area" to
the end of the paragraph

**Now says:**

```
Every 5th floor is a safe rest area, where every member gets back fifteen per cent
instead of the five, not both, and the player may choose to return to the top and exit
the dungeon. The Cook adds to both figures, covered in the Specialists doc. Retreating
always costs the loot gathered since the last safe floor — any party member can carry
some of it, so how much is lost depends on who came along.
```

**Proposed:**

```
Every 5th floor is a safe rest area, where every member gets back fifteen per cent
instead of the five, not both, and the player may choose to return to the top and exit
the dungeon. The Cook adds to both figures, covered in the Specialists doc. The party can
turn back anywhere, not only at a rest area — but leaving between rest areas loses the
gold and loot found since the last rest area. "Anywhere" includes the middle of a battle: a
Retreat button is there all through a floor's battles, and the party can leave with it at
any moment. For now a battle that ends in a stand-off counts as the party turning back
there.

For now gold takes no slots, so carrying capacity never limits the gold a party brings
out, and who came along doesn't change how much: leaving between rest areas loses the
gold found since the last one, and no other gold is left behind. Only the living carry,
so a party with no one left alive brings nothing out, and a dead member's gear comes home
only into the slots the living have free.
```

**Why:** Answered: yes, turn back anywhere, losing the gold found since the last rest
area. The original names the rest area as where the player may exit, and its retreat
sentence only implies leaving elsewhere; this says so outright. "Any party member can
carry some of it, so how much is lost depends on who came along" no longer holds:
turning back between rest areas loses all the gold found since the last rest area
whoever came along. The original's paragraph on capacity, after this one, counts it in
slots and has a healing potion and an item of loot take one each, but doesn't say
whether gold takes any; for now it takes none, so capacity never limits the gold a party
brings out. How a dead member's gear counts against it is in Equipment's change "A dead
member's gear takes a slot a piece, for now", which keeps the original's rule that the
gear comes back only if there's room left. The second paragraph has a default for now on
gold, and the first has a default on stand-offs; each is proposed as a
question for `## Open Questions`. Answered 2026-11-14: the party can retreat at any time, the middle
of a battle included — "you can holler a retreat sign that will take them out". Which
gold a retreat keeps is proposed as a question in "A question on what gold a retreat
keeps".

## Change: How a heal in the dive lands, for now

> Proposed 2026-11-13 · for review

**Where:** `## The Dungeon`, second paragraph, its second sentence (beginning "Between
floors"), with new sentences after it

**Now says:**

```
Between floors, every member gets back five per cent of their maximum health, and nothing
comes back between the battles on a single floor.
```

**Proposed:**

```
Between floors, every member gets back five per cent of their maximum health, and nothing
comes back between the battles on a single floor. Clearing the floor before a rest area
gives the fifteen alone, and pushing on from the rest area to the next floor gives
nothing, so floors 4 → 5 → 6 give one fifteen per cent and no five. For now a heal is a
share of the maximum health a member has once the floor's last battle has shared its
experience, so a level-up on that floor counts. Everything that lands on a member at once
— the party's share and every Cook's — is added up first and turned into health once, and
a fraction of a point rounds up, so every living member gets at least one point back. A
heal never takes anyone past their maximum.
```

**Why:** Answered 2026-11-13: "OK, then just the 15%", which the original now says too.
Clearing the floor before a rest area, and pushing on past it, follow from that; the rest
of the paragraph is how the dive is built. Nothing said which maximum a heal is a share of
when a member levels up on the floor just cleared, whether the party's share and a Cook's
are rounded together or one at a time, or which way a fraction of a point rounds. Those
three are proposed as questions for `## Open Questions`.

## Change: The dungeon's enemies are monsters

> Proposed 2026-11-11 · for review

**Where:** `## The Dungeon`, first paragraph (new paragraphs after it)

**Now says:**

```
Dungeon diving is the main gameplay. Death in the dungeon is permanent — there is no way
to bring a dead member back. The risk is inherent in the choice: send someone you know
will survive, or send a team and see who comes back.
```

**Proposed:**

```
Dungeon diving is the main gameplay. Death in the dungeon is permanent — there is no way
to bring a dead member back. The risk is inherent in the choice: send someone you know
will survive, or send a team and see who comes back.

The dungeon's enemies are monsters. For now the monsters might be limited to just the
Archer's animations; anything a monster has no art for is a bright yellow shape with its
name written on it.

A monster is given a rank and a level like a member is, and uses the same stat rules. For
now every monster in a dungeon is the dungeon's own rank — F, as the guild's starting
dungeon is, and there's no grade below F — and level 1.
```

**Why:** Answered: the enemies are monsters, but for now we might be limited to just the
archer animations. The yellow-shape clause is the
project's standing rule for missing art. A monster's rank follows Combat's `## Enemies`:
an enemy is the dungeon's rank or one grade below it. The first paragraph is unchanged.

## Change: How a monster's gear is rolled and paid for, for now

> Proposed 2026-11-25 · for review

**Where:** `## The Dungeon`, the two paragraphs beginning "The chance an enemy carries a
weapon or wears armour rises with the floor" (new paragraphs after them)

**Now says:**

```
The chance an enemy carries a weapon or wears armour rises with the floor. A weapon's
chance is 1 to 3 per cent on the first floor and rises 5 to 7 points a floor; armour's
chance starts on floor 11 at 3 to 5 per cent and rises at the same rate a floor. A
weapon is therefore always the likelier of the two.

An enemy's cost is its stat points plus what its gear is worth, a piece being worth
the middle of its rolled range — so arming an enemy means fewer of them on the floor.
```

**Proposed:**

```
The chance an enemy carries a weapon or wears armour rises with the floor. A weapon's
chance is 1 to 3 per cent on the first floor and rises 5 to 7 points a floor; armour's
chance starts on floor 11 at 3 to 5 per cent and rises at the same rate a floor. A
weapon is therefore always the likelier of the two.

An enemy's cost is its stat points plus what its gear is worth, a piece being worth
the middle of its rolled range — so arming an enemy means fewer of them on the floor.

For now each dungeon rolls its own three figures once, when it's created, each a whole
number at even odds: the weapon's chance on the first floor, 1 to 3 per cent; the rise,
5 to 7 points a floor, the same for both; and armour's chance on floor 11, 3 to 5 per
cent. Every floor counts toward the rise, rest areas included — so with a start of 2 and
a rise of 6, a weapon's chance is 32 per cent on floor 6 — and a chance of 100 or more
means always. Each monster rolls its weapon chance and its armour chance for itself, one
apart from the other. The starting dungeon is 10 floors deep, so its monsters carry
weapons only.

A monster's weapon is its type's weapon kind, as a member's is. Its armour is one piece,
for now the one armour type its combat type wears: Chainmail for a Fighter, Rags for a
Brute, Platemail for a Tank, Leather armour for an Archer or a Rogue, and Robes for a
Mage. A monster never carries a Shield, a Tower shield or an accessory. For now a piece
is the class of the monster's own rank, and its range and durability are rolled from the
same bands, the same way, as any member's piece, starting at full durability. Deeper
floors give better gear:
once rolled, the piece's range slides toward the top of its band, keeping its width — not
at all on the dungeon's first fighting floor, all the way to the top on its deepest, and
evenly between, counting fighting floors only and rounding down to a whole figure. The
slide stays inside the class's band, so F gear never outclasses F. Durability doesn't
slide.

A piece's worth is the middle of its range after the slide, an exact half rounding up:
an axe of 9–13 is worth 11, and a knife of 4–7 is worth 6.

In a fight a monster's gear adds, wears and breaks exactly as a member's does. For now
the wear lasts that battle only, the same as a monster's health: every battle starts from
the pieces as the dungeon made them, so a floor fought again on a later dive meets the
same gear, unworn. A monster's gear is its own and never the guild's — it never goes into
the stores.
```

**Why:** The game is built this way. The original gives each chance's range, the rise
and what a piece is worth, but not whether the figures are rolled once a dungeon or
afresh, whether rest areas count toward the rise, whether a monster's two chances are
rolled together, what class a monster's piece is, how "the better the equipment those
enemies carry" in Combat's `## Enemies` works, which way a half rounds, or what happens
to a monster's gear after a battle. Battle Test's Test Dungeon table has a weapon at 32
per cent on floor 6, which counts the rest area on 5, and says "any gear an enemy has is
of its own type's kind". Every "for now" here is a default the build chose, not yet the
user's word, and changing one reaches only dungeons made after it: a dungeon already made
keeps its monsters and their gear. For the owner to reconcile: Battle Test's `## The
Enemy Team` has its armour and the Fighter's sword at 10 durability, "matching the player
team's own rolls", but `## The Player's Team` has every piece at the top of its
durability band — 120 for every armour, 160 for the two-handed sword — and a monster's
piece here starts at full durability, as a member's does.

## Change: How a floor's power becomes its enemies, for now

> Proposed 2026-11-24 · for review

**Where:** `## The Dungeon`, the paragraph beginning "An enemy's share becomes its stats in
a fixed shape" (new paragraphs after it)

**Now says:**

```
An enemy's share becomes its stats in a fixed shape. The points are spread down the
ordering its type's stat weighting gives, in the ratio 8 : 7 : 6 : 5 : 4 — so a
30-point enemy comes out at 8 in its type's leading stat, then 7, 6, 5 and 4. The
weightings are in the Guild Members doc.
```

**Proposed:**

```
An enemy's share becomes its stats in a fixed shape. The points are spread down the
ordering its type's stat weighting gives, in the ratio 8 : 7 : 6 : 5 : 4 — so a
30-point enemy comes out at 8 in its type's leading stat, then 7, 6, 5 and 4. The
weightings are in the Guild Members doc.

For now the starting dungeon is 10 floors deep, with rest areas on 5 and 10, rather than
rolled from the F band. "Climbing evenly" is the same ratio from each fighting floor to
the next, counting fighting floors only, and an enemy's scaled cost falls the same way,
from its baseline on the first fighting floor to a third of it on the deepest. So the
starting dungeon runs from 100 power on floor 1 to 300 on floor 9, and from 30 points an
enemy down to 10.

Each battle makes one roll for the cost, from half to twice the scaled figure at even
odds. Its enemy count is its share divided by the rolled cost, rounded down, then held
between 1 and 15. Every enemy in a battle has the same stat points: the share divided by
the count, rounded to the nearest whole point, an exact half rounding up. That is the
only rounding — neither the floor's power nor the share is rounded first — so a battle
can spend a little more or a little less than its share. The same rule covers both
edges: past 15, the share divided by 15 raises every enemy's points, and a share smaller
than one rolled cost fields a single enemy holding the whole share.

For now a battle with gear in it is filled one enemy at a time. Enemies are drawn up to
15, each costing the rolled cost plus the worth of whatever gear it rolled, and one is
kept if it's the first, or if the kept enemies' costs, its own included, come to no more
than the share — landing exactly on the share is kept, armed or not. The first that
doesn't fit is let go and no more are drawn. With no one armed, that is exactly the count
above. The kept enemies still all have the same stat points: the share less the worth of
all their gear, divided by the count and rounded the same way, never below 5. So a share
of 100 at a rolled cost of 30, with the first enemy carrying an axe worth 11, fields two
enemies, each on 45 stat points, costing 56 and 45.

An enemy's cost is its stat points plus its gear's worth, and both are kept as figures of
their own: the cost is never worked back out from the stats, nor the stat points from the
cost less the worth. An unarmed enemy's cost is its stat points. For now the stats are
rounded so they add up to the enemy's stat points: each stat's exact share is rounded
down, and the points left over go one at a time to the stats with the largest fractions,
the stat earlier in the ordering winning a tie. An F enemy never has fewer than 5 stat
points, so no stat is below 1, and a 30-point enemy has exactly its type's starting
stats.

For now there's no enemy-type ladder: every floor draws each monster's type from all six
combat types.
```

**Why:** The game is built this way. The original gives the power, the shares, the
baseline, the roll and the 8 : 7 : 6 : 5 : 4 shape, but not the curve "climbing evenly"
means, how the count and the points round, how the ratio lands on whole stats, or how a
battle is filled once its enemies carry gear; Battle Test's Test Dungeon table, rolled
from these rules, shows the equal ratio. The starting dungeon's depth, the even odds,
rounding the count down and having no type ladder yet are defaults the build chose, and
so are filling a battle with gear in it one enemy at a time and its enemies sharing the
stat points the gear leaves, never below 5 — the original's "arming an enemy means fewer
of them on the floor" is what that keeps. How the stats round, and which way an exact
half goes, are waiting on the user's word, and are proposed as questions in "Questions on
the floor power budget". For the owner to reconcile: Battle Test's `## What This Is For`
says "The largest single battle an F-rank dungeon produces is 150 points", but these
rules give 300 when the deepest fighting floor rolls one battle; and Combat's `## Open
Questions` still asks whether the enemies keep coming once the grid of fifteen fills,
though this doc caps a battle at fifteen.

## Change: A floor's monsters are the same every dive, for now

> Proposed 2026-11-12 · for review

**Where:** `## The Dungeon Board`, second paragraph

**Now says:**

```
A newly claimed dungeon starts near-blank. The enemy types and the floor layout appear
as the party reaches each floor.
```

**Proposed:**

```
A newly claimed dungeon starts near-blank. The enemy types and the floor layout appear
as the party reaches each floor.

For now a floor's monsters are the same on every dive: how many battles the floor has,
which monsters, their levels, their points, their gear and where they stand are set
once, when the dungeon is created, and a dungeon from an older save keeps the monsters it
was made with. Each monster stands on a node of its own, drawn at random. A floor counts
as reached once the party starts its first battle there, or arrives there if it's a rest
area.
```

**Why:** The dive is built this way. "Appear as the party reaches each floor" reads as a
floor's enemies being fixed, but nothing said so outright, or what counts as reaching a
floor for the deepest floor reached. Both are proposed as questions for
`## Open Questions`. Nothing said where a monster stands on its grid either; Combat's
`## Formation` says only that enemies use the same style of grid.

## Change: Where a party re-enters, for now

> Proposed 2026-11-12 · for review

**Where:** `## Entering the Dungeon`, the paragraph beginning "The player re-enters at the
last rest area reached" (its first sentence reworded, and new paragraphs after it)

**Now says:**

```
The player re-enters at the last rest area reached, and must pay the entry fee again plus
a teleportation fee, reckoned from the floor being returned to: 1 gold a floor in an
F-rank dungeon, rising 1 a rank. This stops the player exploring five floors, returning,
and rearranging the party with no penalty.
```

**Proposed:**

```
The player re-enters at any rest area reached so far, and must pay the entry fee again plus
a teleportation fee, reckoned from the floor being returned to: 1 gold a floor in an
F-rank dungeon, rising 1 a rank. This stops the player exploring five floors, returning,
and rearranging the party with no penalty.

When a dive starts, the player picks where: floor 1, or any rest area reached so far in
that dungeon — every rest area no deeper than the deepest floor reached. A later dive
that gets less far takes none of them away. For now any party can re-enter, not only the
one that got there, and its first battle is on the floor after the rest area. There's no
re-entering at a rest area with no floor past it.

For now the teleport fee is the rest area's own floor times the gold a floor, and it's
the gold a floor that rises 1 a rank: 1 at F, 2 at E, and on up to 9 at SSS. So
re-entering an F-rank dungeon at floor 5 costs 5 gold on top of the entry fee, and an
E-rank one at floor 5 costs 10.

For now, once a party is in, the guild hall can't be reached until the dive ends — no
hiring, shopping or changing gear partway through a dive and then carrying on with it.
```

**Why:** Where a dive can start is the user's word, 2026-12-03, asked whether it's floor
1 or the last rest area reached, or every rest area reached so far: "offer every rest
area". The rest is how the dive is built. Nothing said whether the player can leave a
dive for the guild hall and come back to it, so that's proposed as a question for
`## Open Questions`. The teleport fee's "1 gold a floor in an
F-rank dungeon, rising 1 a rank" reads two ways too — the gold a floor rising 1 a rank,
or the whole fee — and doesn't say whether the floor returned to is the rest area's own
or the first one fought after it. Both are defaults the build chose, not yet the user's
word, proposed as questions in "Questions on dungeon gold and fees".

## Change: Healing potions are packed at the start of a raid and come back at its end, for now

> Proposed 2026-11-18 · for review

**Where:** `## Entering the Dungeon`, last paragraph (new paragraphs after it)

**Now says:**

```
Potions take up the party's carrying capacity, and they're added to it at the start of
the raid.
```

**Proposed:**

```
Potions take up the party's carrying capacity, and they're added to it at the start of
the raid.

A raid starts when a party goes into a dive, re-enters one at a rest area, or plays a
mission as a battle. A mission that's sent packs nothing, and a raid that's refused packs
nothing and changes nothing. No member holds a potion, on a raid or off it: a raid's
potions are one pile that belongs to the party as a whole, a count of each kind at each
rank, and every potion waits in the stores until a raid packs it.

For a dive, the player chooses how many of each kind at each rank the party packs while
planning it, and going in or re-entering packs exactly that pile from the stores;
healing potions short of the plan go in with what the stores hold. The pile never holds
more of a kind at a rank than the stores do. The pile holds at most 1 potion for each
member of the party, plus 10 for each Porter in it, whatever the Porter's tier, every
kind and rank counted and no limit on
any one member, and a dive asked to pack more is refused before anything is spent. For
now each member adds one healing potion to the pile as they're picked, while the stores
have one left and the pile has room, and taking a member off never changes the pile.
When the pile is over the party's limit, after a member or a Porter is taken off,
planning shows a warning, "<n> picked, can carry <m>", on the Potions control and in the
Potions pop-up; the count can be lowered but not raised, and the party can't go in until
the pile fits. Nothing is ever removed from the pile for the player. The counts are
never saved: leaving the board drops them. A played mission has no planning
step, so for now its start packs a pile of its own, one healing potion for each member
sent for as long as the stores last.

Any living member of the party can drink from the pile while it holds a healing potion.
When the raid ends, every potion left undrunk goes back to the stores, and one drunk
stays gone. If the whole party falls on a dive, the pile is lost.
```

**Why:** The user, 2026-12-03: "One shared pile no longer slotted item." — so a raid's
potions are one pile for the party, and no member holds one. The game is built this way.
The original says potions take capacity and are added at the start of the raid, but not
which raids, how many are packed, or where the undrunk ones go. Its "the choice is how
many potions to pay for in treasure" is why the player picks the count for a dive. The
pile's limit is the user's, 2026-12-04: "I think 5 per member is to much. Maybe 1 per
member where the porter gives a large advantage with +10 potions or something like
that." The pile is never cut for the player, because of the user, 2026-12-04: "If the
selected potions is over the limit of what the team can carry, then flag a warning on
the potions showing they have more potions selected than they can carry. We can't just
remove potions because later versions add more potions." Every "for now" here is a
default the build chose, not yet the user's word: what a played mission packs is
proposed as a question in "Questions on carrying"; whether an undrunk potion goes back to
the stores is already asked in Equipment's change "Questions on shields and potions". The pile
taking none of the room counted at the dive's end, in "For now a dive drops ore, herb
and healing potions, and gear on set floors", departs from the original's
`## The Dungeon`, "A potion takes 1 slot, and so does an item of loot — they cost the
same, because if loot were free a party would simply fill every slot with potions", so
it stays a question. Each member adding one as they're picked, and the counts not being
saved, are cheap to change.

## Change: Buff potions are packed for a dive and come back at its end, for now

> Proposed 2026-11-25 · for review

**Where:** `## Entering the Dungeon`, last paragraph (new paragraphs after it, after the
ones "Healing potions are packed at the start of a raid and come back at its end, for now"
adds)

**Now says:**

```
Potions take up the party's carrying capacity, and they're added to it at the start of
the raid.
```

**Proposed:**

```
Potions take up the party's carrying capacity, and they're added to it at the start of
the raid.

Buff potions go in the raid's pile with the healing ones, and count as potions wherever
the pile is counted, its limit included. For a dive, the player chooses how many of each
buff kind at each rank the party packs while planning it, and going in or re-entering
packs exactly those from the stores. Every kind starts at none. The pile never holds
more of a kind at a rank than the stores hold of it, and a dive whose plan asks for more
of a buff kind at a rank than the stores now hold is refused before anything is spent.
While choosing, the player sees how many of each kind at each rank the stores hold and
how many the party has packed out of its limit.
For now a played mission packs no buffs, and no buff drops as loot on a dive.

When the raid ends, every buff left unused goes back to the stores, and one used stays
gone. If the whole party falls on a dive, every buff packed for it is lost.
```

**Why:** The game is built this way, carrying buffs in the same pile as healing potions,
the user's "One shared pile no longer slotted item." (2026-12-03).
The original's "A potion takes 1 slot" doesn't say whether a buff counts as one, and
nothing says how buffs are packed or where the unused ones go. A played mission packing
none, and no buff dropping as loot, are defaults the build chose, not yet the user's word,
proposed as questions in "Questions on buff potions in the dive". Each kind starting at
none is cheap to change.

## Change: A question on what gold a retreat keeps

> Proposed 2026-11-14 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- When a party retreats partway through a floor, does it lose only that floor's gold and
  carry on with the gold it had before the floor, or all the gold found since the last
  rest area?
```

**Why:** The user, 2026-11-14: "they won't gain any of that gold for that level. You
should still continue with the gold they had. Before the level." The change "A party can
turn back anywhere, and gold takes no slots for now" has a retreat between rest areas
lose all the gold found since the last rest area, and the two may not agree.

## Change: Questions on the dive's defaults

> Proposed 2026-11-12 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- What does a battle that ends in a stand-off do to the dive?
- Does gold take up slots, or does it ride free, with slots holding only potions and
  items of loot?
- How does a dead member's gear count against the party's carrying capacity, now counted
  in slots?
- When a member dies in the dungeon and the survivors don't have room for all of their
  gear, which pieces get left behind?
- Is the room for a dead member's gear counted when the dive ends, or when the member
  falls?
- After a dive where some of a fallen member's gear was left in the dungeon, should the
  end-of-dive screen say which pieces were lost?
- Is a floor's set of monsters the same every dive, or new each time?
- When does a floor count as reached, for the deepest floor reached?
- While a dive is in progress, can the player leave it for the guild hall — hire, shop,
  change gear — and come back to it?
- If a dungeon is deeper than its last rest area, what happens when the bottom floor is
  cleared?
```

**Why:** The dive is built with a default for now on each of these but the last, in the
changes above and, for a dead member's gear, in Equipment's change "A dead member's gear
takes a slot a piece, for now": one slot a piece, pieces coming home in pick order,
weapon then what is in the accessory slots, the room counted as the dive ends, and no
change to the
end-of-dive screen. None of the docs settles them. The last is open because nothing
says; the starting dungeon's depth is set to end on a rest area, so it doesn't come up
yet. The pending "A question on what gold a retreat keeps" change to this list is
unchanged.

## Change: Questions on healing in the dive

> Proposed 2026-11-13 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- When a member levels up on the floor just cleared, is the heal between floors a share of
  their maximum health before the level-up or after it?
- When the party's heal and a Cook's land on a member at the same moment, are they added
  up and rounded once, or rounded one at a time?
- Which way does a heal's fraction of a point round?
```

**Why:** The dive is built with a default for now on each of these, in "How a heal in the
dive lands, for now", and none of the docs settles them. The pending changes to this list
above are unchanged.

## Change: Questions on carrying

> Proposed 2026-11-18 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- Does a played mission pack healing potions into slots the way a dive does?
- Do potions and loot compete for slots during the dive, or only on the way out?
- When a member is taken off the party while it's planned, does the healing potion
  picking them added go back to the stores?
```

**Why:** Answered 2026-12-03: "One shared pile no longer slotted item." — the party
shares one pile, which settles whether each member drinks only from their own slots.
Answered 2026-12-04: "I think 5 per member is to much. Maybe 1 per member where the
porter gives a large advantage with +10 potions or something like that." — the pile
holds at most 1 potion for each member, plus 10 for each Porter, which settles how many
a party can pack. The game is built with a default for now on the rest, in "Healing
potions are packed at the start of a raid and come back at its end, for now": a played
mission, which has no planning step, packing one healing potion for each member sent
while the stores last, where a dive packs what the player chose; and a member taken off
giving one healing potion back. The question on potions and loot has a default too, in
"For now a dive drops ore, herb and healing potions, and gear on set floors": they never
compete, since loot takes room only on the way out, counted as the dive ends, and the
potions take none of it. The pending changes to this list above are unchanged.

## Change: Questions on loot

> Proposed 2026-11-25 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- When the free slots at the end of a dive can't hold both, which comes home first: the
  loot, or a fallen member's gear?
- What is "an item"? The Dungeon and Equipment say a dive yields "materials or items",
  but no doc names an item a dive drops.
- Does a unit of ore or herb carry a rank, from the dungeon it came from, or are all ore
  alike?
- Does "one enemy in four" mean each enemy rolls on its own, or that exactly a quarter of
  a floor's enemies drop?
- How often is a materials drop ore rather than herb, and how much is one drop?
- When the same floor is cleared on a later dive, are its drops rolled again, or fixed
  when the dungeon is made, as its monsters are?
- Can a healing potion that drops on a dive be drunk on that same dive?
- When the loot doesn't all fit on the way out, which is left behind?
```

**Why:** The dive is built with a default for now on each of these, in "For now a dive
drops ore, herb and healing potions, and gear on set floors": the gear first, the
healing potion, each unit recording its dungeon's rank, each enemy rolling on its own,
even odds and one unit a slot, drops rolled again each dive, a dropped potion not drunk
on its dive, and potions then ore then herb, a higher rank first. None of the docs
settles them. The pending changes to this list above are unchanged.

## Change: Questions on buff potions in the dive

> Proposed 2026-11-25 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- Does a played mission carry buff potions, and if so, how many of each, with no planning
  step to choose them?
- Can a buff potion drop as loot on a dive?
```

**Why:** The game is built with a default for now on both, in "Buff potions are packed for
a dive and come back at its end, for now": a played mission packs none, and no buff
drops. The pending changes to this list above are unchanged.

## Change: Questions on dungeon gold and fees

> Proposed 2026-11-25 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- A floor pays a count from its enemy count less two up to its enemy count. What does a
  floor of one or two enemies pay, where that would start below 0?
- Is every count in that range as likely as any other?
- When the same floor is cleared on a later dive, is its gold drawn again, or fixed when
  the dungeon is made, as its monsters are?
- In the teleport fee's "1 gold a floor in an F-rank dungeon, rising 1 a rank", is it the
  gold a floor that rises 1 a rank, or the whole fee?
- Is "the floor being returned to" the rest area's own floor, or the floor of the first
  battle after it?
```

**Why:** The game is built with a default for now on each of these, in "How a floor's
gold count is drawn, for now" and "Where a party re-enters, for now": the range never
starting below 0, even odds, the gold drawn again each time the floor is cleared, the
gold a floor rising 1 a rank, and the rest area's own floor. None of the docs settles
them. The pending changes to this list above are unchanged.

## Change: Questions on gear finds

> Proposed 2026-11-25 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- Is a dropped piece a weapon or an armour piece at even odds, or one more often than the
  other, and can it be a shield?
- Whose kind is a dropped piece — any of the six combat types, one of the floor's own
  monsters', or one of the party's, so it's gear the party can use?
- Is a dropped piece's class the dungeon's own rank, with a deeper floor giving a better
  piece inside that class, or does a deep enough floor drop a higher class?
- When the free slots at the end of a dive can't hold every dropped piece and the loot,
  which comes home first, and among dropped pieces, which one?
- When the same floor is cleared on a later dive, does it drop a piece again, or only
  once a dungeon?
```

**Why:** The game is built with a default for now on each of these, in "How a dive finds a
weapon or armour piece, for now" and Equipment's change "For now a mission yields only
gold, and a dropped piece is the dungeon's rank": even odds and never a shield, a weapon
of any of the six types and armour of any of the six armour types that aren't shields,
each at even odds, the dungeon's rank with the range sliding deeper down, the pieces
before the loot and the deepest first, and a piece again each time the floor is cleared.
None of the docs settles them. The original's own questions on how many pieces drop and
on throwing something away are unchanged. The pending changes to this list above are
unchanged.

## Change: The guild keeps three saved teams

> Proposed 2026-11-20 · for review

**Where:** `## The Dungeon Board`, the paragraph beginning "The dungeon board is also
where the player enters a dungeon" (its last words reworded, and a new paragraph after it)

**Now says:**

```
The dungeon board is also where the player enters a dungeon, and where they re-enter at
the last rest area reached.
```

**Proposed:**

```
The dungeon board is also where the player enters a dungeon, and where they re-enter at
any rest area reached so far.

The guild keeps three saved teams, Team 1, Team 2 and Team 3, saved with the guild. A
saved team is who goes and the spot each one stands on. While planning a party, the
player can pick a saved team, which fills the grid with its members on their saved spots
in place of whatever was planned, and the player edits from there. A team can be picked
only when every member in it is available — still in the guild, not injured and not out
on a mission; one that isn't shows but can't be picked. A party is saved into a team on
the second planning step, where it's arranged on the grid: the player can save it into
any of the three, over whatever it held, with the members picked on the spots they stand
on. A team is never saved during a dive. A saved team holds no potions, so picking it
adds one healing potion to the party's pile for each member, in saved order, as picking
anyone does.
```

**Why:** The user, 2026-11-18: "I also what a place where i can save team formations.
give me 3 slots to save 3 team formations. a fomratoin is available to select for a
dongeon if all members in that team are available. clicking the formation auto populates
those characters for the doungon dive." Where a team is saved, 2026-12-03: "The Dive
screen should not have the save formations it should be on the Arragned screen." No doc
has saved teams. What "available" means, and a saved team holding no potions, are
defaults the build chose, not yet the user's word, and cheap to change.

## Change: Questions on the floor power budget

> Proposed 2026-11-24 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- A drop the party has no room for is lost, which is the same rule a dead member's
  gear follows. Should a full party be able to throw something away to make room for
  a find instead?
```

**Proposed:**

```
- A drop the party has no room for is lost, which is the same rule a dead member's
  gear follows. Should a full party be able to throw something away to make room for
  a find instead?
- How does 8 : 7 : 6 : 5 : 4 round to whole stats?
- When an enemy's points (share ÷ count) come out at exactly a half, which way do they
  round?
```

**Why:** The game goes ahead with a default on both, in "How a floor's power becomes its
enemies, for now": stats that add up to the enemy's points with none below 1, and a half
rounding up. A half can only come up on the first and last fighting floors, where the
floor's power is a whole number. The pending changes to this list above are unchanged.

## Change: Soul gems drop one enemy in ten, past E rank

> Proposed 2026-12-09 · for review

**Where:** `## The Dungeon`, the list after the paragraph beginning "Dungeon diving
yields materials or items", its first bullet (a new bullet after it)

**Now says:**

```
- One enemy in four drops materials or an item.
```

**Proposed:**

```
- One enemy in four drops materials or an item.
- One enemy in ten drops a soul gem, in a dungeon past E rank — D rank and deeper. An
  F-rank or E-rank dungeon drops none at all. A gem drops when the floor is cleared,
  with the floor's gold and its loot, so a floor the party leaves early drops none and
  neither does a rest area. For now the gem roll is its own, separate from the
  one-in-four, so an enemy can drop a gem and materials both, or a gem and nothing
  else; and for now a drop is one gem, whatever the dungeon's rank and however deep the
  floor.
```

**Why:** The user, 2026-12-09: "soul gems should drop one in ten enemies in the dungeon
after rank E." The ladder runs F → E → D → C → B → A → S → SS → SSS (`Core Concept.md:26`),
so "after E" is D rank and deeper, and the two shallowest dungeon ranks drop no gems. His
word is the rate and the rank gate. Dropping when the floor is cleared, with the floor's
gold and loot, is the timing the pending change "For now a dive drops ore, herb and
healing potions, and gear on set floors" already uses, and that note names exactly what a
dive drops, so the gem is added to it rather than standing against it. Two readings in
this bullet are not his word and are proposed as questions in "Questions on soul gem
drops": the roll being its own rather than coming out of the same one-in-four, competing
with ore, herb and potions; and one gem a drop, which would be the only dungeon figure in
this doc that scales with neither the dungeon's rank nor the floor's depth.

Then, worth seeing written down: gems begin dropping in D-rank dungeons, and the first
thing that costs gems is raising a D-rank member to C — and, with the recruiting change,
hiring a C-rank member. So a guild can first earn gems exactly when it first needs them;
his three figures and his drop rank fit without anything being bent to make them.

Then, as a figure to check rather than a rule: a full clear of a D-rank dungeon works out
at roughly 170 to 265 enemies, so about 17 to 26 gems at one in ten — two D-to-C
promotions' worth. That is derived from this doc's own numbers: a D dungeon's first floor
at 400 power tripling to 1,200 at the deepest, a D enemy's 120-point baseline falling to a
third (40) at the deepest floor, a floor's enemies coming out as its power divided by what
one enemy costs, rest areas holding no power, and a D dungeon's depth of 17 to 27 floors,
which leaves 14 to 22 fighting floors at an average of about 12 enemies each. It is rough:
the fifteen-an-enemy cap on a battle trims the deepest one-battle floors, and the
half-to-twice roll on an enemy's cost averages out rather than landing exactly. Nothing of
this is built.

## Change: A soul gem takes no slots, and comes out the way gold does

> Proposed 2026-12-09 · for review

**Where:** `## The Dungeon`, the paragraph beginning "Capacity is counted in slots"

**Now says:**

```
Capacity is counted in slots, and every member carries 5 slots. Some members carry extra
slots restricted to a particular kind of thing — the Specialists doc covers which ones.
A potion takes 1 slot, and so does an item of loot — they cost the same, because if loot
were free a party would simply fill every slot with potions. At one slot each, the
choice is how many potions to pay for in treasure.
```

**Proposed:**

```
Capacity is counted in slots, and every member carries 5 slots. Some members carry extra
slots restricted to a particular kind of thing — the Specialists doc covers which ones.
A potion takes 1 slot, and so does an item of loot — they cost the same, because if loot
were free a party would simply fill every slot with potions. At one slot each, the
choice is how many potions to pay for in treasure.

A soul gem takes no slots. Carrying capacity never limits how many gems a party brings
out, so a gem never competes with loot for room, is never thrown over for a find, and is
never among what's left behind when the slots run out at the end of a dive. The two
rules that aren't about room still reach gems: turning back between rest areas loses the
gems found since the last rest area, as it loses the gold and the loot, and only the
living carry, so a party with no one left alive brings no gems out.
```

**Why:** The user, 2026-12-09: "gems do not take a slot." That puts a gem on gold's side
of the line rather than loot's. The original counts capacity in slots and has a potion and
an item of loot take one each, but says nothing about gold or gems; the pending change "A
party can turn back anywhere, and gold takes no slots for now" is the matching rule for
gold, and a gem reads as the same kind of thing — with the difference that gold's rule is
still marked "for now" while this one is the user's word. Losing what was found since the
last rest area is the original's "Retreating always costs the loot gathered since the last
safe floor" (`The Dungeon.md:72-74`), and "only the living carry" is that pending change's
own rule. Because nothing about a gem is rationed, the end-of-dive order the pending change
"For now a dive drops ore, herb and healing potions, and gear on set floors" sets — a
fallen member's gear, then the pieces found, then the loot — never mentions gems, and is
unchanged. Nothing of this is built.

## Change: Questions on soul gem drops

> Proposed 2026-12-09 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- Is the one-in-ten soul gem roll its own, independent of the one-in-four for materials
  and an item, or do the two share the one roll, so a gem comes instead of ore, a herb
  or a potion?
- Does a soul gem drop scale with anything — more than one gem a drop in a deeper-ranked
  dungeon, or deeper down a dungeon, the way an enemy's cost and a floor's gold do?
```

**Why:** The soul gem drop goes ahead with a reading on both of these, in "Soul gems drop
one enemy in ten, past E rank", and neither is the user's word: his word is one enemy in
ten, in a dungeon past E rank. One gem a drop would be the only dungeon figure in this doc
that scales with neither rank nor depth. The pending changes to this list above are
unchanged; these go after the entries they add.

## Change: A found dungeon brings a claim mission, on both routes

> Proposed 2026-12-09 · for review

**Where:** `## Finding Dungeons`, the paragraph beginning "There is a small chance of
finding a dungeon on an ordinary mission"

**Now says:**

```
There is a small chance of finding a dungeon on an ordinary mission, and a dungeon found
that way is claimed outright — finding and claiming are one event on this route.
```

**Proposed:**

```
There is a 1 in 100 chance of finding a dungeon on an ordinary mission, and the dungeon
found is of the mission's own rank or below. Finding it isn't claiming it: a claim mission
for that dungeon appears on the board, and the guild has to play that mission before the
dungeon joins the dungeon board. So finding and claiming are two events on this route as
well, and both routes meet at the same claim step. For now the chance is rolled on a
mission that succeeds, so a mission that fails finds nothing.
```

**Why:** His words on the 1 in 100, the dungeon being of the mission's rank or below, the
claim mission appearing, and the player having to play it. The figure, the rank cap, the
claim mission and its having to be played are his word.

"Claimed outright" is reversed by his word. The clause replaced: "a dungeon found that way
is claimed outright — finding and claiming are one event on this route" — and the routes
now converge: the rank-up route already has a reveal and then a claim mission (`The
Dungeon.md:41-44`), and the ordinary-mission route now does the same, so the doc has one
claim step rather than two different endings.

Rolling it only on a success is not his word; it is this note's reading, and
`EhrensDocs/Open Questions.md` question 26, "Can an ordinary mission find a dungeon only
when it succeeds, or on a failed mission too?", is still unanswered. His 1 in 100 gives
that question a figure without settling it, and the figure attaches to whichever way he
settles it.

The mission's rank cap sits inside the guild's own: the board only offers missions at or
below the guild's grade (`Core Concept.md:76-77`), and the original already holds finding
to dungeons at or below the guild's rank (`The Dungeon.md:34-36`), so nothing bends. A
milestone quest is deliberately above the guild's grade (`Core Concept.md:77-78`) but is a
test rather than routine work (`Core Concept.md:22-23`), so it isn't an ordinary mission
and doesn't reach past the guild's cap.

Every mission is rank F in the first version (`EhrensDocs/Core Concept.md:111-112`), so
"the mission's rank or below" finds only F dungeons there — a fact about the first
version, not a problem.

A pending clause it disturbs: "Missions are in the first version, as F-rank jobs that pay
gold" says "For now a mission that succeeds pays gold and nothing else — no items, no
materials, no gear, and it never finds a dungeon." (`EhrensDocs/Core Concept.md:128-129`).
The find now has a figure, so that clause no longer states the design; whether the first
version carries the find is a separate matter and isn't settled here.

How the player is told a dungeon was found is stated in Core Concept's change "A mission
pays experience, and the notice says what it paid and found" — the notice names the
dungeon and the claim mission waiting for it.

Nothing of this is built.

## Change: A claim mission stays on the board until it's won

> Proposed 2026-12-09 · for review

**Where:** `## Finding Dungeons`, the paragraph beginning "Ranking up reveals that a
dungeon is there"

**Now says:**

```
Ranking up reveals that a dungeon is there, and nothing more about it: the guild knows it
exists and no more than that. A claim mission then appears on the board, and it requires a
big group to go and take it. A claim mission can fail, and it stays on the board — the
dungeon isn't lost, so the guild can try again.
```

**Proposed:**

```
Ranking up reveals that a dungeon is there, and nothing more about it: the guild knows it
exists and no more than that. A claim mission then appears on the board, and it requires a
big group to go and take it. A claim mission can fail, and it stays on the board — the
dungeon isn't lost, so the guild can try again.

A claim mission is played rather than sent, and it is the one exception to a played
mission leaving the board when its battle starts: a claim mission lost stays where it is
and can be played again as often as the guild needs. Nothing takes it off the board but
winning it — a restock leaves it alone, the way a restock leaves a mission that is already
out alone — so a claim mission waits as long as the dungeon does.
```

**Why:** His word that the player will need to play that mission to add the dungeon. A
claim mission is played.

The contradiction, with both sides quoted. The original: "A claim mission can fail, and it
stays on the board — the dungeon isn't lost, so the guild can try again" (`The
Dungeon.md:43-44`). The pending "A mission can be played as a battle, for now": "The
mission leaves the board the moment the battle starts, so for now a played mission can't
be played again, won or lost." (`EhrensDocs/Core Concept.md:269-270`). A claim mission
that must be played would vanish on a loss and take the dungeon with it — exactly what the
original forbids.

The tiebreak, cited: `Docs/guild-masters-descent/queue/focus.md:39-41` records his rule,
"if there is a contradiction, the main documents win we need to convert any changes that
those main documents decided over what we had in the EhrenDocs." So the original wins and
the claim mission is the exception; the pending rule stands for every other played
mission.

A second collision the same tiebreak settles: that pending note also has the board's
restock "replaces every mission still on it" and "A restock never touches a mission that's
already out." (`EhrensDocs/Core Concept.md:113-115`). A restock would sweep a waiting claim
mission off the board and lose the dungeon, which the original forbids too, so a claim
mission is exempt on the same ground — and it reads like a mission already out rather than
an offer on the board.

On slots: the original already says anything the guild sends people out on takes one of
the mission slots, a claim mission included (`Core Concept.md:82-84`), which covers it
while the group is out, not while it waits. Whether it holds a slot while waiting is
proposed as a question.

Answered in part: `EhrensDocs/Open Questions.md` question 25 asks how big a "big group" is
and whether a claim mission is a timed mission or a battle the group plays. His word
settles the second half — it is played — and the "big group" half is still open, so that
question is narrowed rather than repeated here.

Nothing of this is built.

## Change: Questions on finding a dungeon and claiming it

> Proposed 2026-12-09 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries the pending
changes above add

**Now says:**

```
- How far can a training mission level a member?
```

**Proposed:**

```
- How far can a training mission level a member?
- Is the 1 in 100 chance of finding a dungeon rolled on every mission sent, only on one
  that succeeds, or on a mission played as a battle too?
- Does a claim mission have a hidden power of its own, the way other missions do, or does
  its battle decide it on its own?
- Can a second dungeon be found while a claim mission is still waiting on the board?
- Does a claim mission take one of the guild's mission slots while it's only waiting on
  the board, or only while the group is out on it?
```

**Why:** The two notes above go ahead with a reading on each of these and none is his
word; his word is the 1 in 100, the dungeon being of the mission's rank or below, and the
claim mission having to be played. Rolling on a success is the pending reading and
question 26 in `EhrensDocs/Open Questions.md` is still open. How big a "big group" is, is
already asked there and isn't repeated. The existing entries, and the pending changes to
this list above, are unchanged; these go after the entries they add.

## Change: Clearing a dungeon pays what ten kills at its rank pay

> Proposed 2026-12-09 · for review

**Where:** `## The Dungeon`, the list after the paragraph beginning "Dungeon diving yields
materials or items", its bullet beginning "A weapon or a piece of armour drops" (a new
bullet after it)

**Now says:**

```
- A weapon or a piece of armour drops on the last fighting floor before each rest area,
  and on the dungeon's last floor.
```

**Proposed:**

```
- A weapon or a piece of armour drops on the last fighting floor before each rest area,
  and on the dungeon's last floor.
- Clearing a whole dungeon pays experience once, on top of what its floors paid: what ten
  kills at the dungeon's own rank are worth, which the Guild Members doc's ladder puts at
  10 at F, 30 at E, 60 at D, 120 at C, 240 at B, 480 at A, 960 at S, 1,920 at SS and
  3,840 at SSS. It's split equally between the party, the members still alive taking the
  shares, and it pays again every time the dungeon is cleared. It's paid the moment that
  floor is cleared, not held back until the dive ends, so turning back afterwards never
  loses it. For now the floor that counts is the dungeon's deepest fighting floor — the
  deepest floor a gear piece drops on — whether that floor is the dungeon's last or a
  rest area sits below it.
```

**Why:** His words on the 10 at F scaling with rank; on completing meaning clearing the
whole dungeon, paid once for going all the way down rather than per floor or per
rest-area stretch; and "the bonus splits among the party, pays every clear." So the 10 at
F, the scaling, completion meaning the whole dungeon, the split and paying every clear are
all his word.

Paying as the floor is cleared is his word too, 2026-12-09: "paid when the floor is
cleared." It follows experience being paid at the end of a combat (`Guild Members.md:158`)
rather than carried home the way gold and loot are, which stay the party's until the dive
ends and can still be lost (`EhrensDocs/Platform.md:47-49`) — the two differ whenever a
party turns back after the bottom floor.

Both of those last two run with the docs' existing grain rather than being choices.
Splitting is how every other experience payment works: the original has a combat's total
"added up at the end of a combat and divided equally between all party members, counting
specialists" (`Guild Members.md:158-159`), narrowed to the living by the pending "Who
shares a combat's experience, for now". Paying every clear is how a floor's own yields
already behave on a later dive: the pending "How a floor's gold count is drawn, for now"
and "For now a dive drops ore, herb and healing potions, and gear on set floors" both have
a floor cleared again draw its gold and its loot again.

Whose share is the one part of the split not his word, and an existing rule settles it
rather than a question: the shares go to the members still alive when the floor is cleared
(`EhrensDocs/Guild Members.md:42-47`). A whole-party wipe therefore pays nothing, and that
needs no statement of its own — a floor isn't cleared by a party that died on it.

The ladder is the proposal, not his word. It is scaled on the only experience ladder in
the docs, the kill values at `Guild Members.md:146-156`, so the rule states as "what ten
kills at its rank pay" and no second ladder is invented — the same principle the mission
figure follows. Plain doubling from 10 would not match the kill ladder's own first step, 1
to 3, so it would need a ladder of its own.

The wrinkle, handled rather than assumed past. The deepest floor is not always fightable:
every 5th floor is a rest area (`The Dungeon.md:70-71`), rest areas hold no battles and no
power (`:100`), and an F dungeon's depth is 5 to 15 floors (`:50`) — 5, 10 and 15 are all
multiples of 5, so an F dungeon ending on a rest area is ordinary rather than a corner
case. The pending "How a dive finds a weapon or armour piece, for now" already needs this
and reads the dungeon's last floor as its last fighting floor: "A rest area is never
fought, so it drops nothing, even as the dungeon's last floor: the starting dungeon, ten
floors with rest areas on 5 and 10, drops a piece on floors 4 and 9." Completion takes the
same reading, which is why the bullet names the deepest floor a gear piece drops on —
floor 9 in the starting dungeon, with nothing left to earn on the rest area below it. That
trigger is the proposal, not his word.

The unanswered question it attaches to, left alone. The original's `## Open Questions`
asks what happens when the bottom floor of a dungeon deeper than its last rest area is
cleared, and `EhrensDocs/Open Questions.md` question 27 asks the same with options. Both
stay exactly as they are. The bonus is earned as the deepest fighting floor is cleared, so
it lands before whatever he settles there — the dive ending, the party going home as at a
rest area, or a boss floor — and the figure attaches to whichever way he answers.

The consequence of paying every clear, stated plainly and then sized, because he answered
before any caution about it existed. Paying every clear makes the bonus repeatable: a
party can run the same dungeon again for it. Then the size. The starting dungeon is ten
floors with rest areas on 5 and 10, so eight fighting floors — 1 to 4 and 6 to 9 — and its
power runs from 100 on floor 1 to 300 on floor 9, climbing evenly across those eight (the
pending "How a floor's power becomes its enemies, for now", with the original's "The power
triples from a dungeon's first fighting floor to its deepest, climbing evenly across
them", `The Dungeon.md:97-99`). Evenly across eight floors the steps are 200 ÷ 7, about
28.6, giving 100, 128.6, 157.1, 185.7, 214.3, 242.9, 271.4 and 300 — 1,600 points in all,
eight floors averaging 200. A battle's experience is set by the power it was given
(`Guild Members.md:161-166`) at 30 F-rank points to the experience point (`The
Dungeon.md:110-111`, `Guild Members.md:148`), so a full clear of the starting dungeon
already pays about 53 experience in kills. The 10 is a little under a fifth of that — a
topper on the run, not a way round doing the run. Against the one worked dungeon in the
docs it is smaller still: the hand-set 14-floor F dungeon pays 73 for a full clear
(`Battle Test.md:86-87`), where 10 is about a seventh. In what it actually shortens: a
party of six takes about 8.9 each from the starting dungeon's kills and 1.67 each from the
bonus, so crossing F rank at 20 experience (`Guild Members.md:210`) moves from roughly two
and a quarter clears to roughly one and nine-tenths. A clear is expensive to repeat
besides — the entry fee is paid again, 2 gold a member in an F dungeon (`The
Dungeon.md:186-187`), and death in the dungeon is permanent (`:64-65`).

Where repeating pays best, as the one sharp edge of "every clear": the bonus is flat while
depth is not. An F dungeon of 5 floors has four fighting floors, about 800 points and so
about 27 experience, where 10 adds better than a third; one of 15 floors has twelve
fighting floors, about 2,400 points and about 80 experience, where 10 adds an eighth. So
the shallowest dungeon of a rank is the one worth running again for it.

Correct the scale of the one figure that looks alarming alone, rather than leaving it to
mislead: 10 experience is half of the 20 it takes to cross F rank, which to a lone diver is
about seven and a half levels at about 1.33 experience a level (`Guild
Members.md:222-226`). But the dive it comes attached to already pays a lone diver about
53, so a solo clear is enormous with or without the bonus, and what bites there is the
level cap — a member stops gaining levels at the threshold until the promotion is paid for
(`Guild Members.md:201-203`), so the overshoot is wasted either way. The bonus is the
smaller part of that, not the cause of it.

Up the ladder it shrinks against the climb — 10 of 20 at F, 30 of 100 at E, 60 of 500 at
D, down to 1,920 of 1,562,500 at SS (`Guild Members.md:209-218`) — because the kill ladder
doubles while a rank's cost multiplies by five, the steepening `Guild Members.md:220-221`
already intends.

His 10 stands, paying every clear stands, and nothing here caps it, cools it down or
diminishes it on a repeat.

Nothing of this is built.
