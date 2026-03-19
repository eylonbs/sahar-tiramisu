# VENETO — Artisanal Tiramisu, Home Made

Landing page for ordering homemade Tiramisu. Orders go directly to WhatsApp.

---

## Features

- **Light theme** — Cream, light brown, yellowish with burgundy accents
- **VENETO** — Large bold burgundy branding
- **Order form** — Name, phone, flavor, quantity (+/−), date, time, delivery/pickup
- **WhatsApp only** — All orders sent via WhatsApp (no Formspree needed)
- **Address only for delivery** — Required only when delivery is selected
- **Quantity +/−** — Choose 1–20 portions with buttons
- **Over 6 tiramisu** — Shows direct contact message with WhatsApp link
- **Bit payment** — Optional link (set `bitPaymentUrl` in config.js)
- **Copyright** — © 2025 in footer
- **Accessibility** — Basic ARIA labels, semantic HTML, focus states

---

## Why WhatsApp Instead of Formspree?

**Formspree** sends form submissions to your email. **WhatsApp** opens a chat with a pre-filled message.

For a small business like Sahar's Tiramisu:
- **WhatsApp** — Orders go straight to Sahar's phone, he can reply instantly, no extra service
- **Formspree** — Adds email as middleman; useful if you want an email backup or don't use WhatsApp

Since all orders go to WhatsApp, Formspree is not needed.

---

## Copyright

**Do you need it?** Not legally required for a simple landing page, but it's good practice. It shows ownership and year. We've added `© 2025 VENETO · Sahar's Tiramisu` in the footer.

---

## Accessibility

For a landing page like this, basic accessibility helps:
- **Semantic HTML** — `<main>`, `<section>`, `<header>`, `<footer>`
- **Labels** — Form inputs have `<label>` and `aria-label` where needed
- **Focus** — Buttons and links are keyboard-focusable
- **Contrast** — Light background with dark text meets basic readability

A full accessibility overlay (e.g. UserWay, AccessiBe) is optional for a simple order page. If Sahar has customers who need screen readers or high contrast, we can add more.

---

## Config (config.js)

```js
email: "Saharh8@gmail.com",
phone: "+972504449508",
phoneDisplay: "+972 50-444-9508",
bitPhone: "+972504449508",      // For Bit payment (usually same as phone)
bitPhoneDisplay: "+972 50-444-9508",
instagram: "saharhoff",
priceRegular: 90,               // ₪ per 0.5kg classic
priceMatcha: 105,               // ₪ per 0.5kg matcha
deliveryFee: 15,                // ₪ for TLV delivery
```

---

## Deploy to GitHub Pages

1. Push to GitHub
2. **Settings → Pages** → Deploy from branch `main`, root
3. Live at `https://USERNAME.github.io/sahar-tiramisu/`
