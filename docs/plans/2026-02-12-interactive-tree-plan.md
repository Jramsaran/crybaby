# Interactive Tree App Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a mobile-friendly web app where a Canvas tree grows with thumbs-up clicks and loses leaves with thumbs-down clicks, alongside emoji feedback and a score counter.

**Architecture:** Single `index.html` with inline `<style>` and `<script>`. HTML handles buttons/counter/emojis. A `<canvas>` renders the tree using recursive branching and a particle system for leaves. A `requestAnimationFrame` loop drives all animations.

**Tech Stack:** HTML5 Canvas, vanilla CSS, vanilla JavaScript. No dependencies.

---

### Task 1: HTML Skeleton + CSS Layout

**Files:**
- Create: `index.html`

**Step 1: Create the base HTML file**

Create `index.html` with:
- Viewport meta tag for mobile
- A `<canvas id="tree-canvas">` element
- An emoji feedback container `<div id="emoji-area">`
- Two buttons: `<button id="btn-up">` (thumbs up) and `<button id="btn-down">` (thumbs down)
- Counter display: `<span id="count-up">`, `<span id="count-down">`, `<span id="score">`
- Inline `<style>` block with:
  - CSS reset (margin/padding 0, box-sizing border-box)
  - Flexbox column layout, full viewport height
  - Canvas takes top 60% (`flex: 3`)
  - Controls area takes bottom 40% (`flex: 2`)
  - Buttons: min 60px tall, large touch targets, green/red tints
  - Button press animation: `transform: scale(0.95)` on `:active`
  - Counter row: flexbox, centered, sans-serif font
  - Score color classes: `.positive { color: green }`, `.negative { color: red }`, `.zero { color: black }`

**Step 2: Verify layout**

Open `index.html` in a browser. Confirm:
- Canvas fills the top portion
- Buttons are large and centered below
- Counter text is visible below buttons
- Buttons show press animation on click

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add HTML skeleton with layout and styling"
```

---

### Task 2: Button Logic + Counter

**Files:**
- Modify: `index.html` (script section)

**Step 1: Add state variables and button handlers**

In the `<script>` block, add:
```javascript
let upCount = 0;
let downCount = 0;
let health = 0;

const btnUp = document.getElementById('btn-up');
const btnDown = document.getElementById('btn-down');
const countUpEl = document.getElementById('count-up');
const countDownEl = document.getElementById('count-down');
const scoreEl = document.getElementById('score');

function updateCounter() {
  countUpEl.textContent = upCount;
  countDownEl.textContent = downCount;
  const score = upCount - downCount;
  scoreEl.textContent = score;
  scoreEl.className = score > 0 ? 'positive' : score < 0 ? 'negative' : 'zero';
}

btnUp.addEventListener('click', () => {
  upCount++;
  health++;
  updateCounter();
});

btnDown.addEventListener('click', () => {
  downCount++;
  health--;
  updateCounter();
});

updateCounter();
```

**Step 2: Verify counter**

Open in browser. Click thumbs up 3 times, thumbs down 2 times. Confirm:
- Up count shows 3, down count shows 2, score shows 1 (green)
- Click thumbs down 2 more times: score shows -1 (red)
- Click thumbs up 1 more time: score shows 0 (black)

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add button click handlers and score counter"
```

---

### Task 3: Emoji Feedback

**Files:**
- Modify: `index.html` (CSS + script sections)

**Step 1: Add emoji float animation**

In CSS, add a `@keyframes floatUp` animation:
- From: `opacity: 1; transform: translateY(0)`
- To: `opacity: 0; transform: translateY(-60px)`

Add `.emoji-float` class: `position: absolute`, `font-size: 2rem`, `pointer-events: none`, `animation: floatUp 1s ease-out forwards`.

**Step 2: Add emoji spawn logic**

In the script, create a function `spawnEmoji(emoji)` that:
1. Creates a `<div>` with class `emoji-float` and the emoji as text content
2. Positions it randomly within the emoji area
3. Appends it to `#emoji-area`
4. Removes it from DOM after 1 second (matching animation duration)

Call `spawnEmoji('😊')` in the thumbs-up handler and `spawnEmoji('😢')` in the thumbs-down handler.

**Step 3: Verify emojis**

Click both buttons rapidly. Confirm:
- Emojis appear, float up, and fade out
- Multiple emojis stack when clicking rapidly
- No leftover DOM elements after animation ends

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add floating emoji feedback on button clicks"
```

---

### Task 4: Canvas Setup + Background Gradient

**Files:**
- Modify: `index.html` (script section)

**Step 1: Initialize canvas and render loop**

```javascript
const canvas = document.getElementById('tree-canvas');
const ctx = canvas.getContext('2d');

function resizeCanvas() {
  canvas.width = canvas.clientWidth;
  canvas.height = canvas.clientHeight;
}
window.addEventListener('resize', resizeCanvas);
resizeCanvas();

function drawBackground() {
  // Sky gradient: blue when healthy, grey when dying
  const healthClamped = Math.max(-15, Math.min(55, health));
  const t = (healthClamped + 15) / 70; // 0 = dead, 1 = ancient
  const topR = Math.round(135 + (100 * (1 - t)));
  const topG = Math.round(160 + (46 * t));
  const topB = Math.round(180 + (75 * t));
  const grad = ctx.createLinearGradient(0, 0, 0, canvas.height);
  grad.addColorStop(0, `rgb(${topR},${topG},${topB})`);
  grad.addColorStop(1, '#90b860');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}

function render() {
  drawBackground();
  requestAnimationFrame(render);
}
render();
```

**Step 2: Verify canvas**

Open in browser. Confirm:
- Canvas shows a sky-to-green gradient
- Click thumbs up many times: sky becomes brighter blue
- Click thumbs down many times: sky becomes greyer
- Resize the window: canvas resizes properly

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add canvas with dynamic sky background gradient"
```

---

### Task 5: Tree Trunk + Recursive Branches

**Files:**
- Modify: `index.html` (script section)

**Step 1: Implement tree structure generation**

Create a `generateTree()` function that builds a tree data structure:
- Trunk starts at bottom-center of canvas
- Trunk height scales with health (min height for seedling, max ~40% of canvas)
- Trunk width scales with health (min 3px, max ~20px)
- Recursive branch function: each branch can split into 2-3 sub-branches
- Branch depth determined by health tier (seedling=0, sapling=1-2, young=3, mature=4, ancient=5+)
- Each branch has: startX, startY, endX, endY, width, depth
- Random angle variation per branch (spread of ~30-50 degrees)
- Store branch endpoints as potential leaf positions

**Step 2: Implement tree drawing**

Create `drawTree(treeData)` that:
- Draws trunk as a tapered line (wider at base) with brown color `#5C4033`
- Iterates branches and draws each as a line with decreasing width at deeper levels
- Uses `ctx.lineCap = 'round'` for organic look
- For dead stump state (health < -10): draw only a short dark brown stump

Call `drawTree()` inside the `render()` loop after `drawBackground()`.

**Step 3: Regenerate tree on health change**

Cache the tree structure. Regenerate it when health changes (inside button handlers). Use a seeded random so the tree shape is consistent for a given health level (only structure changes when health tier changes).

**Step 4: Verify tree**

Open in browser. Confirm:
- At health 0: small sprout visible
- Click thumbs up 5 times: small tree with a few branches
- Click thumbs up 20 more times: taller tree with many branches
- Click thumbs down below -10: dead stump
- Tree looks organic, not perfectly symmetric

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add recursive tree trunk and branch rendering"
```

---

### Task 6: Leaf System (Attached Leaves)

**Files:**
- Modify: `index.html` (script section)

**Step 1: Implement leaf data structure**

Create a `leaves` array. Each leaf object:
```javascript
{ x, y, size, color, opacity, scale, growing }
```
- `color`: randomized green shade, with yellows/pinks at high health
- `growing`: true when newly spawned (for pop-in animation)
- `scale`: animates from 0 to 1 when growing

**Step 2: Add leaf on thumbs up**

In the thumbs-up handler:
- Pick a random branch endpoint from the tree structure
- Create a new leaf at that position with `growing: true`, `scale: 0`
- Push to `leaves` array

**Step 3: Draw leaves in render loop**

In `render()`, after drawing the tree:
- Iterate `leaves` array
- For growing leaves: increment `scale` toward 1 (ease-out)
- Draw each leaf as an oval using `ctx.ellipse()` with the leaf's color and current scale
- Set `growing = false` once scale reaches 1

**Step 4: Verify leaves**

Click thumbs up multiple times. Confirm:
- Leaves appear at branch tips with a small pop-in animation
- Leaves are various shades of green
- Leaves stay attached and persist between clicks

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add leaf spawning system with pop-in animation"
```

---

### Task 7: Falling Leaf Physics (Thumbs Down)

**Files:**
- Modify: `index.html` (script section)

**Step 1: Implement falling leaf data structure**

Create a `fallingLeaves` array. Each falling leaf:
```javascript
{ x, y, size, color, opacity, vy, vx, swayOffset, swaySpeed }
```
- `vy`: vertical velocity (gravity accelerates this)
- `vx`: base horizontal drift
- `swayOffset`/`swaySpeed`: for sine-wave horizontal sway

**Step 2: Detach leaf on thumbs down**

In the thumbs-down handler:
- If `leaves` array is not empty, remove a random leaf
- Create a falling leaf at that position with initial velocities
- Push to `fallingLeaves` array

**Step 3: Animate falling leaves in render loop**

After drawing attached leaves:
- Iterate `fallingLeaves`
- Apply gravity: `vy += 0.15`
- Apply sway: `x += Math.sin(time * swaySpeed + swayOffset) * 1.5`
- Move: `y += vy`
- Fade: `opacity -= 0.005`
- Draw the leaf with current opacity
- Remove from array when `y > canvas.height` or `opacity <= 0`

**Step 4: Verify falling leaves**

Click thumbs up 10 times to grow leaves, then click thumbs down. Confirm:
- A leaf detaches and falls with realistic gravity
- Leaf sways side to side as it falls
- Leaf fades out before or when reaching the bottom
- No leaves remain in the falling array after they exit

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add falling leaf physics on thumbs down"
```

---

### Task 8: Tree State Transitions + Polish

**Files:**
- Modify: `index.html` (script section)

**Step 1: Smooth health interpolation**

Add a `displayHealth` variable that smoothly lerps toward the actual `health`:
```javascript
displayHealth += (health - displayHealth) * 0.1;
```
Use `displayHealth` (not `health`) for all visual calculations (trunk size, branch depth, background).

**Step 2: Dead stump state**

When health < -10:
- Draw a short, dark brown stump (no branches)
- Clear all attached leaves
- Background goes grey
- Any remaining leaves fall automatically

**Step 3: Ancient tree flourishes**

When health > 50:
- Add occasional pink/orange leaves for variety
- Slightly thicker branches
- Brighter, more saturated sky

**Step 4: Ground line**

Draw a simple grass/ground area at the bottom of the canvas (green rectangle or gentle curve) so the tree has something to stand on.

**Step 5: Verify all states**

Test the full lifecycle:
- Start at 0 (seedling sprout)
- Click up to 10 (sapling with sparse leaves)
- Click up to 25 (young tree)
- Click up to 50 (mature tree with lush canopy)
- Click up past 50 (ancient tree with colorful leaves)
- Click down back through all states to below -10 (dead stump)

**Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add smooth state transitions and tree lifecycle polish"
```

---

### Task 9: Final Polish + Responsive Fixes

**Files:**
- Modify: `index.html`

**Step 1: Mobile responsive fixes**

- Test on narrow viewport (375px width)
- Ensure buttons don't overflow
- Ensure canvas redraws on orientation change
- Add `touch-action: manipulation` to prevent double-tap zoom on buttons

**Step 2: Visual polish**

- Verify all animations feel smooth
- Adjust timing/easing if anything feels off
- Ensure counter updates instantly while tree animates smoothly

**Step 3: Update CLAUDE.md**

Update `CLAUDE.md` to describe the project, how to run it (just open `index.html`), and the file structure.

**Step 4: Commit**

```bash
git add index.html CLAUDE.md
git commit -m "feat: add responsive polish and update project docs"
```
