<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=Adding%20a%20Game&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## The 3-Function Contract

Every game in Playmates follows the same simple interface. Once you implement these, the networking, room management, phone controller, and HUD all work automatically — you don't touch any of that.

---

## Step 1 — Create your game file

Create a new file in `client/src/games/`. Name it whatever you want (e.g. `Snake.js`).

---

## Step 2 — Implement the interface

### For a 2D Canvas game:

```js
// Tell the platform what kind of game this is
export const RENDERER_TYPE = 'canvas';
export const INPUT_SCHEMA  = 'pong';    // 'pong' = up/down controls

// Canvas dimensions
export const W = 800;
export const H = 600;

// Called once when the game starts
// Return whatever state your game needs
export function createInitialState() {
  return {
    ball:   { x: W / 2, y: H / 2, vx: 4, vy: 3 },
    p1:     { y: H / 2 },
    p2:     { y: H / 2 },
    score:  [0, 0],
    winner: null,
  };
}

// Called 60 times per second on the host
// inputs.p1 = { up: bool, down: bool }
// inputs.p2 = { up: bool, down: bool }
// Must return the new state — never mutate in place
export function update(state, inputs) {
  const s = JSON.parse(JSON.stringify(state));
  // ... move ball, check collisions, update score ...
  return s;
}

// Called 60 times per second on all clients
// Draw everything — called after update
export function draw(ctx, state) {
  ctx.fillStyle = '#000';
  ctx.fillRect(0, 0, W, H);
  // ... draw ball, paddles, score ...
}

// Return 1 or 2 if someone won, null if game is still going
export function checkWin(state) {
  if (state.score[0] >= 7) return 1;
  if (state.score[1] >= 7) return 2;
  return null;
}
```

---

### For a 3D WebGL game:

```js
import * as THREE from 'three';

export const RENDERER_TYPE = 'webgl';
export const INPUT_SCHEMA  = 'car';    // 'car' = accelerate/brake/left/right

export function createInitialState() {
  return { /* your game state */ };
}

export function update(state, inputs) {
  // inputs.p1 = { accelerate, brake, left, right }
  // ... physics update ...
  return newState;
}

export function checkWin(state) {
  return state.winner || null;
}

// Called once when the game starts — set up your Three.js scene
export function initRenderer(container) {
  // Create scene, camera, renderer, add to container
  // Start your render loop
}

// Called every frame — sync your 3D objects to the game state
export function updateRenderer(state) {
  // Move meshes to match state.cars[0].x, state.cars[0].z, etc.
}

// Called when the component unmounts — clean up Three.js
export function cleanup() {
  // Cancel animation frame, dispose renderer, remove canvas
}

// Called on window resize
export function handleResize(container) {
  // Update camera aspect, renderer size
}
```

---

## Step 3 — Register the game

Open `client/src/pages/Home.jsx` and add your game to the `GAMES` array:

```js
const GAMES = [
  { id: 'pong',     name: 'Pong',     emoji: '🏓', description: 'Classic paddle battle.' },
  { id: 'car-race', name: 'Car Race', emoji: '🏎️', description: 'Full 3D racing.' },
  { id: 'snake',    name: 'Snake',    emoji: '🐍', description: 'Your new game!' },  // ← add this
];
```

---

## Step 4 — Import it in Game.jsx

Open `client/src/pages/Game.jsx` and add your import:

```js
import * as Pong     from '../games/Pong';
import * as CarRace  from '../games/CarRace';
import * as Snake    from '../games/Snake';    // ← add this

const GAME_MODULES = {
  'pong':     Pong,
  'car-race': CarRace,
  'snake':    Snake,   // ← add this
};
```

---

## Step 5 — Done

That's literally it. Start the dev server and your game will appear on the home screen. The networking, QR codes, room management, win screen, and HUD are all automatic.

---

## Input Schemas

Choose the right `INPUT_SCHEMA` for your game:

| Schema | Controls | Best for |
|:---:|:---|:---|
| `'pong'` | Up / Down | Any vertical movement game |
| `'car'` | Accelerate / Brake / Left / Right | Any directional movement game |

If you need completely custom controls, you can extend the `Controller.jsx` page and add your own schema — but `pong` and `car` cover most game types.

---

## Rules for `update()`

The `update` function must be a **pure function**:

✅ Always deep-copy the state before modifying (`JSON.parse(JSON.stringify(state))`)  
✅ Return the new state  
✅ Never mutate the input state directly  
✅ Never use `Date.now()` or random numbers without seeding  
❌ Never do DOM manipulation inside `update()`  
❌ Never make network calls inside `update()`  

This matters because `update()` runs on the host and its output is broadcast to all clients. If it behaves differently on different machines, players will see different things.

---

**Next:** [Deployment →](Deployment)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
