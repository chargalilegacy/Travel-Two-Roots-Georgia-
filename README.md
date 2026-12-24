# Two Roots Travel Georgia

**Website:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/  
**Regional East Africa Page:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/great-experience-east-africa.html  
**Dedicated Kenya 10-Day Page:** https://chargalilegacy.github.io/Two-Roots-Travel-Georgia/kenya-10-days.html

---

## Overview

Single-file static landing page (`index.html`) for **Two Roots Travel Georgia**, presenting private journeys across Georgia and personally planned itineraries to the Middle East and exotic Africa, integrated with the East Africa hub and dedicated Kenya 10-day experience.

---

## Key Features & Sections

- **Header & Localization:** Fixed navigation bar, responsive mobile drawer, and 4-language client-side switcher (`ka`, `en`, `ru`, `ar` with RTL support for Arabic) persisted in `localStorage` (`tworoots_lang`).
- **Hero:** Dual entry points to Georgia routes (`#georgia`) and international destinations (`#beyond`), plus brand emblem.
- **Georgia Routes (`#georgia`):** Interactive cards with detail modal (`psh`, `kaz`, `hrs`, `raf`, `hos`, `shat`) and four service pillars (local guide, experienced driver, warm welcome, personal planning).
- **Middle East & Exotic Africa (`#beyond`):**
  - Embedded partner video (`Greattimes-Travel_20261222_3.mp4`).
  - **Private Aviation & Exclusive Travel** showcase block.
  - Destination cards (`ken`, `uga`, `tan`, `egy`, `dub`, `jor`) with detail modal and booking handoff (`tworoots_selected_trip`).
  - Local East Africa partner attribution: **Great Times Tours & Travel** (`https://greattimestravel.co.ke/`).
- **Editorial Travel Selection (`#news`):** Featured card linking to `great-experience-east-africa.html`.
- **Contact & Inquiry (`#book`):** Travel video, direct WhatsApp/Email copy buttons, and inquiry builder opening WhatsApp (`+995 599 42 67 82`) or `mailto:tworoots.travel.georgia@gmail.com`.
- **Footer Links:** Chargali Legacy, Two Roots Natakhtari, and Chargali Select.

---

## Repository Pages

| File | Purpose |
|---|---|
| `index.html` | Main multilingual landing page (Georgia routes, international destinations, editorial feature, contact form) |
| `great-experience-east-africa.html` | Regional East Africa hub (Kenya, Uganda, Tanzania, Zanzibar, partner, FAQ, 4-step wizard) |
| `kenya-10-days.html` | Dedicated 10-day / 9-night Kenya Safari & Ocean Experience page |

---

## Verification Notes

- Confirm all referenced local images and MP4 files (`Screenshot_20261130_091925_ChatGPT.jpg`, `Greattimes-Travel_20261222_3.mp4`, `Screenshot_20261201_191014_Chrome.jpg`, etc.) exist in the repository root.
- Test `ka`, `en`, `ru`, and `ar` (RTL) switching, modal-to-form prefill, and WhatsApp/Email inquiry links after publishing to GitHub Pages.
