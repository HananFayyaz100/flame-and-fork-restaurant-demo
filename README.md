# Flame & Fork — Restaurant, Pizza & Café (Demo Website)

A premium single-page demo website for a restaurant / pizza / café business, built by **Hanan Fayyaz** to show prospective clients what their own website could look like.

**Live demo:** deployed on Vercel (link shared with the client pitch)
**Portfolio:** https://hananyellowweb1.vercel.app

## Features

- Sticky glass navigation with mobile menu and live cart counter
- Hero with rating, open-now badge (time-aware), and Order Now / Deals CTAs
- Scrolling offers marquee
- Full menu (18 items) with working category filters: Pizza, Burgers, Pasta & More, Café & Drinks, Desserts, Deals
- PKR prices, old-price strikethrough, Bestseller / Spicy / Veg / Deal tags, star ratings
- Working cart drawer: quantity +/-, remove, subtotal, delivery fee (Rs 150, free over Rs 1,500) with free-delivery progress bar
- Checkout form (name, phone, address, cash/card on delivery) → order confirmation with generated order ID and a ready-to-send WhatsApp order message preview + copy button
- Deals section with a live countdown timer to midnight
- Why-us cards and animated stats counters
- Photo gallery, auto-rotating testimonials, FAQ accordion
- Book-a-table reservation form with instant confirmation message
- Location, opening hours and delivery-area info
- Fully responsive, scroll-reveal animations, SEO meta tags, accessible buttons/labels
- Cart persists in `localStorage`

## Tech

Plain HTML + CSS + vanilla JavaScript in a single `index.html`. No build step. Food photography via Unsplash CDN.

## How to customize for a real client

Everything lives in `index.html`:

1. **Brand name / logo** — search and replace `Flame & Fork`; change the 🔥 logo badge in the header/footer.
2. **Menu items, prices, tags** — edit the `MENU` array in the `<script>` section (name, category, price, old price, tag, rating, image, description).
3. **Deals** — edit the `DEALS` array (it points at menu item IDs).
4. **WhatsApp number** — the demo uses the placeholder `+92 300 0000000` and intentionally does **not** send anything. For a live client, replace the placeholder in the contact/footer sections and wire the checkout confirmation to `https://wa.me/<client-number>?text=<encoded order message>` using the generated message.
5. **Address, hours, phone, email** — update the contact card and footer.
6. **Colours** — change the CSS variables at the top of the `<style>` block (`--flame`, `--flame2`, `--ink`, `--cream`).
7. **Images** — swap the Unsplash photo IDs in the `MENU` array and gallery `<img>` tags with the client's own food photos.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Static site — deploy the folder as-is on Vercel, Netlify or GitHub Pages. No configuration needed.

---

Demo website by [Hanan Fayyaz](https://hananyellowweb1.vercel.app) — Full Stack / AI Application Developer.
