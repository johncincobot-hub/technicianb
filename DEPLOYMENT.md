# Deployment Guide - technicianb.com

## Architecture

**Two separate services:**

1. **Main Site** (technicianb.com) - Static Astro site
2. **HandyKid** - Node.js Express app (runs independently)

---

## 1. Deploy Main Site to Cloudflare Pages

### Setup

1. **Push to GitHub**
   ```bash
   cd ~/workspace/technicianb
   git init
   git add .
   git commit -m "Initial commit - technicianb.com"
   gh repo create technicianb --public --source=. --push
   ```

2. **Connect Cloudflare Pages**
   - Log in to Cloudflare Dashboard (johncincobot@gmail.com)
   - Go to **Pages** → **Create a project**
   - Connect GitHub account
   - Select `technicianb` repo
   - **Build settings:**
     - Framework: **Astro**
     - Build command: `npm run build`
     - Build output: `dist`
   - Click **Save and Deploy**

3. **Add Custom Domain**
   - In Cloudflare Pages project settings
   - **Custom domains** → **Set up a custom domain**
   - Enter: `technicianb.com`
   - Cloudflare will auto-configure DNS (your domain is already on Cloudflare)

4. **Done!** ✅
   - Main site live at: https://technicianb.com
   - Auto-deploys on every git push

---

## 2. Deploy HandyKid (Options)

### Option A: Keep Local (Private Neighborhood)

**Current setup - already working!**

- Runs on Mac mini at `http://192.168.0.101:8084`
- Only accessible on your local network
- Perfect for neighborhood use

**To keep running:**
```bash
cd ~/workspace/handykid
npm start

# Or run in background:
nohup npm start > handykid.log 2>&1 &
```

**Access:**
- Local: http://192.168.0.101:8084
- Share this URL with neighbors

### Option B: Deploy to Cloud (Public)

If you want HandyKid accessible from anywhere:

#### Railway.app (Easiest)

1. Sign up at https://railway.app (use johncincobot@gmail.com)
2. **New Project** → **Deploy from GitHub repo**
3. Select `handykid` (or create a separate repo for it)
4. Add environment variables:
   ```
   PORT=8084
   TWILIO_ACCOUNT_SID=your_sid
   TWILIO_AUTH_TOKEN=your_token
   TWILIO_FROM=your_twilio_phone
   EMAIL_USER=your_email
   EMAIL_PASS=your_app_password
   ```
5. Deploy!
6. Railway gives you a URL: `handykid.up.railway.app`

#### Add Subdomain

In Cloudflare DNS:
- **CNAME** record: `handykid` → `handykid.up.railway.app`
- Access at: `handykid.technicianb.com`

---

## 3. Deployment Workflow

### Main Site Updates

```bash
cd ~/workspace/technicianb
# Make changes...
git add .
git commit -m "Update landing page"
git push
# Auto-deploys to technicianb.com in ~1 min
```

### HandyKid Updates

**If running locally:**
```bash
cd ~/workspace/handykid
# Make changes...
# Restart the server
pkill -f "node.*handykid"
npm start
```

**If on Railway:**
```bash
cd ~/workspace/handykid
git add .
git commit -m "Update HandyKid"
git push
# Auto-deploys to Railway
```

---

## 4. DNS Configuration (Cloudflare)

Should look like this:

| Type  | Name      | Target                          | Notes                    |
|-------|-----------|--------------------------------|--------------------------|
| A     | @         | Cloudflare Pages IP            | Auto-configured by Pages |
| CNAME | www       | technicianb.com                | Redirect www to apex     |
| CNAME | handykid  | handykid.up.railway.app        | (Only if using Railway)  |

---

## 5. Future: More Apps/Sites

### Adding Web App Tools

1. Create page: `technicianb/src/pages/apps/my-tool.astro`
2. Add icon to landing page
3. Push to GitHub → Auto-deploys

### Adding Gift Sites

Two strategies:

**A. Static sites (like Shannon's Sweet Treats):**
- Add to `technicianb/src/pages/gifts/shannon-treats.astro`
- Deploy with main site

**B. Dynamic apps (like HandyKid):**
- Keep as separate service
- Deploy to Railway/Vercel/Fly.io
- Add subdomain CNAME
- Link from main site

---

## 6. Cost Estimate

**Current setup (all free):**
- Cloudflare Pages: Free (unlimited bandwidth)
- Cloudflare DNS: Free
- GitHub: Free (public repos)
- Railway.app: Free tier (500 hours/month, plenty for HandyKid)

**Total: $0/month** 🎉

---

## 7. Monitoring

### Check Main Site
- Visit https://technicianb.com
- Cloudflare Pages dashboard shows build logs

### Check HandyKid
- **Local:** Visit http://192.168.0.101:8084
- **Cloud:** Visit https://handykid.technicianb.com
- Check logs: `tail -f ~/workspace/handykid/handykid.log` (local)

---

## Quick Commands Reference

```bash
# Main site dev server
cd ~/workspace/technicianb && npm run dev

# HandyKid dev server
cd ~/workspace/handykid && npm start

# Deploy main site
cd ~/workspace/technicianb && git push

# Restart HandyKid (local)
pkill -f "node.*handykid" && cd ~/workspace/handykid && npm start

# View HandyKid logs
tail -f ~/workspace/handykid/handykid.log
```

---

**Need help?** Check Cloudflare Pages docs or Railway docs, or ask Johnny5! 🤖
