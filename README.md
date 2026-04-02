# Ask the Sommelier — Deployment Guide

A conversational wine recommendation chatbot powered by Master Sommelier
Alexander LaPratt's knowledge base and Claude AI.

---

## What's in this folder

```
index.html      ← the entire front-end (one file)
api/chat.js     ← serverless function that calls Anthropic (keeps API key secret)
vercel.json     ← Vercel configuration
README.md       ← this file
```

---

## Deploy to Vercel in 5 steps

### Step 1 — Get your Anthropic API key
1. Go to https://console.anthropic.com
2. Sign up or log in
3. Click **API Keys** in the left sidebar
4. Click **Create Key** — copy it somewhere safe
5. Add $5 credit (Settings → Billing) — enough for hundreds of conversations

### Step 2 — Create a free Vercel account
1. Go to https://vercel.com
2. Sign up with GitHub, Google, or email (free, no credit card)

### Step 3 — Upload your project
**Option A — Drag and drop (easiest):**
1. Go to https://vercel.com/new
2. Click **"Deploy with drag and drop"** at the bottom
3. Drag this entire folder onto the page
4. Click Deploy

**Option B — Via GitHub (best for updates):**
1. Create a new repo at https://github.com/new
2. Upload these files to it
3. Go to https://vercel.com/new
4. Import your GitHub repo
5. Click Deploy

### Step 4 — Add your API key
1. After deploy, go to your project in Vercel dashboard
2. Click **Settings** → **Environment Variables**
3. Click **Add**
   - Name: `ANTHROPIC_API_KEY`
   - Value: paste your key from Step 1
   - Environment: check Production, Preview, Development
4. Click **Save**

### Step 5 — Redeploy to apply the key
1. Go to **Deployments** tab
2. Click the three dots on your latest deployment
3. Click **Redeploy**
4. Wait ~30 seconds — done

Your URL will be something like `ask-the-sommelier.vercel.app`

---

## Share it

Text or email the URL to anyone. It works on mobile and desktop.
No login required for guests.

---

## Customize the URL

In Vercel dashboard → Settings → Domains:
- You can set a custom subdomain like `sommelier.yourdomain.com`
- Or add a domain you own

---

## To add more wine knowledge

Edit `api/chat.js` — find the `SYSTEM_PROMPT` constant.
Paste in new regional knowledge following the same format.
Push the change to GitHub (or re-upload) and Vercel redeploys automatically.

---

## Costs

- Vercel: **free** (Hobby plan handles hundreds of users easily)
- Anthropic: ~$0.003 per conversation (Claude Sonnet 3.5). $5 credit = ~1,600 conversations.

---

Built by Alexander LaPratt, MS
