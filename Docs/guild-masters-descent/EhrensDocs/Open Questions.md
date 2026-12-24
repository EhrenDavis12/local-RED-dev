# Open Questions — for the design docs' owner

> **Status:** Questions the build is waiting on, asked 2026-11-17, 2026-11-19, 2026-11-20, 2026-11-25, 2026-12-09, 2026-12-16 and 2026-12-23, for the design docs' owner to answer. Write an answer under each question; "going ahead with" means the game already does that, so answer only if you want it different. Buying soul gems with real money isn't built, so those questions say "the proposal is" instead.

## How to answer

Reply under each question, or by number (e.g. "1: 110, 3: A"). Skip any you want to leave.

## Open Questions

### Loot and carrying

Capacity is counted in slots: every member carries 5, and an item of loot takes 1 slot.
Potions are one pile for the whole party, holding at most 1 for each member, plus 10 for
each Porter.

3. **A dead member's gear.** When a member dies in the dungeon, how does their gear get
   home? Going ahead with B, one slot a piece. (Fairly easy to change.)
   - A: It always comes home, free.
   - B: Each piece takes up a slot, and it comes home only if the party has a slot free
     for it.
   - C: Only a Porter can bring it home.

   **Answer:**

4. **Gold and slots.** Going ahead with: gold takes no slots, so the party brings out all
   the gold it keeps, however many came along. Fine, or should gold take slots too, say
   so many coins a slot? (Cheap to change.)

   **Answer:**

5. **Repairing gear.** The current reading is that repair costs gold, for now. Is that
   right? (Cheap to change.)

   **Answer:**

9. **Loot.** Going ahead with: when a party clears a floor, each enemy on it has a
   one-in-four chance to drop something — one time in four an F-rank healing potion,
   otherwise one ore or one herb. Fine, or should an item of loot be something
   other than a healing potion? (Cheap to change.)

   **Answer:**

### Health

10. **Cook and Porter health.** Health comes from Constitution alone (Constitution times
    10), for fighters, Cooks and Porters alike. A Cook's or Porter's tier doesn't change
    it. Going ahead with that. Fine, or should their tier raise their health? (Cheap to
    change.)

    **Answer:**

11. **Promotion.** Promotion, say from F rank to E rank, doesn't change a member's health
    directly. Health is Constitution times 10, so it only rises if their Constitution
    does. Going ahead with that. Fine? (Cheap to change.)

    **Answer:**

12. **Practice runs.** Practice runs can hurt but never kill. If a member hits 0 health on
    one, do they come home injured, or just sit out the rest of that run? (Moderate to
    change.)

    **Answer:**

13. **Injury from dives.** Right now a member comes back from a dive either fine or dead,
    and injuries only come from missions and practice. Should a dive ever leave someone
    injured, for example ending it on low health? (Moderate to change.)

    **Answer:**

14. **Medicine.** Missions gather herbs for medicine. Is medicine only for healing
    injuries faster back at the guild, and never used during a dive? (Cheap to change.)

    **Answer:**

### Battle

15. **Experience split.** After a battle, does the experience get shared among everyone who
    started it, or only the members still standing? Going ahead with: only those standing.
    (Easy to change.)

    **Answer:**

16. **Special bar refilling.** After a special is used, its bar empties. Going ahead
    with: no, the special's own hits don't refill it; only ordinary attacks do. Fine?
    (Easy to change.)

    **Answer:**

### Guild rank

The docs say the guild moves up (F → E → … → SSS) by passing a promotion test — a one-off
mission on the mission board that appears "when the guild is close to promotion" — and
that a higher rank raises how many missions run at once and the roster size. None of this
is built yet; the build waits on these.

20. **When the promotion test appears.** Nothing says what "close to promotion" means.
    A placeholder number goes with whichever you pick. (Moderate to change later.)
    - A: Once a set number of missions or battles have been won at the current rank.
    - B: Once some members have reached the next rank themselves (e.g. one member
      promoted to E).
    - C: Once the guild has earned a set amount of gold in total.
    - D: It is always on the board, one test per rank.

    **Answer:**

21. **What a promotion test is.** How is it passed? (Moderate to change later — it
    decides the test screen and what is saved.)
    - A: A mission like the others — pick members, it runs on a timer and succeeds or
      fails the way missions do, ranked one grade above the guild, so lower-rank members
      on it can die.
    - B: A special dungeon run or battle the party has to win.
    - C: Something else.

    **Answer:**

22. **Failing the promotion test.** If the guild fails it, what happens? Members come
    home injured either way, as on any failed mission. (Cheap to change.)
    - A: It stays on the board and can be tried again straight away.
    - B: It disappears and comes back after a wait.
    - C: It disappears until the guild is "close to promotion" again.

    **Answer:**

23. **What each rank raises.** How many missions can run at once, and how big can the
    roster be, at each rank? Numbers get placeholders until answered. (Cheap to change.)

    **Answer:**

### Finding dungeons

The docs say dungeons are found through the mission board — a 1 in 100 chance on an
ordinary mission, of a dungeon at the mission's rank or below, and a rank-up reveals one
too; either way a claim mission appears that "requires a big group", has to be played, and
stays on the board if it's lost; only dungeons at or below the guild's rank. Finding one
on an ordinary mission and claiming it are built, going ahead with the defaults below; a
rank-up revealing one waits on guild rank.

25. **How big a "big group" is.** How big is a "big group" for a claim mission? (It's a
    battle the group plays — your word, 2026-12-09.) Going ahead with A: at least 5
    members, a placeholder. (Moderate to change later.)
    - A: A fixed number, e.g. at least 5.
    - B: More than a normal mission allows.
    - C: Something else.

    **Answer:**

27. **The bottom floor of a found dungeon.** A found dungeon's depth is random. The
    starting dungeon ends on a rest area, but a random depth can end mid-way (e.g. 13
    floors, last rest area at floor 10). Going ahead with A, with no heal on that floor.
    When the party clears the bottom floor: (Moderate to change later — a dungeon
    already made keeps its depth.)
    - A: The dive ends and the party goes home with everything it carries, as at a rest
      area.
    - B: The bottom floor is always a rest area — depth is a multiple of 5.
    - C: The bottom floor is a boss floor, then home.

    **Answer:**

29. **Buying a dungeon.** Can a dungeon ever be bought? The docs only describe finding
    and claiming them. Going ahead with: no buying. (Cheap to change.)

    **Answer:**

### Buff potions

The five buff potions — Wind Step, Dragon's Vein, Rock Skin, Ancient Gift and God's Wish —
are in the game. The player uses one from the battle screen and it helps the whole party
for the rest of that fight.

31. **Where a buff reaches.** Going ahead with: a buff's raise counts everywhere the
    fight uses that stat — the support ring's help, which of two attacks on the same tick
    goes first, and the Tank's Shields Up included. Rock Skin still never adds health.
    Fine? (Cheap to change.)

    **Answer:**

32. **God's Wish's Trues.** After God's Wish a member's bag holds its own Trues and extra
    ones. Going ahead with: when a True is drawn, an extra one is used up first, so
    the member's own Trues are kept for later fights. Or should it be either one at
    random? (Cheap to change.)

    **Answer:**

34. **Auto and buffs.** Going ahead with: Auto never uses a buff; only the player does.
    Should Auto use them too, and when? (Cheap to change.)

    **Answer:**

### Making potions

The Alchemist makes the healing potion and the five buffs at home, from gold and herb, on
a page the alchemist building on the map opens. The shop sells none. Those are settled,
and nothing below asks about them.

67. **How the Alchemist works.** Going ahead with: the player picks one Alchemist for the
    station, who works it only while at home. One potion is made at a time, and it takes
    minutes at a low rank and longer at a higher one, with the game closed too. The gold
    and herb are paid when it starts. Fine? (Cheap to change.)

    **Answer:**

68. **How strong a made potion is.** Going ahead with: the potion's rank is the rank of
    the herb used. The Alchemist's Intelligence, then two pulls from its Luck bag, set its
    amount inside that rank's band, and the amount is fixed when it's made. A potion found
    on a dive still rolls its amount when it's used. Fine? (Cheap to change.)

    **Answer:**

### Making weapons

The Blacksmith makes the six kinds of weapon at home, from gold and ore, on a page the
blacksmith forge on the map opens. The shop still sells weapons too. Those are settled,
and nothing below asks about them.

69. **What a weapon costs and how long it takes.** Going ahead with: 2 ore, 40 gold and 5
    minutes for any F-class weapon, the gold and the time doubling with each class above.
    The shop charges 60 to 80 gold for an F weapon and pays 30 to 40 for one, so making a
    weapon is cheaper than buying it, but making them to sell doesn't pay. Fine? (Cheap to
    change.)

    **Answer:**

70. **What sets a weapon's class.** Going ahead with A. (Cheap to change.)
    - A: The rank of the ore used, up to the class the Blacksmith's tier can make: a
      Novice makes F only, an Apprentice F or E, and so on.
    - B: The Blacksmith's tier alone, whatever the ore's rank.

    **Answer:**

### Dungeon gold and fees

A cleared floor pays a count drawn from its enemy count less two up to its enemy count,
1 gold each in an F-rank dungeon and doubling each rank. Re-entering at a rest area costs
the entry fee again plus a teleport fee of "1 gold a floor in an F-rank dungeon, rising 1
a rank". The game pays and charges this way, with these readings where the docs don't
say.

35. **A floor with one or two enemies.** "Enemy count less two" goes below zero when a
    floor has fewer than two enemies, and a floor can be one battle against one strong
    enemy. Going ahead with: the count never starts below 0, so one enemy pays 0 or 1
    gold and two pay 0 to 2. Fine, or should every fighting floor pay at least 1? (Cheap
    to change.)

    **Answer:**

36. **The odds of the count.** Going ahead with: every count in the range is as likely as
    any other, so a floor of fifteen enemies at F pays 13, 14 or 15 gold at even odds.
    Fine? (Cheap to change.)

    **Answer:**

37. **Clearing the same floor again.** When a later dive clears a floor that was cleared
    before, going ahead with: its gold is drawn again, the same as its loot. Or should a
    floor's gold be fixed when the dungeon is made, as its monsters are? (Moderate to
    change — a fixed figure would be saved with the dungeon.)

    **Answer:**

38. **What rises in the teleport fee.** Going ahead with: the gold a floor rises 1 a rank
    — 1 at F, 2 at E, up to 9 at SSS — so re-entering an E-rank dungeon at floor 5 costs
    10 gold on top of the entry fee. Or does the whole fee rise 1 a rank, so the same
    re-entry costs 6? (Cheap to change.)

    **Answer:**

39. **Which floor the teleport fee counts.** Going ahead with: the rest area's own floor,
    so re-entering at the floor-5 rest area counts 5 floors. Or should it count the floor
    the party's first battle is on, 6? (Cheap to change.)

    **Answer:**

### Gear finds

A weapon or a piece of armour drops on the last fighting floor before each rest area and
on the dungeon's last floor, and the party carries it home in a slot, the way it carries
loot. The game drops and carries it this way, with these readings where the docs don't
say.

41. **Weapon or armour.** Going ahead with: a weapon or an armour piece at even odds,
    and never a shield. Fine? (Cheap to change.)

    **Answer:**

42. **Whose kind.** A weapon belongs to one combat type; any diver can wear any armour.
    Going ahead with: a weapon of any of the six types, or one of the six armour types
    that aren't shields, at even odds. Or should it be the type of one of the
    floor's own monsters, or of someone in the party, so it's gear the party can use?
    (Cheap to change.)

    **Answer:**

43. **Its class.** Going ahead with: the dungeon's own rank, with a deeper floor giving a
    better piece inside that class, the same way a monster's gear gets better deeper
    down. Or should a deep enough floor drop a higher class? (Cheap to change.)

    **Answer:**

45. **What comes home first.** At the end of a dive the free slots go to a fallen
    member's gear first. Going ahead with: then the pieces found, the deepest first,
    then the loot. Or should loot come before found pieces, or the pieces come in the
    order they were found? (Cheap to change.)

    **Answer:**

46. **Clearing the same floor again.** Going ahead with: a floor cleared again on a
    later dive drops a piece again, the same as its gold and loot. Or should each floor
    drop a piece only once a dungeon, so it can't be farmed? (Moderate to change — the
    dungeon would have to remember which floors have dropped.)

    **Answer:**

### Soul gems and rank up

A member's rank up is paid for in the Barracks — the Dorms renamed, the same room — and
costs gold, plus soul gems from D rank up: 50 gold at F, 100 at E, and 500 gold with 10
soul gems at D, all your own figures. Soul gems are a second currency. They drop in
dungeons past E rank, one enemy in ten; they can be bought with real money; they're spent
on promoting a member, on hiring one when the player chooses gems over gold, and on
finishing an injury, a heal or a mission timer at once; they take no carrying
capacity; and they're lost when the member they were spent on is dismissed. Those are
settled, and nothing below asks about them. Buying gems with real money isn't built yet,
so the two questions on it say what the proposal is rather than what the game does.

51. **What a gem costs in real money.** No figure is proposed. What does a gem cost, and
    are gems sold in bundles — say 10, 50, 100 at a discount? (Moderate to change later
    — the prices go into the phone's store.)

    **Answer:**

55. **What recruiting costs in gold.** No doc has ever said what hiring a member costs
    in gold, at any rank. Going ahead with 100 gold for a diver and 80 for a specialist,
    whatever the rank or tier, or a gem price instead, as the player chooses. What
    should it be? (Cheap to change.)

    **Answer:**

63. **What recruiting costs in soul gems.** A hire can be paid in soul gems instead of
    gold, and no doc gives the gem price. Going ahead with 2 soul gems at F or Novice, 3
    at E or Apprentice, 5 at D or Journeyman, then 10 at C or Adept, doubling each rank
    or tier to 320 at SSS. What should it be? (Cheap to change.)

    **Answer:**

64. **A specialist's gem price.** A specialist costs 80 gold to a diver's 100. Going
    ahead with one gem price for both at the same rank or tier. Should a specialist cost
    fewer gems too? (Cheap to change.)

    **Answer:**

65. **What finishing a wait costs in soul gems.** Soul gems can finish an injury, lost
    health or a sent mission's timer at once, and no doc gives the price. Once gems can be
    bought with real money this price is a money lever. Going ahead with 1 soul gem for
    every started 10 minutes left, never less than 1 (a 25-minute injury costs 3), the
    same rate for all three. What should it be? (Cheap to change — one number.)

    **Answer:**

### Mission pay

A mission's gold follows its hidden power, the board shows it as rich, fair or poor, and
a mission takes at least its stated number of members, each extra taking 5% off the gold.
That's built.

62. **A played mission's gold and extra members.** Every member beyond a mission's stated
    number takes 5% off its gold, and a mission that's played pays its own gold "in full".
    Going ahead with A, so a played mission can't take a full party at no cost. (Cheap to
    change.)
    - A: The 5% comes off a played mission's gold too.
    - B: A played mission pays its full gold however many go.

    **Answer:**

### Specialists' gear

A specialist — the Cook, the Porter, the Alchemist, the Blacksmith — has the three
accessory slots a diver has, and no weapon. That's built.

66. **What a specialist can wear.** The Specialists doc says a specialist has no weapon
    and no armour; the Equipment doc gives it accessory slots, and any member can put any
    armour type in those. Going ahead with A, so a specialist's defence still comes from
    Constitution alone. (Cheap to change.)
    - A: Rings, the amulet and the charm only.
    - B: Anything a diver can put in those slots, armour and shields included.

    **Answer:**
