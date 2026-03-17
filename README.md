# Sahar's Tiramisu — Order Landing Page

Landing page for ordering homemade Tiramisu. Designed for Instagram link-in-bio.

## Features

- **Order form**: Name, phone, flavor (Regular/Matcha), quantity, date, time, delivery or pickup
- **Delivery**: TLV only, 15₪
- **WhatsApp button**: Pre-fills order details and opens WhatsApp
- **Email form**: Formspree sends orders to Sahar's email
- **Newsletter signup**: Optional updates
- **Contact section**: Email + phone

## Setup (Before Going Live)

### 1. Formspree (for email delivery of orders)

1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a **new form** (e.g. "Tiramisu Orders")
3. Copy the form ID from the form URL: `https://formspree.io/f/XYZABC` → `XYZABC`
4. In `index.html`, replace `YOUR_FORM_ID` with your form ID in **both** places:
   - Order form: `action="https://formspree.io/f/YOUR_FORM_ID"`
   - Newsletter form: `action="https://formspree.io/f/YOUR_FORM_ID"` (or create a second form for newsletter)

### 2. Instagram (optional)

When Sahar has an Instagram handle, update the link in `index.html`:

```html
<a href="https://instagram.com/sahar_handle" ...>
```

Search for `id="instagram-link"` and update the `href`.

## Deploy to GitHub Pages

1. Create a new repo on GitHub (e.g. `sahar-tiramisu`)
2. Push this folder:

```bash
cd Sahar_Tiramisu
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sahar-tiramisu.git
git push -u origin main
```

3. In GitHub: **Settings → Pages → Source**: Deploy from branch `main`, folder `/ (root)`
4. Your page will be at: `https://YOUR_USERNAME.github.io/sahar-tiramisu/`

Use that URL as the link in Sahar's Instagram bio.

## Images

The `assets/` folder contains:
- `tiramisu.jpg` — hero product photo
- `design-reference.jpg` — design inspiration (Asparagus restaurant)

## Local Preview

Open `index.html` in a browser, or run:

```bash
npx serve .
```

Then visit `http://localhost:3000`.

## Product Info (current)

| Item | Details |
|------|---------|
| Size | 0.5 kg |
| Flavors | Regular, Matcha |
| Delivery | TLV only, 15₪ |
| Contact | 123eylon123@gmail.com, +972 52-523-6501 |
