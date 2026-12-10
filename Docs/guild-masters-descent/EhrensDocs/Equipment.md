# Equipment — proposed changes

> **Status:** Change notes against `Equipment.md`, for its owner to review. The original is
> not edited.

## Change: For now a mission yields only gold, and a dropped piece is the dungeon's rank

> Proposed 2026-11-25 · for review

**Where:** `## Where Gear Comes From`, fourth and fifth paragraphs

**Now says:**

```
Gear can drop too: both the dungeon and missions can drop a weapon or a piece of armour,
alongside the materials and items they yield. Dropped gear is rolled the same way a
crafted or bought piece is, and its class comes from where it dropped — from the
dungeon's own rank and how deep the floor is for a dungeon drop, and from the mission's
rank for a mission drop.

Materials feed better equipment: some missions are hunts for materials to make better
equipment, and dives yield materials or items.
```

**Proposed:**

```
Gear can drop too: both the dungeon and missions can drop a weapon or a piece of armour,
alongside the materials and items they yield. Dropped gear is rolled the same way a
crafted or bought piece is, and its class comes from where it dropped — from the
dungeon's own rank and how deep the floor is for a dungeon drop, and from the mission's
rank for a mission drop.

Materials feed better equipment: some missions are hunts for materials to make better
equipment, and dives yield materials or items.

For now a mission yields gold and nothing else, and only a dive drops gear. A piece a
dive drops is the class of the dungeon's own rank, and how deep the floor is shows in the
piece rather than its class: it's rolled from its class's bands the way a bought piece
is, starting at full durability, and then its range slides toward the top of its band
the deeper the floor, the same way a monster's piece does, never leaving the band.
Durability doesn't slide. A dropped piece gets no Luck check, since that's a pull from
a crafter's own Luck bag and a dropped piece has no crafter. Its figures are fixed once
it drops, like any other piece's.
```

**Why:** The game is built this way. Both paragraphs have the dungeon and missions
dropping gear; they stay as the longer-term design, and the new paragraph scopes the
first version. "Its class comes from where it dropped — from the dungeon's own rank and
how deep the floor is" reads two ways, the depth raising the class or bettering the
piece inside it; the game goes ahead with the second, a default the build chose, not yet
the user's word, proposed as a question in The Dungeon's change "Questions on gear
finds". Which floors drop a piece, and how it's carried home, is in The Dungeon's change
"How a dive finds a weapon or armour piece, for now". Missions are held to gold, for
now: that's a default the build chose, not yet the user's word, and it's proposed as a
question in Core Concept's change "Questions on missions' defaults".

## Change: A dead member's gear takes a slot a piece, for now

> Proposed 2026-11-12 · for review

**Where:** `## Assignment`, last paragraph (a new paragraph after it)

**Now says:**

```
If a member dies in the dungeon, the party brings their gear back if there's room left
in the party's carrying capacity — the same capacity the Porter adds a lot of and any
member contributes to by carrying some of the loot; otherwise the gear is lost.
```

**Proposed:**

```
If a member dies in the dungeon, the party brings their gear back if there's room left
in the party's carrying capacity — the same capacity the Porter adds a lot of and any
member contributes to by carrying some of the loot; otherwise the gear is lost.

For now each piece a dead member had on — their weapon and whatever is in their
accessory slots, broken or not — takes one slot. The room left is counted as the dive
ends: the slots of the members still alive, a Porter's extra ones too, and for now the
party's potions take none of it. A dead member's slots count for nothing, and no potion
or gold is left behind to make room for gear, though loot is: the
gear takes its slots first, and loot gets what's left. The pieces come home in the order
the party was picked, each dead member's weapon first, then what is in their accessory
slots, slot 1 first, and go back to the stores, held by no one; whatever no longer fits
is left in the dungeon and lost. If a battle leaves no one in the party alive, every
piece the party took in is lost.
```

**Why:** The dive is built this way. The original has the gear come back only if there's
room left in the party's carrying capacity, which is counted in slots (`The Dungeon.md`,
`## The Dungeon`), but doesn't say how many slots a piece takes, how the room is
counted, which pieces come home when there isn't room for all, or what happens to the
gear when no one comes back. One slot a piece is a placeholder kept in the game's tuning
file with the others. Which pieces come home first, and counting the room as the dive
ends, are defaults the build chose, not yet the user's word, and they're proposed as
questions in The Dungeon's change "Questions on the dive's defaults". Gear coming home
before loot is a default too, proposed as a question in The Dungeon's change "Questions
on loot", and so is the potions taking none of the room, in "Questions on carrying". The accessory slots are the user's answer of 2026-12-03, in "Each member
carries one weapon and three accessory slots"; slot 1 first among a dead member's
accessory-slot pieces is a default the build chose too, left to The Dungeon's question on
which pieces get left behind.

## Change: The shop pays the same for a piece whatever its condition

> Proposed 2026-11-11 · for review

**Where:** `## Where Gear Comes From`, second paragraph

**Now says:**

```
The shop is available from rank F, where the player can buy items and equipment. A piece's
class price is 5 gold at F class, doubling each class, and the shop charges twice the
class price for a piece at full durability, so a full-durability F-class piece costs 10
gold to buy. What the shop pays for a piece is that class price reduced by the share of
its durability that's missing, rounded down the way a hit's damage is — a piece at half
its durability fetches half the class price, and a broken piece fetches nothing, since
none of its durability is left. A piece's roll never sets the price — only its class and
its wear do — a well-rolled piece is worth more to the guild than to the shop, so the good
ones go on members and the rest are sold for whatever their class and wear leave them.
```

**Proposed:**

```
The shop is available from rank F, where the player can buy items and equipment. A piece's
class price is 5 gold at F class, doubling each class, and the shop charges twice the
class price for a piece at full durability, so a full-durability F-class piece costs 10
gold to buy. What the shop pays for a piece is that class price, half what the shop
charges, whatever the piece's condition — a worn piece, or a broken one, fetches the same
as a good one. The share is a placeholder, to be balanced later. A piece's roll never
sets the price — only its class does — a well-rolled piece is worth more to the guild than
to the shop, so the good ones go on members and the rest are sold for whatever their class
leaves them.
```

**Why:** Answered: sure, yes — the player can sell gear back to the shop. The user,
2026-12-08: a piece sells back for the existing share of its class price, in any
condition. The original has what the shop pays fall with the durability a piece is
missing, down to nothing for a broken piece; the game pays the same share whatever the
condition, half of what the shop charges, kept in the game's tuning file as a
placeholder. For now the shop buys back only gear: ore, herb and potions can't be sold.
For the owner to reconcile: the game prices each kind at class F with its own
placeholder, 40 to 90 gold, where this paragraph has 10.

## Change: For now repair costs gold only

> Proposed 2026-11-11 · for review

**Where:** `## Repair`, first paragraph

**Now says:**

```
Repairs happen in the guild hall between dives. Repairing a piece that still has
durability left costs gold; fixing a piece that has broken costs gold and materials
both. The gold a repair costs scales with the piece's class, the way its damage and
defence bands do.
```

**Proposed:**

```
Repairs happen in the guild hall between dives. Repairing a piece that still has
durability left costs gold; fixing a piece that has broken costs gold and materials
both. The gold a repair costs scales with the piece's class, the way its damage and
defence bands do. For now, though, repair costs gold only: in the first version a broken
piece is fixed for gold and no materials.
```

**Why:** Answered: for now, repair costs gold only. Dives bring home ore and herb, but
nothing spends them yet, so a broken piece is fixed for gold alone. The paragraph and the
third paragraph's "for gold and materials" stay as the longer-term design; the new
sentence scopes the first version. The open question on how much ore or herb a broken
piece needs stays open for that longer-term design.

## Change: Two questions on stores and condition

> Proposed 2026-11-11 · for review

**Where:** `## Open Questions`, after the entry beginning "Crafting a piece and fixing a
broken one"

**Now says:**

```
- Crafting a piece and fixing a broken one both take materials, which come as ores or
  herbs — the Dungeon doc covers where they come from — and it isn't said how much of
  either goes into which.
```

**Proposed:**

```
- Crafting a piece and fixing a broken one both take materials, which come as ores or
  herbs — the Dungeon doc covers where they come from — and it isn't said how much of
  either goes into which.
- Are the guild's stores capped?
- Where do the condition bands' edges fall? Good is above 50% and Worn is 25% to 49%, so a
  piece at exactly 50% — or between 49% and 50%, or between 24% and 25% — sits in no band.
```

**Why:** None of the docs answers the first. The second is a gap in `## Durability`'s
condition list. The existing entries are unchanged.

## Change: A hit that does nothing still wears gear

> Proposed 2026-11-12 · for review

**Where:** `## Durability`, first paragraph

**Now says:**

```
Gear wears down as it is used — weapons degrade from attacking, armour from being hit. It
works fully until it reaches zero, then breaks and contributes nothing — there is no
gradual decline before that.
```

**Proposed:**

```
Gear wears down as it is used — weapons degrade from attacking, armour from being hit. It
works fully until it reaches zero, then breaks and contributes nothing — there is no
gradual decline before that. A hit counts even when defence takes all of its damage: the
armour that took it still spends a use, and so does the weapon that landed it, unless the
hit came from a special.
```

**Why:** The combat engine is built this way. With no minimum damage, a hit can do nothing,
and "each hit the weapon lands" didn't say whether such a hit still counts.
A special spends none of the weapon's uses, as `## Durability` already says further down.

## Change: The shop sells every class from F up to the guild's rank

> Proposed 2026-11-13 · for review

**Where:** `## Quality`, the paragraph beginning "The shop sells equipment of a baseline
quality" (a new paragraph after it)

**Now says:**

```
The shop sells equipment of a baseline quality, and that baseline rises with guild rank. A
crafter in the guild produces better than the shop's baseline.
```

**Proposed:**

```
The shop sells equipment of a baseline quality, and that baseline rises with guild rank. A
crafter in the guild produces better than the shop's baseline.

The shop sells every class from F up to the guild's rank: a guild at rank F buys class F
gear, and a guild at rank E buys class F or class E. Each class costs double the class
below it, and the doubling is a placeholder, to be balanced later. Potions are the
exception: the shop sells them at F rank only.
```

**Why:** The user, 2026-12-08: the shop sells every class from F up to the guild's rank,
each class at double the price of the one below, as `## Where Gear Comes From` already
has it ("doubling each class"), the doubling kept in the game's tuning file as a
placeholder. Potions stay at F rank, as in "For now the shop sells healing potions and the
five buffs". The game is built this way. No guild rises above rank F yet, so for now the
shop sells class F alone.

## Change: Each member carries one weapon and three accessory slots

> Proposed 2026-12-03 · for review

**Where:** `## What a Member Carries`, the whole section

**Now says:**

```
Each combat type carries one kind of weapon and wears one kind of armour, and both kinds
are fixed by the type — neither changes over a member's life. What changes is their
quality.

The six weapon kinds, one per combat type:

- Fighter — two-handed swords, and only two-handed swords
- Brute — axes
- Tank — war hammers
- Archer — bows
- Mage — staffs
- Rogue — knives

How much damage a weapon adds depends on its kind, so the kinds differ from each other.

The six armour kinds, one per combat type:

- Tank — full armour
- Fighter — light armour
- Brute — tanned hide
- Rogue — hooded armour
- Archer — leather
- Mage — a robe

How much defence armour adds depends on its kind too. The Tank's full armour adds more
defence than the Brute's tanned hide, and the Fighter's light armour sits between the two.
Each kind of armour can only be worn by its own combat type, so the player never chooses
between kinds.

A member's damage comes from whichever of Strength, Dexterity or Intelligence its type
ranks highest, plus their weapon. A member's defence comes from Constitution plus their
equipment. Damage is the stat plus what you carry, defence is the stat plus what you wear.

The weapon the Rogue carries adds less damage than the Fighter's. The Brute wears tanned
hide, which adds a little defence on top of its Constitution — less than a properly
armoured type has.
```

**Proposed:**

```
Each member carries one weapon and has three accessory slots beside it. The weapon's kind
is fixed by the combat type and never changes over a member's life; what changes is its
quality.

The six weapon kinds, one per combat type:

- Fighter — two-handed swords, and only two-handed swords
- Brute — axes
- Tank — war hammers
- Archer — bows
- Mage — staffs
- Rogue — knives

How much damage a weapon adds depends on its kind, so the kinds differ from each other.

Armour comes in eight simple types, and any combat type can wear any of them and get what
it adds:

- Robes
- Chainmail
- Platemail
- Rags
- Leather armour
- Shield
- Tower shield
- Boots

A shield is armour like the rest: the Shield and the Tower shield come in the quality
classes, and each piece rolls its Defence and Durability from the bands for its type and
class when it's made, the same as any other armour.

Rings, amulets and other accessories go in the accessory slots too. There are only a few
of them, and each raises one stat by a set amount for its class: 2 at class F, doubling
with each class up, so 4 at E, 8 at D, and so on to 512 at SSS.

- Ring of Might — Strength
- Ring of Swiftness — Dexterity
- Ring of Insight — Intelligence
- Amulet of Vigour — Constitution
- Lucky Charm — Luck

An accessory's raise counts wherever the game reads that stat, in a fight and in the
member's health, and a buff potion adds on top of it; it never changes the member's own
stat, which level-ups raise as before. An accessory never wears down or breaks. The shop
sells every armour type and all five accessories, at every class from F up to the guild's
rank.

Any armour type or accessory can go in any accessory slot, and nothing stops two or three
slots holding the same type: a member can wear three armours, or three boots, if the
player wants. Every piece in an accessory slot adds what it gives to the member wearing
it.

A member's damage comes from whichever of Strength, Dexterity or Intelligence its type
ranks highest, plus their weapon. A member's defence comes from Constitution plus their
equipment. Damage is the stat plus what you carry, defence is the stat plus what you wear.

The weapon the Rogue carries adds less damage than the Fighter's.
```

**Why:** Answered 2026-12-03, asked whether to keep the weapon and armour slots, with the
Tank's shield, or switch to one weapon plus three free slots: "(b) Switch to one weapon
plus three free slots." and "we only need simple armor types as well. Robes, Chainmain,
Platemail, Rags,  Leather armor, Shiled, tower shield, Boots we can do there armor types
and pull them from what we already created. THen all chachters will be able to equip any
armor type and get those bonuses. They could even equip 3 armors or 3 boots if they want
in the accessories slots. We can also Do Rings, Amulets and other accessories." This
contradicts the original's six armour kinds, one per combat type, and "Each kind of
armour can only be worn by its own combat type, so the player never chooses between
kinds"; the user's answer is what this proposes. The weapon stays fixed by the combat
type. The eight types replace the six kinds and the Tank's own shield slot: the Shield
and the Tower shield are armour types like the rest, worn in an accessory slot by any
combat type. The slots are called accessory slots, the user's own name for them, because
"free slots" already means the carrying room left in a member's slots. The five
accessories and what each raises are the user's, 2026-12-03, approving them with their
stats and class bonuses: "I can approve of these 5.
and go ahead ask annie to build it. do the same styleing as our potion icon. Build those
at the same." The game is built this way. The raise being a set figure for its class
rather than a rolled range, the raise counting toward health, the shop selling all eight
armour types, and every price are defaults the build chose, not yet the user's word, the
prices placeholders kept in the game's tuning file. So is the armour a recruit can arrive
with: one piece in accessory slot 1, the type a monster of its combat type wears, in The
Dungeon's change "How a monster's gear is rolled and paid for, for now"; a recruit never
arrives with an accessory. The armour types' pictures come from the art already made;
the accessories' are new, from the animation side — the user: "come up with a few
items, ask annie to develop those item images. We dont need meny." What each armour type
adds is proposed as a question in "A question on what each armour type adds".
`## Quality`'s list of each kind's F-class Defence band still names the six kinds, and
waits on what each armour type adds. For the owner to reconcile: Individual Types'
`## The Brute` has the Brute wearing tanned hide and pushing the Tank's shield aside,
Guild Members' `## Combat Types` has type advantages coming partly from "how much defence
each kind of armour adds", and Battle Test's teams each wear their own type's armour.
Shields coming in the quality classes with rolled numbers, like all armour, is the
user's answer of 2026-12-06: "yes".

## Change: A broken piece adds nothing, and the rest of what a member wears still counts

> Proposed 2026-12-03 · for review

**Where:** `## Durability`, the paragraph "Broken armour means the member's defence falls
back to Constitution alone."

**Now says:**

```
Broken armour means the member's defence falls back to Constitution alone.
```

**Proposed:**

```
Broken armour adds nothing: the member's defence falls back to Constitution plus what
the other pieces they wear add, if those haven't broken. A member whose every piece has
broken is down to Constitution alone.
```

**Why:** Follows "Each member carries one weapon and three accessory slots": answered
2026-12-03, a member wears up to three pieces in their accessory slots and gets what each
one adds, and `## Durability` already says broken gear contributes nothing. As written,
a member whose one piece of armour breaks would lose what their other pieces still add.

## Change: For now the shop sells healing potions and the five buffs

> Proposed 2026-11-25 · for review

**Where:** `## What a Member Carries`, last paragraph (a new paragraph after it)

**Now says:**

```
The weapon the Rogue carries adds less damage than the Fighter's. The Brute wears tanned
hide, which adds a little defence on top of its Constitution — less than a properly
armoured type has.
```

**Proposed:**

```
The weapon the Rogue carries adds less damage than the Fighter's.

For now the shop sells every potion the guild can get: healing potions, and the five
buffs — Wind Step, Dragon's Vein, Rock Skin, Ancient Gift and God's Wish. A healing
potion costs 20 gold, each of the four stat buffs 30 and God's Wish 40, placeholders to be
balanced later, and every potion bought goes into the guild's stores. A potion can't be
sold back to the shop. Every potion the shop sells is F rank, and rolls its amount in
the F band when it's used, like any other F potion: a healing potion heals 10 to 25
health points, and a stat buff raises its stat by 2 to 5.
```

**Why:** The originals say how a healing potion goes into a dive, how a member drinks one
and how much it heals, and what the five buffs do, but not where a guild gets a potion
before its Alchemist brews; for now the shop sells them, and holding an Alchemist, who
brews nothing yet, changes nothing there.
The user, 2026-11-24, on the buffs: "build them now if nothing is blocking". The prices
are kept in the game's tuning file with the other placeholders. Selling one back is a
default the build chose, not yet the user's word, and it's proposed as a question in
"Questions on shields and potions". The shop selling potions at F rank only is the
user's, 2026-12-08. A shop potion rolling its amount in the F band as it's used is the
user's, 2026-12-04, approving potion ranks: "If you have the docs to support it yes!";
how a potion rolls is in Specialists' change "Every potion carries a rank, and its
amount is rolled when it's used, for now". The Alchemist's Intelligence and Luck place a
brewed potion inside its band; nothing brews yet, so each shop potion rolls across the
whole F band. The shop selling the buffs and their prices are defaults the
build chose, not yet the user's word, proposed as a question in Open Questions. Using a
buff is in Combat's change "Using a buff potion mid-fight, for
now", and carrying one in The Dungeon's change "Buff potions are packed for a dive and
come back at its end, for now". The paragraph's sentence on the Brute's tanned hide goes,
as in "Each member carries one weapon and three accessory slots".

## Change: Each hit wears one piece of armour, picked at random

> Proposed 2026-12-03 · for review

**Where:** `## Durability`, last paragraph (a new paragraph after it)

**Now says:**

```
A special spends none of the attacker's own weapon durability, however many hits it
lands — the Fighter's flurry, the Archer's Volley, the Brute's two-row cleave and the
Mage's field cost the weapon nothing. Armour spends durability for every hit it takes
regardless, whoever lands it and whether it came from an ordinary attack or a special: a
weapon only wears from ordinary attacks, armour wears from everything.
```

**Proposed:**

```
A special spends none of the attacker's own weapon durability, however many hits it
lands — the Fighter's flurry, the Archer's Volley, the Brute's two-row cleave and the
Mage's field cost the weapon nothing. Armour spends durability for every hit it takes
regardless, whoever lands it and whether it came from an ordinary attack or a special: a
weapon only wears from ordinary attacks, armour wears from everything.

A member can wear up to three pieces of armour, and each hit wears only one of them: of
the pieces that hadn't broken when the hit was defended, one, picked at random, spends
the hit's use and the others spend none. A shield is armour like the rest, so a Shield
or a Tower shield is one of the pieces a hit can wear. A member wearing one piece wears
that one, and Shields Up wears nothing, the Tank's shield included. A ring, an amulet or
a charm has no durability, so it never wears down or breaks.
```

**Why:** Answered 2026-12-03, asked how wear works across the three pieces in a member's
accessory slots: "One will randomly ware down. not all 3." The combat engine is built
this way. Even odds among the pieces, and picking only among the pieces still working
when the hit was defended, are defaults the build chose, not yet the user's word. A hit
whose damage defence takes entirely still wears a piece, as in "A hit that does nothing
still wears gear". Accessories never wearing follows "Each member carries one weapon and
three accessory slots". A shield wearing like any other piece of armour, and Shields Up
spending none of it, is the user's answer of 2026-12-06: "yes".

## Change: A member's gear can't change during a dive, for now

> Proposed 2026-11-16 · for review

**Where:** `## Assignment`, the paragraph beginning "Nothing stops the player giving a
member gear" (a new paragraph after it)

**Now says:**

```
Nothing stops the player giving a member gear of a higher class than the member's own
rank — a C-class piece on an F-rank diver is allowed.
```

**Proposed:**

```
Nothing stops the player giving a member gear of a higher class than the member's own
rank — a C-class piece on an F-rank diver is allowed.

For now a member's gear — their weapon and what is in their accessory slots — can't be
put on or taken off from the moment the party goes into a dive until that dive ends,
even while the player has stepped back out to the guild hall. A member away on a mission
can still have their gear put on and taken off, since a mission's outcome is fixed when
it's sent and never reads gear.
```

**Why:** The game is built this way. Nothing says whether gear can change partway
through a dive; it's a default the build chose, not yet the user's word. A member on a
dive that hasn't ended can't be dismissed either; that's in Core Concept's change "A
member on a dive can't be dismissed, for now".

## Change: A piece's stats show in the picker and in the shop

> Proposed 2026-12-03 · for review

**Where:** `## Assignment`, first paragraph (and a new paragraph after it)

**Now says:**

```
Gear sits in the guild's stores rather than belonging to any one member. The player
assigns weapons and armour to members in the Dorms, a part of the guild hall where they
see a piece's stats and hand gear to members.
```

**Proposed:**

```
Gear sits in the guild's stores rather than belonging to any one member. The player
assigns weapons and armour to members in the Dorms, a part of the guild hall where they
hand gear to members. In the Dorms a piece's stats show while the player is picking a
piece for one of a member's slots: the slots themselves show what each holds, its class
and its condition, and none of its numbers. The picker shows each piece's exact numbers,
like Def 13–17, not a rough impression the way the recruiting board shows a candidate's
strengths. A member's own stats show with what their accessories add.

The shop shows a piece's stats too, before the player buys it. A piece isn't rolled until
it's bought, so Buy shows the bands its kind and class roll from: a weapon's damage band
or an armour piece's defence band, and its durability band. An accessory shows the stat
it raises and by how much, and a potion the band it heals or raises by. Sell shows the
piece's own numbers.
```

**Why:** Answered 2026-12-03, on the Dorms: "A gera pieces stats only show when picking
the item." That narrows the Dorms' "see a piece's stats" to the picker. The Dorms is
built this way: a member's slots show a piece's name, class and condition, and the picker
a slot opens shows each piece's range or raise and what the change does to the member's
figures. A member's stats showing with their accessories' raise is a default the build
chose, not yet the user's word. The picker showing a piece's exact numbers rather than a
rough impression is the user's answer of 2026-12-06: "Stay exact." That answers the
original's last open question, which "A question on what each armour type adds"
replaces. The shop showing a piece's stats before it's bought, and its own numbers when
it's sold, is settled 2026-12-08 with the shop's redesign, and the game is built this way.

## Change: Questions on shields and potions

> Proposed 2026-11-14 · for review

**Where:** `## Open Questions`, at the end of the list, after the two entries that "Two
questions on stores and condition" adds

**Now says:**

```
- Crafting a piece and fixing a broken one both take materials, which come as ores or
  herbs — the Dungeon doc covers where they come from — and it isn't said how much of
  either goes into which.
```

**Proposed:**

```
- Crafting a piece and fixing a broken one both take materials, which come as ores or
  herbs — the Dungeon doc covers where they come from — and it isn't said how much of
  either goes into which.
- When a Tank has no shield equipped, can it still use Shields Up?
- When a Brute hits the Tank, should it halve the Tank's whole defence, armour and shield
  together, or ignore the shield's part completely and leave the armour's part whole?
- On a dive, who fixes a Tank's shield in the field — the Armourer, the Blacksmith, or
  nobody, so shields are only repaired back at the guild hall?
- If a member comes home without drinking their potion, does it go back to the stores?
- When a member dies in the dungeon still holding their potion, does it come home the
  way their gear does, and is it lost if the whole party falls?
- Can a potion be sold back to the shop?
```

**Why:** None of the docs answers these, and the answers on shields and potions leave them
open. The game is built with a default for now on selling a potion back, in "For now the
shop sells healing potions and the five buffs", and on each shield question: a Tank
with no shield equipped can still use Shields Up; a Brute's hit quarters the Tank's
whole defence, every piece he wears included; and nobody repairs a shield on a dive,
because field repair isn't built yet.
On potions, answered 2026-12-03: "One shared pile no longer slotted item." A raid's
potions are one pile for the party and no member holds one, on a dive or off it, which
settles whether a potion behaves like gear in the guild hall and whether one can be
handed to or taken from a member on a dive. The default is that potions wait in the
stores and are packed only at the start of a raid, and every undrunk potion goes back to
the stores when the raid ends, unless the whole party fell on a dive. That's in The
Dungeon's change "Healing potions are packed at the start of a raid and come back at its
end, for now". The existing entries, and the pending changes to this list above, are
unchanged.

## Change: A question on what each armour type adds

> Proposed 2026-12-03 · for review

**Where:** `## Open Questions`, the original's last entry, which this replaces

**Now says:**

```
- Does the player see a piece's exact rolled range and durability in the Dorms, or only a
  rough impression the way the recruiting board shows a candidate's strengths?
```

**Proposed:**

```
- What does each of the eight armour types add — its Defence band at each class — and
  what do Boots give?
```

**Why:** The answer of 2026-12-03, in "Each member carries one weapon and three accessory
slots", names the eight armour types but doesn't say what any of them adds, and none of
the docs answers it. The game is built with a default for now, every figure a placeholder
kept in the game's tuning file: each type has a Defence band and a Durability band shaped
like the old armour's, the F-class Defence band doubling with each class up and a
piece's range rolled inside it, and Durability 60–120 at every class. The F-class Defence
bands are 1–6 for Rags and for Robes, 3–10 for Leather armour, 2–8 for Boots, 5–16 for
Chainmail, 6–18 for Platemail, 4–12 for the Shield and 5–16 for the Tower shield; Boots
add defence like any other type. The entry it replaces, on whether the Dorms show a
piece's exact numbers or a rough impression, is answered in "A piece's stats show in the
picker and in the shop". The pending changes to this list above are unchanged.

## Change: A span is counted in whole figures, ends included

> Proposed 2026-11-24 · for review

**Where:** `## Quality`, the paragraph beginning "A weapon carries two attributes"

**Now says:**

```
A weapon carries two attributes: an Attack Damage range and a Durability. Each kind of
weapon has its own Attack Damage range, and so does each class — the ranges differ per
kind so the damage comes out balanced across the combat types. But a weapon's range is not
a fixed figure for its kind and class: each kind at each class has a wider band, and an
individual piece's own range is drawn from inside that band when the piece is made, so two
pieces of the same kind and class are not the same. The span itself is rolled too, not
just where it sits in the band — one piece's range can come out wider or narrower than
another's, not only higher or lower within it. A span is never narrower than a quarter
of its band and never wider than half of it, so no piece comes out as a single flat
figure and none spans its whole band.
```

**Proposed:**

```
A weapon carries two attributes: an Attack Damage range and a Durability. Each kind of
weapon has its own Attack Damage range, and so does each class — the ranges differ per
kind so the damage comes out balanced across the combat types. But a weapon's range is not
a fixed figure for its kind and class: each kind at each class has a wider band, and an
individual piece's own range is drawn from inside that band when the piece is made, so two
pieces of the same kind and class are not the same. The span itself is rolled too, not
just where it sits in the band — one piece's range can come out wider or narrower than
another's, not only higher or lower within it. A span is never narrower than a quarter
of its band and never wider than half of it, so no piece comes out as a single flat
figure and none spans its whole band. A span and a band are both measured by how many
whole figures they cover, ends included: 2–4 covers three, and the knife's F-class band
of 2–12 covers eleven, so an F-class knife's range covers from three figures, like 2–4,
to five, like 2–6.
```

**Why:** The game is built this way, the user's going-ahead default, 2026-11-24. "A
quarter of its band" doesn't say how a span is measured. Measured as the gap between its
ends, 2–4 is 2 against the knife band's 10, under a quarter, so this doc's own example
of an F knife coming out 2–4 or 10–12 would break the rule; counted in whole figures,
ends included, it holds. Armour's range is measured the same way.

## Change: Gear is assigned in the Barracks

> Proposed 2026-12-09 · for review

**Where:** `## Assignment`, first paragraph

**Now says:**

```
Gear sits in the guild's stores rather than belonging to any one member. The player
assigns weapons and armour to members in the Dorms, a part of the guild hall where they
see a piece's stats and hand gear to members.
```

**Proposed:**

```
Gear sits in the guild's stores rather than belonging to any one member. The player
assigns weapons and armour to members in the Barracks, a part of the guild hall where
they see a piece's stats, hand gear to members and pay for a promotion.
```

**Why:** The Dorms is the Barracks — the same room renamed, the user's word on 2026-12-09,
in Core Concept's change "The Dorms is the Barracks". Nothing about assignment changes;
the room's name does, and promotion is now paid for in the same room, which is why this
sentence names it. What a promotion costs is in the Guild Members doc.

## Change: The question on a piece's numbers names the Barracks

> Proposed 2026-12-09 · for review

**Where:** `## Open Questions`, the entry beginning "Does the player see a piece's exact
rolled range"

**Now says:**

```
- Does the player see a piece's exact rolled range and durability in the Dorms, or only a
  rough impression the way the recruiting board shows a candidate's strengths?
```

**Proposed:**

```
- Does the player see a piece's exact rolled range and durability in the Barracks, or
  only a rough impression the way the recruiting board shows a candidate's strengths?
```

**Why:** The Dorms is the Barracks, in Core Concept's change "The Dorms is the Barracks".
The question itself is untouched and still open — only the room's name changes. The
pending changes to this list are unchanged.

## Change: A mission reads gear once, as it's sent

> Proposed 2026-12-09 · for review

**Where:** `## Assignment`, the paragraph beginning "Nothing stops the player giving a
member gear" (and the paragraph the pending change "A member's gear can't change during a
dive, for now" adds after it)

**Now says:**

```
Nothing stops the player giving a member gear of a higher class than the member's own
rank — a C-class piece on an F-rank diver is allowed.
```

**Proposed:**

```
Nothing stops the player giving a member gear of a higher class than the member's own
rank — a C-class piece on an F-rank diver is allowed.

For now a member's gear — weapon, armour and shield — can't be put on or taken off from
the moment the party goes into a dive until that dive ends, even while the player has
stepped back out to the guild hall. A member away on a mission can still have their gear
put on and taken off: a mission does read gear, but only once, as it's sent, and the
outcome is fixed at that moment — so a piece taken off a member already out changes
nothing about the mission they're on.
```

**Why:** Lead with this: the rule is unchanged and only its reason changes, because he
already has the conclusion — a member away on a mission can still have their gear put on
and taken off.

His word on what counts toward a team's power, "stats plus their gear". That makes a
mission read gear, which the pending note's stated reason denies. The sentence replaced,
from `EhrensDocs/Equipment.md:407-409`: "A member away on a mission can still have their
gear put on and taken off, since a mission's outcome is fixed when it's sent and never
reads gear."

The corrected reason: a mission reads gear once, as it's sent, and the outcome is fixed
there, so a change afterwards reaches nothing. It is the same reading that keeps saving
and loading unable to change a mission, in Core Concept's change "A mission's hidden power
decides it, against the team sent".

Gear being locked for a dive, the rest of that pending paragraph, is untouched, and so is
the original paragraph it hangs off. The pending change "Gear is assigned in the
Barracks" anchors on this section's first paragraph and is unchanged.

Nothing of this is built.
