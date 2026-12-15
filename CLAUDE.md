# Mechi — House of Uniforms website

Static multi-page website for Mechi — House of Uniforms, a premium B2B uniform
manufacturer in Siliguri, West Bengal. Plain HTML + one shared stylesheet; no
build step. Live at https://mechihouse.com (Netlify; domain registered at Namecheap, Netlify DNS).

## Structure

- `index.html` — home (4-slide hero slider, sector cards, trust band, How It Works, branding, reach path)
- `about.html` (story + Why Mechi `#why-mechi` + reach), `what-we-make.html` ("All Uniforms"), `contact.html`
- Sector pages: `healthcare-uniforms.html`, `hospitality-uniforms.html`,
  `corporate-uniforms.html`, `school-uniforms.html` — all share one template
  (hero banner, categories, customisation grid, why Mechi / how it works, CTA).
  The placeholder "Design Showcase" tiles and the hospitality "Trusted By" logo placeholders were removed
  (Dec 2026, trust/scam feedback); re-add each only when it has real photos / approved client logos
- `insights.html` + `blog-choosing-scrub-fabric.html`
- `css/style.css` — all styling; `js/site.js` — mobile menu toggle (loaded on every page)
- `images/` — logo (`logo-header.png` / `logo-white-trim.png` are cropped versions used in header/footer),
  favicon, hero photos (`hero2-<sector>.jpg` + `-768/-1536.webp` via srcset; used on home and sector pages),
  `og-image.jpg` (link-preview card), `founder-megha*.jpg/.webp` (real photo, About page; EXIF stripped),
  product photos. Sanchit's photo is pending — add a second `.founder-card` and drop the `one` class
  on `.founder-portraits` in about.html
- `videos/` — `craft-*.mp4` (muted 720×540 H.264 loops; stabilised, colour-graded, 0.8× speed, cream fades; cropped to hands/fabric, no faces or workshop
  identifiers) + `.jpg` posters; played only on screen by `js/site.js`. Removed from the home page at the
  founders' request (Nov 2026); files, CSS (`.craft-grid`) and JS kept for when videos return.

Header nav and footer are duplicated in every page: change them in all pages together.
Menu (founder-approved): Home · Uniforms ▾ (4 sector pages + All Uniforms) · About · Contact.
Insights is linked from the footer "Company" column only, until there are 4–6 articles.
WhatsApp links carry a per-page prefilled message (`?text=`); keep that when adding new links.
Hero photos are text-free; the home headline is HTML (`.hb-caption`) over a soft left fade (stacked above
the photo on mobile). Keep people on the right two-thirds of any replacement photo.
Canonical links use `https://mechihouse.com/<page>.html`.

## Hosting

- Netlify, deploys automatically from `main` (site glowing-tarsier-e85368). Work on a branch, show the
  preview, merge to `main` only after founder approval — merging publishes. `netlify.toml` copies only public files (`*.html`, `robots.txt`, `sitemap.xml`,
  `css/`, `js/`, `images/`, `videos/`) into `dist/` and publishes that — CLAUDE.md and other internal files
  are never deployed. Add any new public top-level file to that copy command.
- `orders.html` + `order-desk.webmanifest` + `images/*order-desk*` icons: hidden team-only launcher for the
  Order Desk (Apps Script web app). Not linked, not in the sitemap, noindex. Opened from the home screen it shows
  the app full-screen in an iframe (standalone web app); `orders.html#setup` shows add-to-home-screen steps.
  Needs the Apps Script `doGet` to use `XFrameOptionsMode.ALLOWALL` (done in v27). If the Order Desk's live
  deployment URL ever changes, update `ORDER_DESK` (and the noscript link) in `orders.html`.
- `404.html` uses root-absolute paths; `sitemap.xml` lists every public page — update it when
  adding or removing pages.

## Brand rules (locked — do not change without the founders' approval)

- Tagline: "Carefully crafted. Confidently worn." Positioning: "The Complete Uniform Partner"
- Fonts: Cormorant Garamond (headings), DM Sans (body)
- Colours: Brand Red #B5201B, Deep Golden Bronze #A88040, Deep Black #1A1A1A, Warm Off-White #F7F3EE
- Never set Cormorant Garamond in all caps; never use italic DM Sans
- Colour usage (founder request Dec 2026: site looked dull): full-width bands in brand colours only.
  Red band (`.section-red`, white text): home number band + every closing CTA band. Gold band
  (`.section-gold`, Deep Black text only, white on bronze fails contrast): founder quote (home, About) and
  the sector pages' "why Mechi / how it works". Black band (`.section-dark`, gold eyebrow): sector intro and
  home founder-led. Gold 4px line above the black footer; red top edge on home sector cards, gold on
  category cards. Never put bronze text on red or white text on bronze. Keep every pairing at 4.5:1 or better.
- No ornamental elements; no AI-generated model imagery unless explicitly approved
- Primary CTA is WhatsApp: https://wa.me/918250649401
- Phones (founder-supplied, Dec 2026): WhatsApp = +91 82506 49401 (all wa.me buttons, the enquiry form, and the
  WhatsApp card on the Contact page). Call numbers shown in every footer + Contact page: +91 77975 10044 and
  +91 90935 67332. The old +91 70017 61444 was removed everywhere (founder request) — never re-add it.
- GSTIN (founder-supplied, checksum-verified): 19AAXFR7569N1ZQ — shown in every footer and on the Contact page.
  Address: founders chose to show only "Siliguri, West Bengal" for now (Dec 2026) — no street address.
  Add the full address later only when the founders supply it (Google profile can't be read from here).
- Google Business Profile: https://share.google/YMsmUgdIj2UiPlhGZ (linked in every footer + contact page)
- Email info@mechihouse.com (free ImprovMX forwarding to the founders' Gmail mechi.uniforms@gmail.com —
  receive-only; MX + SPF TXT records live in Netlify DNS, do not delete them); Instagram mechi_uniforms;
  LinkedIn https://www.linkedin.com/company/108157450/ (public URL only, never the admin URL)
  Founders' personal LinkedIn (linked on the About page, founder-supplied Dec 2026): Megha
  https://www.linkedin.com/in/megha-mittal-khandelwal-787282167/ · Sanchit
  https://www.linkedin.com/in/sanchit-khandelwal-544311a1/

## How to work with the founders (Megha & Sanchit)

- Never invent facts: client names, numbers, products, fabrics, MOQs, lead times and
  testimonials must come from the founders. Ask, don't assume.
- Founders give rough answers; Claude writes polished copy; founders review and approve.
- Work section by section: explain → ask → draft → approve → lock.
- Never name the subcontracting model. Say "manufactured under direct quality control
  using a trusted production partner network".

## Current status (Oct 2026)

- Home stats (founder-confirmed; raised from 500+ to 1,000+ in Dec 2026): 1,000+ organisations, 50,000+ employees outfitted, Pan-India delivery,
  international client in California, USA. ("100% quality-inspected" removed at founders' request.)
  California, Kolkata and Bihar were removed from the reach/delivery path on home + About (Dec 2026, founder
  request: just show Siliguri → Pan-India);
  other mentions (About company story, footer SEO text, "international clients" stat) await a founder decision.
- Hero photos: founder-approved AI images generated in ChatGPT (Nov 2026), text-free, in use on home + all
  sector pages; temporary until a mannequin/real shoot. Old baked-text AI banners were removed.
- Contact page has an enquiry form that sends via WhatsApp or email (no backend).
- Decision: stay on this hand-coded site (no website builder); founders send changes to Claude.
- Process facts (founder-confirmed, used in the 6-step How It Works on home + hospitality): mockups and
  fabric swatches; site visits case by case; physical samples on request (chargeable, adjusted against the
  confirmed order — do not publish charges); sizing by size chart, trial pieces or staff measurement; founders take the first call, then the team
  handles the project with founders in the loop; quality-checked at
  production (not again before dispatch); no MOQ; 1–4 weeks; packed by department, measured pieces numbered
  with a staff list, standard sizes size-tagged; size exchange only for faults on Mechi's side; alterations
  only for local clients on measured pieces; reorders any size.

- All pages exist and every internal link works.
- Product photos are intentionally hidden (files remain in `images/` for reuse); no placeholder tiles
  are shown any more. Never ship visible placeholders ("Client logo", "coming soon", empty photo boxes).
- Working sector by sector to completion. **Next: Hospitality page**, where "complete" means
  real product photos, an accurate product list and details, reviewed/locked copy, and client proof.
- Open questions for Hospitality: roles and garments supplied; fabrics and colours; photos
  available; which clients can be named (ECKO Hotels & Resorts and Royal Heritage Inn are
  clients — confirm before naming); testimonials; hospitality numbers; design/mockup process,
  MOQ, lead time, reorder handling.
- School page copy is a first draft awaiting founder review.
- About founder story was shortened at the founders' request (Dec 2026); do NOT re-add the "Me from Megha,
  chi from Sanchit" name-origin line. NO em dashes (—) in public copy (founder request, Dec 2026: they read as AI-written); use commas,
  colons, full stops or brackets. The brand name "Mechi — House of Uniforms" is the one remaining use; founders decided to
  KEEP it as is (Dec 2026), so do not change it. Hyphens inside words (Pan-India, 12-hour) are fine.
- why-mechi.html was merged into about.html; headline is "The Complete Uniform Partner" (founder decision).
- Pending brand decisions: heading font (Cormorant may change), and whether "INSTITUTIONS"
  replaces "EDUCATION" in the sector line.
