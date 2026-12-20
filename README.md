# OA Imaging - Website

Production-ready website for **OA Imaging**, a diagnostic ultrasound and X-ray clinic located at 115 Simcoe St S, Oshawa, ON.

Built as a fast, accessible, SEO-optimized static site. No build step and no dependencies - just HTML, CSS, and a small amount of vanilla JavaScript. Deploy it anywhere that serves static files (GitHub Pages, Netlify, Vercel, Cloudflare Pages, or standard web hosting).

---

## Quick start

This is a static site. To preview locally, run a simple web server from this folder:

```bash
# Python 3
python3 -m http.server 8000
# then open http://localhost:8000
```

To deploy, upload the entire contents of this folder to your host's web root.

---

## Deploying with GitHub Pages

1. Create a new repository and push these files to it.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose your branch (e.g. `main`) and the `/ (root)` folder, then save.
4. Your site will be published at the URL shown on that page.

If you use a custom domain (`www.oaimaging.ca`), add it under **Settings → Pages → Custom domain**, then create a `CNAME` file (GitHub can do this for you) and point your DNS at GitHub Pages.

> The site's canonical URLs, sitemap, and structured data all use `https://www.oaimaging.ca/`. If the production domain ever changes, update those references (see **Configuration** below).

---

## Project structure

```
.
├── index.html                          Home page
├── about.html                          About the clinic
├── services.html                       Services overview
├── ultrasound.html                     Ultrasound hub (service detail)
├── x-ray.html                          X-ray (service detail)
├── obstetrical-ultrasound.html         Obstetrical ultrasound (service detail)
├── musculoskeletal-ultrasound.html     MSK & soft tissue (service detail)
├── abdominal-pelvic-ultrasound.html    Abdominal, pelvic, kidney & bladder (service detail)
├── patient-forms.html                  Downloadable forms & requisitions
├── patient-preparation.html            How to prepare, by exam
├── referring-physicians.html           Information for referring physicians
├── faq.html                            Frequently asked questions
├── contact.html                        Contact + booking form + map
├── privacy.html                        Privacy policy
├── accessibility.html                  Accessibility statement
├── 404.html                            Not-found page
├── sitemap.xml                         XML sitemap (all pages)
├── robots.txt                          Crawler directives + sitemap link
├── site.webmanifest                    PWA / installable web app manifest
├── forms/                              Clinic PDF form (linked from the site)
│   └── Ultrasound_Requisition_Form.pdf
└── assets/
    ├── css/styles.css                  Full design system (single stylesheet)
    ├── js/main.js                      Nav, scroll reveal, counters, form handling
    ├── img/
    │   ├── (19 photographs)            Real clinic and imaging photography (hero, reception, ultrasound, X-ray, etc.)
    │   ├── hero-scan.svg               Animated scan motif (retained for accents)
    │   └── og-image.jpg                Social share image (Open Graph / Twitter)
    ├── logo.png                        Primary logo (transparent)
    ├── logo-white-bg.png               Logo on white background
    ├── favicon-32.png / favicon-16.png Favicons
    ├── apple-touch-icon.png            iOS home-screen icon
    └── icon-192.png / icon-512.png     PWA / manifest icons
```

---

## Clinic information (single source of truth)

This information is used across the site. If any of it changes, update it everywhere it appears (a project-wide find-and-replace is the quickest way).

- **Name:** OA Imaging
- **Address:** 115 Simcoe St S, Oshawa, ON L1H 4G7
- **Phone:** +1 (905) 215-1815  ·  link form `tel:+19052151815`
- **Fax:** +1 (905) 215-2145
- **Email:** info@oaimaging.ca
- **Hours:** Mon to Fri 9:00 AM to 6:00 PM, Sat 10:00 AM to 4:00 PM · Sun Closed
- **Areas served:** Oshawa, Whitby, Courtice, Bowmanville, Ajax, Pickering, Clarington, Durham Region

---

## What's included for SEO

- Unique `<title>` and meta description on every page.
- Canonical URLs on every page.
- Open Graph + Twitter Card tags with a branded share image.
- Structured data (JSON-LD): `MedicalClinic` / `LocalBusiness` with address, geo, hours and services on the home page; `FAQPage` on the home, FAQ and service pages; `BreadcrumbList` on inner pages.
- `sitemap.xml` and `robots.txt`.
- Semantic HTML, descriptive alt text, and mobile-first responsive layout.
- Real, web-optimized photography (compressed baseline JPEGs) plus lightweight SVG accents for fast loading and strong Core Web Vitals.

---

## Customisation notes

**Photography.** The site ships with real clinic and imaging photography throughout (hero, reception, ultrasound, X-ray, musculoskeletal and more), all in `assets/img/` as web-optimized baseline JPEGs. To swap any image, replace the file in `assets/img/` (keep the same filename) or update the `src` on the relevant `<img>`.

**The contact form.** `contact.html` and the home page include an appointment-request form. On submit, it opens the visitor's email app with a message to info@oaimaging.ca, pre-filled with their name, phone, email, requested service, preferred date, and message, ready to send. This requires no backend and works on any static host. If you later prefer the form to submit silently to a backend (for example Formspree, Netlify Forms, or your own endpoint), update the `#contactForm` handler in `assets/js/main.js`.

**The map.** The contact page and home page embed a Google Maps view of the address. No API key is required for the basic embed used here.

**Updating the year.** The footer year updates automatically via JavaScript.

---

## Browser support

Works in all modern browsers (Chrome, Edge, Firefox, Safari) on desktop and mobile. The layout uses CSS grid/flexbox and progressive enhancements; if JavaScript is disabled, all content remains readable and all links work.

---

© OA Imaging. All rights reserved.

---

## Changelog - 4 September 2026

**Public forms reduced to the Ultrasound Requisition only.** The Consent (Transvaginal/Transrectal),
Kidney & Bladder, Soft Tissue, and Wrist Ultrasound worksheet PDFs were removed from `forms/`, and their
download cards were removed from `patient-forms.html` and the homepage forms section. The
"Updated 2026 / discard earlier copies" note on the requisition card was also removed. References to the
consent form on `abdominal-pelvic-ultrasound.html` (including its FAQ schema) were reworded accordingly.
Page meta descriptions for `patient-forms.html` were updated to match.

## Changelog - 26 July 2026

**Requisition form replaced.** `forms/Ultrasound_Requisition_Form.pdf` now holds the updated 2026 version.
The filename was intentionally kept the same so all 10 existing download links across the site continue to
work with no markup changes.

**Blog added.** Three new pages:

| File | Purpose |
| --- | --- |
| `blog.html` | Article index |
| `what-to-expect-ultrasound-appointment-oshawa.html` | Patient guide, published 14 Jul 2026 |
| `musculoskeletal-ultrasound-shoulder-wrist-knee-pain.html` | MSK explainer, published 22 Jul 2026 |

A "Blog" link was added to the desktop nav, mobile nav, and footer on every page. The desktop nav collapse
breakpoint moved from 1200px to 1300px so the seventh nav item does not overflow the header.

**Adding a future post.** Copy an existing article file, then update: `<title>`, meta description, canonical,
OG/Twitter tags, the three JSON-LD blocks (BlogPosting, BreadcrumbList, FAQPage), the `<h1>`, the article
`<time>` and read time, the TOC list, and the body. Then add a card to `blog.html`, add a card to the
`#blog` section on `index.html`, and add a `<url>` entry to `sitemap.xml`.

**Article components available** (see the BLOG section at the end of `assets/css/styles.css`):
`.key-points` TL;DR box, `.table-wrap` + `.data-table` responsive tables, `.steps` numbered timeline,
`.pathway` flow diagram, `.note` callout, `.toc-card` sticky contents, `.post-card` index cards,
`.read-progress` scroll bar.

**Two pre-existing bugs fixed.**
- `assets/js/main.js` showed a stale phone number (905-215-1815) in the booking form fallback message.
  Corrected to +1 (289) 481-0263.
- `musculoskeletal-ultrasound.html` had a "Related Services" link pointing at itself and an empty third
  slot. Both replaced with links to the new articles.

**Internal linking.** The new posts are linked from the homepage, `patient-preparation.html`, `faq.html`,
`patient-forms.html`, `referring-physicians.html`, and `musculoskeletal-ultrasound.html`, so neither
article is an orphan page.

---

## Changelog - 12 November 2026

Two new articles: `thyroid-ultrasound-neck-lumps-oshawa.html` (12 Nov 2026) and
`pelvic-ultrasound-oshawa-what-to-expect.html` (13 Nov 2026). Both are linked from the blog index, the homepage
blog section, `sitemap.xml`, and from `ultrasound.html`, `abdominal-pelvic-ultrasound.html` and
`patient-preparation.html` so they are not orphan pages.

Meta descriptions on 13 pages were shortened to 160 characters or fewer so Google shows them in full.

---

## Changelog - 3 December 2026

Two new articles: `kidney-bladder-ultrasound-oshawa-what-to-expect.html` (3 Dec 2026) and
`ultrasound-referral-ohip-coverage-oshawa.html` (4 Dec 2026). Both carry BlogPosting, FAQ and breadcrumb
schema and are linked from the blog index, the homepage blog section and `sitemap.xml`.

Internal linking for the "ultrasound oshawa" push: the referral and OHIP guide links to every exam guide
from one table, and is linked from `ultrasound.html`, `patient-preparation.html`, `faq.html` and the booking
sections of the pelvic and thyroid guides. The kidney and bladder guide is linked from
`abdominal-pelvic-ultrasound.html` and `patient-preparation.html`. No other pages changed.

---

## Changelog - 20 December 2026

**Temporary closure notice.** The clinic is closed for renovations and reopens Monday, January 11, 2027.
A red notice bar sits at the top of every page, and a closure line was added to the hours on the home and
contact pages. Both hide themselves from January 11, 2027. To remove them fully, delete the
`RENOVATION NOTICE` block from each page and the `closure-note` elements.

**Rebrand to OA Imaging.** The clinic name is now OA Imaging and the site lives at `www.oaimaging.ca`.
All page text, titles, structured data, the sitemap, robots file, web manifest and `CNAME` use the new
name and domain. Public email is `info@oaimaging.ca`. New logo files (`assets/logo.png`,
`assets/logo-white-bg.png`), icons and the social share image were added, the five clinic photos that
showed the old sign were updated, and the five PDF forms in `forms/` carry the new header. The contact
form script (`assets/js/main.js`) was left as is for now and still sends to the previous address.
