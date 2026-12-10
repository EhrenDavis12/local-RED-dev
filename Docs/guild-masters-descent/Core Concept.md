# Guild Master's Descent

> **Status:** Early concept. Nothing is built yet — the systems are taking shape,
> including the second currency, how a mission is decided and how both routes pay, but
> most of the numbers aren't set: what a soul gem costs in real money, and what
> recruiting costs in gold.

## The Premise

The player manages a guild. The player has no presence or avatar in the world — they are
not a character in it. The main screen is the inside of a guild hall.

## Time

Time passes in real time, and it keeps passing while the game is closed — missions
complete, injuries heal, and lost health is recovered while the player is away.

A dive in progress is the exception: it doesn't advance while the game is closed. It
pauses, and picks up again right where it left off.

## Guild Rank

The game starts at an F-rank guild. Grade is raised by clearing milestone quests — named,
one-off tests that appear when the guild is close to promotion. They appear on the mission
board, marked out as the promotion test, and they're separate from the routine work there.
The full ladder, in order:

F → E → D → C → B → A → S → SS → SSS

## The Three Boards

The hall has three boards — a mission board, a recruiting board, and a dungeon board.

## The Barracks and the Stations

The Barracks are where the player sees members' stats, assigns their weapons and armour,
and pays for a member's promotion.

Each specialist that works at home has a station of its own: the smithy for the
Blacksmith, the armoury for the Armourer, the laboratory for the Alchemist, and the mead
hall for the Cook. When the guild holds more than one of a trade, it is the one assigned
to that station whose work counts. A specialist away from the hall, on a dive or a
mission, is not working its station.

How gear and quality actually work is covered in the Equipment doc.

## The Mead Hall

Health lost on a dive doesn't come back at once — a member that comes home hurt needs
time to heal, the same as an injury. With no Cook in the guild, health comes back on its
own at 1 point a minute, and there is nothing to pay for — waiting is all there is. The
mead hall is a room in the hall where the player pays gold to speed that up: recovery
happens on its own given time, and gold buys it sooner.

What a single heal restores, and what it costs, are both set by the Cook — the
Specialists doc covers the Cook's tiers.

The mead hall works on every member that needs healing at once, not one at a time. Each
member being healed is charged for each minute, so what a minute costs is the Cook's
price multiplied by however many members it's healing at once — a whole party is put
right in the time a single member alone would take.

## The Party

A party is made of multiple divers, plus specialists. Specialists have a reason for being
there and need to be protected by the party. Specialists have out-of-combat abilities.

The maximum team is 15 members, including specialists, and the player chooses how many of
that to take.

## Missions

Missions are support activities that help the guild — things like gathering herbs to make
medicine, or hunting for materials to make better equipment. Missions are timed, and any
member sent on one is not available for the dungeon dive.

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

For now a mission needs exactly its stated number of members, no more and no fewer.
Divers and specialists can both go. A member already out on a mission, or in a dive that
hasn't ended, can't be sent, and for now a member out on a mission can't be promoted or
dismissed either, not until they're back.

For now the board holds a handful of missions and is stocked the first time it's opened.
It restocks on a timer, open or closed: a restock replaces every mission still on it, and
a mission that's sent leaves the board and isn't replaced until the next restock. A
restock never touches a mission that's already out.

Sending costs nothing, and for now a mission can't be called back early: once it's sent
it runs its full length. A mission that's sent doesn't touch a member's health or wear
their gear. A mission that ends while the player is away has already paid, or already
injured its members, by the time they're back, and an injury from it has already healed
by the time since the mission ended.

A few missions can run at once, and the cap grows with guild rank. Anything the guild
sends people out on takes one of those slots — a claim mission and a milestone quest
included, not just routine work. How many members a mission needs varies by the mission
— some want one, some want several. How long a mission takes varies by its rank: low-rank
missions take minutes, high-rank ones take hours.

Mission failure normally results in an injured status, not death — members abandon a
mission before dying. An injured member is out of action until healed — they can't be sent
on a mission or taken on a dive. They recover on their own for free, though slowly — or
the player can pay gold to speed it up. Gold only reaches the injury: a mission timer runs
its full length whatever the player pays. The exception: sending an individual member
whose own rank or tier is below the mission's rank, even one the guild as a whole is
otherwise suited for, carries a chance that member is killed.

A mission that fails pays nothing, and every member sent comes home injured.

Missions pay, and they also collect items and materials the guild can sell; some mission
rewards can themselves be items. A mission can also bring back gear — a weapon or a piece
of armour.

Every mission on the board can be sent, or played: fought as a battle by the player, with
the members picked for it, on the same battle screen a dive uses. Play is refused whenever
Send would be, a free mission slot included, and a refused play changes nothing. The
mission leaves the board the moment the battle starts, so for now a played mission can't
be played again, won or lost. For now there's no planning step: the members are placed the
way the Dungeon Board places them.

For now a played mission fields monsters drawn the way a dungeon's are, at the mission's
rank, and how many depends on its secret variance: one fewer than the members it needs
(never fewer than one) if it turned out easier, the same number if it's as stated, one
more if it turned out harder. The counts are placeholders. A mission isn't a floor, so
its monsters aren't built from a floor's power: each has its type's starting stats,
carries no gear, since there's no floor for the chance to come from, and its kill pays
its rank's value in full. Neither the monsters nor the variance shows before the fight.

The battle plays by every rule any battle has. Gear wears as it's used, and the party
drinks from a pile packed for the mission alone, as in any battle: for now one healing
potion for each member sent, while the stores last, and no buffs. The wear and the
potions drunk stay that way after the mission, and every potion left undrunk goes back
to the stores.

For now a played mission has no timer: it ends the moment its battle does, and it never
shows among the missions out. No one dies on a played mission: a member brought to no
health drops out of the fight rather than dying, and comes home at 1 health, injured and
still on the roster. A loss or a retreat pays nothing, and every member sent comes home
injured; a won mission injures only those who dropped out. Leaving with the Retreat button
is a retreat, and once the battle is decided it can't be undone. The battle's result says
how it went, so the hall's notice adds nothing.

A mission that's played pays the fight in full: its kills are worth what any kill at that
rank is worth, and the mission's own gold is paid in full besides, with the rewards that
come with it. Those kills go to the members still standing when the battle ends, and a
retreat pays none.

A mission that's sent pays the mission's set gold and a smaller experience. It pays as if
its hidden power were that many stat points of enemies at the mission's rank, and then
half of that — so at F rank, where an enemy at its full baseline cost is 30 points and an
F kill is worth 1 experience, a mission pays 1 experience for every 60 points of its
hidden power. That figure is split equally between every member sent, specialists counted
the same as divers. A mission that fails pays no experience at all.

The next time the hall is shown after a sent mission ends, a notice says how it went. A
mission that succeeded reports the gold and the experience it paid, and, when it found a
dungeon, that the dungeon is there and a claim mission for it is waiting on the board. A
mission that failed reports who came home injured, and has no gold and no experience to
report. The notice is for a mission that was sent: a mission played as a battle is
reported by its own battle result instead, which is where the player sees how that one
went.

The intent is that mission rewards keep the guild going but don't advance it — the climb
comes from milestone quests and from what the dungeon yields.

How many missions can run at once, how many the board offers, how often it restocks, how
long a mission takes and what it pays are all placeholders, to be balanced later.

## The Recruiting Board

The recruiting board is where new members are hired — divers and specialists alike.
Recruiting costs gold, and from C rank up it costs soul gems as well, on top of the
gold. A recruit's rank or tier caps out at the guild's own: an A-rank guild can hire up
to A-rank members, so the gem cost sits inside that cap rather than reaching past it.

For now what a recruit costs in soul gems matches what promoting into that rank costs:
10 gems for a C-rank recruit, 20 for B, 40 for A, 80 for S, 160 for SS and 320 for SSS,
and none at F, E or D. A specialist pays on the matching tier, the two ladders lining up
rung for rung — so an Adept costs 10 and a Novice, Apprentice or Journeyman none. The
Specialists doc covers the tiers, and the Guild Members doc what a promotion costs.

A candidate on the board shows its type and its rank or tier plainly, along with a rough
impression of where its strengths lie — promising, unremarkable, that kind of thing. There
are no exact stat numbers.

The board restocks over time: new candidates appear as time passes, so a poor board is
worth waiting out.

The guild's roster size grows with guild rank. That's separate from the fifteen-member
party cap, which stays the same regardless of guild rank.

A member can be dismissed to make room on the roster. The gold and the soul gems spent
recruiting and promoting that member are lost.

The intent is that a member raised up through the ranks ends up stronger than one hired at
that rank, because it keeps the stats earned at every level climbed along the way.

Which specialist types the guild can recruit is covered in the Specialists doc.

## The Economy

Gold is the money in the game, and soul gems are the second. The guild can't go into
debt: its gold and its soul gems never drop below zero, and a payment the guild can't
cover doesn't happen — nothing changes.

Soul gems come two ways: they drop in dungeons past E rank, covered in the Dungeon doc,
and they can be bought with real money. They're spent on raising a member's rank, from D
rank up, and on hiring a recruit at the higher ranks. The Guild Members doc has what a
promotion costs, and the Recruiting Board above has what a recruit costs.

At rank F the guild has access to a shop. The guild sells items and materials there, and
the shop sells to the guild too — the player can buy items and equipment.

Having a blacksmith, armourer or alchemist in the guild gives it that kind of crafting.

The quality of the equipment the shop sells, and how a crafter's work compares, are
covered in the Equipment doc.

## Open Questions

- What changes at each rank from F to SSS?
- A member short of health is not the same as an injured one, and nothing says whether
  it holds them back. Can a member be sent on a dive or a mission while still short of
  health, or must they be whole first?
- Can soul gems be spent on anything beyond raising a member's rank and hiring one?
- What does a soul gem cost in real money, and are gems sold in bundles?
- Is a soul gem bought with real money the same gem as one that drops in a dungeon?
- At what rank should a recruit start costing soul gems? The figures start them at C,
  the rank the first gem-costing promotion reaches.
- Should a recruit's soul gem cost match what promoting into that rank costs, or should
  hiring be dearer, since a member raised up through the ranks ends up stronger than one
  hired at that rank?
- What does recruiting cost in gold, at any rank? No doc says.
- The stated rank is the only signal the player gets before sending a mission. Should the
  player see something of its hidden power instead?
- A mission needs exactly its stated number of members. Should it take at least that
  many instead?
- A failed mission pays nothing, and every member sent comes home injured. Should a
  failed mission pay something instead, or should only some members come home injured?
- A member out on a mission can't be promoted or dismissed until they're back. Should the
  player be able to do either while they're still out?
- A played mission has no timer and ends the moment its battle does. Should it still run
  out the mission's timer before it pays instead?
- A played mission fields one fewer monster than it needs if easier, the same if as
  stated, or one more if harder, never fewer than one. Should the hidden variance decide
  the count some other way?
- A played mission can't be played again, won or lost. Should it be replayable after a
  loss instead?
- Play is refused whenever Send would be, a free mission slot included. Should a played
  mission skip that requirement instead, since it never runs on a timer?
- The party drinks from a pile packed for the mission alone, and the potions drunk stay
  drunk afterwards. Should a played mission skip using up potions instead?
- A member who drops out of a played mission comes home injured whatever the outcome, and
  a loss or a retreat injures everyone sent besides. Should a loss instead injure only
  those who dropped out?
