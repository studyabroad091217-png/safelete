# Safelete — Static Website

Smart safety awareness for youth sports. Built by Brian Cho.

## What's in this folder

```
safelete/
├── index.html      # Complete single-file site (HTML + CSS + JS inline)
├── vercel.json     # Vercel static deployment config
├── .gitignore
└── README.md
```

## Tech stack

- Pure HTML, CSS, JavaScript — no build step, no framework, no dependencies
- Google Fonts (Barlow Condensed + DM Sans) loaded via CDN
- All animations and interactions are inline — no external JS libraries
- Waitlist form: [Tally](https://tally.so/r/q4oP5g)

## Deploy on Vercel (recommended)

### Option A — Deploy via GitHub (recommended)

1. Create a new repository on [github.com](https://github.com/new)
   - Name it `safelete` (or anything you like)
   - Set it to **Public** or **Private** — both work with Vercel
   - Do **not** initialize with a README (you already have one)

2. Push this folder to GitHub:
   ```bash
   cd safelete
   git init
   git add .
   git commit -m "Initial Safelete site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/safelete.git
   git push -u origin main
   ```

3. Go to [vercel.com](https://vercel.com) and sign in (or sign up free)

4. Click **Add New → Project**

5. Import your GitHub repository

6. Vercel will auto-detect it as a static site. No build settings needed.
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: *(leave empty or set to `.`)*

7. Click **Deploy**. Your site will be live at `https://safelete.vercel.app` (or your custom domain).

---

### Option B — Deploy via Vercel CLI

```bash
npm i -g vercel
cd safelete
vercel
```

Follow the prompts. Choose **Static Site** when asked.

---

### Option C — Drag and drop (fastest, no GitHub needed)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the entire `safelete` folder onto the page
3. Done — live in under 60 seconds

---

## Custom domain

After deploying, go to your Vercel project → **Settings → Domains** and add your custom domain (e.g. `safelete.com`). Vercel handles SSL automatically.

## Update the waitlist URL

All four waitlist CTA buttons point to:
```
https://tally.so/r/q4oP5g
```

To change the form, find-and-replace that URL in `index.html`. It appears 4 times:
- Navbar "Join Waitlist"
- Mobile menu "Join Waitlist"
- Hero "Join the Waitlist"
- Final CTA section "Join Waitlist"

## Local preview

No server needed. Just open `index.html` in any browser.

---

*© 2025 Safelete · Created by Brian Cho*
