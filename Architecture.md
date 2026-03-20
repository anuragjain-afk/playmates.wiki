<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=Architecture&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## The Big Picture

Playmates has three components that talk to each other in real time:

```
┌──────────────┐        ┌──────────────────┐        ┌──────────────┐
│              │        │                  │        │              │
│  Host        │◄──────►│  Socket.io       │◄──────►│  Guest /     │
│  Laptop      │        │  Server          │        │  Phone       │
│              │        │                  │        │              │
│ Runs the     │        │ Routes messages  │        │ Sends inputs │
│ game loop    │        │ Manages rooms    │        │ Shows the    │
│ Broadcasts   │        │ No game logic    │        │ game state   │
│ game state   │        │                  │        │              │
└──────────────┘        └──────────────────┘        └──────────────┘
```

The server is intentionally dumb — it doesn't know anything about games or physics. It just manages who's in which room and passes messages between them. All game logic lives in the client.

---

## The Host Model

The **host** (whoever created the room) runs the game loop. Every frame:

1. Read the latest inputs from all players
2. Calculate new physics and positions
3. Broadcast the new game state to everyone in the room

Everyone else just receives that state and renders it. This single-source-of-truth approach means both players always see exactly the same thing, because there's only one place calculating what happens.

---

## Socket Events

These are the only messages the system uses. Four events, entire multiplayer platform.

| Event | Sent by | Received by | Purpose |
|:---|:---|:---|:---|
| `create-room` | Host | Server | Create a room, get back a 5-letter ID |
| `join-room` | Guest | Server | Join a room using its ID |
| `join-controller` | Phone | Server | Register phone as a controller (Mode 2) |
| `player-input` | Guest / Phone | Host | Relay input state at 60fps |
| `game-state` | Host | All players | Broadcast game state at 60fps |
| `game-start` | Server | Everyone | All players connected, begin |
| `player-disconnected` | Server | Everyone | Someone left the room |

---

## Room Lifecycle

```
Host creates room
      │
      ▼
Server stores: { id: "X7K92", players: [host], gameType: "car-race", mode: 1 }
      │
      ▼
Guest joins with "X7K92"
      │
      ▼
Server adds guest → now 2 players
      │
      ▼
Server fires "game-start" to both players
      │
      ▼
Game begins — host runs loop, guest receives state
      │
      ▼
Someone disconnects
      │
      ▼
Server notifies remaining player, destroys room
```

---

## The Game Loop

On the host, at 60 frames per second:

```
┌─────────────────────────────────────┐
│              EVERY 16ms             │
│                                     │
│  1. Read inputs from inputsRef      │
│     (keyboard OR phone via socket)  │
│                                     │
│  2. Call game.update(state, inputs) │
│     → returns new state (physics)   │
│                                     │
│  3. socket.emit("game-state", state)│
│     → server broadcasts to all      │
│                                     │
│  4. game.updateRenderer(state)      │
│     → visual update (3D) or         │
│       game.draw(ctx, state) (2D)    │
│                                     │
│  5. Check for winner                │
│     → if yes, stop loop             │
└─────────────────────────────────────┘
```

---

## The Renderer Types

Playmates supports two rendering systems, chosen per game:

**Canvas (2D)** — Used by Pong. Draws shapes directly onto an HTML `<canvas>` element using the 2D Context API. Runs entirely in the browser, no GPU needed.

**WebGL (3D)** — Used by Car Race. Uses Three.js to create a full 3D scene with meshes, lights, shadows, and a camera. Runs on the GPU. The game loop drives both the physics and the Three.js render loop.

Both are abstracted behind the same `update()` / `draw()` / `updateRenderer()` contract, so the networking layer doesn't need to know which one is in use.

---

## Project Files

| File | What it does |
|:---|:---|
| `server/index.js` | Express server + all Socket.io event handlers |
| `server/roomManager.js` | Room creation, joining, destruction, cleanup on disconnect |
| `client/src/socket.js` | Single shared Socket.io client instance |
| `client/src/App.jsx` | React Router — three routes: `/`, `/lobby/:game`, `/game/:roomId` |
| `client/src/pages/Home.jsx` | Game and mode selection UI |
| `client/src/pages/Lobby.jsx` | Create / join room UI + socket events |
| `client/src/pages/Game.jsx` | Main game screen — handles both renderers, host loop, guest sync |
| `client/src/pages/Controller.jsx` | Phone gamepad — connects as controller, sends inputs |
| `client/src/games/Pong.js` | All Pong logic: state, physics, rendering |
| `client/src/games/CarRace.js` | All Car Race logic: state, physics, Three.js scene |

---

**Next:** [Adding a Game →](Adding-a-Game)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
