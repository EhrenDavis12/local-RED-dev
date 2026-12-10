# Core Concept — proposed changes

> **Status:** Change notes against `Core Concept.md`, for its owner to review. The original
> is not edited.

## Change: The guild can't go into debt

> Proposed 2026-11-11 · for review

**Where:** `## The Economy`, first paragraph

**Now says:**

```
Gold is the money in the game.
```

**Proposed:**

```
Gold is the money in the game. The guild can't go into debt: its gold never drops below
zero, and a payment the guild can't cover doesn't happen — nothing changes.
```

**Why:** No doc said what happens when the guild can't afford something. Promotion's "both
are required" already means a guild short of the gold can't promote; this states it once
for every payment, so the shop, recruiting, repair and paying to heal faster all work the
same way.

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
board's restocks, and the missions that are out. The two "for now" rules are defaults, not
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

For now a mission needs exactly its stated number of members, no more and no fewer.
Divers and specialists can both go. A member already out on a mission, or in a dive that
hasn't ended, can't be sent. Sending costs nothing, and for now a mission can't be called
back early: once it's sent it runs its full length.

For now how a mission goes is decided the moment it's sent. When a mission appears on
the board it is secretly easier, as stated, or harder than its rank, and that sets its
chance of failing; who is sent — their stats, type, gear or how many — counts for
nothing. Because the outcome is fixed at sending, saving and loading, or how often the
game is opened while it runs, can't change it.

For now a mission that succeeds pays gold and nothing else — no items, no materials, no
gear, and it never finds a dungeon. A mission that fails pays nothing, and every member
sent comes home injured. A mission that ends while the player is away has already paid,
or already injured its members, by the time they're back, and an injury from it has
already healed by the time since the mission ended. No one dies on a mission, since no
member is below F. A mission that's sent gives no experience, and it doesn't touch
health or wear gear.

For now, while a member is out on a mission they can't be taken on a dive, sent on
another mission, be promoted or be dismissed — not until they're back. Their gear can
still be put on and taken off while they're out, since the outcome is fixed at sending
and never reads gear; it can't be changed while they're in a dive. The next time the hall
is shown after a sent mission ends, a notice says how it went: the gold it paid, or who
came home injured.

How many missions can run at once, how many the board offers, how often it restocks, how
long a mission takes, what it pays and how likely each kind is to fail are all
placeholders, to be balanced later.
```

**Why:** The user, 2026-11-14: "I need a way to send my guys out onto other missions to
make money." That brings missions into the first version, and the game is built this
way. Ranks above F stay out of the first version, the user's word on 2026-11-11.
The original says what a mission is, what failing costs and what it pays. It doesn't say
how the board fills, whether a mission's member count is exact, what decides the
outcome, or what the player can do with a member who is away. Every "for now" in the
new paragraphs is a default the build chose, not yet the user's word, and each one is
proposed as a question in "Questions on missions' defaults". The existing paragraphs are
unchanged: the longer-term design stands, with ranks above F, items, materials, gear,
claim missions, milestone quests and the Herbalist's and Miner's yield.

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
- What decides whether a mission succeeds or fails — do the members' stats, types, gear
  or number count — and what does the backend variance move?
- On a failed mission, are all the members injured or only some, and is any gold paid?
- Does a mission need exactly its stated number of members, or at least that many?
- Can a mission bring back gear in the first version?
- How does the mission board fill and refill?
- While a member is out on a mission, can the player change their gear, promote them or
  dismiss them?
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
mission leaves the board the moment the battle starts, so for now a played mission can't
be played again, won or lost. For now there's no planning step: the members are placed the
way the Dungeon Board places them, and the fight is in the meadow, since a mission is
above ground.

For now a played mission fields monsters drawn the way a dungeon's are, at the mission's
rank, and how many depends on its secret variance: one fewer than the members it needs
(never fewer than one) if it turned out easier, the same number if it's as stated, one
more if it turned out harder. The counts are placeholders. A mission isn't a floor, so
its monsters aren't built from a floor's power: each has its type's starting stats,
carries no gear, since there's no floor for the chance to come from, and its kill pays
its rank's value in full. Neither the monsters nor the variance shows
before the fight.

The battle plays by every rule any battle has. Gear wears as it's used, and the party
drinks from a pile packed for the mission alone, as in any battle: for now one healing
potion for each member sent, while the stores last, and no buffs. The wear and the
potions drunk stay that way after the mission, and every potion left undrunk goes back
to the stores.
Kills pay experience as in any combat, to the members still standing when it ends; a
retreat pays none.

For now a played mission has no timer: it ends the moment its battle does, and it never
shows among the missions out. A win pays the mission's gold at once, and nothing else. A
loss, a stand-off or a retreat pays nothing, and every member sent comes home injured,
whoever fell; a won mission injures no one. Leaving with the Retreat button is a retreat,
and so is quitting from the pause pop-up in a development build; once the battle is
decided neither one can undo it. No one dies: a member brought to no health drops out of
the fight, and after it everyone sent is back at full health and still on the roster. The
battle's result says how it went, so the hall's notice adds nothing.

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
in the first version, as F-rank jobs that pay gold" now says its "no experience, no wear"
covers only a mission that's sent. Having no timer departs from the original's "Missions
are timed", so it stays a question. Every "for now" here is a default the build chose, not
yet the user's word, and each one is proposed as a question in "Questions on played
missions". Answered 2026-11-24: the pause is only in a development build, so in the game
as released a played mission is left with the Retreat button. What a played mission
packs is a default too, proposed as a question in The Dungeon's change "Questions on
carrying".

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
- The original says missions are timed. Should a played mission resolve the moment its
  battle ends, or still run out the mission's timer before it pays? The default is the
  moment the battle ends.
- Who shares a played mission's kill experience? The default is the members still
  standing when it ends, as in a dive, so a loss pays none, a stand-off pays for its
  kills, and a retreat pays nothing.
- Should a played mission bring back items, materials or gear as well as gold, as the
  original docs say missions do? The default is gold only, until there is a rule for what
  and how much.
- Should a member drink their potion in a played mission, using it up? The default is
  yes, as in any battle.
- When the player retreats from a played mission, or it ends in a stand-off, are the
  members injured as on a loss, or do they come home fine with no pay? The default is
  injured.
- In a played mission, is injury per member (whoever fell is injured, win or lose) or per
  outcome (a loss injures everyone, a win no one)? The default is per outcome.
- If the game is closed partway through a played mission, the default loses the mission
  with no pay and no injury, so closing the game dodges a loss's injury. Should a cut-off
  battle count as a retreat instead? That would need a change to the save.
- How many monsters does a played mission field, and should the mission's hidden variance
  decide it? The default is one fewer, the same, or one more than the members needed.
- Can a played mission be replayed after it's lost? The default is no: it leaves the board
  when the battle starts.
- Does a played mission need a free mission slot, even though it never runs on a timer?
  The default is yes.
- If the game is closed partway through a played mission, its fighters keep the health
  they had when it closed, rather than coming back at full as they do once its battle is
  decided. Should a cut-off battle send them home at full too? The default is they keep
  it.
```

**Why:** The game is built with a default for now on each of these, in "A mission can be
played as a battle, for now", and none of the docs settles them. The pending changes to
this list above are unchanged.

## Change: A guild with no members and no way to hire gets nothing, for now

> Proposed 2026-11-17 · for review

**Where:** `## The Economy`, after the paragraph that "The guild can't go into debt" adds

**Now says:**

```
Gold is the money in the game.
```

**Proposed:**

```
Gold is the money in the game. The guild can't go into debt: its gold never drops below
zero, and a payment the guild can't cover doesn't happen — nothing changes.

For now nothing happens when the guild is stuck. If every member has died, the gold is
under the cheapest hire, and nothing in the stores sells for enough to make up the
difference, the game gives no help — no free recruit, no gold trickling in, and no screen
saying the guild has fallen. The player is better off starting a new game. This will
change later.
```

**Why:** The user, 2026-11-17: "For now nothing at this point a user is better off starting
a new game. This will be changed later." No doc said what happens to a guild with no
members and no money. Death is permanent and the guild can't go into debt, so a guild in
this state can never move again. A guild with even one living member is never stuck,
because missions cost nothing to send and pay gold. Starting a new game over the stuck
save already asks the player first, as the Platform doc's save slots say.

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
Once a played mission's battle is decided, everyone sent is back at full health anyway.

A member heals at 1 point a minute whenever the mead hall isn't healing them. For now
lost health holds no one back: a member short of health isn't injured, and can still be
sent on a dive or a mission or picked into a saved team. Lost health and an injury heal
on their own counts, and neither pauses or speeds up the other; the mead hall heals lost
health only.
```

**Why:** The game is built this way. The original says lost health comes back at 1 point
a minute and keeps coming back while the game is closed, and that a dive doesn't advance
while closed, but not what time counts toward a member's healing while they're away
fighting, or what becomes of part of a minute. Lost health comes back by the same count
as everything else time moves, in "How time away is counted". A member on a sent mission
healing, and a played mission still sending everyone home at full, are the user's word on
2026-11-24. The "for now" rules are defaults the build chose, not yet the user's word.
Whether a member short of health may be sent stays a question, as the original's
`## Open Questions` already asks it.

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

## Change: The Dorms is the Barracks

> Proposed 2026-12-09 · for review

**Where:** `## The Dorms and the Stations`, the heading and its first paragraph

**Now says:**

```
## The Dorms and the Stations

The Dorms are where the player sees members' stats and assigns their weapons and armour.
```

**Proposed:**

```
## The Barracks and the Stations

The Barracks are where the player sees members' stats, assigns their weapons and armour,
and pays for a member's promotion.
```

**Why:** Asked whether the Barracks is a new room or the Dorms renamed, the user,
2026-12-09, said the same room, renamed. So stats, gear and promotion are all in the one
room, and the Dorms is gone from the docs rather than standing beside a new room. What a
promotion costs is in the Guild Members doc's `## Promotion`. The heading changes with the
room, so the roadmap's index of this doc's headings changes with it once this is approved.
Two other places in the originals name the Dorms and change with it, both in Equipment —
`## Assignment` and an entry in `## Open Questions` — each covered by its own change note.
Three pending change notes also say "the Dorms": `EhrensDocs/Equipment.md`'s "Questions on
shields and potions", in the entry beginning "In the guild hall, does a member's potion
behave like their gear"; `EhrensDocs/The Dungeon.md`'s "Healing potions are packed at the
start of a raid and come back at its end, for now", in "there's no handing one to a member
in the Dorms"; and that same note's Why. Those three are left as they are, since they are
still under review and rewriting them would change text being reviewed; if both they and
this are approved, each reads "the Barracks".

## Change: Soul gems are the second currency

> Proposed 2026-12-09 · for review

**Where:** `## The Economy`, first paragraph

**Now says:**

```
Gold is the money in the game.
```

**Proposed:**

```
Gold is the money in the game, and soul gems are the second. The guild can't go into
debt: its gold and its soul gems never drop below zero, and a payment the guild can't
cover doesn't happen — nothing changes.

Soul gems come two ways: they drop in dungeons past E rank, covered in the Dungeon doc,
and they can be bought with real money. They're spent on raising a member's rank, from D
rank up, and on hiring a recruit at the higher ranks. The Guild Members doc has what a
promotion costs, and the Recruiting Board above has what a recruit costs.
```

**Why:** The user, 2026-12-09: "soul gems will be drops found in the dungons or can be
purchesed with reall cash", and "soul gems should be spendable on recruiting too at higher
ranks". The original's one line makes gold the only money; it now has a second beside it.
The pending change "The guild can't go into debt" edits this same paragraph, and its
sentence is reproduced here with soul gems added — that the guild can't go into gem debt
either is the reading its own "a payment the guild can't cover doesn't happen" already
implies for any payment, not the user's word. The pending change "A guild with no members
and no way to hire gets nothing, for now" adds its paragraphs after this paragraph and is
unchanged. What a gem buys beyond these two things, what one costs in real money, and
whether a bought gem is the same as a dropped one are proposed as questions in "Questions
on soul gems". Nothing of this is built.

## Change: Recruiting costs soul gems from C rank up

> Proposed 2026-12-09 · for review

**Where:** `## The Recruiting Board`, first paragraph

**Now says:**

```
The recruiting board is where new members are hired — divers and specialists alike.
Recruiting costs gold. A recruit's rank or tier caps out at the guild's own: an A-rank
guild can hire up to A-rank members.
```

**Proposed:**

```
The recruiting board is where new members are hired — divers and specialists alike.
Recruiting costs gold, and from C rank up it costs soul gems as well, on top of the
gold. A recruit's rank or tier caps out at the guild's own: an A-rank guild can hire up
to A-rank members, so the gem cost sits inside that cap rather than reaching past it.

For now what a recruit costs in soul gems matches what promoting into that rank costs:
10 gems for a C-rank recruit, 20 for B, 40 for A, 80 for S, 160 for SS and 320 for SSS,
and none at F, E or D. A specialist pays on the matching tier, the two ladders lining up
rung for rung — so an Adept costs 10 and a Novice, Apprentice or Journeyman none. The
Specialists doc covers the tiers, and the Guild Members doc what a promotion costs.
```

**Why:** The user, 2026-12-09: "soul gems should be spendable on recruiting too at higher
ranks." His word is that gems reach recruiting at the higher ranks, and nothing more.
Where "higher" starts, and the six figures, are a placeholder: gems enter recruiting at
the rung they enter promotion, so a C-rank member costs gems whichever way the guild gets
one — raised into the rank or hired at it. The rank cap is the original's own gate and is
untouched. A specialist paying on the matching tier is what `Specialists.md:26-28`
requires. **No doc has ever said what recruiting costs in gold, at any rank** — that gap
is older than this change and is not filled here. Where the gems start, whether hiring
should be dearer than promoting given this section's own "a member raised up through the
ranks ends up stronger than one hired at that rank" (`Core Concept.md:122-123`), and the
gold gap are all proposed as questions in "Questions on soul gems". Nothing of this is
built. The pending change "A member on a dive can't be dismissed, for now" anchors on a
later paragraph of this section and is unchanged. The dismissal sentence at
`Core Concept.md:119-120` is not touched by this note — "A dismissed member's soul gems
are lost too" is the note that edits it.

## Change: A dismissed member's soul gems are lost too

> Proposed 2026-12-09 · for review

**Where:** `## The Recruiting Board`, the paragraph beginning "A member can be dismissed"

**Now says:**

```
A member can be dismissed to make room on the roster. The gold spent recruiting and
promoting that member is lost.
```

**Proposed:**

```
A member can be dismissed to make room on the roster. The gold and the soul gems spent
recruiting and promoting that member are lost.
```

**Why:**

The user, 2026-12-09: "gems are lost when a member is dismissed." His word, and it needs
no paragraph of its own — the gem half joins the gold half in the sentence that already
says it, so the sentence states the whole rule in the present tense as it did before. The
pending change "A member on a dive can't be dismissed, for now" appends its paragraph
after this paragraph and is unchanged; it shares the anchor and does not touch this
sentence.

Then, plainly, the consequence his four answers together produce: nothing anywhere gives
a soul gem back. A gem is lost on dismissal. The shop doesn't buy one — the pending
Equipment change "Gear can be sold back to the shop" holds the shop to buying back gear
only, with ore, herb and potions unsellable, and a gem is no more sellable than they are.
And turning back between rest areas loses the gems found since the last one, in the
Dungeon's change "A soul gem takes no slots, and comes out the way gold does". So a gem
bought with real money and spent on a member who is later dismissed is simply gone; soul
gems only move one way.

Then the tension, flagged and not resolved: that sits against this same section's standing
intent at `Core Concept.md:122-123` — "The intent is that a member raised up through the
ranks ends up stronger than one hired at that rank, because it keeps the stats earned at
every level climbed along the way." Raising a member through C rank and above now spends a
currency that can be bought with real money and that dismissing them destroys, so the
route the docs call the stronger one is also the one a mistake costs the most on. That
raises the price of a mistake considerably. It is flagged for the owner, not settled here,
and nothing in these notes softens the rule.

## Change: Questions on soul gems

> Proposed 2026-12-09 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries the pending
changes above add

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Can soul gems be spent on anything beyond raising a member's rank and hiring one?
- What does a soul gem cost in real money, and are gems sold in bundles?
- Is a soul gem bought with real money the same gem as one that drops in a dungeon?
- At what rank should a recruit start costing soul gems? The figures start them at C,
  the rank the first gem-costing promotion reaches.
- Should a recruit's soul gem cost match what promoting into that rank costs, or should
  hiring be dearer, since a member raised up through the ranks ends up stronger than one
  hired at that rank?
- What does recruiting cost in gold, at any rank? No doc says.
```

**Why:** The soul gem changes go ahead with a reading on each of these, in "Soul gems are
the second currency" and "Recruiting costs soul gems from C rank up", and none of the docs
settles them. The gold a recruit costs has never been in any doc, and the new gem figures
sit on top of a gold figure that doesn't exist. The pending changes to this list above are
unchanged; these go after the entries they add.

## Change: A mission's hidden power decides it, against the team sent

> Proposed 2026-12-09 · for review

**Where:** `## Missions`, the paragraph beginning "Missions have a stated rank"

**Now says:**

```
Missions have a stated rank, using the same F–SSS ladder as guild rank — a mission marked
C is one a C-rank guild is expected to handle. The mission board only offers missions at
or below the guild's own grade; a guild cannot reach for a mission ranked above itself. A
milestone quest is the exception: it's deliberately above the guild's grade, and the board
shows it anyway because it's a test rather than a job. There's backend variance on top of
that, though: a mission can turn out easier or harder than its stated rank suggests.
That's deliberate, to give the player a sense of mystery.
```

**Proposed:**

```
Missions have a stated rank, using the same F–SSS ladder as guild rank — a mission marked
C is one a C-rank guild is expected to handle. The mission board only offers missions at
or below the guild's own grade; a guild cannot reach for a mission ranked above itself. A
milestone quest is the exception: it's deliberately above the guild's grade, and the board
shows it anyway because it's a test rather than a job. There's backend variance on top of
that, though: a mission can turn out easier or harder than its stated rank suggests.
That's deliberate, to give the player a sense of mystery.

That variance is a hidden power, counted in the same stat points a dungeon floor's power
is counted in — the Dungeon doc covers them. The stated rank sets roughly where a
mission's power sits, and the hidden figure sits above or below what the rank suggests, so
the rank stays the only thing the player reads and the mystery is how far off it the
mission really is.

The team sent is measured against that power. A team's power is every member's five base
stats added up, plus what their gear is worth, a piece being worth the middle of its
rolled range — specialists counted the same as divers. A team at or above the mission's
hidden power succeeds; a team below it fails. The team's power is read as the mission is
sent and the outcome is fixed there, so nothing afterwards can change it: taking a
member's gear off while they're away, saving and loading, and how often the game is opened
while the mission runs all leave a mission already out exactly as it was sent.
```

**Why:** The user, 2026-12-09, on the hidden power: "the missions should have a hidden
dificulty power. if the team that is selected is under the power level then it fails, if
it is over then it succeeds"; on what counts toward a team's power: "stats plus their
gear"; and "half the dungeon is fine, equal power succeeds." His word is the hidden power,
the check, what a team's power counts, and that meeting the bar is enough.

The hidden power is read as the original's own backend variance given a unit, not a
second mechanism beside it — "There's backend variance on top of that, though: a mission
can turn out easier or harder than its stated rank suggests" (`Core Concept.md:78-80`).
That keeps the stated rank as the player's only signal, which is what makes a blind check
fair rather than arbitrary; two hidden figures would need the doc to say how they
combined.

Measuring a team in stat points with gear at the middle of its rolled range is the
measure the Dungeon doc already uses for an enemy: "An enemy's cost is its stat points
plus what its gear is worth, a piece being worth the middle of its rolled range"
(`The Dungeon.md:141-142`). So a team's power and an enemy's cost are the same kind of
figure measured the same way. A team's power can land on a half, since an even range has
a half in its middle — the same as an enemy's cost, and harmless to a comparison.

What this supersedes is a pending note, not the original. The superseded paragraph, from
"Missions are in the first version, as F-rank jobs that pay gold"
(`EhrensDocs/Core Concept.md:122-126`): "For now how a mission goes is decided the moment
it's sent. When a mission appears on the board it is secretly easier, as stated, or
harder than its rank, and that sets its chance of failing; who is sent — their stats,
type, gear or how many — counts for nothing. Because the outcome is fixed at sending,
saving and loading, or how often the game is opened while it runs, can't change it." The
whole paragraph is replaced: the team decides it, and the variance is a threshold rather
than a chance of failing.

The save-proofing that paragraph claimed still holds, for a different reason, with one
condition. It came from the outcome being fixed at sending and reading nothing; it now
comes from the team's power being read at sending and the result being kept rather than
worked out again when the mission comes home. Worked out on return it would not hold,
because gear can be put on and taken off while a member is away
(`EhrensDocs/Equipment.md:405-409`).

That pending note's "For now a mission needs exactly its stated number of members, no
more and no fewer" is unchanged, and it is what stops a player clearing the bar by
sending bodies. As an observation rather than a rule: with an exact count a mission's bar
is passed by levels and gear rather than by numbers, so the original's own "How many
members a mission needs varies by the mission — some want one, some want several"
(`Core Concept.md:83-84`) sets how hard a mission is as much as its rank does, and a
mission wanting one member is gated on that one member being good enough. The pending
question "Does a mission need exactly its stated number of members, or at least that
many?" carries more weight than it did and is left as it is.

Answered in part: the pending list "Questions on missions' defaults" asks "What decides
whether a mission succeeds or fails — do the members' stats, types, gear or number count
— and what does the backend variance move?" (`EhrensDocs/Core Concept.md:175-176`). His
answers settle it — stats and gear count, the number is fixed by the mission, and the
variance is the power itself. That entry sits in a note still under review, so it is left
as it is rather than rewritten.

Every mission is rank F in the first version (`EhrensDocs/Core Concept.md:111-112`), so
the original's death rule for a member sent below the mission's rank
(`Core Concept.md:91-94`) still has nothing to bite on.

The pending Equipment note's reason for letting gear change while a member is away is now
false and is corrected by its own note, "A mission reads gear once, as it's sent".

Whether the player sees anything of the hidden power before sending is proposed as a
question in "A question on what the player sees of a mission's power". Nothing of this is
built.

## Change: A mission pays experience, and the notice says what it paid and found

> Proposed 2026-12-09 · for review

**Where:** `## Missions`, the paragraph beginning "Missions pay, and they also collect
items and materials"

**Now says:**

```
Missions pay, and they also collect items and materials the guild can sell; some mission
rewards can themselves be items. A mission can also bring back gear — a weapon or a piece
of armour.
```

**Proposed:**

```
Missions pay, and they also collect items and materials the guild can sell; some mission
rewards can themselves be items. A mission can also bring back gear — a weapon or a piece
of armour.

A mission that succeeds pays experience as well. It pays as if its hidden power were that
many stat points of enemies at the mission's rank, and then half of that — so at F rank,
where an enemy at its full baseline cost is 30 points and an F kill is worth 1 experience,
a mission pays 1 experience for every 60 points of its hidden power. That figure is split
equally between every member sent, specialists counted the same as divers, and nobody is
left out of the split since nobody dies on a mission. A mission that's sent and fails pays
no experience at all.

A mission played as a battle pays for its kills besides, the way any combat does, and a
played mission that's won pays both — the mission's own figure for winning it, and the
kills on top. A played mission that's lost pays only what it killed, and one left by
retreating pays neither. The mission's figure goes to everyone sent, since it's paid for
succeeding; the kills go to whoever is still standing when the battle ends, since they're
paid for killing.

The next time the hall is shown after a sent mission ends, a notice says how it went. A
mission that succeeded reports the gold and the experience it paid, and, when it found a
dungeon, that the dungeon is there and a claim mission for it is waiting on the board. A
mission that failed reports who came home injured, and has no gold and no experience to
report. The notice is for a mission that was sent: a mission played as a battle is
reported by its own battle result instead, which is where the player sees how that one
went.
```

**Why:** The user, 2026-12-09: "experiance should be give when running missions. not as
much as can be earned in a dungon"; "half the dungeon is fine, equal power succeeds";
"failed missions pay no experience"; "a won played mission pays both"; and "the notice
should say both." All five are his word.

The construction is the proposal, not his word. What he approved is the ratio; turning a
power figure into an experience figure is this note's doing, and it reuses the docs' own
rate rather than inventing a second ladder: a kill pays its rank's value scaled by what
the enemy cost (`Guild Members.md:161-163`), an F enemy's full baseline cost is 30 points
(`The Dungeon.md:110-111`) and an F kill is worth 1 (`Guild Members.md:148`), so 30 points
of F enemies pay 1 experience. If he wants a different construction the figure moves and
the ratio stays.

Why the rate transfers at all: a team's power and an enemy's cost are the same kind of
figure, both stat points plus gear at the middle of its range (`The Dungeon.md:141-142`),
so a mission's hidden power reads as that many points of enemies.

The four payment cases are stated once, in the third paragraph, and nowhere else: sent
and succeeded pays the halved figure; sent and failed pays nothing; played and won pays
the halved figure and its kills; played and lost pays its kills only, and a retreat pays
neither — the kills by combat's own rule, "Kills pay experience as in any combat, to the
members still standing when it ends; a retreat pays none" (`EhrensDocs/Core
Concept.md:286-287`).

One line of consequence, stated and not weighed: a played mission that's won is therefore
the better-paying route, since it collects both, which gives the player a reason to fight
a mission rather than send it beyond the gold.

A worked F-rank example he can check. The Battle Test fixture is fully set out: its six
F-rank level-1 members are 180 base stat points between them (`Battle Test.md:13`), and
their gear at the middle of each rolled range (`Battle Test.md:45-57`) adds 108 — axe 11
and tanned hide 5, war hammer 13 and full armour 13, two-handed sword 9.5 and light armour
13, knife 5.5 and hooded armour 4, staff 8 and robe 3, bow 16.5 and leather 6.5. So that
team's power is 288. Those tables include the one help bonus the fixture's formation
gives (`Battle Test.md:36-38`); help is a battle thing, so a member counts 30 before it. A
mission whose hidden power is 288 is one they exactly meet, and it pays 288 ÷ 30 = 9.6 as
kills, halved to 4.8 — 0.8 each across six. A level costs about 1.33 at F and crossing to
E takes 20 (`Guild Members.md:209-211`, `Battle Test.md:120-122`), so about 25 such
missions carry one of them to the E-rank threshold. A full clear of the hand-set 14-floor
F dungeon pays 73 experience, 12.17 each (`Battle Test.md:86-87`) — about 15 of those
missions.

Worked up the ladder. Per point of power the rate is 1 per 60 at F and 1 per 40 at every
rank above, because his kill ladder is 1, 3, 6, 12 (`Guild Members.md:148-156`) while
baseline cost doubles from 30 (`The Dungeon.md:110-120`) — F's 1 is below half of E's 3,
so F pays two-thirds the per-point rate of the ranks above it. That wrinkle is already in
the docs, not made by the halving: `EhrensDocs/Platform.md:98-101` records it as "a
thirtieth of a point at F, a twentieth from E up". Against a rank's cost the mission
shrinks as the ladder climbs: a mission whose power matched a dungeon's first floor pays
1.67 at F against 20 to cross F (`The Dungeon.md:84-85`), and 10 at D against 500 to cross
D (`The Dungeon.md:88`, `Guild Members.md:212`) — 8 per cent of a rank down to 2. That is
the steepening `Guild Members.md:220-221` already intends, and the mission intent at
`Core Concept.md:100-101`.

A figure for him to check, on the two routes paying from unrelated sources. The halved
figure is reckoned from the mission's hidden power, but a played mission's monsters are
not built from that power — "A mission isn't a floor, so its monsters aren't built from a
floor's power: each has its type's starting stats", and it fields "one fewer than the
members it needs (never fewer than one) if it turned out easier, the same number if it's
as stated, one more if it turned out harder" (`EhrensDocs/Core Concept.md:274-281`).
Worked through, the two agree in direction: a mission that turned out harder has a power
above its rank, so a bigger figure, and fields one more monster, so more kills. They also
come out close in size at F, out of his own figures — a level-1 F member is 30 base stat
points and the Battle Test pieces put a member's gear between 9.5 and 26, 18 on average,
so a geared fresh F member is about 48 points; a mission pitched near what such a team can
field pays about 48 ÷ 60 = 0.8 a member for sending, while its monsters pay a full F kill
each, about 1 a member. So playing and winning pays a member roughly twice what sending
pays, a little more when the mission turns out harder, and because both halves scale with
the number sent that ratio holds at any party size: for the six-member fixture, 4.8 for
sending against 4.8 plus 5 to 7 kills for playing and winning. Above F it cannot be
checked: reckoning the sent half needs what a team at a rank is worth in stat points, and
no doc says — the original gives only "the rank or tier sets their magnitude — so a
C-rank hire starts higher across the board than an F-rank one" (`Guild
Members.md:131-133`). The kill half is known at every rank. So the two routes can only be
compared at F today, and that gap is older than these decisions.

One asymmetry he should see: the mission's figure goes to everyone sent while the kills
go to whoever is still standing, and a played mission does drop members out — "a member
brought to no health drops out of the fight" (`EhrensDocs/Core Concept.md:294-295`). So a
won played mission pays a member who dropped out the mission figure and no share of the
kills.

A figure for the save, to check rather than a rule. At F the half stays exact in the
save's units: a sixtieth of a point is 360,360 of the 21,621,600 parts to the point, and
360,360 divides by every party size from 1 to 15 (`EhrensDocs/Platform.md:98-101`). From
E up it does not — half a twentieth is a fortieth, 540,540 parts, which 8 doesn't divide —
so an E-rank mission of odd power split eight ways wouldn't come out whole, against that
doc's "a combat's share is never rounded". Every mission is F in the first version so
nothing bites yet; if the half stands above F, the parts to the point would have to
double.

The notice is folded into this note rather than standing alone, because it is how the
player learns what this note adds. The original's `## Missions` never mentions a notice;
the sentence superseded is in "Missions are in the first version, as F-rank jobs that pay
gold" (`EhrensDocs/Core Concept.md:140-141`): "The next time the hall is shown after a
sent mission ends, a notice says how it went: the gold it paid, or who came home
injured." The timing is unchanged; what it reports grows by the experience and the find.

The notice's outcome-by-outcome shape is kept rather than a list with blanks: a mission
that fails pays nothing (`EhrensDocs/Core Concept.md:129`) and pays no experience, so a
failed mission has no gold and no experience to report. The find is reported on a success
because the chance is rolled on a success for now, and `EhrensDocs/Open Questions.md`
question 26 is still unanswered, so that clause widens with his answer there.

The notice is scoped to a sent mission, because a played one has no hall notice: "The
battle's result says how it went, so the hall's notice adds nothing." (`EhrensDocs/Core
Concept.md:296`). For a played mission the battle's own result reports the outcome, the
gold and its kills' experience.

A gap one of the new questions decides, flagged and not resolved: whether a mission
played as a battle rolls the 1 in 100 is asked and unanswered. If a played mission does
roll it, a find would have no hall notice to appear in and would need surfacing on the
battle result, since nothing else would tell the player. That falls to his answer on that
question; it is not settled here.

The other clauses it supersedes, in that same pending note: "A mission that's sent gives
no experience, and it doesn't touch health or wear gear." (`:133-134`) — only the
experience half is reversed, health and gear stand; and "For now a mission that succeeds
pays gold and nothing else" (`:128-129`), which now reads as gold and experience. That
note's "A mission that fails pays nothing" (`:129`) now covers experience as well as gold,
which is why the failure rule is stated once rather than twice.

Who shares it: the original splits a combat's experience "equally between all party
members, counting specialists" (`Guild Members.md:158-159`), and the pending "Who shares a
combat's experience, for now" narrows that to the members still alive
(`EhrensDocs/Guild Members.md:42-47`) — which doesn't reach a sent mission, where nobody
dies (`EhrensDocs/Core Concept.md:132-133`), so everyone sent shares.

Nothing of this is built.

## Change: A question on what the player sees of a mission's power

> Proposed 2026-12-09 · for review

**Where:** `## Open Questions`, at the end of the list, after the entries the pending
changes above add

**Now says:**

```
- What changes at each rank from F to SSS?
```

**Proposed:**

```
- What changes at each rank from F to SSS?
- Does the player see anything of a mission's hidden power before sending, or is the
  stated rank the only signal?
```

**Why:** This is the one reading the notes above go ahead with that isn't his word. His
word is the hidden power and the check, that a team's power is stats plus gear, that
meeting the bar is enough, the half, that a failed mission pays nothing, that a won played
mission pays both, and that the notice says both. The pending "Questions on missions'
defaults" entry asking what decides a mission's outcome is answered by his answers and is
left as it is, since it sits in a note still under review. The pending changes to this
list above are unchanged; this goes after the entries they add.
