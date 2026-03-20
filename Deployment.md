<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=140&section=header&text=Deployment&fontSize=46&fontColor=ffffff&fontAlignY=42&animation=fadeIn" width="100%"/>

</div>

← [Back to Home](Home)

---

## Why Deploy?

Right now, Playmates runs on `localhost`. That means:

- Mode 1 only works if both players are on the same network (or using ngrok)
- Mode 2 QR codes only work if phones are on the same WiFi as the laptop

Once deployed, **anyone in the world** can play — just by visiting a URL. Phones in Mode 2 work from anywhere, not just the same WiFi.

---

## The Plan

You need to deploy two things separately:

| | What | Where | Cost |
|:---:|:---|:---|:---|
| 🖥️ | Server (Node.js + Socket.io) | Railway | Free tier available |
| 🎨 | Client (React + Vite) | Vercel | Free |

---

## Deploy the Server to Railway

Railway is perfect for the Playmates server because it supports WebSockets out of the box.

**1. Go to [railway.app](https://railway.app) and sign up**

**2. Create a new project**
- Click **New Project**
- Choose **Deploy from GitHub repo**
- Select your `playmates` repository

**3. Configure the deployment**
- Set the **Root Directory** to `server`
- Railway will auto-detect it's a Node.js app

**4. Set environment variables** (optional)
- Railway sets `PORT` automatically — you don't need to change anything

**5. Deploy**
- Click Deploy. Railway builds and runs your server.
- You'll get a URL like: `https://playmates-server.up.railway.app`

**Save that URL** — you'll need it in the next step.

---

## Deploy the Client to Vercel

**1. Go to [vercel.com](https://vercel.com) and sign up**

**2. Import your GitHub repo**
- Click **Add New Project**
- Select your `playmates` repository
- Set the **Root Directory** to `client`

**3. Add environment variable**
- Under **Environment Variables**, add:
  - Name: `VITE_SERVER_URL`
  - Value: `https://playmates-server.up.railway.app` (your Railway URL from above)

**4. Deploy**
- Click Deploy. Vercel builds your React app.
- You'll get a URL like: `https://playmates.vercel.app`

---

## Update the Socket Config

In `client/src/socket.js`, make sure it reads the environment variable:

```js
const SERVER_URL = import.meta.env.VITE_SERVER_URL || 'http://localhost:3001';
```

If this line is already there, you're good. If `socket.js` has the URL hardcoded, update it to this and push the change.

---

## After Deployment

Visit your Vercel URL. Everything should work exactly like local — except now:

✅ Anyone can visit the URL and play  
✅ Mode 2 QR codes work from any network  
✅ No need for ngrok  
✅ Friends across the country can play Mode 1 using the public URL  

---

## Automatic Deploys

Once connected to GitHub, both Railway and Vercel will **automatically redeploy** every time you push to your main branch. So every future update you make goes live automatically.

---

## Custom Domain (Optional)

Both Railway and Vercel let you connect a custom domain for free.

1. Buy a domain from Namecheap, GoDaddy, or similar (~$10/year)
2. In Vercel: Settings → Domains → Add your domain
3. In your domain registrar: add the DNS records Vercel shows you
4. Done — your game is live at `playmates.gg` or whatever you picked

---

## Troubleshooting Deployment

**"Cannot connect to server" on the live site**  
→ Check that `VITE_SERVER_URL` is set correctly in Vercel environment variables. Make sure it matches your Railway URL exactly (no trailing slash).

**QR codes point to localhost**  
→ The QR code URL is built from `window.location.origin` in the client code. Make sure you're visiting the Vercel URL, not localhost.

**Railway app sleeping**  
→ Free tier Railway apps sleep after inactivity. The first person to connect each day may experience a 5–10 second cold start. Upgrading to a paid plan ($5/month) keeps it awake.

**WebSocket connection refused**  
→ Railway supports WebSockets by default. If you're using a different host, make sure WebSocket connections are enabled — some platforms (like basic Heroku dynos) don't support them.

---

**Next:** [FAQ →](FAQ)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&animation=fadeIn" width="100%"/>
</div>
