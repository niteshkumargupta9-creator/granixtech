# Granix Tech Solutions — Official Website (v3)

**Granix Tech Solutions Private Limited**
Rake Specialist · NHAI-Grade Supplier · Bulk Logistics by Road & Rail
CIN: U46632UP2026PTC242268

---

## What's inside

A single-file static website built for GitHub + Cloudflare Pages deployment.

- `index.html` — the entire website (HTML + CSS + JS in one file)
- `assets/img/` — 27 photos extracted from the company profile PDF
- `README.md` — this file

### v3 design overview

**Full-bleed banner hero** with the iconic railway rake loading photo as the homepage background — exactly the style used by L&T, Adani, and other top construction/infrastructure websites.

- Big editorial photo banner covering the entire viewport
- Strong serif headline ("Material that builds India by road & rail")
- Eyebrow tagline + sub copy + chip tags + CTAs over the photo
- Slow Ken Burns zoom on the banner for cinematic feel
- Top-right corner: GPS coordinates (documentary signature)
- Bottom-right: photo identification card (rake loading credit)
- Left edge: vertical SCROLL indicator
- Bottom: full-width stats bar (15+ years · 25 fleet · 100+ partners · 12+ EPC clients)

Below the hero:
- Scrolling client marquee
- Editorial about section with offset photos + credentials grid
- 4 capability cards with real photos as backdrops (no clip-art icons)
- "By the Numbers" section with full-bleed photo background
- Materials portfolio with featured 65mm ballast product card + 12-item industrial catalog
- Fleet section with banner photo + stat cards + capability badges
- Operations gallery in editorial masonry layout (10 photos)
- Timeline (2017 → 2026)
- Featured client cards + 10-name grid
- Director cards with full bios
- 6 differentiator cards
- Contact section with reg details + CTA block
- Footer with site map

**Typography:** Fraunces (serif headlines) + Barlow Condensed (industrial labels) + Inter (body) + JetBrains Mono (technical codes).

**Fully responsive** — tested at 390px mobile, 900px tablet, 1440px desktop.

---

## Deployment — GitHub + Cloudflare Pages (5 minutes, free)

### Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **New repository**
3. Name it: `granix-website` (or anything you prefer)
4. Set it to **Public** (required for Cloudflare Pages free tier)
5. Click **Create repository**

### Step 2 — Upload Files to GitHub

**Option A — Drag & Drop (easiest):**
1. Open your new repository on GitHub
2. Click **Add file → Upload files**
3. Drag the entire contents of this folder (not the folder itself — its contents):
   - `index.html`
   - `assets/` folder (with all images inside)
4. Click **Commit changes**

**Option B — Git CLI:**
```bash
git init
git add .
git commit -m "Initial commit — Granix Tech Solutions website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/granix-website.git
git push -u origin main
```

> ⚠️ The folder structure must be exactly:
> ```
> index.html
> assets/
>   img/
>     director-rudresh.jpg
>     director-peeyush.jpg
>     ops-1.jpg
>     ... (all other images)
> ```

### Step 3 — Deploy on Cloudflare Pages (Free)

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) and sign in (free account)
2. Click **Workers & Pages** in the left sidebar
3. Click **Create application → Pages → Connect to Git**
4. Connect your GitHub account if not already connected
5. Select your `granix-website` repository
6. **Build settings:**
   - Framework preset: **None**
   - Build command: *(leave blank)*
   - Build output directory: `/` *(or leave blank)*
7. Click **Save and Deploy**

Cloudflare will deploy your site in ~1 minute and give you a free URL like:
`https://granix-website.pages.dev`

### Step 4 — Add Your Custom Domain

Once you've bought a domain (e.g., `granixtech.in`):

1. In Cloudflare Pages → your project → **Custom domains**
2. Click **Set up a custom domain**
3. Enter your domain name (e.g., `granixtech.in`)
4. Follow the DNS instructions:
   - Domain on Cloudflare: done automatically
   - Domain on GoDaddy/BigRock/Namecheap: add a `CNAME` record pointing to your `.pages.dev` URL

**Recommended domain names to check:**
- `granixtech.in`
- `granixindia.com`
- `granixsupplier.in`
- `granix.co.in`

---

## Future Updates

To update the website after the initial deployment:

1. Edit `index.html` (or add/replace images in `assets/img/`)
2. Upload to GitHub (drag-drop or git push)
3. Cloudflare Pages automatically re-deploys within ~1 minute

No manual deployment step needed after the initial setup.

---

## Tips for the founder

**Want to change the hero banner photo?**
The hero uses `assets/img/ops-1.jpg` (railway rake loading). To swap, either:
- Replace `ops-1.jpg` in the assets folder with a new photo of the same name, OR
- Edit line ~1815 in `index.html` and change `src="assets/img/ops-1.jpg"` to any other photo in the assets folder.

Best hero photo candidates from your existing assets:
- `ops-1.jpg` — railway rake loading (currently used, iconic)
- `ops-2.jpg` — sunset tipper dispatch (dramatic golden hour)
- `ops-3.jpg` — bulk aggregate dispatch
- `fleet-trucks.jpg` — 18/22-wheeler trucks

**Want to change phone / email / address?**
Search `index.html` for `granixtech@gmail.com` or `94158 13487` — they appear in the contact section and footer.

**Want to add a logo?**
Replace the `<div class="logo-mark">GX</div>` in the nav with `<img src="assets/img/logo.png" />`. Recommended logo size: 80×80px transparent PNG.

**Want to enable Google Analytics or contact form?**
Add the GA snippet just before `</head>`. For a contact form, services like Formspree or Web3Forms work with zero server setup.

---

*Website built from Granix Tech Solutions Company Profile — June 2026*
