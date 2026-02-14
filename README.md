# technicianb.com

> *"I find purpose in being of use to others by things like tools and experiences, being of value to others and selfishly building a better world for myself and others."*

**Your creative workshop & gift factory** 🌲🛠️🎁

---

## Overview

A forest canopy-themed portfolio site showcasing web app tools and gift websites for friends and family.

**Live:** https://technicianb.com (coming soon)  
**Local preview:** http://localhost:4321

---

## Features

- 🎨 **Forest Canopy Theme** - Dark British racing green with pops of color
- 📱 **iOS-Inspired Design** - Rounded icon grid, smooth transitions
- 🍔 **Hamburger Navigation** - Clean, minimal menu
- ⚡️ **Lightning Fast** - Built with Astro (static site generation)
- 🌐 **Responsive** - Mobile-first, scales beautifully

---

## Structure

```
technicianb/
├── src/
│   ├── layouts/
│   │   └── Layout.astro         # Main layout with nav
│   ├── pages/
│   │   ├── index.astro          # Landing page (icon grid)
│   │   ├── about.astro          # Philosophy & story
│   │   ├── apps.astro           # Web app tools index
│   │   ├── gifts.astro          # Gift sites gallery
│   │   ├── apps/
│   │   │   └── diagram-downloader.astro
│   │   └── gifts/
│   │       ├── handykid.astro
│   │       └── shannon-treats.astro (coming soon)
│   └── styles/
│       └── global.css           # Forest theme colors
├── public/
│   └── favicon.svg              # Forest tree icon
└── DEPLOYMENT.md                # How to deploy
```

---

## Tech Stack

- **Framework:** [Astro](https://astro.build) 5.x
- **Styling:** [Tailwind CSS](https://tailwindcss.com) 4.x
- **Hosting:** Cloudflare Pages (free, fast, global CDN)
- **Domain:** technicianb.com (Cloudflare DNS)

---

## Local Development

### Prerequisites
- Node.js 18+ (you have v25.5.0 ✅)
- npm

### Setup

```bash
cd ~/workspace/technicianb
npm install
```

### Start Dev Server

```bash
npm run dev
```

Visit: http://localhost:4321

Hot reload enabled - changes appear instantly!

### Build for Production

```bash
npm run build
```

Output: `dist/` (ready to deploy)

---

## Customization

### Change Colors

Edit `src/styles/global.css`:

```css
/* Adjust British racing green shades */
--color-forest-dark: #001810;
--color-forest-base: #013220;
--color-forest-green: #004225;
```

### Add/Remove Icons

Edit `src/pages/index.astro` - look for the icon grid section.

### Update Philosophy

Edit `src/pages/about.astro` - your story and values.

---

## Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for full guide.

**Quick deploy:**

```bash
# 1. Push to GitHub
git add .
git commit -m "Ready to deploy"
git push

# 2. Connect Cloudflare Pages
# Visit Cloudflare dashboard → Pages → Create project
# Select repo → Astro preset → Deploy

# 3. Add custom domain
# Pages project → Custom domains → technicianb.com
```

Auto-deploys on every push! 🚀

---

## Linked Projects

### HandyKid 👷‍♂️
**Location:** `~/workspace/handykid`  
**Type:** Node.js Express app  
**Access:** http://192.168.0.101:8084 (local)

A neighborhood job board connecting homeowners with young helpers. Runs independently from the main site.

**Landing page:** https://technicianb.com/gifts/handykid

---

## Color Palette

### Base Colors
- `#001810` - Forest Dark (background)
- `#013220` - Forest Base (cards, borders)
- `#004225` - Forest Green (hover states)
- `#006837` - Moss (muted text)

### Accent Colors
- `#1e4d5a` - Sky Filtered (blue accent)
- `#2d6d7a` - Mist (lighter blue)

### Pops of Color
- `#ff6b9d` - Bloom Pink
- `#ff8c42` - Bloom Orange
- `#ffd166` - Bloom Yellow

---

## Roadmap

- [ ] Shannon's Sweet Treats page
- [ ] Diagram Downloader tool (functional)
- [ ] More web app utilities
- [ ] Blog/project updates section
- [ ] Dark mode toggle (optional)
- [ ] Analytics (Cloudflare Web Analytics)

---

## License

Built by Technician B. Use however you like! 🌲✨

---

**Questions?** Check the docs or ask Johnny5! 🤖
