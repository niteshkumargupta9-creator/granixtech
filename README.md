# Granix Tech Solutions — Official Website (v4)

**Granix Tech Solutions Private Limited**
Rake Specialist · NHAI-Grade Supplier · Bulk Logistics by Road & Rail
CIN: U46632UP2026PTC242268

---

## What's inside

A single-file static website built for GitHub + Cloudflare Pages deployment.

- `index.html` — the entire website (HTML + CSS + JS in one file)
- `assets/img/` — high-resolution photos
- `README.md` — this file

### v4 changes

- **Hero photo opacity reduced** — the gradient overlay is lighter so the background photo (truck dispatching aggregate, dust cloud) is now clearly visible
- **Hero text alignment fixed** — eyebrow tagline changed to "Rake Specialist · NHAI-Grade Supplier" so it no longer duplicates the logo's "GRANIX TECH SOLUTIONS PVT. LTD."
- **CTA buttons no longer clipped** — hero content padding adjusted so "Enquire Now" / "Our Capabilities" sit above the stats bar
- **Logo cleaned up** — removed the awkward gold square accent on the "GX" mark
- **Photo identification card resized** — smaller and less intrusive in the bottom-right corner
- **All low-res photos replaced** with the high-resolution photos you provided
- **NEW: CC Patel Minerals LLP Crusher Plant section** added between Materials and Fleet — covers the partner crusher facility with:
  - Wide banner photo of the Metso-equipped plant
  - Strategic partnership intro + credentials grid (Equipment, Capacity, Grades, Certification)
  - 3-up feature cards (Metso-Grade Crushing · Multi-Grade Screening · Inventory at Scale)
  - "Produced grades" output chip strip showing all material grades
  - 4-photo detail strip of plant exterior, conveyor, sample, machinery

### Sections (in order)

1. About Granix
2. Capabilities (Railway Rake · Material Supply · Bulk Logistics · NHAI/Flyash)
3. By the Numbers (photo-bg KPI strip)
4. Materials Portfolio
5. **Partner Crusher Plant — CC Patel Minerals LLP** ← NEW
6. Fleet & Logistics
7. Operations Gallery
8. Our Journey (timeline 2017→2026)
9. Clients
10. Board of Directors
11. Differentiators (Why Granix)
12. Contact

**Typography:** Fraunces (serif headlines) + Barlow Condensed (industrial labels) + Inter (body) + JetBrains Mono (technical codes).

**Fully responsive** — tested at 390px mobile, 900px tablet, 1440px desktop.

---

## Deployment — GitHub + Cloudflare Pages (5 minutes, free)

### Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click **New repository**
3. Name it: `granix-website` (or anything)
4. Set it to **Public** (free Cloudflare Pages requires this)
5. Click **Create repository**

### Step 2 — Upload Files to GitHub

**Drag & Drop (easiest):**
1. Open your repo → Click **Add file → Upload files**
2. Drag the contents of this folder (not the folder itself):
   - `index.html`
   - `assets/` folder
3. Click **Commit changes**

**Or via Git CLI:**
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/granix-website.git
git push -u origin main
```

### Step 3 — Deploy on Cloudflare Pages

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) and sign in (free account)
2. **Workers & Pages → Create application → Pages → Connect to Git**
3. Connect GitHub, select your repo
4. **Build settings:**
   - Framework preset: **None**
   - Build command: *(blank)*
   - Output directory: `/` *(or blank)*
5. **Save and Deploy**

You'll get a free URL: `https://granix-website.pages.dev`

### Step 4 — Add Custom Domain

After buying a domain (e.g., `granixtech.in`):

1. Cloudflare Pages → your project → **Custom domains**
2. **Set up a custom domain** → enter domain
3. Follow DNS instructions

**Domain suggestions:** `granixtech.in`, `granixindia.com`, `granixsupplier.in`, `granix.co.in`

---

## Future Updates

Edit `index.html` or swap images in `assets/img/`, then push to GitHub — Cloudflare auto-redeploys in ~1 minute.

---

## Tips

**Change the hero banner photo?**
Edit the line `<img src="assets/img/ops-truck-dust.jpg" ...>` in the hero section (~line 1820). Best alternatives in your assets:
- `ops-train-wagons.jpg` — Indian Railway wagons on track
- `ops-rake-loading.jpg` — excavator loading ballast into rake
- `ops-yard.jpg` — railway yard with material stockpiles
- `ops-tipper-sunset.jpg` — golden hour truck shot

**Change phone / email / address?**
Search `index.html` for `granixtech@gmail.com` or `94158 13487`.

**Add a logo image?**
Replace `<div class="logo-mark">GX</div>` in the nav with `<img src="assets/img/logo.png" />`.

**Enable Google Analytics / contact form?**
Add GA snippet before `</head>`. For forms: Formspree or Web3Forms work with zero backend.

---

*Built from Granix Tech Solutions Company Profile — June 2026 (v4)*
