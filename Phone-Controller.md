<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=Phone%20Controller&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## How It Works

When you start a Mode 2 game, the laptop screen splits in half. Each half displays a QR code. When a player scans it, their phone opens a web page — and that web page is a game controller.

No app store. No Bluetooth. No pairing screens. Just a QR code.

---

## The QR Code

Each QR code encodes a URL that looks like this:

```
http://192.168.1.5:5173/controller/X7K92/1
```

It contains:
- The laptop's IP address on the local network
- The port the app is running on
- The Room ID (`X7K92`)
- Which player this controller is for (`1` or `2`)

When the phone opens that URL, it automatically connects to the right room as the right player. There's nothing to type or configure.

> **Why same WiFi?** The IP address in the QR code is a local network address — only reachable on the same WiFi. Once the server is deployed online, the QR code will point to a public URL and phones can connect from anywhere.

---

## The Controller Screen

The phone shows a full-screen gamepad with no navigation, no browser chrome — just controls.

### Car Race Controller

```
┌─────────────────────────────────────┐
│  P1                                 │
│                                     │
│  ┌──────┐  ┌────────────┐  ┌──────┐ │
│  │      │  │            │  │      │ │
│  │  ◀   │  │     ▲      │  │  ▶   │ │
│  │ LEFT │  │ ACCELERATE │  │RIGHT │ │
│  │      │  │            │  │      │ │
│  └──────┘  └────────────┘  └──────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │          🛑  BRAKE              │ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Pong Controller

```
┌──────────────────────┐
│                      │
│                      │
│       ▲  UP          │
│                      │
│                      │
│──────────────────────│
│                      │
│                      │
│       ▼  DOWN        │
│                      │
│                      │
└──────────────────────┘
```

---

## Haptic Feedback

Every time you press a button, your phone vibrates for **20 milliseconds** — just enough to feel like a physical button press without being annoying. This makes the controller feel tactile and real rather than like tapping glass.

This uses the Web Vibration API built into every modern mobile browser. No special setup needed.

---

## Input Sending

The controller sends your inputs to the server **60 times per second**. Every 16 milliseconds, it fires a message with the current state of all buttons — pressed or not pressed. The server instantly relays this to the game running on the laptop.

This means even on a decent WiFi connection, your input reaches the game in **20–50 milliseconds** — fast enough that it feels responsive for casual games like Pong and Car Race.

---

## Tips for Best Experience

🔋 **Keep your screen from sleeping** — most phones will lock after 30–60 seconds. Go to your phone's display settings and temporarily increase the screen timeout before you start.

📶 **Strong WiFi helps** — the closer your phone is to the WiFi router, the lower the input latency.

🤳 **Landscape vs Portrait** — the controller is designed for portrait mode (holding your phone normally upright).

🔇 **Mute notifications** — a notification buzzing on top of the haptic feedback can be confusing mid-game.

---

**Next:** [Architecture →](Architecture)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
