# Sahar's Tiramisu — Order Landing Page

Landing page for ordering homemade Tiramisu. Designed for Instagram link-in-bio.

**Live demo:** Deploy to GitHub Pages (see below)

---

## Features

- **Menu from JSON** — Flavors, quantities, delivery options in `menu-data.json`
- **Order form** — Name, phone, flavor, quantity, date, time, delivery/pickup
- **Multiple submission options:**
  - **Email** — Formspree sends orders to Sahar's inbox
  - **WhatsApp** — Pre-filled message opens in WhatsApp
  - **Fallback** — If Formspree not set up, opens mailto: with order details
- **Newsletter** — Optional signup for updates
- **Contact section** — Email + phone + Instagram
- **Responsive** — Mobile-first for Instagram traffic

---

## Project Structure

```
Sahar_Tiramisu/
├── index.html        # Main landing page
├── config.js         # Contact info, Formspree IDs (edit before deploy)
├── menu-data.json    # Product options (flavors, quantities, delivery)
├── assets/
│   ├── tiramisu.jpg  # Hero product photo
│   └── design-reference.jpg
└── README.md
```

---

## Setup Before Going Live

### 1. Formspree (email orders)

1. Go to [formspree.io](https://formspree.io) → Sign up (free)
2. Create a new form → "Tiramisu Orders"
3. Copy the form ID from the URL: `https://formspree.io/f/xyzabc` → `xyzabc`
4. Edit `config.js` and set:
   - `formspreeOrderId: "xyzabc"`
   - `formspreeNewsletterId: "xyzabc"` (or create a second form for newsletter)

### 2. config.js

Edit `config.js` with:

- `email` — Sahar's email
- `phone` — For WhatsApp link (digits only, e.g. `972525236501`)
- `phoneDisplay` — How to show (e.g. `+972 52-523-6501`)
- `instagram` — Handle without @ (e.g. `sahar_tiramisu`)

---

## Deploy to GitHub Pages

### Option A: Create repo on GitHub, then push

1. On GitHub: **New repository** → name it `sahar-tiramisu` (or similar)

2. Run:

```bash
cd /Users/eylonb/Sahar_Tiramisu
git remote add origin https://github.com/YOUR_USERNAME/sahar-tiramisu.git
git branch -M main
git push -u origin main
```

3. In the repo: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/(root)`
   - Save

4. Page will be at: `https://YOUR_USERNAME.github.io/sahar-tiramisu/`

Use that URL in Sahar's Instagram bio.

### Option B: GitHub CLI

```bash
cd /Users/eylonb/Sahar_Tiramisu
gh repo create sahar-tiramisu --public --source=. --push
# Then enable Pages in Settings
```

---

## Local Preview

```bash
cd /Users/eylonb/Sahar_Tiramisu
npx serve .
```

Open `http://localhost:3000`

---

## Menu Data (menu-data.json)

Edit `menu-data.json` to change:

- **flavors** — Add/remove (e.g. Regular, Matcha)
- **quantities** — Portion options
- **delivery** — Pickup vs delivery, price, area

---

## Product Info (current)

| Item | Details |
|------|---------|
| Size | 0.5 kg |
| Flavors | Regular, Matcha |
| Delivery | TLV only, 15₪ |
| Contact | 123eylon123@gmail.com, +972 52-523-6501 |
