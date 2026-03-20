<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=FAQ&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## General

**Do I need to create an account to play?**

No. Never. Playmates has no user accounts, no sign-up, no login. You open the URL and play.

---

**Is it free?**

Yes. Completely free. No subscriptions, no paywalls, no "premium" modes. Open and play, always.

---

**What devices does it work on?**

Any device with a modern web browser — Windows laptop, Mac, Chromebook, Linux. The phone controller works on any iPhone or Android phone with Safari or Chrome.

---

**Does it work offline?**

No. Playmates is real-time multiplayer — it needs a server connection for both players to communicate. It won't work without internet (or local network access to the server).

---

## Playing

**The game won't start — it's just showing "Connecting..."**

Make sure both the server (`/server`) and the client (`/client`) are running. The client won't work without the server. Check that the server is on port 3001 and the client is on port 5173.

---

**My friend can't join my room — it says the room doesn't exist**

Room codes expire when the host disconnects or the browser is closed. Ask the host to create a new room and share the new code. Also double-check the code is typed correctly — it's case-insensitive but must be exactly 5 letters.

---

**The game is laggy / inputs feel delayed**

For Mode 1 over the internet, 50–100ms latency is normal depending on the distance between players. For Mode 2 phone controllers, 20–50ms is normal on a good WiFi connection. If it feels worse than that, try moving closer to your WiFi router.

---

**My phone disconnected mid-game — can I reconnect?**

Not yet. When a controller disconnects, the game ends. Reconnection support is on the roadmap.

---

**Can more than 2 people play?**

Not currently — rooms support exactly 2 players. The architecture supports more, but the games themselves are built for 1v1. 3+ player modes are on the roadmap.

---

**Can I spectate a game?**

Not yet. Spectator mode is planned for a future update.

---

## Phone Controller

**The QR code scanner won't open**

On most phones, just open your camera app and point it at the code — it should auto-detect it. If that doesn't work, go to your phone's Settings and enable "Scan QR codes" in the camera options. Or use a QR scanner app as a backup.

---

**My phone shows the controller but it's not responding in the game**

Make sure your phone is on the **same WiFi network** as the laptop. The QR code points to a local IP address that only works on the same network. If you're on a deployed version, this restriction doesn't apply.

---

**The phone screen keeps turning off mid-game**

Go to your phone's Display settings and increase the screen timeout before you start playing. Some phones have a "Keep screen on" option you can enable temporarily.

---

**I don't feel the haptic feedback on my phone**

Haptic feedback requires your phone's vibration to be enabled and not silenced. Check that your phone isn't in Do Not Disturb mode and that vibration is turned on in settings.

---

## Development

**How do I add a new game?**

See the [Adding a Game](Adding-a-Game) page — it walks through the whole process. The short answer: create a file in `client/src/games/`, implement four functions, add it to the games list in `Home.jsx`. Done.

---

**Can I change the number of laps or points needed to win?**

Yes. Open `client/src/games/CarRace.js` and change the `LAPS_TO_WIN` constant at the top. For Pong, open `client/src/games/Pong.js` and change the score limit. Both are constants defined at the top of their files.

---

**I deployed it but the QR codes still show a localhost URL**

The QR code URL is built from `window.location.origin` on the client side — it automatically uses whatever domain the app is deployed to. If you're seeing `localhost`, you're probably accessing the app via `localhost:5173` instead of the deployed Vercel URL. Visit the Vercel URL and the QR codes will update automatically.

---

**Does the server store any data?**

No. The server holds room and player data **only in memory** while the room is active. When everyone disconnects, the room is destroyed and all data is gone. Nothing is written to disk, no database is used.

---

**What happens if the host closes their browser mid-game?**

The server detects the disconnection and sends a `player-disconnected` event to the guest. The game screen shows a disconnection message. The room is destroyed.

---

**Can I run the server and client on the same port?**

Not in development — they need separate ports (3001 for server, 5173 for client). In a production deployment, you could configure a reverse proxy like Nginx to serve both from the same domain, but Railway + Vercel handles this automatically for you.

---

<div align="center">

### Still have a question?

[Open an issue on GitHub](https://github.com/anuragjain-afk/playmates/issues) and we'll get back to you.

</div>

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
