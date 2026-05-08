# Madhurya Dhaam — ISKCON Vasant Kunj

Website for Madhurya Dhaam, an ISKCON-affiliated spiritual centre at Sector E-2, Vasant Kunj, New Delhi.

## Folder Structure

```
madhurya-dhaam/
├── index.html              ← Main site (single file)
├── vercel.json             ← Vercel config (caching + security headers)
├── assets/
│   ├── audio/
│   │   └── Radha_Madhav_01.mp3   ← ADD YOUR MP3 HERE
│   └── images/
│       ├── og-image.jpg          ← 1200×630 social share image (add later)
│       ├── favicon.ico           ← Optional (favicon is inline SVG)
│       └── logo.png              ← Optional branding asset
└── README.md
```

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Go to vercel.com → New Project → Import repo
3. Vercel auto-detects `index.html` — zero config needed
4. Hit Deploy

## Before Going Live (checklist)

- [ ] Add `Radha_Madhav_01.mp3` to `assets/audio/`
- [ ] Replace placeholder phone/email in `index.html`
- [ ] Replace WhatsApp number in the `wa.me` link
- [ ] Wire contact form (Formspree or EmailJS)
- [ ] Add Razorpay / UPI donate button
- [ ] Add Google Analytics 4 tag
- [ ] Add `og-image.jpg` (1200×630) to `assets/images/`
- [ ] Update Janmashtami date constant in JS when exact Panchang date confirmed
- [ ] Update social media links (Facebook, Instagram, YouTube etc.)
- [ ] Update Google Maps directions link in footer

## Jaya Sri Krishna 🙏
