# 277 — A new colour for primary buttons

> **Status:** Research for queue item #277, waiting on the user's pick. Nothing in the game
> changed.

## What was asked

Heal is a big red scroll, and red reads as danger. Find a primary button colour that draws
the eye for the right reason, with a secondary colour for the scroll's trim and the text, that
fits the parchment look.

## How the mocks were made

The red scroll is one baked sprite
(`Assets/Resources/Menus/popups/pause/pieces/button_red_300x100__normal.png`), so every red
button in the game — Back, Rank up, Heal, Buy, Done — changes with it. The sprite's red face
was recoloured by hue (texture and torn edges kept), its orange curled end recoloured as the
trim, and the rod left alone. Each version was dropped into a throwaway copy of the project and
the game's own screenshot tools shot three real screens: the Barracks card (hurt Mage at the
cap, so Heal and Rank up both show), the Potions pop-up, and the Shop with Buy. The main
checkout and every branch are untouched.

The picture attached to the item stacks six rows, each marked with a band in its own colour,
top to bottom: today's red, then A to E below. Columns: Barracks, Potions pop-up, Shop.

## The options

Text stays cream (`#fff4dc`) on all of them — the mocks show that, since the label colour is
set in code, not the sprite. Contrast is cream text on the face's middle shade; 4.5:1 is the
usual bar for readable text.

| | Face (light / mid / dark) | Trim (curled end) | Text | Text contrast | What it means in this game |
|---|---|---|---|---|---|
| Today | red `#a5262d` | orange | cream | 6.6 | Same colour as health bars, the Injured chip and the "Need 80 gold" warning — so the main action looks like a warning |
| **A** | verdigris teal `#24766c` | brass `#c9a24a` | cream | 5.0 | No other meaning on any screen yet; the opposite of the warm parchment, so it pops |
| **B** | lapis blue `#26487f` | gold `#d9a93a` | cream (or gold, 7.0) | **8.3** | Classic illuminated-manuscript pairing; only clash is the blue mana/stamina bar in battle |
| **C** | forest green `#2f7631` | orange (kept) | cream | 5.1 | Green already means a heal and a stat gain — apt for Heal, but every Buy and Back then says "good thing" |
| **D** | royal plum `#66397a` | gold `#d9a93a` | cream (or gold, 6.7) | 7.9 | Regal, but it is the soul-gem currency's colour and the Mage's robe |
| **E** | burnt copper `#ad5520` | dark brown `#6b3a1c` | cream | 4.7 | Still warm and red-adjacent, sits close to the gold "selected" fill; weakest text contrast |

## Recommendation

**B, lapis blue with gold trim.** It has the best text contrast of the set by a clear margin,
it is the coolest colour on a warm parchment screen so it draws the eye without shouting
"danger", and blue-and-gold is the look of illuminated manuscripts, which suits the inked
parchment style. It stays far apart from gold (selected) and red (danger) on every screen.
Its one overlap, the blue mana/stamina bar, is a battle-only element, while these scrolls live
on the menus.

**A, teal with brass,** is the close second: just as distinct, a little more "fantasy guild",
but its contrast (5.0) is only just over the bar.

C, D and E each borrow a colour that already means something here (heal, soul gems, warning or
selected), which is the same problem red has, smaller.

## What red keeps

Red stays where it means danger or a problem: the Injured chip, health bars, "Need 80 gold"
lines, the dashed short-of-price numbers, and destructive buttons — Dismiss (today a parchment
scroll with red lettering) and the Dismiss confirmation's red button. A red scroll would then
mean only "this destroys something".

## A thing the mocks show

The Barracks card has three scrolls in the main colour at once: Back, Rank up and Heal. The
menu rules say one main action per screen, or Back. Whatever colour wins, the screen still
reads as three equal shouts. That is a separate choice, asked alongside the colour.

## What changing it costs

Cheap and reversible: one recoloured sprite, plus a new name for the variant and the text
token in code, and the Look and Feel rule rewritten. A destructive button needs a red
variant kept alongside, so the Dismiss confirmation stays red.

## Open Questions

- Which colour should the main-action scroll be: A teal, B lapis, C green, D plum, E copper,
  or keep red?
- Should Back stay in the main-action colour, or become a plain parchment scroll?
