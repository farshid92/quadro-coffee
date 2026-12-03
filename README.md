# Quadro Coffee website

Bilingual website for Quadro Coffee, a café in Köşklüçiftlik, Lefkoşa (Nicosia). Turkish at `/`, English at `/en/`.

| Page | Turkish | English |
|---|---|---|
| Home (one page with all sections) | `/` | `/en/` |
| Full menu (searchable, easy to share) | `/menu/` | `/en/menu/` |

On desktop the site is a set of full-screen panels in flat brand colours that you step through with a curved wipe, opening with a "diamond window" intro based on the logo; a soft glow follows the mouse. Phones, tablets and visitors who prefer reduced motion get a normal scrolling page, where each section fades from top to bottom.

The home page has the whole menu in one section: visitors pick a category tab (hot coffees, cold drinks, shakes…) and only that category shows, sized to fit one screen on desktop. The separate menu page lists everything with a search box. The Google map in the contact section loads by itself when the visitor gets near it, never on the first screen.

**Built with** [Astro](https://astro.build), TypeScript and [Tailwind CSS](https://tailwindcss.com). No paid dependencies and no tracking scripts.

## Getting started

Requires Node.js 22.23.4 or newer (Astro's minimum).

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # static site in dist/
npm run preview   # serve the built site locally
```

## Where things live

| What | Where |
|---|---|
| All visible text (Turkish / English) | `content/tr/site.json`, `content/en/site.json` |
| Phone, address, opening hours, links | `content/business.json` (read by `src/lib/business.ts`) |
| Menu items, prices and photo names (both pages read it) | `content/menu.json` |
| Evening programme (match screenings, live music) | `content/events.json` |
| Brand colours and fonts | `brand.json`, mirrored in `src/styles/global.css` |
| Photos | `src/assets/images/` (referenced by file name from the content files); drink photos in `menu/`, event photos in `events/` |
| Content editor for the owner | `public/admin/` (Sveltia CMS), set-up in `docs/cms-setup.md` |
| Page sections | `src/components/` (each section is a `Panel`; the menu section is `MenuPanel.astro`, the menu page `MenuPage.astro`) |
| Desktop panel navigation and curved wipe | `src/scripts/deck.ts` |
| Project brief and open items | `brief.md` |

Every text change has to be made in both language files.

### Content editor (for the owner)

The owner edits events, menu and prices, opening hours, contact details and the home page texts himself at **`/admin/`**, in Turkish, without touching code. Each save is a commit to this repository and Cloudflare rebuilds the site in about 1–2 minutes. The layout can't be changed from there. Set-up steps and the owner's short guide: [`docs/cms-setup.md`](docs/cms-setup.md).

To use the editor locally: run `npm run dev`, open `http://localhost:4321/admin/` in Chrome or Edge, choose **Yerel Repo ile Çalış** and pick the project folder. It edits the files on disk directly.

### Changing the menu by hand

Everything is in `content/menu.json`:

- **Price:** change `price` (numbers only, the ₺ is added automatically; two sizes are written `"50 / 80"`).
- **New item:** add `{ "name": "My Drink", "price": "250", "photo": "menu/my-drink.jpg" }` to its section, and put the photo (about 960px wide) in `src/assets/images/menu/`. Add `"tr": "…"` when the Turkish name differs.
- **Hide an item:** add `"hidden": true` (it stays in the file for later).

Both the home page menu and the menu page update from this one file.

## Deploying

The site runs on Cloudflare as a Worker with static assets (`wrangler.jsonc`: serves `dist/`, unknown addresses get the 404 page). The Worker is connected to this GitHub repository, so every push to `main`, including the owner's saves in the editor, builds (`npm run build`) and deploys automatically. Browser caching rules are in `public/_headers`. The build output is a plain static folder, so any static host would also work.

Build variables (set on the Worker under Settings → Build → Variables; for local builds copy `.env.example` to `.env`):

| Variable | What for |
|---|---|
| `PUBLIC_CF_ANALYTICS_TOKEN` | Cloudflare Web Analytics (free, cookie-free visitor numbers). Empty or missing: no analytics script on the site. |

Hand-over notes for the owner (Turkish), with accounts and contacts: [`HANDOFF.md`](HANDOFF.md).

## Status

Ready for launch; waiting for the domain (`quadrocoffee.com`). Menu, prices, opening hours and the match programme are real and checked with the owner. Some photos are AI-edited versions of real café photos and will be replaced over time. Open items are in `brief.md`.
