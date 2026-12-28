# BHARAT DEFENCE ARCHIVE — Indian Defence Information & Technology Portal

[![Visit Live Site](https://img.shields.io/badge/Live%20Site-GitHub%20Pages-2ea44f?style=flat-square&logo=github)](https://ariomen9670-create.github.io/bda_star/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=flat-square&logo=three.js&logoColor=white)

A responsive Indian Defence research and information portal combining a **full-screen 100vh WebGL curved-gallery glass-rim homepage** (`index.html`, featuring 10 motion posters) with archive pages covering **66 equipment platforms** (`45` Army, `11` Air Force, `10` Navy), **Military History (1947–2026)**, **Heroes of Bharat**, **2025–2026 defence news**, and **official X (Twitter) handles** for all three Indian Armed Forces — hosted statically on **GitHub Pages**.

**Visit Site:** [https://ariomen9670-create.github.io/bda_star/](https://ariomen9670-create.github.io/bda_star/)

> **Educational Disclaimer:** Bharat Defence Archive is an independent, unofficial, informational website created for public education and awareness. It is **not** affiliated with, endorsed by, or representing the Ministry of Defence, the Government of India, or the Indian Armed Forces. See [`pages/about.html`](./pages/about.html) for full photo attributions and sources.

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features & Highlights](#key-features--highlights)
- [Official X Handles & Chiefs Listed in Archive](#official-x-handles--chiefs-listed-in-archive)
- [Pages & Navigation](#pages--navigation)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [How to Run the Project](#how-to-run-the-project)
- [Technical Notes](#technical-notes)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [Author](#author)

## Project Overview

`bda_star` is an earlier standalone snapshot of the Bharat Defence Archive portal featuring 10 iconic equipment posters on its Three.js WebGL hero carousel and multi-page HTML archives powered by a single client-side dataset (`js/data.js`). No backend or build step is required.

> For the expanded **Digital Defence Museum** edition (with nested category drill-downs, Defence Science & Innovation, global search, dark/light themes, bookmarks, 14 hero profiles, 25 timeline events, and custom `404.html`), see [`bharat-defence-archive`](https://github.com/ariomen9670-create/bharat-defence-archive) ([Live Site](https://ariomen9670-create.github.io/bharat-defence-archive/)).

## Key Features & Highlights

- **WebGL Curved-Gallery Homepage (`index.html`)** — Full-viewport 100vh Three.js (`r128`) curved gallery showcasing 10 featured posters (`tejas`, `vikrant`, `arjun`, `su30mki`, `akash`, `arihant`, `rafale`, `t90`, `prachand`, `pinaka`) with quick-access top-right navigation (`Army`, `Air Force`, `Navy`, `News & X`).
- **Comfortable Typography** — Readable sizing (`16px` body, `14.5px` card copy, `14px` navigation, `15px` spec tables) using **Inter** and **JetBrains Mono**.
- **66 Equipment Platforms** — Verified directly in `js/data.js`: **45 Indian Army**, **11 Indian Air Force**, and **10 Indian Navy** entries spanning **18 equipment categories**, backed by **75 JPEG** (`assets/images/`) and **75 WebP** (`assets/images-webp/`) local assets plus **36 `PHOTO_CREDITS` records**.
- **Cleanly Divided Service Category Sections** — Quick jump pills across:
  - `pages/army.html` (**9 categories**): Small Arms & Guns, Launchers, Tanks, Armoured Vehicles, Artillery & Rockets, Missile Systems, Air Defence Systems, Drones & UAVs, Military Transport
  - `pages/airforce.html` (**5 categories**): Fighter Aircraft, Transport Aircraft, Helicopters, Airborne Surveillance & Radar, Missile Systems
  - `pages/navy.html` (**5 categories**): Aircraft Carriers, Destroyers, Frigates & Corvettes, Submarines, Naval Aircraft & Helicopters
- **Additional Curated Data (`js/data.js`)** — `11` military history milestones (1947–2026, including Operation Sindoor in May 2025 and 2026 milestones), `8` Heroes of Bharat profiles, `8` verified official news items (2025–2026 releases from PIB, Indian Navy, IAF, Army, and DRDO), `6` upcoming projects, `6` indigenous defence initiatives, `6` gallantry award entries, `13` defence days, and `6` official joining pathways.

## Official X Handles & Chiefs Listed in Archive

Recorded in `js/data.js` (`OFFICIAL_SOCIALS`, dated December 2026):

| Service / Body | Official Handle | Chief / Note Listed in `js/data.js` |
|----------------|-----------------|-------------------------------------|
| Indian Army | [`@adgpi`](https://x.com/adgpi) | COAS: General Dhiraj Seth (since 30 June 2026) |
| Indian Air Force | [`@IAF_MCC`](https://x.com/IAF_MCC) | CAS: Air Chief Marshal Ashutosh Dixit (since 31 October 2026) |
| Indian Navy | [`@indiannavy`](https://x.com/indiannavy) | CNS: Admiral Krishna Swaminathan (since 31 May 2026) |
| CDS / HQ IDS | [`@HQ_IDS_India`](https://x.com/HQ_IDS_India) | CDS: Gen. N. S. Raja Subramani (since 31 May 2026) |
| Ministry of Defence | [`@SpokespersonMoD`](https://x.com/SpokespersonMoD) | Official MoD Spokesperson |
| DRDO India | [`@DRDO_India`](https://x.com/DRDO_India) | Missile tests, radars & defence R&D |
| Raksha Mantri Office | [`@DefenceMinIndia`](https://x.com/DefenceMinIndia) | Official policy announcements |

## Pages & Navigation

| File | Purpose |
|------|---------|
| `index.html` | Full-screen WebGL curved-gallery hero with 10 featured posters |
| `pages/army.html` | Indian Army overview & 9 categorized equipment sections |
| `pages/airforce.html` | Indian Air Force overview & 5 categorized equipment sections |
| `pages/navy.html` | Indian Navy overview & 5 categorized equipment sections |
| `pages/equipment.html` | Searchable, filterable catalogue of all 66 platforms |
| `pages/heroes.html` | Heroes of Bharat profiles (8 entries) |
| `pages/history.html` | Military History timeline (1947–2026) |
| `pages/news.html` | Curated 2025–2026 news & official X feeds |
| `pages/about.html` | Unofficial educational disclaimer, official sources & photo credits |

## Technologies Used

- **HTML5 & CSS3** — Responsive layout, custom properties, spec tables (`css/style.css`, `css/responsive.css`)
- **Vanilla JavaScript** — Data catalog (`js/data.js`), filtering (`js/filters.js`), WebGL gallery (`js/gallery.js`), shared UI (`js/main.js`)
- **Three.js (`r128`)** — Loaded via cdnjs for the WebGL curved-gallery homepage
- **Typography** — Google Fonts (`Inter`, `JetBrains Mono`)
- **Hosting & SEO** — GitHub Pages (`main` branch, root directory), `.nojekyll`, `robots.txt`, `sitemap.xml`

## Project Structure

```text
bda_star/
├── index.html          # WebGL curved-gallery homepage (10 featured posters)
├── css/
│   ├── style.css       # Core typography, cards, layout & theme styles
│   └── responsive.css  # Mobile and tablet responsive rules
├── js/
│   ├── data.js         # Canonical archive dataset (66 platforms, news, history, X handles)
│   ├── filters.js      # Equipment search and filter logic
│   ├── gallery.js      # Three.js r128 curved-gallery WebGL scene
│   └── main.js         # Navigation and interactive page behaviors
├── pages/              # 8 archive subpages (army, airforce, navy, equipment, heroes, history, news, about)
├── assets/
│   ├── images/         # 75 original image assets
│   └── images-webp/    # 75 optimized WebP assets
├── .nojekyll           # Disables Jekyll processing on GitHub Pages
├── robots.txt          # Crawler instructions
├── sitemap.xml         # XML sitemap
└── README.md           # Project documentation
```

## Installation & Setup

No build step or package manager is required.

```bash
git clone https://github.com/ariomen9670-create/bda_star.git
cd bda_star
```

## How to Run the Project

### Online (GitHub Pages)

Visit the deployed site:
**[https://ariomen9670-create.github.io/bda_star/](https://ariomen9670-create.github.io/bda_star/)**

### Locally

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser. Serving over HTTP is required so WebGL textures and relative paths load reliably without `file://` CORS restrictions.

## Technical Notes

- **Canonical / Sitemap URLs:** `robots.txt`, `sitemap.xml`, and page `<link rel="canonical">` tags currently reference `https://ariomen9670-create.github.io/bharat-defence-archive/` rather than `/bda_star/` (reflecting this repository's origin as a snapshot of the archive).
- **External Network Assets:** Three.js `r128` (cdnjs) and Google Fonts (`Inter`, `JetBrains Mono`) load from external CDNs and require internet access.
- **Photo Attributions:** Existing poster and equipment images are credited in `pages/about.html` and `PHOTO_CREDITS` in `js/data.js` (including Wikimedia Commons and DRDO/PIB GODL-India photos). Verify individual licensing before reusing assets outside this archive.
- **README Count Correction:** Previous README notes listed 39 platforms and 8 Army sections; the current `js/data.js` dataset contains **66 platforms** and **9 Army categories**.

## Future Improvements

- Update canonical URLs, `robots.txt`, and `sitemap.xml` if `bda_star` is intended to be indexed independently from `bharat-defence-archive`.
- Vendor Three.js locally for full offline/strict-CSP compatibility.
- Add automated link and data-schema validation tests.

## Contributing

1. Fork the repository and create a branch (`git checkout -b content/your-update`).
2. Keep factual defence entries sourced from official releases (PIB, MoD, DRDO, Armed Forces) and update `PHOTO_CREDITS` for any new imagery.
3. Submit a pull request with verifiable source links.

## Author

**Lalit Kumar** — [@ariomen9670-create](https://github.com/ariomen9670-create)

*No license file is currently present in this repository. External photographs and emblems remain under their respective attributions/licenses documented in `pages/about.html`.*
