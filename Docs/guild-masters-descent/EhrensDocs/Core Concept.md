# Core Concept — proposed changes

> **Status:** Change notes against `Core Concept.md`, for its owner to review. The original
> is not edited.

## Change: Three questions on the roster, injury and a new guild

> Proposed 2026-11-11 · for review

**Where:** `## Open Questions`

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Does the roster cap count specialists as well as divers?
- If an already-injured member is injured again, what happens to the time left on the
  injury?
- Does a new guild start with any members or gear, or only gold?
```

**Why:** None of the docs answers these, and the guild's roster, injuries and starting
state all need an answer. The existing entry is unchanged.

## Change: How time away is counted

> Proposed 2026-11-11 · for review

**Where:** `## Time`, first paragraph (new paragraphs after it)

**Now says:**

```
Time passes in real time, and it keeps passing while the game is closed — missions
complete, injuries heal, and lost health is recovered while the player is away.
```

**Proposed:**

```
Time passes in real time, and it keeps passing while the game is closed — missions
complete, injuries heal, and lost health is recovered while the player is away.

Every second counts once, whether the game was open, sitting in the background or
closed: an injury heals by exactly the time that has passed since it happened. The
clock is real time, so changing time zone, or the clocks going forward or back for
summer time, neither adds time nor takes it away.

For now, there's no limit on how much time away counts — a player gone for a month
comes back to a month's healing. And if the phone's clock is set back, the guild's time
stands still until the clock catches up to where it was, so setting it back and then
forward again never counts the same time twice.
```

**Why:** No doc said how time away is counted, and the game now counts it. The existing
paragraph is unchanged. Everything that moves while the player is away moves by this one
count: injuries healing, lost health coming back, the recruiting board's and the mission
board's restocks, the missions that are out, the potion the Alchemist is making and the
weapon the Blacksmith is making. The two "for now" rules are defaults, not
yet the user's word. With no limit, setting the phone's clock forward heals the guild
early and brings missions home early; nothing guards against that.

## Change: Missions are in the first version, as F-rank jobs that pay gold

> Proposed 2026-11-14 · for review

**Where:** `## Missions`, last paragraph (new paragraphs after it)

**Now says:**

```
The intent is that mission rewards keep the guild going but don't advance it — the climb
comes from milestone quests and from what the dungeon yields.
```

**Proposed:**

```
The intent is that mission rewards keep the guild going but don't advance it — the climb
comes from milestone quests and from what the dungeon yields.

Missions are in the first version. Every mission is rank F, since the guild doesn't rise
above F in the first version. For now the board holds a handful of missions and is
stocked the first time it's opened. It restocks on a timer, open or closed: a restock
replaces every mission still on it, and a mission that's sent leaves the board and isn't
replaced until the next restock. A restock never touches a mission that's already out.

A mission takes at least its stated number of members; every member beyond it takes 5%
off the gold the mission pays. Divers and specialists can both go. A member already out
on a mission, or in a dive that hasn't ended, can't be sent. Sending costs nothing, and
for now a mission can't be called back early: once it's sent it runs its full length
unless it's finished with soul gems.

For now a mission that succeeds pays gold and experience — no items, no materials, no
gear — and one that succeeds, sent or played, can also find a dungeon, as The Dungeon
doc's `## Finding Dungeons` says. A mission that fails pays nothing, and every member
sent comes home injured. A mission that ends while the player is away has already paid,
or already injured its members, by the time they're back, and an injury from it has
already healed by the time since the mission ended. No one dies on a mission, since no
member is below F. A mission that's sent doesn't touch health or wear gear.

For now, while a member is out on a mission they can't be taken on a dive, sent on
another mission, be promoted or be dismissed — not until they're back. Their gear can
still be put on and taken off while they're out, since the mission read it only as it
was sent; it can't be changed while they're in a dive. The next time the hall is shown
after a sent mission ends, a notice says how it went: the gold and experience it paid,
or who came home injured.

How many missions can run at once, how many the board offers, how often it restocks, how
long a mission takes and what it pays are all placeholders, to be balanced later.
```

**Why:** The user, 2026-11-14: "I need a way to send my guys out onto other missions to
make money." That brings missions into the first version, and the game is built this
way. Ranks above F stay out of the first version, the user's word on 2026-11-11.
The original says what a mission is, what decides it, what failing costs and what it
pays. It doesn't say how the board fills, whether a mission's member count is exact, or
what the player can do with a member who is away. Every "for now" in the
new paragraphs is a default the build chose, not yet the user's word, and each one is
proposed as a question in "Questions on missions' defaults". The existing paragraphs are
unchanged: the longer-term design stands, with ranks above F, items, materials, gear,
milestone quests and the Herbalist's and Miner's yield. Finding a dungeon on a mission,
sent or played, is in the first version, in The Dungeon's change "How a dungeon is found
and claimed on the find route, for now".

## Change: Questions on missions' defaults

> Proposed 2026-11-14 · for review

**Where:** `## Open Questions`, at the end of the list

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Can a mission bring back gear in the first version?
- How does the mission board fill and refill?
- Can a mission be called back early?
- Can a member who is in a dive that hasn't ended be sent on a mission?
- How does the player learn that a mission finished, and how it went?
```

**Why:** The game is built with a default for now on each of these, in "Missions are in
the first version, as F-rank jobs that pay gold", and none of the docs settles them. The
pending "Three questions on the roster, injury and a new guild" change to this list is
unchanged.

## Change: A member on a dive can't be dismissed, for now

> Proposed 2026-11-15 · for review

**Where:** `## The Recruiting Board`, the paragraph beginning "A member can be dismissed"

**Now says:**

```
A member can be dismissed to make room on the roster. The gold spent recruiting and
promoting that member is lost.
```

**Proposed:**

```
A member can be dismissed to make room on the roster. The gold spent recruiting and
promoting that member is lost.

For now a member who is in a dive that hasn't ended can't be dismissed, even while the
player has stepped back out to the guild hall — not until the dive ends, the same as a
member away on a mission.
```

**Why:** The game is built this way. Dismissing a member partway through a dive can break
the save. It's a default the build chose, recorded as cheap to change and not yet the
user's word, and it's proposed as a question in "A question on dismissing a member on a
dive".

## Change: A question on dismissing a member on a dive

> Proposed 2026-11-15 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries that "Questions on
missions' defaults" adds

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Can a member who is in a dive that hasn't ended be dismissed?
```

**Why:** The game is built with a default for now, in "A member on a dive can't be
dismissed, for now", and none of the docs settles it. The pending changes to this list
above are unchanged.

## Change: A mission can be played as a battle, for now

> Proposed 2026-11-16 · for review

**Where:** `## Missions`, after the paragraphs that "Missions are in the first version, as
F-rank jobs that pay gold" adds

**Now says:**

```
The intent is that mission rewards keep the guild going but don't advance it — the climb
comes from milestone quests and from what the dungeon yields.
```

**Proposed:**

```
The intent is that mission rewards keep the guild going but don't advance it — the climb
comes from milestone quests and from what the dungeon yields.

Every mission on the board can be sent, or played: fought as a battle by the player, with
the members picked for it, on the same battle screen a dive uses. Play is refused whenever
Send would be, a free mission slot included, and a refused play changes nothing. The
mission leaves the board the moment the battle starts, so a played mission can't
be played again, won or lost — a claim mission is the one exception. For now there's no
planning step: the members are placed the way the Dungeon Board places them, and the
fight is in the meadow, since a mission is above ground.

A played mission fields monsters drawn the way a dungeon's are, at the mission's
rank, and how many depends on its secret variance: one fewer than the members it needs
(never fewer than one) if it turned out easier, the same number if it's as stated, one
more if it turned out harder. A mission isn't a floor, so
its monsters aren't built from a floor's power: each has its type's starting stats,
carries no gear, since there's no floor for the chance to come from, and its kill pays
its rank's value in full. Nor is it one of a dungeon's sets of floors, so each monster's
type is any of the six combat types, not one from a set's pool. Neither the monsters nor
the variance shows before the fight.

The battle plays by every rule any battle has. Gear wears as it's used, and the party
drinks from a pile packed for the mission alone, as in any battle: for now one healing
potion for each member sent, while the stores last, and no buffs. The wear and the
potions drunk stay that way after the mission, and every potion left undrunk goes back
to the stores.
Kills pay experience as in any combat, to the members still standing when it ends; a
retreat pays none.

A played mission has no timer: it ends the moment its battle does, and it never
shows among the missions out. A win pays the mission's gold at once, less the cut for any
extra members, and nothing else; an ordinary mission that's won can also find a dungeon,
as The Dungeon doc's `## Finding Dungeons` says. No one dies on a played mission: a
member brought to no health drops out of the fight rather than dying, and comes home at 1
health, injured and still on the roster. A loss, a stand-off or a retreat pays nothing,
and every member sent comes home injured; a won mission injures only those who dropped
out. Every member still standing when the battle is decided is back at full health.
Leaving with the Retreat button is a retreat, and so is quitting from the pause pop-up;
once the battle is decided neither one can undo it. The battle's result says how it went,
a dungeon found included, so the hall's notice adds nothing.

The battle itself isn't saved, and the save doesn't change. If the game is closed partway
through, the mission is gone, unpaid, and nobody is injured, and the potions packed for
it are back in the stores, less any drunk. For now its fighters keep the health they had
when the game closed, one brought to no health coming back with 1, and heal from there at
home.
```

**Why:** The user, 2026-11-15: "i need a way to actually fight with out going into the
doungon to make some chash on my own. Allow me to auto a mission whcih it currently does
or let me run through it. from the mission board." The game is built this way. Kills
paying experience and gear wearing follow the originals' `## Levels and Experience` in
Guild Members and `## Durability` in Equipment, which govern any combat, so "Missions are
in the first version, as F-rank jobs that pay gold" says only that a mission that's sent
doesn't wear gear. Every "for now" here is a default the build chose, not yet the user's
word, and each one is proposed as a question in "Questions on played
missions". The original lets the player pause; the pop-up and quitting from it are the
game's, and quitting is a retreat. What a played mission
packs is a default too, proposed as a question in The Dungeon's change "Questions on
carrying". A member who drops out coming home at 1 health and injured, and a won mission
injuring only those who dropped out, follow the original's `## Missions`.
A won mission finding a dungeon follows the original's `## Finding Dungeons` in The
Dungeon. A played mission's monsters taking any of the six types follows from The
Dungeon's pools belonging to a dungeon's sets of floors.

## Change: Questions on played missions

> Proposed 2026-11-16 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries that "A question
on dismissing a member on a dive" adds

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Who shares a played mission's kill experience? The default is the members still
  standing when it ends, as in a dive, so a loss pays none, a stand-off pays for its
  kills, and a retreat pays nothing.
- Should a played mission bring back items, materials or gear as well as gold, as the
  original docs say missions do? The default is gold only, until there is a rule for what
  and how much.
- When a played mission ends in a stand-off, are the members injured as on a loss, or do
  they come home fine with no pay? The default is injured.
- If the game is closed partway through a played mission, the default loses the mission
  with no pay and no injury, so closing the game dodges a loss's injury. Should a cut-off
  battle count as a retreat instead? That would need a change to the save.
- If the game is closed partway through a played mission, its fighters keep the health
  they had when it closed, rather than coming back at full as the members still standing
  do once its battle is decided. Should a cut-off battle send them home at full too? The
  default is they keep it.
```

**Why:** The game is built with a default for now on each of these, in "A mission can be
played as a battle, for now", and none of the docs settles them. The pending changes to
this list above are unchanged.

## Change: A guild with no members and no way to hire gets nothing, for now

> Proposed 2026-11-17 · for review

**Where:** `## The Economy`, the first paragraph (a new paragraph after it)

**Now says:**

```
Gold is the money in the game, and soul gems are the second. The guild can't go into
debt: its gold and its soul gems never drop below zero, and a payment the guild can't
cover doesn't happen — nothing changes.
```

**Proposed:**

```
Gold is the money in the game, and soul gems are the second. The guild can't go into
debt: its gold and its soul gems never drop below zero, and a payment the guild can't
cover doesn't happen — nothing changes.

For now nothing happens when the guild is stuck. If every member has died, the gold and
the soul gems are each under the cheapest hire's price in that currency, and nothing in
the stores sells for enough to make up the gold, the game gives no help — no free
recruit, no gold trickling in, and no screen saying the guild has fallen. The player is
better off starting a new game. This will change later.
```

**Why:** The user, 2026-11-17: "For now nothing at this point a user is better off starting
a new game. This will be changed later." No doc said what happens to a guild with no
members and no money. Death is permanent and the guild can't go into debt, so a guild in
this state can never move again. A guild with even one living member is never stuck,
because missions cost nothing to send and pay gold, and neither is one holding the gem
price of a hire, since a hire can be paid in soul gems instead of gold. Starting a new game
over the stuck save already asks the player first, as the Platform doc's save slots say.
The existing paragraph is unchanged.

## Change: Lost health heals at home, for now

> Proposed 2026-11-24 · for review

**Where:** `## The Mead Hall`, first paragraph (new paragraphs after it)

**Now says:**

```
Health lost on a dive doesn't come back at once — a member that comes home hurt needs
time to heal, the same as an injury. With no Cook in the guild, health comes back on its
own at 1 point a minute, and there is nothing to pay for — waiting is all there is. The
mead hall is a room in the hall where the player pays gold to speed that up: recovery
happens on its own given time, and gold buys it sooner.
```

**Proposed:**

```
Health lost on a dive doesn't come back at once — a member that comes home hurt needs
time to heal, the same as an injury. With no Cook in the guild, health comes back on its
own at 1 point a minute, and there is nothing to pay for — waiting is all there is. The
mead hall is a room in the hall where the player pays gold to speed that up: recovery
happens on its own given time, and gold buys it sooner.

A member comes home from a dive with the health they ended it on, however it ended —
from a rest area, on a retreat or in a stand-off. From then on they get 1 point back for
every full minute, up to their maximum and never past it. The minute is counted the way
all time away is: open, in the background or closed, every second counts once. Part of a
minute is never lost; it carries over to the next point, across saving and loading too.

Only time at home counts. Time a member spends in a dive that hasn't ended, or in a
played mission whose battle isn't decided, heals them nothing, whether the game is open
or closed. A member out on a sent mission keeps healing, the same as one in the hall.
Once a played mission's battle is decided, a member still standing is back at full
health, and one who dropped out heals from 1 at home, the count starting at the
battle's end.

A member heals at 1 point a minute whenever the mead hall isn't healing them. A
member at half health or above can still be sent on a dive or a mission; below half they
are unavailable, the way an injured member is, and the player is warned when a member
they are sending is hurt but still eligible. Lost health and an injury heal
on their own counts, and neither pauses or speeds up the other; the mead hall heals lost
health only.

Half health means half the member's maximum as it stands, gear included, and exactly
half can go: 50 of 100 can be sent, 49 of 100 can't. It holds for divers and specialists
alike, and everywhere an injury refuses: picking a member for a dive, entering or
re-entering a dungeon, sending or playing a mission, and picking a saved team. It's read
only as members are sent, so a member who drops below half in a dive or a played battle
carries on. Putting on Constitution gear raises the maximum but not the health, so it can
take a member below half.

For now the warning is in the member pickers on the dungeon board and the mission board,
and there's no confirm step when the player sends, plays or enters. A member below half
can't be picked, and their row wears a red "Low health" chip; one who is injured as well
reads "Injured". A member who can go but has lost health wears a neutral "Hurt" chip
beside the tick box, picked or not. Where more than one applies, the first wins: Injured,
then Low health, then On a mission, On the dive, Party full or Crew full, and Hurt last.
```

**Why:** The game is built this way. The original says lost health comes back at 1 point
a minute and keeps coming back while the game is closed, and that a dive doesn't advance
while closed, but not what time counts toward a member's healing while they're away
fighting, or what becomes of part of a minute. Lost health comes back by the same count
as everything else time moves, in "How time away is counted". A member on a sent mission
healing, and a played mission still sending its members home at full, are the user's word
on 2026-11-24; the one exception, a member who drops out coming home at 1 health, is the
original's `## Missions`. The "for now" rules are defaults the build chose, not yet the
user's word.
The half-health line is the original's, and where it's read follows its "the way an
injured member is". How the warning shows, a chip in the pickers rather than a confirm,
and the order of the reasons, are defaults the build chose (queue item #286), not yet the
user's word, and cheap to change.

## Change: The mead hall's paid healing has a switch

> Proposed 2026-12-04 · for review

**Where:** `## The Mead Hall`, last paragraph (new paragraph after it)

**Now says:**

```
The mead hall works on every member that needs healing at once, not one at a time. Each
member being healed is charged for each minute, so what a minute costs is the Cook's
price multiplied by however many members it's healing at once — a whole party is put
right in the time a single member alone would take.
```

**Proposed:**

```
The mead hall works on every member that needs healing at once, not one at a time. Each
member being healed is charged for each minute, so what a minute costs is the Cook's
price multiplied by however many members it's healing at once — a whole party is put
right in the time a single member alone would take.

Paid healing has a switch, and the player turns it on and off as they wish. The switch
is saved, so it stays where the player left it. While it's on, the mead hall keeps
healing and charging while the game is closed, the same as while it's open. When the
gold runs out the paid healing stops, but the switch stays on: once there is gold again
it starts back up on its own, unless the player has switched it off. While paid healing
is stopped or switched off, health still comes back on its own at 1 point a minute.
```

**Why:** The user, 2026-12-04: "Yes it should keep going while the game is closed" and
"Im thinking the user can turn it off and on as they wish when goal runs out the healing
stops but the switch stays on. so once their is more gold it resumes on its own unless
its switched off". The original says the player pays gold at the mead hall to heal
sooner, and what a minute costs, but not whether the player switches paying on or it
happens on its own, what happens when the gold runs out, or whether it runs while the
game is closed. Time closed counts the way all time away does, in "How time away is
counted". The last sentence, that the free 1 point a minute still comes back while paid
healing is stopped or switched off, is a reading, not the user's words: it follows the
original's "recovery happens on its own given time, and gold buys it sooner". The
existing paragraph is unchanged.

## Change: How the mead hall runs, for now

> Proposed 2026-12-05 · for review

**Where:** `## The Mead Hall`, after the paragraph that "The mead hall's paid healing has a
switch" adds

**Now says:**

```
The mead hall works on every member that needs healing at once, not one at a time. Each
member being healed is charged for each minute, so what a minute costs is the Cook's
price multiplied by however many members it's healing at once — a whole party is put
right in the time a single member alone would take.
```

**Proposed:**

```
The mead hall works on every member that needs healing at once, not one at a time. Each
member being healed is charged for each minute, so what a minute costs is the Cook's
price multiplied by however many members it's healing at once — a whole party is put
right in the time a single member alone would take.

Paid healing has a switch, and the player turns it on and off as they wish. The switch
is saved, so it stays where the player left it. While it's on, the mead hall keeps
healing and charging while the game is closed, the same as while it's open. When the
gold runs out the paid healing stops, but the switch stays on: once there is gold again
it starts back up on its own, unless the player has switched it off. While paid healing
is stopped or switched off, health still comes back on its own at 1 point a minute.

The mead hall's door stands on the guild hall's map, drawn as the missing-art stand-in
until its art is approved. For now a new guild starts with the switch off and the
station empty, and hiring a Cook doesn't put it there: the player picks the Cook at the
mead hall, or No Cook to leave the station empty. A Cook away on a dive or a mission can
be picked, but it heals no one until it's home. An injured Cook at home still works its
station. If the assigned Cook is dismissed or dies, the station is left empty and the
switch stays where it was.

For now a member the mead hall heals gets the Cook's heal that minute in place of the
free point, not on top of it, and is charged the full price even when they need fewer
points than it restores. The Cook heals itself the same way. A member out on a sent
mission isn't in the hall, so the mead hall doesn't heal them; they keep the free point.

Each member is healed on their own minute, so when the gold can't cover everyone, the
members whose minute comes first are healed and the rest get the free point. Paid
healing runs again as soon as the gold covers one member's heal. The Cook's Luck check
is made only on a heal the gold covers, so while paid healing is stopped or switched
off no member is healed in full for free. The check pulls from the bag the Cook fights
with, so a token spent at the mead hall is gone from its next battle.

For now the mead hall's minutes are counted whenever the game catches up on time, the
same as everything else time moves. Each catch-up is charged from the gold, and heals the
members and the Cook at home, as they stood when it began: gold a mission pays during
it, or a member coming home, counts from the next one. So after a long time away, paid
healing can sit idle where it could have run. Changing the switch or the Cook, or
dismissing any Cook, catches up first, so the minutes already gone are charged as things
stood; a pick or a dismissal that's refused catches up nothing. Spending gold anywhere
else doesn't catch up first, so those minutes are charged from whatever gold is left
when they're next counted. Coming back says nothing about what the mead hall healed or
spent while away.
```

**Why:** The game is built this way (queue item #189). The original says the mead hall is
a room, that the assigned Cook's work counts, what a heal restores and costs, and that
every hurt member is healed at once; "The mead hall's paid healing has a switch" says when
paid healing runs. None of it says where the room is, where the switch and the station
start, what happens when the gold covers some members but not all, whether the Cook's free
full heal needs gold, or when a minute's gold is taken. The door on the map is the user's
brief for #189. Every "for now" is a default the build chose, not yet the user's word, and
the ones most likely to matter are proposed as questions in "Questions on the mead hall's
defaults". The pending switch paragraph is unchanged.

## Change: Questions on the mead hall's defaults

> Proposed 2026-12-05 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries that "Questions on
played missions" adds

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Should the mead hall start switched on, or put the first Cook hired at the station by
  itself? The default is off and empty, until the player picks.
- Should a heal cost less when the member needs fewer points than it restores? The
  default is the full price.
- When the gold can't cover every hurt member, who is healed first? The default is
  whoever's minute comes first.
- Does the mead hall heal a member out on a sent mission? The default is no; they get the
  free point.
- Can the Cook's Luck check heal a member in full while paid healing is stopped for gold?
  The default is no.
- Gold a mission pays while the player is away only reaches the mead hall at the next
  catch-up, so paid healing can sit idle after a long time away. Should it start the
  moment the gold arrives instead? The default is it waits.
- Should coming back after time away say what the mead hall healed and spent? The default
  says nothing.
```

**Why:** The game is built with a default for now on each of these, in "How the mead hall
runs, for now", and none of the docs settles them. The pending changes to this list above
are unchanged.

## Change: The recruiting board shows exact stat numbers

> Proposed 2026-12-09 · for review

**Where:** `Core Concept.md`, the recruiting board paragraph (the one starting "A candidate
on the board shows its type and its rank or tier plainly")

**Now says:**

```
A candidate on the board shows its type and its rank or tier plainly, along with a rough
impression of where its strengths lie — promising, unremarkable, that kind of thing. There
are no exact stat numbers.
```

**Proposed:**

```
A candidate on the board shows its type and its rank or tier plainly, along with a rough
impression of where its strengths lie — promising, unremarkable, that kind of thing — and
its exact stat numbers: Strength, Dexterity, Constitution, Intelligence and Luck, so the
player can see what they're paying for.
```

**Why:** The user's call: "I like to see the stats give me the information." The new
recruiting board draws the exact numbers in the candidate's detail panel, and the game now
shows them.

## Change: How a mission's hidden power is drawn, and what a team's gear is worth

> Proposed 2026-12-11 · for review

**Where:** `## Missions`, the paragraph beginning "The team sent is measured against that
power" (new paragraphs after it)

**Now says:**

```
The team sent is measured against that power. A team's power is every member's five base
stats added up, plus what their gear is worth, a piece being worth the middle of its
rolled range — specialists counted the same as divers. A team at or above the mission's
hidden power succeeds; a team below it fails. The team's power is read as the mission is
sent and the outcome is fixed there, so nothing afterwards can change it: taking a
member's gear off while they're away, saving and loading, and how often the game is opened
while the mission runs all leave a mission already out exactly as it was sent.
```

**Proposed:**

```
The team sent is measured against that power. A team's power is every member's five base
stats added up, plus what their gear is worth, a piece being worth the middle of its
rolled range — specialists counted the same as divers. A team at or above the mission's
hidden power succeeds; a team below it fails. The team's power is read as the mission is
sent and the outcome is fixed there, so nothing afterwards can change it: taking a
member's gear off while they're away, saving and loading, and how often the game is opened
while the mission runs all leave a mission already out exactly as it was sent.

A mission's hidden power is fixed the moment it appears on the board, and a mission
that's sent keeps it. What the rank suggests is 30 points for each member the mission
needs at F, doubling at each rank up the way an enemy's baseline cost does. The hidden
power is a whole number of points drawn evenly from 50% below that to 50% above it, both
ends included. The same figure says whether the mission turned out easier, as stated or
harder: within 10% of what the rank suggests, either side and ends included, it's as
stated; below that it's easier, and above it harder. The 30, the 50% and the 10% are
placeholders; the doubling by rank is not.

A piece's middle rounds up when it falls on an exact half, the same as an enemy's gear. A
ring, the amulet or the charm has no rolled range, so it's worth the set amount it raises
its stat by. Boots and a broken piece are worth nothing.
```

**Why:** The user, 2026-12-11, settled the suggested power and its doubling by rank, the
spread, how the hidden power reads as easier, as stated or harder, and what rings, the
amulet, the charm, boots and broken pieces are worth. The game is built this way. The
original says the hidden power sits above or below what the rank suggests, and that a
played mission's monster count goes by whether it turned out easier, as stated or harder,
but not what the rank suggests, how far off it the power can sit, how that reads as
easier or harder, or what a piece with no rolled range is worth. The half rounding up is
the rule enemy gear already uses, in The Dungeon's change notes.

## Change: How a sent mission's experience is shared and reported

> Proposed 2026-12-11 · for review

**Where:** `## Missions`, the paragraph beginning "The next time the hall is shown after a
sent mission ends" (new paragraph after it)

**Now says:**

```
The next time the hall is shown after a sent mission ends, a notice says how it went. A
mission that succeeded reports the gold and the experience it paid, and, when it found a
dungeon, that the dungeon is there and a claim mission for it is waiting on the board. A
mission that failed reports who came home injured, and has no gold and no experience to
report. The notice is for a mission that was sent: a mission played as a battle is
reported by its own battle result instead, which is where the player sees how that one
went.
```

**Proposed:**

```
The next time the hall is shown after a sent mission ends, a notice says how it went. A
mission that succeeded reports the gold and the experience it paid, and, when it found a
dungeon, that the dungeon is there and a claim mission for it is waiting on the board. A
mission that failed reports who came home injured, and has no gold and no experience to
report. The notice is for a mission that was sent: a mission played as a battle is
reported by its own battle result instead, which is where the player sees how that one
went.

A sent mission's experience is paid when it ends, with its gold, and each member's share
is exact and never rounded. A member already at their level cap takes nothing, and the
others' shares don't grow to make up for it. The stats a level-up raises come out the
same however the time away was counted and however often the game was saved and loaded.
The notice gives the whole mission's experience, not each member's share, to the nearest
tenth: 50 points of hidden power at F reads 0.8.
```

**Why:** The user, 2026-12-11: the notice shows the whole mission's experience to one
decimal place. The game is built this way. The original says a sent mission's experience
is split equally and that the notice reports it, but not whether the split rounds, what a
member at the level cap does with a share, or how the figure is shown. The exact split
follows Guild Members' change note that what a kill pays is exact and never rounded. A
capped member's share going unspent is a default the build chose, not yet the user's
word.

## Change: What a mission pays, and how the board shows it, for now

> Proposed 2026-12-16 · for review

**Where:** `## Missions`, the paragraph beginning "A mission takes at least its stated number
of members" (new paragraphs after it)

**Now says:**

```
A mission takes at least its stated number of members, not exactly that many — every
member beyond the stated number takes 5% off the gold the mission pays, because the
extras have to be paid, so sending more buys a better chance at the cost of the reward.
Divers and specialists can both go. A member already out on a mission, or in a dive that
hasn't ended, can't be sent, and a member out on a mission can't be promoted or dismissed
either, not until they're back.
```

**Proposed:**

```
A mission takes at least its stated number of members, not exactly that many — every
member beyond the stated number takes 5% off the gold the mission pays, because the
extras have to be paid, so sending more buys a better chance at the cost of the reward.
Divers and specialists can both go. A member already out on a mission, or in a dive that
hasn't ended, can't be sent, and a member out on a mission can't be promoted or dismissed
either, not until they're back.

A mission's gold is its hidden power times a figure for each point, rounded down to whole
gold, so it's fixed the moment the mission appears on the board, the same as the hidden
power. For now that figure is 1 gold a point, a placeholder. The rank needs no figure of
its own, since the hidden power already doubles at each rank. A claim mission has no
hidden power and pays no gold.

The board shows that gold as a band beside the rank, never as a figure: rich when the
mission turned out harder, fair when it's as stated, poor when it turned out easier, read
by the same 10% either side of what the rank suggests. A claim mission shows no band. No
exact gold for a mission on the board shows anywhere before it's sent, the member picker
included, and the board and the picker both say the stated number is the least that can
go.

For now no mission takes more than 15 members, the most a party holds. The cuts for
extra members add up against the full gold, so two extras take 10%, and what's left
rounds down to whole gold, though a mission that pays anything never pays under 1. The
cut comes off a played mission's gold as well as a sent one's. Once more members are
picked than the mission states, the picker shows the cut as a percentage, "-10% pay",
never as gold.

What a sent mission pays, its cut included, is fixed as it's sent. For now a mission
that's out shows its band in the Crews out drawer, not its gold, since the exact figure
would give the hidden power away. The hall's notice, and a played mission's battle
result, give the exact gold paid after the cut.
```

**Why:** The game is built this way (queue item #285). The original says a mission's gold
follows its hidden power, that the board shows it as rich, fair or poor rather than a
figure, and that every extra member takes 5% off the gold. It doesn't say what a point of
hidden power is worth, which band goes with which reading, how many members a mission can
take, how the cuts add up or round, or what the player sees of the pay once a mission is
picked or sent. The 1 gold a point is a placeholder. Rich, fair and poor following harder,
as stated and easier, and every "for now", are defaults the build chose, not yet the
user's word, and each is proposed as a question in "Questions on mission pay". The cut on
a played mission departs from the original's "the mission's own gold is paid in full
besides"; it's there so a played mission can't take a full party at no cost. The existing
paragraph is unchanged.

## Change: Questions on mission pay

> Proposed 2026-12-16 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries that "Questions on
the mead hall's defaults" adds

**Now says:**

```
- What changes at each rank from F to SSS?
- What does a soul gem cost in real money, and are gems sold in bundles?
- What does recruiting cost in gold, at any rank? No doc says.
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- What does a soul gem cost in real money, and are gems sold in bundles?
- What does recruiting cost in gold, at any rank? No doc says.
- Does the 5% for each extra member come off a played mission's gold too, or is a played
  mission's own gold paid in full whoever goes? The default takes it off.
- Do the cuts add up, so two extras take 10%, or does each take 5% of what's left? The
  default adds them up, rounds down to whole gold, and never pays under 1 gold.
- What's the most members a mission takes? The default is 15, the most a party holds.
- Once a mission is out, should the Crews out drawer show its gold? The default shows
  only its band, since the gold would give the hidden power away.
- How does the player see what extra members cost before sending? The default shows the
  cut as a percentage in the member picker, never as gold.
```

**Why:** The game is built with a default for now on each of these, in "What a mission
pays, and how the board shows it, for now", and none of the docs settles them. The first
is a tension in the original's `## Missions`, which has every extra member take 5% off
"the gold the mission pays" and a played mission's own gold "paid in full besides". The
pending changes to this list above are unchanged.

## Change: Questions on what a hire costs in soul gems

> Proposed 2026-12-16 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries that "Questions on
mission pay" adds

**Now says:**

```
- What changes at each rank from F to SSS?
- What does a soul gem cost in real money, and are gems sold in bundles?
- What does recruiting cost in gold, at any rank? No doc says.
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- What does a soul gem cost in real money, and are gems sold in bundles?
- What does recruiting cost in gold, at any rank? No doc says.
- What does recruiting cost in soul gems, at any rank or tier? No doc says. The default
  is 2 at F or Novice, 3 at E or Apprentice, 5 at D or Journeyman, then 10 at C or Adept
  and doubling each rank or tier to 320 at SSS.
- Does a specialist's gem price differ from a diver's at the same rank or tier, the way
  its gold price does? The default is one gem price for both.
```

**Why:** A hire can be paid in soul gems instead of gold, as `## The Recruiting Board`
says, so the game has a gem price for every rank and tier, and no doc gives a figure.
Each default is a placeholder the build chose, not yet the user's word. The pending
changes to this list above are unchanged.

## Change: Soul gems finish a wait at once, for now

> Proposed 2026-12-16 · for review

**Where:** `## The Economy`, the paragraph beginning "Soul gems come two ways" (new
paragraphs after it)

**Now says:**

```
Soul gems come two ways: they drop in dungeons past E rank, covered in the Dungeon doc,
and they can be bought with real money — a bought gem and a found gem are the same gem,
one currency and one balance, so a patient guild reaches anything a paying one can, more
slowly. They're spent on raising a member's rank, from D rank up, on hiring a recruit —
never required there, but available as the player's choice at any rank — and on
finishing a wait instantly: an injury, a heal, or a mission timer. Gold already speeds an
injury, so gems are the faster version of a lever the game already has. The Guild Members
doc has what a promotion costs, and the Recruiting Board above has what a recruit costs.
```

**Proposed:**

```
Soul gems come two ways: they drop in dungeons past E rank, covered in the Dungeon doc,
and they can be bought with real money — a bought gem and a found gem are the same gem,
one currency and one balance, so a patient guild reaches anything a paying one can, more
slowly. They're spent on raising a member's rank, from D rank up, on hiring a recruit —
never required there, but available as the player's choice at any rank — and on
finishing a wait instantly: an injury, a heal, or a mission timer. Gold already speeds an
injury, so gems are the faster version of a lever the game already has. The Guild Members
doc has what a promotion costs, and the Recruiting Board above has what a recruit costs.

Each of those waits is its own purchase, and finishing one never shortens another: an
injury and lost health heal on their own counts, so finishing an injury leaves the
member's health as it is, and finishing the heal leaves an injury as it is. Finishing a
wait gives exactly what the wait would have given at its end, only now. A finished injury
is gone. A finished heal brings the member to full health. A finished mission ends as if
its timer had run out this moment: its outcome is still the one fixed when it was sent,
so a success pays its gold and experience and can find a dungeon, and a failure sends
every member home injured, the injury starting now; the members and the slot are free at
once, and the hall's notice reports it the way it reports any sent mission.

A finish is paid in soul gems only, never gold, and the gold that speeds an injury keeps
its price: the player pays one or the other, never both. For now the price is 1 soul gem
for every started 10 minutes of the wait left, never less than 1, the same for all three
waits, a placeholder. The time left is read as the player taps, once time has caught up,
so a wait that ran out in the meantime costs nothing. Lost health is priced at the free 1
point a minute to full, never at the mead hall's faster rate. Lost health can be finished
only while it's healing: not for a member in a dive that hasn't ended or in a played
mission whose battle isn't decided, but a member out on a sent mission can be. Only a
sent mission can be finished, since a played mission has no timer. For now there's no
confirm step: a finish pays on the tap.
```

**Why:** The game is built this way (queue item #288). The original says soul gems finish
an injury, a heal or a mission timer, but not what that costs, how the time left is read,
whether finishing one wait touches another, or what a finished mission pays. A finished
mission keeping the outcome fixed at the send follows the original's `## Missions`. The
price and every "for now" are defaults the build chose, not yet the user's word; the
price is proposed as a question in "Questions on finishing a wait with soul gems". The
existing paragraph is unchanged.

## Change: A finished mission timer doesn't run its full length

> Proposed 2026-12-16 · for review

**Where:** `## Missions`, the paragraph beginning "Sending costs nothing" and the paragraph
beginning "Mission failure normally results"

**Now says:**

```
Sending costs nothing, and for now a mission can't be called back early: once it's sent
it runs its full length. A mission that's sent doesn't touch a member's health or wear
their gear. A mission that ends while the player is away has already paid, or already
injured its members, by the time they're back, and an injury from it has already healed
by the time since the mission ended.
```

```
Mission failure normally results in an injured status, not death — members abandon a
mission before dying. An injured member is out of action until healed — they can't be sent
on a mission or taken on a dive. They recover on their own for free, though slowly — or
the player can pay gold to speed it up. Gold only reaches the injury: a mission timer runs
its full length whatever the player pays. The exception: sending an individual member
whose own rank or tier is below the mission's rank, even one the guild as a whole is
otherwise suited for, carries a chance that member is killed.
```

**Proposed:**

```
Sending costs nothing, and for now a mission can't be called back early: once it's sent
it runs its full length unless it's finished with soul gems, as `## The Economy` says. A
mission that's sent doesn't touch a member's health or wear their gear. A mission that
ends while the player is away has already paid, or already injured its members, by the
time they're back, and an injury from it has already healed by the time since the
mission ended.
```

```
Mission failure normally results in an injured status, not death — members abandon a
mission before dying. An injured member is out of action until healed — they can't be sent
on a mission or taken on a dive. They recover on their own for free, though slowly — or
the player can pay gold to speed it up. Gold only reaches the injury: a mission timer runs
its full length whatever gold the player pays. The exception: sending an individual
member whose own rank or tier is below the mission's rank, even one the guild as a whole
is otherwise suited for, carries a chance that member is killed.
```

**Why:** The game is built this way (queue item #288). The original's `## The Economy` has
soul gems finish a mission timer, while `## Missions` says a sent mission runs its full
length whatever the player pays; this makes the two agree. Finishing isn't a recall: the
mission's result is delivered, not dropped.

## Change: Questions on finishing a wait with soul gems

> Proposed 2026-12-16 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries that "Questions on
what a hire costs in soul gems" adds

**Now says:**

```
- What changes at each rank from F to SSS?
- What does a soul gem cost in real money, and are gems sold in bundles?
- What does recruiting cost in gold, at any rank? No doc says.
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- What does a soul gem cost in real money, and are gems sold in bundles?
- What does recruiting cost in gold, at any rank? No doc says.
- What does finishing a wait cost in soul gems? No doc says. The default is 1 soul gem
  for every started 10 minutes left, never less than 1, the same for an injury, lost
  health and a mission timer.
```

**Why:** Soul gems finish a wait, as `## The Economy` says, so the game has a price for it,
and no doc gives one. The default is a placeholder the build chose, not yet the user's
word. The pending changes to this list above are unchanged.
