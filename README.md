# Blossom Collections – Premium Boutique Website

> **Tagline:** Every Woman Deserves to Blossom.  
> **Location:** Thuraiyur, Tiruchirappalli District, Tamil Nadu.  
> **Brand Palette:** Cream (`#F5EDE5`), Dusty Rose (`#D9B5B0`), Rose (`#8D5960`), Maroon (`#713B43`), Dark Brown (`#40312E`)  
> **Typography:** Playfair Display (Headings) & Poppins (Body Text)

---

## 🌸 Overview

Blossom Collections is a complete, mobile-first, premium website created specifically for an Indian women's fashion boutique in Thuraiyur, Tamil Nadu. 

Unlike basic template websites or generic e-commerce clones, Blossom Collections is designed around how boutique customers in South India actually discover, enquire about, and purchase clothing: **direct WhatsApp communication, personal tailoring consultations, and Instagram styling.**

---

## ✨ Features & Architecture

### 1. Complete Homepage (14 Dedicated Sections)
1. **Announcement Bar:** Highlight festive arrivals, custom stitching, and boutique notices.
2. **Branded Navigation:** Floral-inspired Blossom Collections logo, quick links, search button, and mobile slide-out drawer.
3. **Hero Section:** High-resolution Indian fashion showcase, "Every Woman Deserves to Blossom" headline, and dual CTAs.
4. **Shop by Category:** Visual circular & arched boutique portals for Nightwear, Women's Fashion, Tailoring Studio, and Organic & Lifestyle.
5. **New Arrivals:** Dynamic boutique showcase with WhatsApp enquiry buttons and quick-view modals.
6. **Bestselling Collections:** Handpicked favorites with price tags and available colors.
7. **Nightwear Collection:** Regular Nighties, Feeding-Friendly Gown Model Nighties, and Smocking Nighties.
8. **Designer Blouse Showcase:** Bridal Aari Work, Sweetheart Puff Designer Cuts, and Traditional Pattern Blouses.
9. **Tailoring Services & Enquiry:** Tabbed galleries for all 7 tailoring types + WhatsApp stitching enquiry generator.
10. **Organic Products:** Chemical-free bamboo fibre sanitary napkins, cold-pressed artisanal soaps, pure cotton saree falls, and rubia lining materials.
11. **Why Choose Blossom Collections:** Custom fit guarantee, master Aari karigars, pure breathable South loom cottons, and direct owner WhatsApp support.
12. **Instagram Gallery:** Grid previewing daily styling, fabric unboxings, and blouse fitting previews.
13. **Contact and Location:** Thuraiyur boutique address, timings, telephone, and embedded Google Maps.
14. **Professional Footer:** Structured navigation, boutique hours, social links, and owner admin portal access.

### 2. Product Categories & Catalog (`collections.html`)
- **Nightwear (7 Distinct Subcategories):**
  - **Regular Nighties:** Time-tested South Indian cotton daily comfort cuts.
  - **Gown Model Nighties:** Flowing flared silhouettes with lace accents and soft drape.
  - **Smocking Nighties:** Elasticated hand-smocked bustlines for maximum relaxed comfort.
  - **Apron Box Nighties:** Practical double utility front pockets and box pleated cuts.
  - **Embroidery Nighties:** Hand-finished Lucknowi chikan threadwork and resham floral vines.
  - **Night Feeding Nighties:** Concealed dual vertical zippers and soft protective inner shields for nursing mothers.
  - **Alpine Nighties:** Heavyweight cozy brushed Alpine warm fabric for AC and monsoon/winter comfort.
- **Women's Fashion:** Chudi Materials, Readymade Chudithar, 2-Piece Sets, 3-Piece Anarkali Sets, Fusion Tops.
- **Other Collections:** Bamboo Napkins, Organic Soaps, Saree Falls, Lining Materials.
- **Features:** Real-time search, category chips, subcategory pills, price sorting (low-to-high, high-to-low, newest), live stock availability tag, color swatch indicators, available size indicators, and interactive modal quick-view.

### 3. Dedicated Tailoring & Designing Studio (`tailoring.html`)
Separate galleries and pricing guides for:
- Blouse Stitching (Princess Cut, 4-Tuck Katori, High Neck Mandarin Collar)
- Chudi Stitching (Straight Cut Suits, Cigarette Pants, Anarkali Kalis)
- Aari Work Blouses (Grand Bridal Peacock Medallions, Pearl Vines, Sleeve Cutwork)
- Embroidery Blouses (Multi-color Resham Threadwork, Foil Mirrors)
- Designer Blouses (Sweetheart Cuts, Net Illusion Yokes, Organza Puff Frills)
- Pattern Blouses (Geometric Keyhole Backs, Handcrafted Potli Buttons, Dori Bell Latkans)
- **WhatsApp Stitching Enquiry Form:** Captures customer name, service required, preferred design, target date, and additional notes. Includes the required notice: *"Blossom Collections does not promise automatic delivery dates. Stitching timelines depend on fabric evaluation, Aari handcrafting complexity, and karigar queue."*

### 4. Owner Product Management (`admin.html`)
A shop owner management dashboard allowing:
- Adding new products with custom photo uploads
- Editing existing product details and pricing
- Adding and updating available sizes (e.g. M, L, XL, XXL, 3XL, Free Size)
- Adding and updating available colours
- Changing main categories and any of the 16 subcategories
- Toggling stock availability (In Stock / Out of Stock)
- Direct WhatsApp customer enquiry simulation to test messages
- Exporting catalog to a JSON backup file
- Importing catalog from a JSON file
- Resetting to boutique defaults

---

## 🗂️ Project File Structure

```
Blossom Collection/
│
├── index.html               # Complete Homepage with 14 required sections
├── collections.html         # Full Product Catalog with live category filters, search & sorting
├── tailoring.html           # Dedicated Tailoring Studio & WhatsApp Stitching Generator
├── contact.html             # Boutique Location, Timings, Direct Call, WhatsApp & Google Map
├── admin.html               # Owner Product Management Portal (CRUD, Stock Toggle, Photos)
│
├── css/
│   ├── style.css            # Master styles: brand colors, typography, header, footer, animations
│   ├── components.css       # Buttons, cards, modals, forms, badges, trust features
│   ├── collections.css      # Catalog layout, filter sidebar, search toolbar, product grid
│   ├── tailoring.css        # Tailoring galleries, process timeline, measurement guide
│   └── admin.css            # Admin portal dashboard, tables, modals, image preview
│
├── js/
│   ├── config.js            # Central configurable settings (WhatsApp, phone, address, timings)
│   ├── data.js              # Initial seed product catalogue & tailoring categories
│   ├── store.js             # Backend-ready ProductRepository (localStorage + REST API adapter)
│   ├── main.js              # Core UI interactivity (mobile nav, header scroll, quick view modal)
│   ├── collections.js       # Dynamic catalog rendering, filters, search, quick view
│   ├── tailoring.js         # Tailoring gallery switcher, WhatsApp stitching form generator
│   └── admin.js             # Full CRUD interface for owner (Add, Edit, Delete, Toggle stock)
│
└── README.md                # Documentation & backend integration guide
```

---

## ⚙️ Configuration (Central Contact & WhatsApp)

All boutique contact details, phone numbers, and WhatsApp numbers are configured in a **single file**: [`js/config.js`](file:///c:/Blossom%20Collection/js/config.js).

To update the boutique WhatsApp number or phone number:
1. Open `js/config.js`.
2. Update the `BLOSSOM_CONFIG.contact.whatsappNumber` and `displayPhone`.
3. Save the file. All buttons, prefilled enquiry links, footer items, and mobile action bars will update automatically across every page.

---

## 🔌 Architecture & Backend Integration Guide

### How Data is Currently Saved
In browser-only mode, the site uses `BlossomProductStore` in [`js/store.js`](file:///c:/Blossom%20Collection/js/store.js). Any product added, edited, or deleted in `admin.html` is saved into the browser's `localStorage` and immediately updates across `index.html` and `collections.html`.

### How to Connect a Multi-User Cloud Backend
To allow multiple customers and the boutique owner to access synchronized data from different devices simultaneously:
1. In `js/store.js`, change `this.useBackendAPI = true;` and set `this.apiBaseUrl = 'https://your-api.com/api/products';`.
2. The frontend expects the standard REST API endpoints:
   - `GET /api/products` &rarr; Returns array of product objects
   - `POST /api/products` &rarr; Creates a new product
   - `PUT /api/products/:id` &rarr; Updates existing product
   - `DELETE /api/products/:id` &rarr; Removes product
3. Example backend options:
   - **Node.js / Express** with SQLite or MongoDB
   - **Supabase / Firebase** (PostgreSQL / Firestore)
   - **Python / FastAPI** with SQLAlchemy
