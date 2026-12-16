# PRD: Members below half health are unavailable

> **Status:** Draft · Source docs read: `Core Concept.md` (original), `EhrensDocs/Core
> Concept.md`, `The Dungeon.md` (original), `EhrensDocs/The Dungeon.md`, `EhrensDocs/Combat.md`,
> `EhrensDocs/Guild Members.md`, `EhrensDocs/Look and Feel.md`, plus a grep of the rest for
> health, injury and availability. Code read: `Guild.Missions.cs`, `PartyPlan.cs`,
> `Guild.Formations.cs`, `Dive.cs` (`TryBegin`, `TryBuildParty`), `Member.cs`,
> `PartyPickRow.cs`, `MissionPickRow.cs`, `RosterRow.cs`.

## Problem

Only an injury stops a member going out. A member who came home from a dive at 5 / 100
health can be picked for a dive, a sent mission, a played mission, or a saved team, and
nothing tells the player that someone they are sending is hurt.

## Goal

Whenever the player sends members out, a member below half their maximum health is
refused exactly where an injured one is, and the picker says why. A hurt member at or above
half can still go, and the picker marks them so the player can see who is going out short.

## Requirements

**The line**

1. A member is eligible on health when `2 × CurrentHealth ≥ MaxHealth`, and is below half
   otherwise. Exactly half is eligible: 50 / 100 can go, 49 / 100 cannot. `MaxHealth` is the
   member's maximum as it stands, accessory Constitution included. This applies to every
   member, divers and specialists alike.
   *Source: `Core Concept.md` § The Mead Hall, "A member at half health or above can still
   be sent on a dive or a mission. Below half they are unavailable"; `EhrensDocs/Core
   Concept.md` § Change: Lost health heals at home, for now (same words).*
2. A member is **hurt** when `CurrentHealth < MaxHealth`.
   *Source: as 1, "hurt but still eligible".*

**Where it refuses**: everywhere an injury refuses today, and nowhere else

3. A dive refuses a below-half member: they cannot be picked onto the Dungeon Board's party,
   a plan holding one does not pass the plan check, and a dive start (a first entry or a
   re-entry at a rest area) is refused with one in the request.
   *Source: `Core Concept.md` § The Mead Hall, "the way an injured member is"; § Missions,
   "An injured member … can't be sent on a mission or taken on a dive".*
4. Sending a mission and playing a mission (claim missions and milestone quests included)
   both refuse a crew holding a below-half member, and that member cannot be picked in the
   Mission Board's picker.
   *Source: as 3.*
5. A saved team holding a below-half member is not available. It still shows, but cannot
   be picked, the same as a team holding an injured member.
   *Source: `EhrensDocs/The Dungeon.md` § Change (saved teams), "A team can be picked only
   when every member in it is available — still in the guild, not injured, not below half
   health and not out on a mission; one that isn't shows but can't be picked."*
6. The refusal is enforced in the rules, not only on screen: each check that refuses an
   injured member today (pick, plan check, dive start, mission send and play, saved-team
   availability) also refuses a below-half one, and reports it as its own reason, not as
   `Injured`.
   *Source: as 3. A separate reason is so the picker in 7 can say which it is.*
7. In both pickers a below-half member's row reads **"Low health"** as its status and its
   chip, in red, and cannot be picked. A member both injured and below half reads "Injured".
   *Source: as 3 for "can't be picked"; wording, tone and order are Defaults taken.*

**The warning**

8. In both pickers a hurt-but-eligible member shows a neutral **"Hurt"** chip, whether picked
   or not, and can still be picked. A reason that stops the pick (Injured, Low health, On a
   mission, On the dive, Party/Crew full) wins over "Hurt". Nothing else is added: no confirm
   step at Send, Play or Enter dungeon.
   *Source: `Core Concept.md` § The Mead Hall, "The player is warned clearly when a member
   they are sending is hurt but still eligible." Where and how it shows is a Default taken.*

## Defaults taken

The docs say *that* a below-half member is refused and *that* the player is warned; they
are silent on how either looks. Each of these is cheap to change.

- **"Low health" in red** (7). Red because `UiChip` uses red for "something is wrong" and
  this blocks the pick, the same as "Injured". No minutes-until-eligible figure, because the
  pickers' "Injured" chip carries none either.
- **The reason order** (7, 8): Injured, then Low health, then the pickers' existing order
  (On a mission, On the dive, Party/Crew full), then Hurt. The rules' own first-failure
  order puts the below-half check straight after the injury check.
- **The warning is a chip on the picker row, not a confirm** (8). Neutral, because the
  member can go. It shows on picked members too, which today wear no chip, since those are
  the ones being sent. The Mission Board picker shows no health figures, so this chip is the
  only sign there.
- **A saved team gives no reason** (5). It reads unavailable the way it does for an
  injured member today; the player sees why in the pick rows.

## Out of Scope

- **The Barracks roster and card.** They still say "Ready" for a diver below half. No doc
  asks for a change there; a follow-up if it reads wrong.
- **Saving a team.** A team holding a hurt or below-half member can still be saved.
- **A dive or played mission already under way.** The line is read only when members are
  sent; dropping below half mid-dive or mid-battle changes nothing.
- **Training runs.** No code builds them yet.
- **Healing.** How lost health comes back, and the mead hall, are unchanged.

## Open Questions

None. Every gap above is a cheap default under **Defaults taken**.
