<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=The%20Games&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## 🏓 Pong

### The Feel

Pong is the game everyone knows — but this version has physics that make it deeply satisfying to play. The ball doesn't just bounce predictably. Where it hits your paddle changes the angle. The more you hit it, the faster it goes. A long rally in Playmates' Pong feels genuinely tense.

### What Makes It Different

**Angle-based deflection** — The paddle is divided into invisible zones. Hitting the ball at the top edge sends it sharply upward. Hitting it dead centre sends it straight across. This means you can aim, not just react.

**Speed escalation** — Every time the ball is hit, it gets slightly faster. A rally that reaches 10+ hits becomes genuinely difficult for both players.

**No ceiling** — The ball bounces off the top and bottom walls, but your goal is always to get it past your opponent's paddle on their side.

### Stats

| | |
|:---|:---|
| 🎯 Renderer | HTML5 Canvas |
| 🏆 Win condition | First to 7 points |
| ⚡ Physics | Angle-based deflection + speed escalation |
| 🎮 Modes | Mode 1 (keyboard) + Mode 2 (phone tap) |
| ⌨️ Controls | W/S for P1, ↑/↓ for P2 |

---

## 🏎️ Car Race

### The Feel

This is the one that surprises people. You open a browser tab and there's a **full 3D race track** — not a flat cartoon, but a proper perspective 3D view with a real circuit, barriers, trees, and a grandstand in the background. The cars have real physics. You build momentum into a straight, brake before a corner, and fight for position on the track.

In Mode 2, your phone becomes the controller. Tap accelerate and you feel the phone vibrate as the car surges forward. It feels like a handheld console, except it's just a browser tab on your laptop and a web page on your phone.

### What Makes It Different

**Real momentum physics** — The car doesn't instantly respond to inputs. It builds speed, has a braking distance, and carries momentum through corners. Driving fast requires actually thinking about when to brake and accelerate.

**Drift** — If you overcook a corner, the car slides. Higher-drift cars (like the Titan) slide more and are harder to control at the limit. Lower-drift cars (like the Phantom) feel more precise but cap out at lower top speed.

**3D perspective with chase camera** — The camera follows your car from behind, pulling back at high speed for that sensation of velocity. The field of view widens as you go faster.

**Exhaust particles** — When you drift or push hard, smoke trails from the exhaust. It's a small detail that makes the cars feel alive.

### Stats

| | |
|:---|:---|
| 🎯 Renderer | Three.js WebGL |
| 🏆 Win condition | First to complete 3 laps |
| ⚡ Physics | Acceleration + friction + drift model |
| 🎮 Modes | Mode 1 (keyboard) + Mode 2 (phone joystick) |
| ⌨️ Controls | W/A/S/D for P1, Arrow keys for P2 |

### Cars

| Car | Character | Top Speed | Handling | Drift |
|:---:|:---|:---:|:---:|:---:|
| 🟣 **Phantom** | Formula Racer — precise, fast, sharp | ⬛⬛⬛⬛⬜ | ⬛⬛⬛⬛⬜ | ⬛⬜⬜⬜⬜ |
| 🔴 **Titan** | Muscle Beast — raw power, loose rear | ⬛⬛⬛⬛⬛ | ⬛⬛⬜⬜⬜ | ⬛⬛⬛⬛⬜ |
| 🟢 **Blitz** | Rally Champion — balanced all-rounder | ⬛⬛⬛⬜⬜ | ⬛⬛⬛⬛⬛ | ⬛⬛⬛⬜⬜ |

### Tracks

| Track | Vibe | Challenge |
|:---:|:---|:---|
| 🌅 **Sunset Circuit** | Golden-hour oval with a chicane | Medium — sweeping but that chicane bites |
| 🏜️ **Desert Canyon** | Tight hairpins through canyon walls | Hard — one mistake ruins your lap |
| 🌃 **Night City** | Neon-lit streets at midnight | Medium — wide track, but the visuals are distracting |

---

## 🔮 Upcoming Games

These are in the roadmap — not built yet, but coming:

| Game | Style | Status |
|:---:|:---|:---:|
| 🐍 Snake | Classic snake — on the same board, competing for food | 🗓️ Planned |
| 🧱 Breakout | Two paddles, one shared board, racing to clear more bricks | 🗓️ Planned |

---

**Next:** [Phone Controller →](Phone-Controller)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
