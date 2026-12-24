# Platform

> **Status:** Early design. The phone runs sideways and the game saves by itself; the
> save rules marked "for now" are defaults, not yet settled.

## Orientation

Always sideways. On the iPhone the game runs in landscape only — there is no portrait mode.

## Saving

The game saves by itself: the guild is saved when the phone sends the game to the
background, and when the game quits. There's no Save button, because on the iPhone a
backgrounded app can be killed with no warning, and a guild saved only on request would
lose play. Coming back from the background carries on with the guild as it was and
counts the time spent there, because the iPhone often never closes a backgrounded app.

A dive in progress is saved too. If the game is sent to the background or killed partway
through a dive, the save holds the dive itself, and opening the game again carries the
dive on where it stopped — partway through a floor, if that's where it was. Closing the
game never undoes a death: a member who died on the dive is still dead when the game
opens again. Nor does it give back a potion: one drunk on the dive is still gone, a buff
used on it too, and the dive opens again with exactly the pile it was saved with, buffs
included.
Nor does it roll a floor's loot again, or the weapon or armour piece it dropped: a
floor's drops come from the dive's own saved rolls, and a piece the party carries keeps
the figures it dropped with.
A played mission's battle isn't saved, so a save made during one holds that mission's
undrunk potions in the stores, its drunk ones gone — which is how a played mission the
game closed partway through comes back.

That holds inside a battle too. For now the rest of a battle the game closed in plays out
exactly as it would have if the game had never closed, the same rolls and all — closing
and opening the game can't re-roll an attack or dodge a death. An attack already made
counts as made, even if it hadn't finished showing on screen, and so does every special
that went off in the middle of it. The save holds where every cooldown stands — how long
each fighter still has to wait, whether one is owed a free attack from the Luck reset,
whether a full bar's special is still waiting to go off, and how far each lasting effect
has run — and what's left in every fighter's Luck bag, the enemies' too, so nothing is
drawn again as it loads. A Fighter or a Brute can be waiting on its special and a free
attack at once, and the save holds both. The save holds every buff running and what it
raises, and how many of a God's Wish's Trues each member's bag still holds unspent, so
closing and opening the game neither ends a buff early nor gives a used one back. It
doesn't hold an order the player gave that hasn't been used yet: an ordered drink is lost
when the game closes, and the battle carries on from the save with none, and a buff that
hadn't yet taken effect isn't used, its potion still in the pile. Saving doesn't bank anything,
either: the gold, loot and gear found on the dive are still the party's until the dive
ends, and what was found since the last rest area can still be lost.

A battle doesn't move on while the game is closed or in the background: it picks up at
the moment it stopped. A long gap between two frames is dropped rather than played fast —
for now at most a quarter of a second of fight plays in one frame, a placeholder — so
coming back from the background, or a long stall, never fast-forwards a fight.

A save never costs the player the save before it. If saving fails, or the phone dies
partway through, the slot still holds the last good save, whole.

Loading never changes or deletes a save. A save the game can't read, or one made by a
newer version of the game, is reported as such and left on the phone as it is. A save made
by an older version still loads; a dive one of those saved between battles, from before
the save held special bars, loads with every bar empty, a save from before potions loads
with none in the stores and none in a dive's pile, a save from before slots puts the one
potion each member on the saved dive held in the dive's pile and anyone else's in the
stores, so no potion is made or lost, a save from before shields loads with no shields in
the stores and
none on any Tank, a save from before the Luck bag loads every member, and every enemy in a
saved battle, with an empty bag that fills from that character's Luck at its first pull, a
save from before saved teams loads with all three empty, a battle saved before specials
went off by themselves loads with no special waiting, a bar full in it going off as the
battle carries on, a save from before lost health healed at home loads every member in the
hall at full health, and a save from before enemies had a cost keeps each dungeon as it
was made, three battles a floor, with every monster saved without a cost, on a floor or in
a battle saved partway through, costing its rank's baseline: at F its type's starting
stats, and a kill that pays the full F value, never nothing. A save from before monsters
carried gear keeps each dungeon as it was made, with every monster, on a floor or in a
battle saved partway through, carrying no gear and keeping the cost and stats it was
saved with. A save from before loot loads with no ore or herb in the stores, and a dive
saved in it carries no loot. A dive saved before dives dropped gear carries no dropped
piece. A save from before buff potions loads with none in the stores, none in a dive's
pile, and none running in a saved battle. A save from before the shared pile, when each
member held their own potions, sums what each member on the saved dive held, after the
fixes below, into the dive's pile, and puts anyone else's in the stores quietly, so no
potion is made or lost. A save from before potion ranks loads every potion as F, in the
stores and in a saved dive's pile, so none is made or lost. A saved battle is never
judged against a
placeholder number — a fighter left
waiting longer than its own cooldown is accepted — so rebalancing a placeholder can't
turn a good save into one the game can't read.

A save from before the accessory slots loads each member's armour in their first
accessory slot and their shield, if they had one, in the second, with the third empty.
Every piece of an old armour kind or an old shield becomes the armour type that replaces
it — full armour Platemail, light armour Chainmail, leather and hooded armour Leather
armour, a robe Robes, tanned hide Rags, and every shield the Shield — wherever it is: in
the stores, on a member, found on a saved dive, or on a monster in a saved dungeon or in a
battle saved partway through. It stays the same piece, its class, range and durability
unchanged, even where its range now lies outside the new type's band. The pieces change
before anything checks whether the save can be true, so an old save's armour is never
what makes it one the game can't read.

A save made by a version where specialists wear accessories is one an older version of
the game reports as made by a newer one, though nothing in a save's shape changed for it,
so an older version never loads one and takes a specialist's accessories off.

Maximum health is never taken from a save: every member's and every monster's comes from
the Constitution saved with them, a member's with what any accessory they wear adds, so a
save made before health followed Constitution loads under the rule as it is now.

Current health is taken from a save. Every member is saved with the health they have and
the part of a minute already counted toward their next point, so closing and opening the
game gives back no more health than the time away heals, and never loses that part of a
minute. As a save loads, a member's health is capped at the maximum their Constitution
gives; a higher maximum doesn't raise it, and the gap heals with time at home.

Every member's Luck bag is saved with them, part-used as it is, so closing the game
between battles or between dives never refills a bag or hands back a token.

The Alchemist's station is saved with the guild: who is assigned, the potion being made
with its time left and the rank and amount already fixed for it, and the amount of every
made potion, in the stores and in a saved dive's pile. So closing and opening the game
never re-rolls a potion being made. The recipe isn't saved, so changing one never touches
a potion already paid for. A save from before the Alchemist made potions loads with nobody
assigned, no potion being made and no amounts, every potion in it rolling as it's used.

The forge's station is saved the same way: who is assigned, and the weapon being made with
its time left and the class, damage range and Durability already fixed for it. So closing
and opening the game never re-rolls a weapon being made, and changing a recipe never
touches one already paid for. A save from before the Blacksmith made weapons loads with
nobody assigned and no weapon being made.

Experience is saved exactly, as a whole number of parts of a point, 21,621,600 parts to
the point. That is 360,360, which every party size from 1 to 15 divides, times 60, so a
point of an enemy's cost pays a whole number of parts — a thirtieth of a point at F, a
twentieth from E up — and a combat's share is never rounded. Times 30 would cover F only:
an E-rank share split eight ways would stop coming out whole. A save from before enemies
had a cost counted 360,360 parts to the point, and as it loads every member's experience
is multiplied by 60, once and without loss, so their bar, level and whole experience
read the same.

For now:

- There are three save slots. The number is a placeholder.
- Starting a new game in a slot that already holds a save — even one the game can't
  read — needs the player to say to overwrite it. The game never replaces a save on its
  own.
- A save with gear equipped where it can't be — a weapon on the wrong combat type or in
  an accessory slot, anything but a weapon in the weapon slot, a weapon or armour on a
  specialist, a piece in two slots at once, or gear that's no longer in the stores — is
  fixed as it loads: the gear comes off and goes back to the stores, and the save loads.
  A piece on two members stays with the one hired first, and a piece in two of one
  member's slots stays in the first of them: the weapon slot, then accessory slots 1, 2
  and 3.
- A save holding fewer than no potions of a kind and rank in the stores or in a dive's
  pile, or a potion of a rank that doesn't exist, is fixed as it loads: that count goes
  to none, and the save loads.
  So, in a save from before the shared pile, is a member holding fewer than none, who
  goes to none, and a member on the saved dive holding more than their slots take, whose
  extra goes to the stores.
- A save holding fewer than no ore or herb of a kind and rank in the stores, or a
  material or rank that doesn't exist, is fixed as it loads: that count goes to none,
  and the save loads.
- A save holding fewer than no buff potions of a kind, in the stores, in a dive's pile or,
  from before the shared pile, on a member, is fixed as it loads: that count goes to
  none, and the save loads. In a save from before the shared pile, a member on the saved
  dive holding more potions in all than their slots take is cut to their slots, the buffs
  going back to the stores before any healing potion, the last kind the Alchemist's list
  names first.
- A saved dive's pile holding more potions in all than the saved party can pack — 1 for
  each member, plus 10 for each Porter — is cut to that as it loads, the extra going back
  to the stores at its rank, buffs before any healing potion, the last kind the
  Alchemist's list names first, within a kind the lowest rank first, and within a rank the
  potions with no amount of their own first, then the made ones from the lowest amount up,
  each keeping its amount. A member who fell on the dive still counts, since a death
  mid-dive never shrinks the pile. A pile saved with no dive goes back to the stores,
  quietly. The save loads.
- A made potion's amount that can't be true is fixed as it loads, in the stores, in a
  dive's pile or on the potion being made: one below 1 is dropped and the potion kept,
  rolling as it's used, and one above its kind's SSS top is brought down to it. In the
  stores or a pile, an amount for a kind or rank that doesn't exist is dropped, and where
  there are more amounts than potions of a kind and rank, the lowest extra ones are. The
  save loads.
- A potion being made that can't be true — a kind or rank that doesn't exist, or a final
  rank that is neither its herb's nor the next one up — is dropped as it loads, with no
  refund. Its time left is held between none and the full time for its herb's rank, so
  shortening that time shortens a potion already being made. A station whose assigned
  member isn't an Alchemist on the roster loads empty. The save loads.
- A weapon being made that can't be true — a kind that isn't one of the six weapons, an
  ore rank or a class that doesn't exist, or a class that is neither its ore's rank nor
  the next one up — is dropped as it loads, with no refund. Its damage range is cut to the
  part inside its class's band, and the weapon is dropped, with no refund, if fewer than
  two whole figures are left. A range narrower than a quarter of the band is left alone,
  since a weapon the Luck check raised a class has one. Its Durability is brought inside
  its kind's band, and its time left is held between none and the full time for its ore's
  rank, so shortening that time shortens a weapon already being made. A station whose
  assigned member isn't a Blacksmith on the roster loads empty. The save loads. A weapon
  being made is the only gear held to the gear bands as a save loads, so rebalancing a
  band can change or drop one; once it's in the stores it's never judged against them.
- A saved battle's buffs that can't be true are fixed as it loads: a raise below none
  goes to none, and a member's unspent God's Wish Trues are held between none and the
  smaller of the most an SSS God's Wish converts, 10 for now, and the Trues left in their
  bag — the save holds each member's unspent count, not the wish's roll. The save loads.
- A saved dive's loot that can't be true — fewer than none of anything, a material or
  rank that doesn't exist, or more found since the last rest area than the party carries
  in all — makes the save one the game can't read, as the dive's gold does.
- A saved dive's dropped weapon or armour piece that can't be true — a Shield, a Tower
  shield or an accessory, a kind or class that doesn't exist, a range starting below 0 or
  above its top, a maximum durability below 1, or a current durability below none or past
  its maximum — makes the save one the game can't read, as its loot does. A dropped piece
  is never judged against the gear bands.
- A special bar saved below empty or past full is brought back inside the bar as it
  loads, and a dive saved between battles where every bar should be empty — at a rest
  area, or before a floor's first battle — loads with them empty.
- A member on a saved dive keeps the health they had when the game saved, capped at
  their maximum — so a member saved at 7 of 10 under the old rule loads at 7 of, say,
  50, rather than keeping the damage they had taken.
- A member in the hall saved with no health, which would read as dead, loads with 1. A
  count toward the next point saved below none, or at a full minute or more, is brought
  inside the minute as it loads, and a member at full loads with none counted.
- A save made before experience became one bar per rank loads each member with their
  level and stats kept and their experience at the point where that level starts — an
  F-rank member at level 5 loads with 6, one at level 1 with none. On a dive one of those
  saved partway through a floor, the battles already won on that floor never pay their
  experience.
- A saved Luck bag that can't be true — more than 50 tokens, fewer than none, or more
  Trues than tokens left — is emptied as it loads, and the save loads. A bag is never
  judged against the character's Luck, since a level-up leaves a bag whose Trues no
  longer match it.
- A saved team that can't be true — more than 15 members, a spot off the grid or used
  twice, or a member in it twice — is emptied as it loads, and the save loads. A saved
  team holding a member who has since left the guild keeps them, and can't be picked
  until it's saved over.
- A saved monster's weapon or armour that can't be true — a weapon that isn't its own
  type's, armour other than the one armour type its combat type wears, a class that
  doesn't exist, a range starting below 0 or above its top, a maximum durability below 1,
  or a current durability below none or past its maximum —
  makes the save one the game can't read, on a dungeon floor or in a battle saved partway
  through. So do a monster's stat points saved above its cost, or below 5 other than 0,
  which reads as the cost. A monster's gear is never judged against the gear bands, so
  rebalancing a band can't turn a good save into one the game can't read.

## Open Questions

- Is a save holding a special bar below empty or past full refused, or fixed as it loads?
- When a save holds a special bar where every bar should be empty — at a rest area, or
  before a floor's first battle — is that bar emptied as it loads, or is the save refused?
- A member on a dive saved before health followed Constitution loads with the health they
  had, capped at their new maximum. Should they keep the damage they had taken instead?
- Is a saved Luck bag that can't be true — more tokens than a bag holds, fewer than none,
  or more Trues than tokens — emptied as it loads, or is the save refused?
- A member in the hall saved with no health loads with 1. Is that right, or is the save
  refused?
- A member on a saved dive holding more potions than their slots take is cut to their
  slots. Which kind goes back to the stores first?
- Is a saved battle's buff that can't be true — a raise below none, or more of a God's
  Wish's Trues unspent than the bag could hold — fixed as it loads, or is the save
  refused?
