# Look and Feel

> **Status:** New doc proposed for the originals. The user's approved look for the game,
> gathered from the animation work; binding on the game build. Each choice carries the
> user's approving words, the animation-side item number (written "animation item #56" so
> it is not confused with the build queue's numbers) and where the final asset lives. The
> assets live in the other checkout, under
> `/Users/ehrendavis/work/local-RED-dev/src/`, and are copied into the game, never linked.
> A choice marked "in review" or "not picked" is not approved.

## Battle scene (meadow)

The first battle scene is a sunny meadow seen from the side, built in layers that drift at
different speeds so the camera move reads as depth. The Unity scene that holds it all is
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1/`.
Approved 2026-10-29: "almost identical to the video im happy with that." (animation item
#41).

**Sky and clouds.** A bold sky with 11 separate bold clouds drifting on three layers. Far
clouds are smaller, paler and slower; near ones are bigger and faster. A faint edge line on
the near clouds is accepted. The user, 2026-10-23: "I would like to go with bold… layer
many individual clouds." Approved 2026-10-24: "everything looks so great with the parallax
effect. I love it. Let's keep it." (animation item #16). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle1/sky/C3/`,
exported as `/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1/Textures/`
layers L01 to L04.

**Mountains.** Separate flat two-tone mountains: 4 in front and 3 paler behind, both ranges
drifting very slowly. Same 2026-10-24 words as the sky: "everything looks so great with
the parallax effect. I love it. Let's keep it." (animation item #17). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle1/mountains/M2/`,
exported as layers L05 and L06 in the same Textures folder.

**Hills.** Option A, the reviewer's pick; the user did not choose between A and C. Same
2026-10-24 words: "everything looks so great with the parallax effect. I love it. Let's
keep it." (animation item #18). Exported as layer L07 in the same Textures folder.

**Trees.** Style T-B: separate trees on two or three parallax layers, plus trees planted
on the ground that move at ground speed and read as rooted. The user, 2026-10-26: "the
trees look amazing i think you can wrap up that work" (animation item #19). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle1/trees/v3/`,
exported as layers L08 to L10 and L14.

**Ground.** Textured sandy soil with fine stones and no grass blades, 3840 by 680 pixels
from the horizon at y=400. The user, 2026-10-26: "I do like the ground that has a
texterue to it and does a good blend" (animation item #20). Exported as layer L11.

**Bushes, rocks and grass patches.** Style S-B: two-tone with a light band and a thin
dark-green outline, moving with the ground; the front clumps move faster. The user,
2026-10-24: "the rocks and the bushes and some grass going along with the terrain. That
looks wonderful." (animation item #21). Exported as layers L15 and L17.

**No grass edge.** The ground has no grass edge. The user, 2026-10-26: "i only like the top
one. Just keep it simple and clean." (animation item #25).

**Ground and grass blend.** A grey-pattern mask blends grass into the soil. The user,
2026-10-29: "OK this all works for me." (animation item #50). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1GroundBlend/`
(shader GbMix, masks M1 to M3, G_grass).

**Wind.** The strong take: close trees, grass and bushes sway sideways only, the tops by
about 15.7 pixels, with a gust roughly every 4 seconds. Mountains, hills and far trees
stay still. The user, 2026-10-30: "I prefer the strong version otherwise its almost un
noticiable." (animation item #55). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1Wind/`
(the WwWind shader plus masks).

**Scene preview.** The user, 2026-10-26: "I love it finalize it." (animation items #22
and #27).

**Formation.** Option B3 with straight columns: 3 wide by 5 deep per side. Back rows are
smaller and the spacing grows to compensate; rows zig-zag; heads may rise into the sky;
both armies are mirrored. The user, 2026-10-26: "lets sign off on the placement and move
on" (animation item #26). Reference sheet:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle1/formation/compare_sheet_B3fix.png`.

**Size by distance.** A figure's height is 0.1101 times its feet's y plus 126.4 pixels.
The user, 2026-11-12: "1, 3, 5,10 work for me." (animation item #209). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/209/`.

**Idle mix.** Idle, head turn and weight shift are mixed at random, with random start
frames so nobody breathes in step. The user, 2026-10-28: "the idling we're done. Consider
that complete." (animation item #32). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle1/preview_idle_attack/preview_v2/`.

**The intro.** The final take, F: an empty field, then a 4 second camera scroll with
parallax. The left army runs in at random times at normal leg speed; the enemies slide in
from the right in formation. The clouds stop when the camera stops. The first arrow flies
at about 6.25 seconds. Dead bodies stay down and their bar goes away. The user,
2026-11-01: "Battle scene intro is approved." (animation item #64). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/battle_scene1_full/take1f/`; the scene is
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1Full/Scenes/BattleScene1Full.unity`
and holds the ground blend, wind, bars, arrows and hit effects together.

## Battle scene (cave)

The second battle scene is a small enclosed tunnel. The back wall moves at almost floor
speed, the ceiling is solid rock with stalactites here and there, ore veins run through
the rock, and a soft light comes from the upper left. The user, 2026-10-26: "I love it
finalize it." (animation item #27). Assets, with the brief, the preview still and the
stalactite renderer:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle2/`
(`BRIEF.md`, `preview/stal_TEST_still.png`, `stal_render.py`).

## Shadows and depth

Approved 2026-11-12 for both scenes. These exist only as sandbox tests; there are no
game-ready layers yet.

**Contact shadows.** One shadow per object: a faint sliver for grass, a soft oval for
bushes, the strongest for trees. Characters get deeper shadows, about 25 to 30 percent.
The user, 2026-11-12: "i do like the idea of sadows makes the game come alive" and "the
deeper shadows for the charachters are better." (animation items #201 and #221). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/221/`
(`sheet_r3.png`).

**Foreground occluder.** Dark, blurred bush or stalactite cards cropped by the frame edge,
kept small. The user, 2026-11-12: "I do like the the foreground objects but the just need
to be small." (animation item #212). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/212/`.

**Cave darkness.** A camera-fixed vignette and a light pool under the fighters. The user,
2026-11-12: "1, 3, 5,10 work for me." (animation item #214). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/214/vignette_layer.png`.

**Repeat-free ground.** Stochastic tiling, so the ground never visibly repeats. Same
words: "1, 3, 5,10 work for me." (animation item #203). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/203/`.

**Not picked.** Haze (animation item #213), the tree strip (animation item #202) and the
material swatches (animation items #196 and #199) were filed away; they are not part of
the look.

**Still in review, not approved.** The full 15-a-side preview (animation item #222).

## Health and mana bars

The user, 2026-10-30: "1,5,11 thesee are what we want to go with for the Health bar
system." (animation item #56). Each character has two thin vertical columns side by side:
bright red health and bright blue mana or stamina, each 6 pixels wide. The separator is dark
brown (74,46,26) and the empty part is paper colour (236,222,190). A front-row bar is 15 by
64 pixels.

- The bar stands about 15 pixels from its character, on the back side (the quiver side),
  and does not follow the body.
- It is drawn on top of all characters whatever their row, with no body glow (option 1).
- Where it overlaps the quiver of the archer in front, it stays as it is (option 5).
- It nudges out of the way when its character is hit or attacks (option 11; the plan's
  values are 16 to 40 pixels). This is the "bump".

Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/battle1/hud_bars/round4/`.
Unity code:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1Full/Runtime/SfDirector.cs`
(Bars, DrawBar). Data:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1Full/Data/full_plan_f.json`
(bars, colors, nudge).

## Characters and animations

The animation chart is
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/chart/chart.json`.
Character files live under
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/`.

**Archer** (Forest Robes with Wood Bow). Idle, head turn, weight shift, attack with no
draw (animation item #14), hurt, defend, run, run stop and death are done. Run start and
the hit spark are still in review, not approved.

**Assassin** (the game's Rogue). Approved as clips; there are no game-ready sheets.
- Idle key, animation item #1: "The assassin is looking good".
- Main idle, a 6 second breathing bob (animation item #65): "ok we can approve the assaisn
  ideal". Assets:
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/rogue/work/idle_v6/g0/`.
- Weight shift (animation item #43): "keep it".
- Attack with no dip (animation item #4): "I love the snap right into the attack action".
- Hurt, v9 s10902 (animation item #5): "let's just go with the new video".
- Defend, the guard key (animation item #6): "call it good".
- Run, r9 v6 (animation item #52): "i can approve it".
- Run stop (animation item #53): "approve that".
- Death, take s9803 (animation item #10).
- Before attacking, the assassin dashes forward by code, with no new animation (animation
  item #68): "a single jump is fine by me".

**Fighter.** Design 1 (animation item #105, 2026-11-09): "design 1 is good to go". Attack
is a 0.6 second start-and-end chop (animation item #208, 2026-11-12): "OuRS SE(TEST) looks
the best". Asset:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/fighter/startend_v1/`.
- Idle v4 (animation item #218, 2026-11-19): "Fighter idle_v4 is approved."
- Defend, the guard (animation item #217, 2026-11-16): "approved for the fighter guard".
- Hurt (animation item #216, 2026-11-20): "Fighter hurt is approved".
- Death, take 1 (animation item #219, 2026-11-15): "The fighter death animation is good
  just approve it".
- Six basic poses, relaxed, ready, attack start, attack end, hurt and dead (animation item
  #249, 2026-11-16): "Yes keep these poses for our selves."
- Game sheets: attack, idle, defend, hit (the hurt) and death, in
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/handoff/characters/Fighter/`
  (`<clip>.png` and `<clip>.sheet.json`).

**Knight** (the Tank). Base key F_s3935_fix (animation item #13) with the warhammer
(animation item #115).
- Attack from the user's start and end keys, hurt recovering to the ready pose, and death
  from the ready pose to the dead key (animation items #244, #245 and #246, 2026-11-16):
  "wow the Attack, Hurt and, death look good they are approved."
- The six cleaned keys with the warhammer grip fixed are approved with them (animation
  item #175).
- Game sheets: attack, hit (the hurt) and death, in
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/handoff/characters/Knight/`.

**Blacksmith.** Design 2 with the hammer fix (animation item #176). For now his ready pose
stands in battle, and his relaxed pose is in menus and round icons. Files:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/blacksmith/basekey_v1/`.
- Hurt (animation item #294, 2026-12-14): "Black smith Hurt is approved."
- Attack, one swing (animation item #375, 2026-12-23): "Blacksmith attack approved".
- His idle, run and death aren't made yet. The ready pose stands in for the idle and the
  run, and he dissolves when he dies, as in "Enemy death dissolve".
- Game sheets: attack and hit (the hurt), in
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/handoff/characters/Blacksmith/`.

**Six-pose sets.** Relaxed, ready, attack start, attack end, hurt and dead, approved for:
- Assassin (animation item #250, 2026-11-17): "assasin approved."
- Archer (animation item #251, 2026-11-19): "archer 6 poses is approved"
- Porter, relaxed v2 plus the five already approved (animation item #254, 2026-11-20):
  "Porter is approved."
- Cave spider (animation item #263, 2026-11-17): "cave spider is approved."
- Dragon boss, six keys v2, Ember Wyrm (animation item #264, 2026-11-20): "Dragon is
  approved."

**Designs approved as stills only.** No animations yet.
- Cook, ready pose, the cleaned Cook picture (animation item #243, 2026-11-19): "Cook at
  the ready is approved." Files:
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/cook/`.
- Mage, Star Sage (animation item #96), ready pose 2 (animation item #102):
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/mage/ready_v2/`.
- Brute, stance G_s3741 (animation item #12).
- Porter, design 4 (animation item #117), "for now".
- Alchemist, design 3 (animation item #120), her ready pose standing in battle and her
  relaxed pose in menus and round icons until her animations exist.
- Cleric, design 1 with healing stance 4 (animation items #178 and #183).
- Scout, Pathfinder column 2, spyglass off (animation item #207):
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/scout/design_v5/`.
- Goblin, Cutthroat (animation item #137):
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/goblin/fix_v1/`.
- Orcs: Gorehorn, Ironjaw, Ironback, Warboss and Tusker (animation item #109).
- Skeletons: Gravehorn, Hound Skull, Barrow Brute and Hollow Stalker (animation item
  #110).
- Spiders (animation item #100).
- All 5 round-2 dragons, with Sand Horn's horn fixed (animation items #182 and #192).

Each of these has its pick sheet at
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/characters/<name>/…/review/pick_sheet.png`.

**Roster colour rule.** Every character keeps to the colour families taken from the
Archer. The user, 2026-11-02: "let's enforce that". (animation items #98 and #101).
Reference:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/style_guide/families.png`.

**Gear and the art.** A character's art never changes with its gear. The Brute swings its
axe, the Tank holds its warhammer and its shield, and the Archer wears its Forest Robes,
whatever they have equipped: the Tank shows the shield it is drawn with whichever shield
it carries, or none, and the Archer's leather armour is gear, not a change of costume.
The user, 2026-11-14: "nothing about the animations character changes so the shield he
has the shield he'll always have" and "let them have what the design says, but in the
end, the art is not gonna change".

## Effects

**Particle sprites.** Twelve kinds. The user: "yes apporved so we can move on". (animation
item #39). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/effects/particles_v1/`.

**Layered arrow hit.** A subtle arrow trail, a flash, a core, front and back particles, a
shockwave, a linger and a light. The user: "Lets keep it for now" (animation item #40); a
plain hit may want fewer layers later. It is used on every hit in the intro. Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/archer_vs_archer/v2/`
and
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/ArcherVsArcher/`;
code in
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/BattleScene1Full/Runtime/SfEffect.cs`.

**Archer miss.** The user: "I love the archer miss". (animation item #69). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/arrow_miss/`
and
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/ArrowMiss/`.

**Assassin knife hit and miss.** (animation item #68). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/knife_fx/`
and
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/KnifeFx/`.

**Enemy death dissolve.** The hurt pose dissolves into particles from the head down. It is
used for any character with no death animation of its own; a figure drawn as the
missing-art stand-in has no pose to dissolve, so it dims instead. The user: "Enemy death
is good approved". (animation item #81). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/EnemyDeath/`.

**Mage fire arrow, v1.** The user, 2026-11-12: "can be approved for now". (animation item
#111). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/FireArrowSpell/`
and
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/fire_arrow_spell/A/`.

**Skeleton cleaver hit and miss, v1.** The user: "can be a V1". (animation item #133).
Assets:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/SkeletonClawFx/`.

**Block clash.** Parked, not approved (animation item #215).

## Damage text

Damage numbers use the chibi font (Titan One, baked) at half size, and show damage only.
Damage is red with no minus sign; a heal is green with a "+". "Miss" is pale cream and
"Blocked" is pale steel blue. The text rises and drifts. The user, 2026-11-02: "The damage
numbers are good, approved" (animation item #71). Glyphs:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/DamageText/Textures_chibi_half/`;
clip:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/damage_text/take_c_chibi_half/`.

## Menus and the scroll

**The menu screens.** The menus are the UI redesign of 2 December: information blocks
are flat parchment panels, light parchment cards with a thin inked edge and no rod, and
only buttons are scrolls, each with a wooden rod on its left edge. Screen titles are large
ink lettering with a hand-ruled line under them, never a scroll. A red scroll is the
screen's one main action, or Back; gold is whatever is selected, chosen or in use; a
parchment scroll is a secondary action. A button that can't be pressed keeps full-strength
ink and wears a dashed outline. Detail you read and close opens in a drawer from the
right; anything that changes the game or needs a choice opens in a pop-up that only its
own button closes. The user, 2026-12-03: "keep the new menu screens designs." The spec, the screen
pictures and the exact sizes and colours:
`/Users/ehrendavis/work/local-RED-dev-2/.claude/systems/forge/queue/refs/ui-redesign-2026-12/`
(DESIGN_SPEC.md, SCREENS.md, tokens.json, screens/).

**Scroll animation.** Made by code: the rod rolls across while the writing stays still,
0.8 seconds each way, and closing is opening reversed. The user: "The scroll animation is
amazing approved" (animation item #74). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/unity-side-scroler/sideScrollerBattles/Assets/Annie/ScrollUnroll/`
and
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/unity/scroll_unroll/take_A/`.

**Screens.** The map is the main menu, and each building opens its own screen. There
is no title screen; the user: "No not needed for now" (animation item #113). The picks are
settings 4, about 6, character select 8 and shop 10. Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/screens_v1/`.

**Victory and Defeat pop-ups.** Victory 2 is a tall scroll with the loot as a written
list. It stays a scroll pop-up for now, and the scroll's width grows to fit the longest
loot name in the list plus the margins, so a loot name never wraps; the user, 2026-12-11:
"we could just control the width of the scroll depending on the items name". Defeat 9 is
brown ink with hand-lettered Retry and Exit. Exit is red on a win and Retry is red on a
loss; there is no loot on a loss. The user: "I'm picking two and nine" (animation items
#77 and #83). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/victory_v1/`,
re-lettered in
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/font_v1/`.
A won played mission lists its gold as the one Gold row. One that found a dungeon writes
the find under that row as two lines, the hall notice's find line split at its full stop:
"Found a dungeon of rank F." and "Its claim mission waits on the Mission Board." The
scroll is a row taller for each, and grows wider to fit the longer one the way it does
for a loot name, so neither wraps.

**Game-ready pieces.** All 7 screens with no baked text, plus `layout.json` text slots,
in normal, pressed and selected states (animation item #223). Still in review, not
approved:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/game_ready_v1/`.

**Readable text and spacing.** On the redesigned menu screens no text is smaller than
42 px (14 pt) on a 2532x1170 phone, and a badge or tag goes down to 34 to 38 px only
inside a pill. Every other text in the game obeys one minimum text size, no exceptions:
cap height 32 px on a 2340x1080 phone for any text, 36 for button and tab labels, 44 for
titles (provisional; not yet checked on a device). Text never shrinks to fit below its
minimum: a label that doesn't fit gets a wider scroll or shorter words. There is no
faded or 0.6-alpha ink, and disabled words keep at least 3:1 contrast. On the redesigned
screens a scroll is only ever a button; elsewhere a scroll holds only a page, a title, a
one-action button (two words at most) or an icon pick. Status, stats,
prices, reasons and long text go on the page paper: Buy, Hire and Send say only the action,
the price sits on the paper above, and a red "Need 80 gold" line sits on the paper when
gold is short. Every text and every image on a scroll is padded on all four sides inside
that scroll's paper, and nothing runs off or touches the scroll's edge; the user: "give
padding on TRBL of the image on the scroll dont let the any text or image bleed off the
scroll its ment to be on." (queue item #116, 2026-11-16). The paper is measured
from the art itself, between the rod and the start of the orange curl and inside the torn
top and bottom edges, never the art box, whose right edge is drop shadow; each scroll
piece has its own measured ends. Inner margins are a share of that paper: buttons, tabs
and chips 11% each side and 15% top and bottom; headers 15% and 5%; pick tiles and cards
8% on all four sides; pages and pop-ups 4% left, 6% right, 10% top and 8% bottom. The
vertical shares are a share of the paper's height. Pictures (icons, stills) are fitted
inside the paper with one picture margin of 8%; when annie's icons arrive with their own
even transparent margin, that margin is lowered rather than added to. When words don't
fit, the scroll grows, wider or taller, and words never shrink below the floor; the one
exception is a shop item name whose single word is too wide for its title size, which
drops to body size. A list of members beside a detail never widens for "Blacksmith", the
widest type name: where it doesn't fit its row it's drawn smaller, never under 42 px, so
the detail keeps its room. Stacked lines keep a clear
gap between their ink, and nothing is drawn over a portrait but its rank badge. The font
has no "#" and no middle dot, so menu text uses neither ("F-rank Fighter 2", "-" as the
separator). Shop tiles show the icon, its rank badge and the price only; the name is in
the detail panel. The user approved the
mocks 2026-11-15: "The mocks do look cleaner. Lets implament them." and "We should have a
global min text value so we stop displaying unreadable text." (animation item #242, queue
item #104). Measurements and the mock sheet:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/ui_review/242/`
(REPORT.md, sheet.png).

**The Potions pop-up.** On the Arrange step the team's Potions pop-up has a card for each
kind, the healing potion and the five buffs, at F, and after each a card for every higher
rank of that kind the stores or the team's plan hold. Each card has a stepper of the
team's own count of that kind at that rank and how many of it the stores hold. A card
above F says its rank after the name, as "Healing potion (E)"; an F card says no rank. A
gold "n of max packed" chip sits under the title: the pile's total, every kind and rank
counted, out of the most the team can pack, 1 for each picked member plus 10 for each
Porter among them. No text says the potions are shared out among the members or held by
one, since the team packs one pile. For now the line under the title keeps the approved
redesign's words, "Members drink them by themselves in battle".

**The Shop.** The Shop is built to screen 2 of the menu package of 8 December. The user,
2026-12-08: "Lets make sure we have each of these and lets move forward creating all the
tickets for these pages and start working it." (queue item #243). Approved under the
user's standing approval. The screen pictures:
`/Users/ehrendavis/work/local-RED-dev-2/.claude/systems/forge/queue/refs/ui-redesign-2026-12b/screens/`.
For now, as going-ahead defaults the user can still change: once the guild is above rank
F, each class of an item is its own card, F first, each with a small line naming its
class, as "Class E"; after a buy the detail panel says "Bought: Axe", and after a sale
"Sold: Axe for 30 gold"; the Sell side still lists Potions, with a count of 0 and the line
"Potions can't be sold back"; and when gold is short, a red "Need 80 gold" line stands
where the gold left after buying would show. The Sell side lists only gear no member has
equipped: a piece someone is wearing has no card and is not counted, and a category with
only worn pieces says "Nothing here to sell". The user, 2026-12-11: "Don't show any
equipped items. They just show the items that are not equipped." (queue item #268). The
Sell side has Materials as its sixth category, listing the ore and herb in the stores, one
card per kind and rank. Each card carries the picture, the rank badge, how many are held
as "12 in stores" (999+ above 999) and the price of one; one unit sells per tap, and
after a sale the stack stays picked while units are left. Buy has no Materials and no
Potions. The category rows stand closer together on Sell so all six fit.

**The Alchemist's page.** For now, as going-ahead defaults the user can still change
(queue item #315): before a potion is made the page shows its rank's whole band, never the
amount it will come to. While one is being made it shows the herb's rank and the time
left, and nothing hints at the amount or at a rank the Luck check has raised. A potion
that finishes with the page open is named with its rank and amount until the next tap; one
that finished earlier gets no message, there or in the hall. For half a second after the
tap that clears it, "Make potion" does nothing, so a double tap never pays for another
potion (queue item #318). When a potion can't be started the page gives one reason up
front, the first that applies: no Alchemist, the Alchemist away, a potion already being
made, short of gold, short of herb. While a potion stands still it says why. A made
potion's amount shows nowhere else: the stores, the Potions pop-up and the battle screen
show counts only.

**The Smithing page.** It has the Alchemist's page's layout. For now, as going-ahead
defaults the user can still change (queue item #316): each weapon's card says which type
uses it, and the ore starts on the lowest rank the stores hold. Ore above the Blacksmith's
tier can still be picked. Before a weapon is made the page shows the whole damage band of
its kind at the ore's rank, and nothing about Durability. While one is being made it shows
the ore's rank and the time left, and nothing hints at its damage range, its Durability or
a class the Luck check has raised. A weapon that finishes with the page open is shown with
its class, damage range and Durability until the next tap; one that finished earlier gets
no message, there or in the hall. For half a second after the tap that clears it, "Make
weapon" does nothing, so a double tap never pays for another weapon. When a weapon can't
be started the page gives one reason up front, the first that applies: no Blacksmith, the
Blacksmith away, a weapon already being made, ore above the Blacksmith's tier, short of
gold, short of ore. While a weapon stands still it says why.

**The Barracks.** The Barracks has no details page: the selected member's card holds
everything. The user, 2026-12-11: "just remove the details, Page. ... that should bring
the bottom row of ... the item row down more that way you should actually have more room
to display and let the display the stats on the current page and let them breathe a bit
more. There's no reason to go to a details page anymore if the main page can now hold
those stats." (queue item #269). The card is two bands with a message lane between them;
the user approved it 2026-12-15: "Yes release it" (queue item #274). The top band is who
the member is and how they are. At its left is the portrait column: the portrait in its
own tray, one width and one height for everyone. Beside it
come the title on one line, set smaller rather than wrapped when it is long; Level and
Health side by side, each its word, its figures and a bar; the XP line, as "XP 40 / 100",
under Level; and the status chip under Health at the right: the injury and the minutes
left in red, or "On a mission", or "On a dive". Last in the band the five stats sit in one
tray, each a big number over its short word (Str, Con, Dex, Int, Luck) with a divider
between neighbours, and Dismiss closes the row at the card's right edge. The portrait
column, the stats tray and Dismiss end on one line. For now, as a going-ahead default the
user can still change, a member with a treatment to buy has a row of red buttons under
the top band (queue item #288). While the member is injured it holds Heal, reading
"Heal", a gold coin and the cost, as wide as the portrait column, and beside it a second
Heal with the soul gem's picture and the gem price; while the member has lost health and
is healing, it holds Restore, with the gem's picture and the gem price. The row pushes the
message lane and the item cards down by its own height, and the card scrolls to reach the
gear; a member with nothing to treat has no row. Under the band, and under the row when
there is one, is the message lane,
always kept free, at the card's left edge: it is the one place the card answers a tap, as
"Ranked up: ...", "Healed: ...", "Restored: ...", "Need 50 gold" or "Away on a mission",
and a message coming or going moves nothing else. The bottom band is the weapon and the
three accessories as four item cards across the card, equal in width wherever the names
allow, with the Weapon and Accessories labels above them, resting on the card's bottom
edge at the same height for every member with no treatment row. Each card shows the
piece's picture, its class letter and its name, or a dashed "Empty". Tapping a card
opens its picker. A specialist has no weapon card; its three accessory cards stand where
a diver's are, and on the recruiting board a specialist candidate's detail shows the same
three cards, empty, where a diver candidate's shows four. While a
member is below the level cap, the card shows Level, its figures, the bar and the XP
line. At the level cap with a rank to go to, a red "Rank up" button stands where Level
was, and nothing else on the card moves; a member at the top rank at the cap keeps Level,
a full bar and "At the level cap". The button's price (a gold coin and number, and soul
gems when the rank costs any) stands beside it, or under it on 16:9 screens, not inside
it. When the guild cannot pay, or the member is on a mission, the button is dashed, each
number the guild is short of is red, and a tap says why in the lane. Heal is the same:
when the guild is short its cost is red, the button is dashed, and a tap says "Need 30
gold"; the gem Heal and Restore say "Need 2 soul gems", the price, not what's missing.
An injured member at the cap shows both Heal and Rank up, and an injured member who has
lost health too shows both Heals and Restore. The roster list says
"Can rank up" for a ready member. Dismiss asks first, and the question says letting a
member go can't be undone; for a member who is away Dismiss is dashed and a tap says why
in the lane, "Away on a mission" or "Away on a dive". On a 16:9 screen Dismiss stands at
the foot of the portrait column, the stats tray spans the right side, the status chip has
a row of its own, and the item cards are a little shorter.

**Soul gems on screen.** Wherever the game shows gold for something, it shows the soul
gems for it too, each count after the gem's picture. The guild hall has them on the
gold's row at the top left, after the gold's number, even at 0. In the Barracks a
rank up's price shows the gems only when it has some, after the gold's, and when the
guild is short a tap says "Need 10 soul gems" — or names the gold, when both
are short. On the recruiting board a candidate's row ends with its gold price and,
directly under it, its gem price, for now, as a going-ahead default the user can still
change, so the list stays narrow enough for the details and both pay buttons to fit on
every phone. The detail shows both, and the player pays one or the other, never both.
For now, as a going-ahead default the user can still change, the detail has two pay
buttons side by side, gold then soul gems, each with its price. A full roster is checked
first: both buttons are dashed and "Roster full." and "Make room in the Barracks." show
up front, whichever currency the player would pick. A button whose currency the guild
can't cover is dashed with its price red, the Barracks' way, and a tap on it says so
beside the buttons, or above them when there isn't room beside, as
"Not enough soul gems." and "Need 10." — the number is the price,
not what's missing — and changes nothing. A shortfall is never said before a tap, and
being short in the other currency is never said. On the Mission Board's Crews out drawer,
for now, as a going-ahead default the user can still change, each crew's card carries a
red Finish button with the gem's picture and the price, which falls as the time runs down
(queue item #288). One the guild can't cover is dashed with its price red, and a tap says
"Need 2 soul gems" on the card and changes nothing. A finish, here or in the Barracks,
pays on the tap with no confirm step. A finished crew's card gives way to a free slot and
the board says nothing more; the result waits for the hall's notice. A cleared floor's
victory list gives the
floor's gems as its second row, after the gold, so the list holds up to six rows. The
dive screen shows the gems found so far, as "3 soul gems", at the right end of the "Your
party" line, and only in a dungeon that can drop them, D rank and deeper. The Leave
pop-up names soul gems among what stays behind, after the gold, and adds them to its
"You lose" lines. At the end of a dive the loot list gives the gems brought home as its
second row, after the gold, and any lost are named in its "Left behind" line.

**Claims on the Mission Board.** For now, as a going-ahead default the user can still
change, a picked claim has a parchment Abandon button in Play's usual spot, left of the
claim's red Play, which stands in Send's spot (queue item #290). Abandon answers a tap
whatever members are picked. It asks first, the way the Barracks' Dismiss does: a pop-up
titled "Abandon this claim?", its body three lines, "The F-rank dungeon is lost for
good.", "You get the mission slot back." and "An abandoned claim can't be undone.", with
the claim's own rank, and Keep beside a red Abandon. Keep changes nothing. After an
abandon the message line says "Abandoned: F-rank dungeon claim.", and the board picks the
first routine mission, else the first claim, with no members picked, as it does when a
picked mission leaves the board. A tap on Abandon while the claim's battle is on says
"That claim's battle is already on" and asks nothing. The Crews out button counts the
claims waiting among the slots in use, and the drawer gives each one a card after the
crews out and before the free slots, reading "F-rank dungeon claim" over "Waiting on the
board", with no Finish button, since a claim has no timer.

## Map

A parchment inked map, style 4, on one fixed screen with no labels for now. The user,
2026-10-28: "the parchment Inc. map looks to be the winner" (animation item #31). The map
and the buildings are approved. The user, 2026-12-11: "The buildings are approved / The
map is approved". Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/handoff/UI/map/`.
It is recoloured with "paper kept warm" (animation item #197). The map is an interactive
menu only; the user: "that map was just ment to be an interactive menu", so there is no
pathfinding on it.

The map has no roads. The user, 2026-12-10: "Do we really need roads in the map? Let's
skip the roads. So. We can just place random buildings in random places. This way we
don't need to generate new maps each time." So a new building can stand anywhere on the
base without a new map.

It holds twelve buildings: arena, guild, cave, home, armory, about, shop, settings, mead
hall, alchemist hall, blacksmith forge and the blue Test Arena at the bottom left. The
alchemist hall opens the Alchemist's page, which wears the game's approved look. Its
picture overlaps a corner of the guild's, and a tap there opens the guild. The blacksmith
forge opens the Smithing page, in the same look. The armory is drawn but opens nothing
until it has a room.

The Test Arena is a tool for testing as a developer, and it always shows for now. The
user, 2026-12-18: "This arena is meant for kind of dev testing in a way. Just always show
it for now." It has three pages: build a team of up to 15 with any stats, gear and
potions; arrange them on the grid; and build the fight, where enemies of any kind and
rank, big dragons included, are dragged onto each battle's own grid and any number of
battles are chained. Test fights them back to back on the normal battle screen, with
health, deaths and potions carrying from one battle to the next. An empty battle in the
chain is skipped, and Retry starts the chain again from battle 1. Nothing in it touches
the campaign or its save.

## Font

One game font: Eagle Lake (option 11, "Steady Manuscript") with its ink treatment, for all
text except damage numbers. The user, 2026-11-01: "No font other than that for now" and
"The font for the rest of the app is approved" (animation items #76 and #83). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/lettering_v2/fonts/eaglelake/EagleLake-Regular.ttf`;
baked atlases at 18, 28, 44 and 92 in
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/font_v1/bake/`.

## Icons

**Icon style.** I03 "Scorched Edge": 14 items_v3 icons, boot B1, shields S1 to S4 and
close button Q1, with hard red slashes, best on tan buttons. The user: "yes that's it.
We're going with it." (animation item #60). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/icons_v2/I03/`.

**Item set.** Scroll C, key A, chest B, staff A, bow B, arrows B, ring A and amulet A
(animation item #112). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/icons_items/`.

**Currency.** Gold icon 1, "for now" (animation items #75 and #82), and for the soul gem a
teal teardrop with a flame inside. Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/scenes/ui_parchment/icons_currency/gold/`
and
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/handoff/UI/icons/icon_soul_gem_128.png`
(and `icon_soul_gem_64.png` beside it).

**What the game carries.** Only the pictures the game draws: the gear icons, the shield
for the Shield, the boot for Boots, and the red round flask, which is the health potion.
The rest are left out of the game and out of the shop — the food and the jug, the ring,
the amulet, the key, the chest, the scroll, the curved sword, the arrows, the crystal and
the other two flasks. The user, 2026-11-14: "remove the 21 pictures that nobody uses we
don't need them them from the shop too". Ore, herb and the five buff potions have their
own pictures, drawn in the victory list, the shop and the battle screen. The soul gem
wears a teal teardrop with a flame inside, drawn wherever a gem is shown. The user,
2026-12-18: "For the soul gem go with number one it looks good" (queue item #311).

**Shield and armour pictures.** The Shield wears the purple shield with the gold cross,
and Platemail wears a picture of armour, never a shield. The user, 2026-11-30: "move the
nights shield to represent his shield and not his armor" (queue item #135). Every armour
type wears a picture already made: the old armour kinds' pictures for the armours, and
boot B1 for Boots. The user, 2026-12-03: "we can do there armor types and pull them from
what we already created". The Tower shield has no picture yet and draws the missing-art
stand-in.

**Accessory pictures.** The five accessories — Ring of Might, Ring of Swiftness, Ring of
Insight, Amulet of Vigour and Lucky Charm — get pictures of their own from annie, in the
potion icons' style and at their size. The user, 2026-12-03: "I can approve of these 5.
and go ahead ask annie to build it. do the same styleing as our potion icon. Build those
at the same." Until they're approved, each draws the missing-art stand-in.

**Member icons.** A member type's icon is never separate art: the game makes it by
shrinking the character's picture into the round frame, the Alchemist's included. The
user, 2026-12-11: "The icon is generated by Code by taking the character, the alchemist
character and shrinking it down and putting into a circle just like we do for all the
other characters."

**Rank badges.** One rule everywhere in the game. On a full picture, like a member's
portrait or an item's art, the rank badge sits on the picture's bottom-right corner and
overlaps it only a little. With a small icon, like a member's small round icon or a small
item icon, the badge and the icon sit side by side, and the badge never covers the icon.
Every potion wears its rank this way wherever it's drawn: the Potions pop-up, the stores
and the battle screen's potion buttons. So do the Shop's products and the
loot in the victory list and the end-of-dive loot list, whose ore and herbs wear their
rank too. The user, 2026-12-11: "The picture that the icon ranking is
going over is a picture, then attach the icon image to the corner of that picture if the
icon ranking is being attached to another icon like a players smaller round icon, then it
should be put side-by-side." and "make that the standard rule throughout the application."

## Palette

The game palette is palette_v4 option 3: red, green and blue plus gold corners, at
"bright" strength. The user, 2026-11-11: "go with 3 RGB + gold Bright" (animation item
#193). Assets:
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/style_guide/palette_v4/`.
Every screen uses "paper kept warm" ("3 (paper kept warm)", animation item #197):
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/style_guide/palette_v4/menus_map_v1/`.

## Sound and music

**Sound effects.** Approved buckets: arrows (animation items #62, #63 and #66), assassin
(#67), grunts and battle cries (#72), the menu click pool and paper pool (#73), gold
(#78), and animation items #106, #107, #108, #144, #149, #154, #160 and #174. They are
gathered, 67 buckets and 801 sounds, in
`/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/sounds/`
(animation item #220), and that gathering is still in review, not approved. The 13
fill-in buckets of animation item #185 are unheard and not approved.

**Music.** All music is turned down about 2 dB.
- Battle songs: animation item #61,
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/61/paid/takes/`;
  and animation item #80,
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/80/`.
- Menu songs: animation item #70,
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/70/takes/`.
- Victory and defeat songs: animation item #79,
  `/Users/ehrendavis/work/local-RED-dev/src/asset-animation-demo/local_runs/auto/sandbox/79/takes/`.
- The Celtic title and town songs (animation item #114) and the boss loop (animation item
  #132) "could also be approved"; they are not recorded as approved.

## Open Questions

- Which way does the wind blow? (It is built left to right; the question was never
  answered.)
- How tall is the bush in front of the front row?
- What vertical bar size do the back rows get? (The approved data is in pixels at scene
  scale.)
- The Potions pop-up's line under the title says "Members drink them by themselves in
  battle", but the whole team drinks from one pile, and a member drinks on their own only
  with Auto on. Keep it, or change it?
- The Potions pop-up names a card above F with its rank, as "Healing potion (E)", and an
  F card with no rank. Should the F cards say "(F)" too?
- The battle screen's drink and buff buttons each show one count, every rank of the kind
  together. Should they show a count for each rank instead?
- The recruiting board's detail has two pay buttons side by side, one for gold and one
  for soul gems. Is that the control wanted for choosing what to pay with?
- A recruiting board pay button the guild can't cover says why only when it's tapped,
  the Barracks' way. Should it say why up front instead?
- On the recruiting board each candidate's gem price stands under its gold price. Keep
  that, or put them side by side again in smaller writing?
- Some specialists of Grandmaster tier and up have names long enough that the two pay
  buttons would not fit beside the list on a 16:9 phone. The board doesn't offer them
  yet. When it does, should the name wrap onto two lines, or should the pay buttons stand
  one above the other?
- A member with a treatment to buy has a row of treatment buttons under the top of their
  Barracks card, and you scroll down to see their gear. Keep that, or put the choices
  behind one "Treat…" button that opens a pop-up, or have the stats tray step aside while
  a treatment is on offer?
- Finishing a mission early with soul gems makes the crew's card disappear, and the
  result shows in the hall notice like any mission that ended on its own. Should the
  board also show a line like "Finished: <crew>"?
