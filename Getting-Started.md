<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=Getting%20Started&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## Before You Begin

You need two things installed on your computer:

- **Node.js** version 18 or higher → [nodejs.org](https://nodejs.org)
- **Git** → [git-scm.com](https://git-scm.com)

Check if you have them:

```bash
node --version    # should say v18 or higher
git --version     # any version is fine
```

---

## Step 1 — Get the Code

```bash
git clone https://github.com/anuragjain-afk/playmates.git
cd playmates
```

---

## Step 2 — Start the Server

The server handles all real-time connections between players.

```bash
cd server
npm install
npm run dev
```

> ✅ You'll see: `🎮 Playmates server running on http://localhost:3001`

Keep this terminal window open.

---

## Step 3 — Start the Client

Open a **second** terminal window:

```bash
cd client
npm install
npm run dev
```

> ✅ You'll see: `Local: http://localhost:5173`

---

## Step 4 — Play

Open your browser and go to:

```
http://localhost:5173
```

You should see the Playmates home screen. Pick a game, pick a mode, and play. 🎉

---

## Playing with a Friend (Mode 1)

For Mode 1 (Two Devices), your friend needs to access the app too. During local development, you have two options:

**Option A — Same WiFi network**

Find your local IP address:
- Windows: run `ipconfig` in terminal, look for IPv4
- Mac/Linux: run `ifconfig` or `ip addr`

Share your IP with your friend: `http://192.168.x.x:5173`

**Option B — Different networks (using ngrok)**

```bash
# Install ngrok at ngrok.com, then:
ngrok http 5173
```

Share the ngrok URL (e.g. `https://abc123.ngrok.io`) with your friend. They open it in their browser — done.

---

## Playing with Phones (Mode 2)

> ⚠️ Phones must be on the **same WiFi network** as your laptop for local development.

1. Start the app on your laptop
2. Select a game → Split Screen → Create Room
3. Two QR codes appear
4. Each player scans with their phone
5. Game starts when both phones connect

For phones on a different network, see [Deployment](Deployment) or use ngrok above.

---

## Folder Structure at a Glance

```
playmates/
├── server/    ← run this first
└── client/    ← run this second
```

Both need their own `npm install`. Both need to be running at the same time.

---

## Troubleshooting

**"Cannot connect to server"**
→ Make sure the server is running in its own terminal on port 3001.

**"Blank white screen"**
→ Check the browser console (F12) for errors. Usually a missing `npm install`.

**"Phone can't connect via QR code"**
→ Phone and laptop must be on the same WiFi. See ngrok option above for different networks.

**Port already in use**
→ Something else is using port 3001 or 5173. Kill the other process or change the port in `server/index.js` and `client/vite.config.js`.

---

**Next:** [How to Play →](How-to-Play)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
