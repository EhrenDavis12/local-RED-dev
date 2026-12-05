# PRD: The Mead Hall

> **Status:** Draft · queue item #189 · size M · Source docs read: `Core Concept.md`,
> `Specialists.md`, `Guild Members.md`, `Combat.md`, `EhrensDocs/Core Concept.md`,
> `EhrensDocs/Specialists.md`, `EhrensDocs/Guild Members.md`, `EhrensDocs/Platform.md`,
> `EhrensDocs/Look and Feel.md`, `EhrensDocs/Open Questions.md`; the rest scanned for the
> mead hall, the Cook and stations (no other mentions).

## Problem

A member who comes home hurt gets 1 point of health back a minute, and that is all there
is: there is no mead hall to pay at, and a Cook does nothing at home
(`EhrensDocs/Core Concept.md`, change "Lost health heals at home, for now", last
paragraph). A party back from a hard dive waits a long time, and gold can't buy it back
sooner, as the design says it should.

## Goal

The guild hall has a mead hall. With a Cook assigned to it, at home, and the player's
switch on, every hurt member at home heals by the Cook's highest stat each minute instead
of 1, at the Cook's tier price per member per minute, with a Luck True healing a member in
full for free. It keeps running while the game is closed, stops without debt when the gold
runs out, and starts again by itself when there is gold.

## Requirements

**The room and the Cook**

1. The guild hall has a mead hall, a room reached by a door on the hall map. Until annie
   has approved art for it, the door draws the missing-art stand-in, a bright yellow shape
   with its name on it. — `Core Concept.md` § The Mead Hall ("a room in the hall"); the
   door on the map and its yellow placeholder are the user's brief for queue item #189, not
   a design doc (no doc says whether a station is a map building or a room inside the
   hall); `EhrensDocs/Look and Feel.md` § Icons describes the stand-in itself.
2. The mead hall is the Cook's station. The player assigns one of the guild's Cooks to it,
   and only the assigned Cook's work counts; any other Cook adds nothing to it. —
   `Core Concept.md` § The Dorms and the Stations.
3. The assigned Cook works the station only while home. While it is on a dive that hasn't
   ended, in a played mission whose battle isn't decided, or out on a sent mission, the
   mead hall doesn't heal. — `Core Concept.md` § The Dorms and the Stations ("A specialist
   away from the hall, on a dive or a mission, is not working its station").

**The switch**

4. Paid healing has one switch for the guild, which the player turns on and off at the
   mead hall as they wish. The switch is saved and stays where the player left it. —
   `EhrensDocs/Core Concept.md`, change "The mead hall's paid healing has a switch".

**What a minute does**

5. Paid healing is *running* while the switch is on, a Cook is assigned and at home
   (requirement 3), and the guild's gold covers the Cook's price. While it runs, every
   member at home who is short of health is healed, all at once, not one at a time. "All
   at once" means every hurt member is healed over the same minute, not on the same
   second: each member's heal lands on that member's own minute (requirement 6), so two
   members' heals usually land at different moments. —
   `Core Concept.md` § The Mead Hall ("works on every member that needs healing at once");
   `EhrensDocs/Core Concept.md`, change "The mead hall's paid healing has a switch".
6. A heal lands once a minute, on the same beat as the free point: each member's own count
   of seconds toward their next point (`Member.HealthRegenSeconds` today), with part of a
   minute carried as it is now. — `Specialists.md` § The Cook ("the same beat healing runs
   on with no Cook at all"); `EhrensDocs/Core Concept.md`, change "Lost health heals at
   home, for now".
7. A heal restores the assigned Cook's highest base stat (of Strength, Dexterity,
   Constitution, Intelligence and Luck) in health points, a flat number, never past the
   member's maximum. A Novice Cook on its starting line (6 / 7 / 8 / 4 / 5) heals 8. —
   `Specialists.md` § The Cook; `EhrensDocs/Guild Members.md`, change "Starting stats by
   type".
8. Each heal costs the assigned Cook's tier price, charged per member per minute: Novice 1,
   Apprentice 5, Journeyman 10, Adept 15, Master 20, Grandmaster 25, Grandmaster S 30,
   Grandmaster SS 35, Grandmaster SSS 40 gold. These are the design's figures, not
   placeholders. — `Specialists.md` § The Cook; `Core Concept.md` § The Mead Hall ("Each
   member being healed is charged for each minute").
9. Each heal makes one Luck check, a pull from the assigned Cook's own Luck bag. A True
   heals that member to full and costs no gold. The pull spends a token from the Cook's
   saved bag like any other check, so what the mead hall pulls is gone from the Cook's next
   battle, and closing the game never hands a token back. — `Specialists.md` § The Cook;
   `Combat.md` § Luck Checks ("Every Luck check a character makes draws from the same
   bag"); `EhrensDocs/Platform.md` § Saving (bags saved part-used).

**Gold**

10. The guild never goes into debt: a heal is made only when the gold covers its price,
    and gold never drops below zero. — `EhrensDocs/Core Concept.md`, change "The guild
    can't go into debt".
11. When the gold runs out, paid healing stops but the switch stays on. Once there is gold
    again it starts back up on its own, unless the player has switched it off. —
    `EhrensDocs/Core Concept.md`, change "The mead hall's paid healing has a switch".
12. Whenever paid healing isn't running — switched off, stopped for gold, no Cook assigned,
    or the Cook away — every member at home still gets the free 1 point a minute. —
    `EhrensDocs/Core Concept.md`, changes "The mead hall's paid healing has a switch" and
    "Lost health heals at home, for now".

**Time**

13. Paid healing runs and charges by the same count as all time: open, in the background or
    closed, every second counts once. A player who comes back after hours finds the minutes
    healed and charged, worked out from how things stood when time was last brought up to
    now (D9). A stretch of any length settles without overflow: a year away, with the
    switch on, a Cook home and enough gold, settles inside one test's time limit. —
    `EhrensDocs/Core Concept.md`, changes "The mead hall's paid healing has a switch" and
    "How time away is counted".
14. A member in a dive that hasn't ended, or in a played mission whose battle isn't
    decided, is neither healed nor charged for. — `EhrensDocs/Core Concept.md`, change "Lost
    health heals at home, for now" ("Only time at home counts").
15. The mead hall heals lost health only. An injury's time is untouched by it, and the
    existing pay-to-heal-an-injury price is unchanged. — `EhrensDocs/Core Concept.md`,
    change "Lost health heals at home, for now" ("Lost health and an injury heal on their
    own counts").

**Saving**

16. The save holds the switch and which Cook is assigned (a new save version). Loading
    never re-runs a minute already settled. — `EhrensDocs/Core Concept.md`, change "The mead
    hall's paid healing has a switch"; `EhrensDocs/Platform.md` § Saving.

## Going ahead with

Defaults for what the docs leave open. Each is a guess of this PRD's, cheap to change, and
pinned by tests so the build is not guessing; none is the user's word yet.

- **D1 — Gold for only some members.** Each member is charged on their own minute
  (requirement 6), so when the gold can't cover everyone, the members whose minute comes
  first are healed and charged, and a member whose minute comes when the gold is short of
  the price gets the free point instead. Two minutes landing on the same second go in
  roster order, the member hired first first. Resuming needs only one member's price, not
  a full minute's gold for everyone.
- **D2 — The free Luck True needs paid healing running.** The Cook's Luck check is made
  only on a heal that is going ahead and that the gold covers. While paid healing is
  stopped for gold, switched off, or has no Cook at home, no token is pulled and no free
  full heal can happen.
- **D3 — Where the switch starts.** Off, for a new guild and for a save from before the mead
  hall. Hiring a Cook doesn't turn it on, and doesn't assign the Cook: the station starts
  empty and the player picks the Cook at the mead hall. So no gold is spent on healing
  until the player has asked for it twice over.
- **D4 — Paid heal instead of the free point.** On a minute the mead hall heals a member,
  that member gets the Cook's heal, not the Cook's heal plus 1.
- **D5 — Full price for a small top-up.** A heal costs the full tier price even when the
  member needs fewer points than it restores.
- **D6 — The Cook heals itself.** The assigned Cook, at home and short of health, is healed
  and charged like any other member, pulling from its own bag.
- **D7 — A sent mission is away.** A member out on a sent mission isn't in the hall, so the
  mead hall doesn't heal them; they keep the free point, as now.
- **D8 — An injured Cook still works.** Injury keeps a member off dives and missions; nothing
  says it keeps a Cook from its station, so an injured assigned Cook at home still heals.
- **D9 — One settle, one state.** Within one stretch of time being brought up to now, the
  gold, who is home and whether the Cook is home are as they stood at its start. Gold a
  mission pays during the stretch, or a Cook or member coming home from a sent mission
  during it, counts from the next stretch. Nothing brings time up to now on a timer: it
  happens when a screen opens or is tapped, when the game comes back from the background,
  on loading, and as a dive or a played mission begins and ends. So a stretch can be long
  even with the game open — a player sitting on one screen — and after a long time away
  this can leave paid healing idle where it could have run. No timed catch-up is added.
- **D10 — When time is brought up to now first.** Only before the switch is changed, before
  the mead hall's Cook is changed, and before a Cook is dismissed, so the minutes already
  gone are charged as things stood. Every other place gold is spent stays exactly as it is
  today — a buy, a repair, a promotion or a dive's fee doesn't bring time up to now first —
  and no existing rule is replaced. The mead hall charges its minutes from whatever gold
  the guild holds when the catch-up runs: gold spent before then simply isn't there to pay
  with, and D1's shortfall rule applies.
- **D11 — Losing the Cook.** An assigned Cook who is dismissed or dies empties the station;
  the switch is left as it is. A save whose assigned Cook isn't a Cook on the roster loads
  with the station empty, quietly.
- **D12 — No away notice.** Coming back says nothing about what the mead hall healed or
  spent while away.
- **D13 — What the room shows.** The switch, the assigned Cook with a way to change it (or
  "none"), what a heal restores and costs, and whether paid healing is running, stopped
  for gold, or waiting on a Cook. Built on the redesigned menu kit and looked at, not
  specified further.

- **D14 — Where the Luck pull's randomness comes from.** `Guild.Settle` has no random
  number generator today, and requirement 9's pull needs one. It is attached to the guild
  where the clock is, in `SaveManager.Load` and `SaveManager.NewGame`, before the Settle
  `Load` runs right after `AttachClock` — so a load after a long time away makes its Luck
  pulls there. Like the clock it isn't saved. A guild given a clock but no generator (the
  existing tests and screenshot tools) still settles, using a fresh one; tests of the
  mead hall attach a seeded one.

## Out of Scope

- The other stations — smithy, armoury, laboratory — and any general station screen.
- The Cook's heal on a dive (`EhrensDocs/Specialists.md`, change "Two Cooks heal twice as
  much…"); unchanged.
- Choosing which members the mead hall heals; it heals every hurt member at home.
- A limit on how much time away counts; there is none (`EhrensDocs/Core Concept.md`, change
  "How time away is counted").
- Whether a member short of health may be sent on a dive or mission; unchanged (see Open
  Questions).
- Art for the mead hall door beyond the stand-in.

## Follow-ups

None yet.

## Open Questions

- A member short of health is not the same as an injured one, and nothing says whether
  it holds them back. Can a member be sent on a dive or a mission while still short of
  health, or must they be whole first? (`Core Concept.md` § Open Questions; the game goes
  ahead with "lost health holds no one back", unchanged here.)
- Every default under **Going ahead with** above is open until the user confirms it.
