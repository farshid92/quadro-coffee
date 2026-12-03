# Quadro Coffee: brief

Accepted by the owner (a friend; first client). Live on Cloudflare at quadro-coffee.farshidcheraghchian.workers.dev; official launch once `quadrocoffee.com` is connected.

## Business (verified from public listings, 30 Oct 2026)
- **Name:** Quadro Coffee (listings say "3rd generation coffee shop", but per Farshid that is not the focus)
- **Offer (per Farshid, 30 Oct 2026):** hot and cold coffees, non-coffee drinks, wine, beer (not craft) and whisky. Desserts are not a focus; keep them off the site.
- **Address:** Memduh Asaf Sokak No 15/C, Köşklüçiftlik, Lefkoşa 1010 (Osmanpaşa Caddesi side). Neighbourhood per Farshid; listings said Dereboyu.
- **Phone:** +90 548 889 73 21
- **Hours:** set in the content editor (`content/business.json`). Google listed Mon, Tue, Thu 07:30–23:00 · Wed, Fri, Sat 07:30–23:30 · Sun 09:00–23:00; changed on 25 Nov 2026 to Mon–Sat 08:00–23:00 · Sun 09:00–23:00 (confirmed by Farshid, 27 Nov 2026)
- **Google:** 4.7★ from 37 reviews; no website; listing shows "Own this business?" (likely unclaimed)
- **Instagram:** @quadrocyprus, verified, ~1,590 followers. Highlights: live music, gelato, Dubai cake, cakes, Dubai cheesecake
- **Facebook:** "Quadro Coffee", ~250 followers
- **Service:** dine-in and takeaway, no delivery (per Google). Terrace. Cards and contactless accepted.
- **Audience:** university students (CIU discount), groups, locals; football match nights; live music
- **Student discount (permanent, per Farshid, 20 Nov 2026):** 10% for students showing a student card. The site shows Americano, Iced Americano, Latte and Iced Latte as the discounted coffees (confirm whether it is these or everything)

## Goal of the site
Visitors from Instagram and Google on their phone should quickly see: what's special, the menu with prices, where it is, when it's open, and how to contact (WhatsApp/phone/directions).

## Design direction (approved v3)
Light, warm layout inspired by a coffee-shop landing page reference: full-width photo hero, beige category strip, product cards, promo band, evening events, reviews, visit section, dark footer. Colours and type in `brand.json`.

## Sitemap
Turkish at `/`, English at `/en/`. Home page sections: Hero · Menu (category tabs) · Student discount · Evenings · Reviews · Visit · Footer. Full menu page at `/menu/` and `/en/menu/`. Content editor for the owner at `/admin/` (see `docs/cms-setup.md`).

## Open items (TODO)

Confirmed by Farshid (27 Nov 2026): menu prices, photos, opening hours. The evening programme has the real Turkish big-club matches up to 29 Dec 2026; live music shows a "coming soon" poster until the owner adds a night.

Before launch:
- [ ] Domain: buy `quadrocoffee.com` (Cloudflare Registrar), connect it to the `quadro-coffee` Worker (Custom domains), redirect `www` to the plain domain, then set `site` in `astro.config.mjs` and the OAuth app's homepage URL
- [ ] Web Analytics: add the site in Cloudflare Web Analytics and set its token as the build variable `PUBLIC_CF_ANALYTICS_TOKEN` on the Worker (see `README.md`). After the domain is connected, check the domain's Web Analytics is not also auto-injecting a second beacon
- [ ] Owner's OK: the 3 Google reviews shown (Johannes M., Vahid M., Melin, picked 4 Nov 2026), and update the rating and count (4.7 from 37, 4 Nov 2026) in `content/*/site.json`
- [ ] Confirm with the owner: WhatsApp number (assumed same as the phone), which coffees the student discount covers
- [ ] Native check of the Turkish copy (owner or a Turkish speaker), including the review translations
- [ ] Owner's GitHub account and repository access (step 6 in `docs/cms-setup.md`)
- [ ] Fill in Farshid's contact line in `HANDOFF.md`

After launch:
- [ ] Owner adds January matches in the editor (the list ends 29 Dec 2026)
- [ ] Claim the Google Business Profile ("Own this business?") and add the website link
- [ ] Real photos: the hero is an AI-edited version of a real terrace photo; the drink photos are AI-composed from the café's cups. Replace with real photos over time
- [ ] Logo as SVG or high-res file (current source: `src/assets/brand/quadro-logo-original.png`, 1254 px)
