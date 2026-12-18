# 19 Bull Gym: official website

[![Live website](https://img.shields.io/badge/Live-bullgym19.com-e11d2a?style=for-the-badge)](https://bullgym19.com)
[![GitHub Pages](https://img.shields.io/badge/Hosted-GitHub%20Pages-181717?style=for-the-badge&logo=github)](https://github.com/mahindra27/BullGym19)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **No excuses. Just iron.**
> A fast, mobile-first landing page for Bull Gym 19, an affordable neighbourhood gym in Taman Teratai Mewah, Kuala Lumpur.

---

## Gym details (keep these identical everywhere)

These details must match on the page, in the structured data (JSON-LD) and on the Google Business Profile.

| Item | Value |
| --- | --- |
| Name | Bull Gym 19 |
| Address | 23-2, Jalan 1/23f, Taman Teratai Mewah, 53000 Kuala Lumpur |
| Phone (calls) | 012-798 9032 · `tel:+60127989032` |
| WhatsApp | 012-798 9735 · `https://wa.me/60127989735` |
| Instagram | [@bullgym19](https://www.instagram.com/bullgym19/) |
| TikTok | [@bull.gym19](https://www.tiktok.com/@bull.gym19) |

The old WhatsApp number **012-798 9035 is retired**. Don't use it anywhere.

---

## Tech stack

- **HTML, CSS and vanilla JavaScript** in one `index.html`, with no build step and no npm packages
- **Fonts:** Anton (headings) and Inter (body) from Google Fonts, plus a subset of Material Symbols Rounded for icons
- **Hosting:** GitHub Pages from the `main` branch root, with a custom domain in `CNAME`
- **DNS:** Cloudflare

Keep the site static. Only add a framework or backend if a real feature needs one, such as online booking, payments or member logins.

---

## Project structure

```
BullGym19/
├── index.html                # The whole site: markup, CSS (in <style>) and JS (at the end of <body>)
├── 404.html                  # Branded "page not found" page (GitHub Pages serves it automatically)
├── logo.jpeg                 # Main logo (nav, footer)
├── robots.txt                # Allows crawling and points to the sitemap
├── sitemap.xml               # Update <lastmod> when content changes
├── CNAME                     # bullgym19.com
├── images/
│   ├── hero-gym.webp         # Hero background and video poster (frame from the gym tour)
│   ├── og-image.jpg          # 1200×630 share preview for WhatsApp, Facebook and X
│   ├── favicon-32.png        # Browser tab icon
│   ├── logo.png              # 180×180 Apple touch icon
│   ├── logo-192.png          # 192×192 icon
│   ├── logo-512.png          # 512×512 logo (used in structured data)
│   ├── logo.webp             # WebP copy of the logo
│   ├── strength-training.*   # Program cards: .jpeg fallback, .webp (960w) and -480.webp (phones)
│   ├── weight-loss.*
│   └── personal-training.*
└── videos/
    └── gym_video.mp4         # Gym tour, H.264/AAC, about 4.6 MB, fast-start for streaming
```

---

## Page sections

1. **Nav:** desktop links, click-to-call number (shown from 1100px wide), "Train now" button; on mobile, a full-screen menu
2. **Hero:** live open/closed badge (always in Malaysia time), headline, CTAs, key stats
3. **Why us:** value proposition and eight feature tiles
4. **Programs:** strength, weight loss, personal training (swipe carousel on mobile, three columns on desktop)
5. **Gym tour video:** loads only when the visitor taps play, and plays with sound
6. **Membership:** 1-month / 3-month toggle, four plans (swipe carousel on phones), registration fee, walk-in rates
7. **RM5 trial day:** WhatsApp booking
8. **Reviews:** rating and three member quotes
9. **Hours and FAQ:** today's row is highlighted automatically
10. **Contact:** address, phone, WhatsApp, join buttons, Google Map
11. **Footer**, a sticky Call/WhatsApp bar on mobile, and a floating WhatsApp button on desktop

---

## Design system

The tokens are CSS custom properties at the top of the `<style>` block in `index.html`:

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#0b0b0c` | Page background |
| `--surface` | `#17171a` | Cards |
| `--text` | `#f4f4f5` | Body text |
| `--muted` | `#a1a1aa` | Secondary text |
| `--red` | `#e11d2a` | Primary buttons, accents |
| `--red-bright` | `#ff3b47` | Highlights, hover, focus ring |
| `--wa` | `#25d366` | WhatsApp buttons |

- **Buttons:** `.btn` plus `.btn-primary` (red), `.btn-ghost` (outline), `.btn-wa` (WhatsApp green); `.btn-sm` and `.btn-block` change the size. Every button is at least 44px tall.
- **Icons:** `<span class="icon" aria-hidden="true">name</span>`. When you add a new icon name, also add it to the `icon_names=` list in the Material Symbols font URL in `<head>`, **in alphabetical order**, or it won't render.
- **Scroll animations:** add `class="reveal"` (with `d1` to `d4` for a stagger). People who prefer reduced motion get no animation.

---

## How to update content

Open `index.html` in any editor and search for the text you want to change.

| To change | Search for | Notes |
| --- | --- | --- |
| Membership prices | `data-m1=` | `data-m1` is the 1-month price, `data-m3` the 3-month price. Also update the visible `<span class="amt">`, both FAQ blocks (visible and JSON-LD) and `priceRange` in the JSON-LD |
| Walk-in rates | `Daily walk-in rates` | |
| Opening hours | `hours-row` | Also update `openingHoursSpecification` in the JSON-LD and the `updateStatus` function near the end of the file |
| Phone or WhatsApp | `60127989` | Every `tel:` and `wa.me` link, the JSON-LD `telephone`, `404.html` and this README |
| FAQ | `<details>` | Keep the FAQPage JSON-LD in `<head>` word-for-word in sync |
| Reviews | `class="review` | Only use real reviews, with the reviewer's permission |
| Hero photo | `hero-gym.webp` | Use a landscape WebP about 1600px wide and under 200 KB |

After changing content, update `<lastmod>` in `sitemap.xml`.

### Image guidelines

- Use **WebP**, sized to how big the image is shown (max 1600px wide for full-width images and 960px for cards), and give it a JPEG fallback inside `<picture>` where it matters.
- Always set `width` and `height` and descriptive `alt` text. Use `loading="lazy"` for anything below the first screen.
- Name files descriptively, for example `ladies-section.webp`, not `IMG_1234.webp`.

---

## Local development and deployment

```bash
git clone https://github.com/mahindra27/BullGym19.git
cd BullGym19
# Open index.html in a browser, or use the VS Code "Live Server" extension
```

To deploy, push to `main`. GitHub Pages rebuilds in about 1 to 2 minutes; you can watch progress under the repository's **Actions** tab.

### Before every push

- [ ] Check the page at about 360px (phone), 820px (tablet) and 1366px+ (desktop): nothing should scroll sideways
- [ ] Tap every WhatsApp and Call button and confirm the numbers are correct
- [ ] Check the browser console has no errors
- [ ] If structured data changed, validate it at https://validator.schema.org/ and https://search.google.com/test/rich-results
- [ ] If the share image or title changed, check the preview with https://developers.facebook.com/tools/debug/

### DNS (Cloudflare)

```
A     @    185.199.108.153
A     @    185.199.109.153
A     @    185.199.110.153
A     @    185.199.111.153
CNAME www  mahindra27.github.io
```

GitHub Pages: deploy from the `main` branch root, custom domain `bullgym19.com`, **Enforce HTTPS** on.

---

## SEO

- Unique title and meta description, canonical URL, Open Graph and X card tags with a 1200×630 share image
- `HealthClub` JSON-LD with address, geo coordinates, phone, hours, price range, logo and social profiles
- `FAQPage` JSON-LD that mirrors the visible FAQ
- `robots.txt`, `sitemap.xml` and a branded `404.html`
- One `<h1>`, then `<h2>` per section and `<h3>` per card

## Performance and accessibility

- The hero image is self-hosted WebP and preloaded with high priority (it's the largest thing on the first screen)
- Program images are served as WebP at the right size for each screen (`srcset`), and below-the-fold images are lazy-loaded
- The video doesn't download until the visitor presses play
- Hero parallax runs only on mouse/trackpad devices and stops when the visitor prefers reduced motion
- Visible focus rings, a mobile menu that keeps keyboard focus inside while open (`inert`), icons hidden from screen readers, and tap targets of 44px or more

---

## Still to do

These need information or assets from the gym, so they haven't been done yet:

- [ ] **Google Business Profile:** add its link (directions buttons and `hasMap` in the JSON-LD) and confirm the exact business name matches the site
- [ ] **Real photos:** a landscape hero photo and photos for the three program cards (the current cards are promo posters with text on them)
- [ ] **Reviews:** confirm the 4.8 / 120+ Google reviews figure and the three quotes are real and current
- [ ] **3-month prices:** confirm RM230 / RM200 / RM170 / RM170
- [ ] **Opening hours in Google:** the JSON-LD currently lists walk-in hours (Mon–Sat 9 AM, Sun 12 PM); confirm whether to publish member hours (6 AM) instead
- [ ] **Area keyword:** confirm the neighbourhood name people search for, so it can be added to the title and description
- [ ] **Cloudflare proxy:** consider turning it on for caching, compression and security headers (GitHub Pages can't set headers itself)
- [ ] Self-host the fonts and replace the icon font with inline SVGs (removes two render-blocking requests)

---

## Developer

**Mahindra Prasad**, Bull Gym member and freelance web developer

- GitHub: [@mahindra27](https://github.com/mahindra27)
- LinkedIn: [Mahindra Prasad](https://www.linkedin.com/in/mahindra-prasad-4b32b02ba)

## License

MIT. See [LICENSE](LICENSE).
