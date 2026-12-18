# Battle effects: what has a visual (#306)

> **Status:** Built 2026-12-18. Every battle effect the docs call for now has a visual,
> except the Fighter's special, whose animation belongs to annie.

## What was added

- **Hit bursts:** a short particle burst where a blow lands. Each kind has its own look:
  - Tank: a steel ring and gold sparks.
  - Fighter: a slash streak. His two strikes cross.
  - Brute: a cleave arc on each of the three targets. His special sweep adds a low dust swipe.
  - Cook, Porter and Alchemist: a small tap.
  - Goblin: a slash streak.
- **Archer Volley:** a gold ground ring with falling streaks on every target, on top of the
  arrow hit.
- **Fire field tick:** a burst of embers when the Mage's field burns someone.
- **Healing potion:** a green glow, a ring at the feet and rising motes when a member drinks.
- **Taunt marker:** a crimson reticle over an enemy the Tank has taunted. It pops when the
  taunt lands and stays while the taunt stands. It fades when the enemy uses the taunt up (the
  game now reports which action does that) or when either of them dies.

Colours, sizes and timings are numbers in `HitBurstArt` and `TauntMarkArt`, so a look is
cheap to change.

## The full list

| # | Effect | Visual now |
|---|---|---|
| 1 | Archer shot, hit | Arrow spark particles |
| 2 | Archer shot, miss | Arrow miss particles |
| 3 | Archer special, Volley | **New:** a volley burst on each target |
| 4 | Rogue basic, two knife strikes | Knife hit and miss particles |
| 5 | Rogue special, Vanish | Smoke puff and the figure fades |
| 6 | Vanish ends | Smoke disperses |
| 7 | Tank strike and taunt | **New:** a Smash burst and the taunt marker |
| 8 | Tank special, Shields Up | Guard particles |
| 9 | Fighter basic, two strikes | **New:** two crossing slashes |
| 10 | Fighter special, flurry | A slash on each strike; the special's own animation is annie's |
| 11 | Brute basic, three-wide cleave | **New:** a cleave burst on each target |
| 12 | Brute special, back-row sweep | **New:** a sweep burst |
| 13 | Mage basic, fire arrow | Fire cast, arrow and impact particles |
| 14 | Mage special, fire field | Field fire particles |
| 15 | Fire field damage tick | **New:** an ember burst |
| 16 | A special goes off | Sound, with the effects above carrying the look |
| 17 | Special bar full | Bar colour |
| 18 | Helper strike (Cook, Porter, Alchemist) | **New:** a tap burst |
| 19 | Hit reaction | Hurt clips for most types |
| 20 | Damage, Miss and Heal numbers | Floating numbers |
| 21 | Evade | Defend pose (Archer, Fighter, Rogue only) |
| 22 | "Blocked" text | Built, but nothing in the game blocks yet |
| 23 | Death | Death clips, or the dissolve |
| 24 | Healing potion drunk | **New:** a heal burst |
| 25 | Buff potions | Green capsule and glow |
| 26 | Luck free attack | Nothing, and no doc asks for one |
| 27 | Spider (monster Archer) | As for the Archer |
| 28 | Goblin (monster Rogue) | **New:** a slash burst on each strike |
| 29 | Dragon (monster Mage) | Fire from the jaws, field fire |
| 30 | Monster Brute, Tank and Fighter | **New:** as for the party types |
| 31 | Cleric holy light | Built, but the Cleric is not a fighter in the game yet |

These are in the docs only, with nothing in the game to show yet:

- The skeleton cleaver: there are no skeletons.
- The block clash: parked in the docs.
- Burn, poison and stun: no doc asks for them.

## Choices made along the way

- A melee miss gets no burst; the "Miss" text shows it.
- A blow that lands without damage still bursts.

## Open Questions

- Some hurt and defend reactions are still missing: the Brute, Cook, Alchemist and Goblin have
  no hurt clip, and only the Archer, Fighter and Rogue have a defend pose. Those are animation
  work, so they belong to annie.
