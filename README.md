<div align="center">

# Harvest British College — Website v1

### First version of the Harvest British College website · React 18 · Bootstrap 5

The first website build I made for Harvest British College, an English-language training college in Egypt, while working there as a Front-End Developer (January–September 2023). It is a React single-page app with a course-marketplace style landing page and the February 2023 course offers.

[![React](https://img.shields.io/badge/React-18.2-149ECA?logo=react&logoColor=white)](https://react.dev)
[![React Router](https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Create React App](https://img.shields.io/badge/Create_React_App-build-09D3AC?logo=createreactapp&logoColor=white)](https://create-react-app.dev)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2.2-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-5.15.4-528DD7?logo=fontawesome&logoColor=white)](https://fontawesome.com)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=githubpages&logoColor=white)](https://eslamraafat1.github.io/Harvest/)
[![Client project](https://img.shields.io/badge/Client-Harvest_British_College-2E7D32)](https://harvestcollege.co.uk/)

**[Live demo](https://eslamraafat1.github.io/Harvest/)** ·
**[New version (HarvestNew)](https://github.com/Eslamraafat1/HarvestNew)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Harvest v1 landing page: navbar with search and hero carousel" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Harvest v1 on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/offers.jpg" alt="February 2023 course offers grid with prices in EGP"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>"Top categories": February 2023 English Diploma offers</sub></td>
  </tr>
</table>

---

## Contents

- [Overview](#overview)
- [v1 vs. HarvestNew](#v1-vs-harvestnew)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Author](#author)

## Overview

**Client:** Harvest British College ([harvestcollege.co.uk](https://harvestcollege.co.uk/)), an English-language training college based in Giza, Egypt.
**My role:** Front-End Developer at Harvest (January–September 2023).
**Date of this build:** February 2023.

This repository is the **first version** of the site. It was an early React build: the landing page follows the layout of an online-course marketplace (hero carousel, "Top categories" course cards, "Featured topics by category", promotional banners, a multi-column footer) and fills it with Harvest's February 2023 English Diploma offers. Several promotional banners are placeholder images taken from a course-marketplace homepage, and the "Featured topics" student counts are placeholder copy, not Harvest data.

The site was then rebuilt a month later with real college content in **[HarvestNew](https://github.com/Eslamraafat1/HarvestNew)**.

## v1 vs. HarvestNew

| | **Harvest (this repo, v1)** | **[HarvestNew](https://github.com/Eslamraafat1/HarvestNew) (v2)** |
| --- | --- | --- |
| Date | February 2023 | March 2023 |
| Approach | React 18 single-page app (Create React App), only the production build is committed | Static one-page site in plain HTML, CSS and JavaScript |
| Base | React app scaffold reused from an earlier project of mine; the whole landing page lives in the navbar component | Bootstrap 5 one-page template, restyled and filled with Harvest content |
| Content | Course-marketplace layout with placeholder banners and copy; real Feb 2023 offer names and EGP prices | Real college content: who we are, vision, curriculum, services with prices, accreditation, team, contact details |
| Interactivity | Bootstrap carousels and responsive navbar | Hero carousel, filterable offers grid (Isotope), team slider (Swiper), scroll animations (AOS), lightbox (GLightbox), enquiry form |
| Links | Footer and topic links point to harvestcollege.co.uk | Real phone numbers, address, email and social accounts in the footer |

## Features

- **Responsive navbar** with the Harvest brand, links, a dropdown and a search box. It collapses into a hamburger menu on mobile.
- **Hero carousel** (Bootstrap carousel, auto-playing) with previous / next controls.
- **"Top categories" offers grid:** eight February 2023 English Diploma offers (e.g. "Feb Offer 3 Levels (Single)" for 990 EGP, "Feb Offer 18 Levels (All Inclusive)" for 6666 EGP).
- **"Featured topics by category"**: four columns (Development, Business, IT and Software, Design) linking to the college's courses page.
- **Second image carousel** and promotional image sections.
- **Footer** with three link columns pointing to harvestcollege.co.uk, a language button and "Powered by Harvest British College © 2023".
- **Hash-based routing** (React Router 6 `createHashRouter`), so the app works on GitHub Pages without server rewrites.

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18.2 (function components) |
| Routing | React Router 6 (`createHashRouter` + `RouterProvider`) |
| Styling | Bootstrap 5.2.2, custom CSS |
| Icons | Font Awesome 5.15.4 (CDN) |
| Tooling | Create React App (webpack build) |
| Hosting | GitHub Pages |

## Project structure

This repository holds the **production build** that GitHub Pages serves; the React source (`src/`) is not committed here.

```text
.
├── index.html              # CRA entry page (title "Harvest")
├── static/
│   ├── js/                 # bundled React app
│   ├── css/                # bundled styles (Bootstrap + custom CSS)
│   └── media/              # images imported by components (offers, banners)
├── images/                 # images referenced by relative path
├── asset-manifest.json     # CRA build manifest
├── manifest.json · robots.txt · favicon.ico · logo192.png · logo512.png
└── docs/screenshots/       # README images
```

## Getting started

The build is static, so any static file server works:

```bash
git clone https://github.com/Eslamraafat1/Harvest.git
cd Harvest
npx serve .        # then open the printed URL
```

## Deployment

Deployed with **GitHub Pages** from the `master` branch: [eslamraafat1.github.io/Harvest](https://eslamraafat1.github.io/Harvest/).

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)

---

© Harvest British College. Code shared for portfolio purposes.
