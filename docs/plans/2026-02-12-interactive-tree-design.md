# Interactive Tree App Design

## Overview

A mobile-friendly web app with thumbs up/down buttons. A tree on an HTML5 Canvas grows organically with each thumbs up and loses leaves with each thumbs down. Emojis and a score counter provide feedback.

## Tech Stack

- Single `index.html` file (inline CSS + JS)
- HTML5 Canvas for tree rendering
- Plain HTML for buttons, emojis, counter
- No dependencies, no build tools

## Layout

```
+---------------------------+
|                           |
|     Canvas Tree           |
|     (top ~60% viewport)   |
|                           |
+---------------------------+
|   Emoji feedback area     |
|                           |
|  [thumbs up]  [thumbs dn] |
|  up: N  down: N  score: N |
+---------------------------+
```

## Tree Lifecycle

Health score starts at 0. Thumbs up = +1, thumbs down = -1.

| Health   | State       | Visual                                              |
|----------|-------------|------------------------------------------------------|
| < -10    | Dead stump  | Dark brown stump, no branches, grey background       |
| -10 to -1| Withering   | Thin trunk, bare branches, leaves falling             |
| 0        | Seedling    | Small sprout, no leaves                               |
| 1 to 10  | Sapling     | Short trunk, few branches, sparse leaves              |
| 11 to 25 | Young tree  | Taller trunk, more branches, moderate leaves          |
| 26 to 50 | Mature tree | Full trunk, many branches, lush canopy                |
| 50+      | Ancient     | Thick trunk, dense branches, overflowing leaves/flowers|

## Animation & Rendering

**Tree drawing:**
- Trunk from bottom-center, width proportional to health
- Recursive L-system branches (2-3 splits per branch, random angles)
- Branch depth/count scales with health
- Brown gradient trunk with texture variation

**Leaf animations:**
- Thumbs up: leaf pops into existence at a random branch tip (scale-up animation)
- Thumbs down: random leaf detaches, falls with gravity + horizontal sine-wave sway, fades out
- Leaves are small ovals with randomized green shades (high health adds yellow/orange/pink)

**Rendering loop:**
- `requestAnimationFrame` continuous loop
- Tree structure redraws on health change (smoothly interpolated)
- Falling leaves are particles updated each frame
- Background: sky gradient, brighter when healthy, greyer when dying

## Buttons, Emojis & Counter

**Buttons:**
- Two large tap-friendly buttons (min 60px tall)
- Thumbs up: green-tinted with icon, thumbs down: red-tinted with icon
- Scale-down press animation on tap

**Emoji feedback:**
- Thumbs up: floating/fading smiley appears
- Thumbs down: floating/fading sad face appears
- Stack and fade if clicked rapidly

**Counter:**
- Three values: up count, down count, score (sum)
- Score color: green positive, red negative, black zero
- Clean sans-serif font

## Scope Boundaries

- No persistence (resets on refresh, localStorage can be added later)
- No sound effects
- No server/backend
