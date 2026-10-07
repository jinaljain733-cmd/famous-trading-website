# 🌶️ Famous Trading — B2B Food Products Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat&logo=netlify&logoColor=white)
![Custom Domain](https://img.shields.io/badge/Domain-famousfoodstockist.in-gold?style=flat)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=flat&logo=google&logoColor=white)
![SEO](https://img.shields.io/badge/SEO-Optimised-brightgreen?style=flat)
![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=flat)

> ⭐ **Client Project** — Real business, real domain, real deployment.

A fully responsive single-page B2B website built for **Famous Trading**, a Mumbai-based trader, stockist, distributor and wholesaler of spices, masalas, Birista (fried onions), dehydrated food products, dry fruits, papad, pasta, grains and pulses. Built with pure HTML, CSS and JavaScript — deployed on Netlify with a custom domain, production-grade security headers, full technical SEO, structured data, and WhatsApp-based lead capture (no cart, checkout or backend required).

---

## 🌐 Live Website

**[https://www.famousfoodstockist.in](https://www.famousfoodstockist.in)**

---

## 📸 Preview

![Famous Trading Banner](og-image.jpg)

---

## ✨ Features

- Auto-rotating distribution-partner hero slider (Sarang, Freshco, Royal Falooda, Greatest)
- 15 product category tiles covering 218 individual products — expandable panels with full product lists
- Sticky header + mobile hamburger nav
- Scroll-reveal animations on sections, tiles and images
- Birista (fried onions) feature section with circular visual
- FAQ accordion — 6 geo-targeted Q&As, matched word-for-word to `FAQPage` schema
- Business Hours accordion (collapsed by default)
- Two WhatsApp-based lead forms — main enquiry form + a session-gated, ~11s-delayed callback popup — both submit as pre-filled `wa.me` messages, no backend
- Light client-side phone-number format validation on both forms
- Honeypot spam trap on both forms (off-screen, not `display:none`, so it still fools bots without tripping accessibility scanners)
- Responsive `<picture>` images — WebP with JPEG fallback, 4 sizes per photo (480/768/1024/1600w)
- First hero slide loads `eager`/`fetchpriority="high"`; hero slides 2–7 load on demand (neighbours of the current slide are prepared after page load and on every slide change); every other image lazy-loads
- Custom 404 page
- Google Analytics 4 hook wired to real conversion events (form submit, WhatsApp click, phone click)
- Favicon set — ico, 16/32/48px, SVG, Apple touch icon, PWA icons
- Deployed on **Netlify** with custom domain `famousfoodstockist.in`
- Production security headers — HSTS, CSP, COOP, Permissions-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- Aggressive asset caching — WebP/JPEG/PNG cached for 1 year

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Single-page semantic structure, SEO meta tags, Open Graph, JSON-LD |
| CSS3 | Custom properties, Grid, Flexbox, `clamp()` fluid scaling, scroll-reveal |
| JavaScript (ES6+) | Sliders, category accordions, FAQ, forms, WhatsApp deep links, GA4 events |
| Google Fonts | Fraunces + Work Sans + JetBrains Mono |
| Netlify | Hosting, custom domain, headers, catch-all 404 redirect |
| `netlify.toml` | Header/cache config |

---

## 🧠 JavaScript Features

- Centralised `CATEGORIES` data array — single source of truth for all 15 categories / 218 products, driving tile badges, panel lists and product counts
- `IntersectionObserver` — scroll-reveal animations
- Generated per-product "bowl" icon visuals — seeded pseudo-random pattern per product name (`mulberry32` PRNG), no fetched photography needed for individual products
- `encodeURIComponent` — WhatsApp message URL encoding for both forms
- Real-time + on-submit form validation, including a phone-format regex check
- `sessionStorage`-gated callback popup (shows once per session, ~11s after load)
- `aria-expanded` / `aria-hidden` wiring on hamburger menu, FAQ accordion, category panels and hours accordion
- `prefers-reduced-motion` respected in 4 separate places
- GA4 `gtag` event tracking for phone clicks, WhatsApp clicks and form submissions

---

## 🔍 SEO & Performance

- `sitemap.xml` — single-URL sitemap (site is intentionally one page)
- `robots.txt` — allows all crawlers, points to sitemap
- Open Graph + Twitter Card meta tags — rich preview on WhatsApp & social shares
- `og-image.jpg` — custom OG image for link previews
- JSON-LD structured data: `Organization`, two `LocalBusiness` entities (Office + Godown, each with `geo` and `openingHoursSpecification`), `WebSite`, `FAQPage`
- All 218 product names rendered into static, crawlable HTML (not JS-only) inside each category panel
- Responsive `<picture>` images — WebP source + JPEG fallback, 480/768/1024/1600w
- Google Analytics 4 live (Measurement ID in `index.html`); the GA library loads after the page finishes loading or on first interaction, so it never competes with the hero/LCP images
- Google Search Console verification tag ready (commented, drop in your real token)
- Favicon set — all sizes including Apple touch icon and PWA icons

---

## 🔒 Security Headers (via Netlify)

```
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=31536000; includeSubDomains   (no preload, by choice)
Cross-Origin-Opener-Policy: same-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
Content-Security-Policy: see netlify.toml
```

The CSP allows this site plus Google Fonts and Google Analytics only. It keeps `'unsafe-inline'` for scripts and styles because the page uses inline `<script>`/`<style>` blocks. **If you add a new third-party script, font, map or embed, add its host to the CSP in `netlify.toml` or it will be blocked.** `netlify.toml`, `README.md` and `.gitignore` are blocked from being served publicly via redirect rules.

---

## 📁 Project Structure

```
famous-trading/
├── index.html                     # Entire single-page site (HTML/CSS/JS)
├── 404.html                       # Custom not-found page
├── robots.txt                     # Search crawler rules
├── sitemap.xml                    # SEO sitemap
├── site.webmanifest               # PWA manifest
├── netlify.toml                   # Netlify config — headers, cache, redirect
├── llms.txt                       # Plain-language business summary for AI crawlers

├── favicon.ico / favicon-16/32/48.png / favicon.svg
├── apple-touch-icon.png           # iOS home-screen icon
├── icon-192.png / icon-192-maskable.png / icon-512.png  # PWA icons
├── og-image.jpg                   # Open Graph social preview image
├── images/
│   ├── ft-mark.png                # "FT" roundel brand mark (400px, used in JSON-LD logo)
│   ├── ft-mark-76.webp            # Small WebP of the mark used in header/footer/404
│   ├── brand-marquee/             # Brand logo images (+ sm/ phone-sized versions)
│   └── brand/
│       ├── *.webp                 # Source photography
│       └── responsive/            # Generated WebP + JPEG variants (480/768/1024/1600w)
└── README.md
```

---

## 🚀 Deployment

Deployed on **Netlify** with a custom domain.

```
Live URL:  https://www.famousfoodstockist.in
Platform:  Netlify
Domain:    famousfoodstockist.in (custom)
Pages:     Single-page site — catch-all redirect to 404.html for any other path
```

**Before going live on the new domain**:

1. In Netlify → Domain management, add `www.famousfoodstockist.in` as the primary domain and `famousfoodstockist.in` as an alias (the apex → www redirect in `netlify.toml` only works once the alias exists). Wait for the HTTPS certificate.
2. In Google Search Console, add `https://www.famousfoodstockist.in/` as a new property, confirm the verification tag in `<head>` verifies it (replace the token if Google gives a new one), then submit `sitemap.xml`.
3. In GA4 (Admin → Data streams), update the stream's website URL to the new domain. The Measurement ID in `index.html` is unchanged.

---

## 📞 Business Details

**Famous Trading**
Trader · Stockist · Distributor · Wholesaler — Spices, Masalas, Birista & Dehydrated Foods
📍 Office: Shop G58, An Nasar Tower, Khara Tank Road, Bohri Mohalla, Mumbai – 400003
📍 Godown: Shop L13, APMC Masala Market, MAFCO Road, Sector 19, Vashi, Navi Mumbai
💬 WhatsApp: +91 70215 07599
🌐 [famousfoodstockist.in](https://www.famousfoodstockist.in)

---

## 👩‍💻 Built By

**Jinal Jain** — Frontend Developer & Technical SEO Specialist
🌐 [growoninternet.com](https://www.growoninternet.com/)

---

## 📄 License

© 2026 Famous Trading. All rights reserved.

> This is a **client project**. Code and design are proprietary and may not be reused, copied or redistributed without written permission.
