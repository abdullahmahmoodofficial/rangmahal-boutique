# RangMahal Boutique

Website **#43 of the 100 Websites Challenge** — a complete, professional
website for a fashion boutique in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page fashion boutique website for **RangMahal Boutique**:

- **Home** (`index.html`) — hero with open-now badge, why RangMahal,
  popular outfits preview, order banner, customer stories
- **Collection** (`collection.html`) — nine outfits with fixed Rs. prices
  and a filter by category (All / Lawn & Casual / Formal & Party /
  Bridal / Kids & Men):
  Embroidered Lawn Suit (Rs. 4,500), Luxury Chiffon Formal (Rs. 12,500),
  Bridal Lehenga (Rs. 85,000), Casual Kurti (Rs. 2,800),
  Party Wear Maxi (Rs. 9,500), Silk Saree (Rs. 15,000),
  Kids Festive Frock (Rs. 3,500), Men's Kurta (Rs. 5,500),
  Ready-to-Wear 2-Piece (Rs. 3,200)
- **Size Guide** (`sizeguide.html`) — women's sizes XS to XXL
  (bust/waist/hip/length in inches), kids sizes by age, and how to
  measure yourself in four steps
- **Order** (`order.html`) — pick your outfit and size, choose a
  designer, add extras, see the price live, get an order reference
  (`RM-…`) and WhatsApp confirmation
- **About** (`about.html`) — our story (since 2018), meet the designers,
  value packages (Festive Ready Rs. 9,999, Bridal Complete Rs. 95,000,
  Wardrobe Refresh Rs. 19,999), customer stories & FAQs
- **Contact** (`contact.html`) — hours, location & inquiry form

## Boutique facts

- **Address:** Ground Floor, Plaza 14, Main Boulevard, Johar Town, Lahore
- **Phone:** 0300 456 7890 · **Email:** hello@rangmahal.pk
- **Hours:** Mon–Sat 11:00 AM – 9:00 PM, Sun 2:00 PM – 9:00 PM
- **Designers:** Ayesha Khan (Head Designer, 10 yrs), Mahnoor Fatima
  (Bridal Specialist, 8 yrs), Sana Raza (Stitching & Fitting Expert, 7 yrs)
- **Extras:** Custom Stitching + Rs. 1,500, Express Delivery (3 days)
  + Rs. 1,000, Gift Wrapping + Rs. 500
- **Rating:** 4.9 stars from 650+ reviews · 2,500+ happy customers

## Run it

No build step and no backend. Any static server works:

```bash
# Option 1 — Python (from this folder)
python3 -m http.server 8000
# then open http://localhost:8000

# Option 2 — just open index.html in a browser
```

Google Fonts (Manrope + Playfair Display) load from
fonts.googleapis.com; the site falls back to system fonts offline.

## Project structure

```text
.
├── index.html            # Home
├── collection.html       # Collection + prices + category filter
├── sizeguide.html        # Size guide tables + how to measure
├── order.html            # Order form, live estimate, reference + WhatsApp
├── about.html            # Story, designers, packages, stories, FAQs
├── contact.html          # Hours, location, inquiry form
├── assets/
│   ├── css/
│   │   └── style.css     # All styles (responsive, light + dark)
│   ├── js/
│   │   └── script.js     # Menu, filters, order form + live estimate
│   │                     # + reference + WhatsApp, inquiry form, FAQ,
│   │                     # hours highlight, open/closed badge
│   └── img/
│       ├── img-01.jpg    # Hero — boutique interior
│       ├── img-02.jpg    # Embroidered lawn suit
│       ├── img-03.jpg    # Bridal lehenga
│       ├── img-04.jpg    # Designer at work in the atelier
│       ├── img-05.jpg    # Party wear maxi dress
│       └── img-06.jpg    # Customer trying on an outfit
├── README.md
└── .gitignore
```

## Notes

- Orders are front-end only: the form validates the required fields
  and shows an on-page confirmation. There is no server or database.
- Prices, designers, hours and contact details are the boutique's own
  content from the finished website — please update them here if the
  boutique changes them.
- The hero "Open Now" badge is time-aware: it reads the visitor's
  clock against the opening hours above.

## Challenge

This is website #43 in Abdullah Mahmood's **100 Websites Challenge**
— one professional business website at a time, following the
"Top 100 Business Website Ideas for Pakistan" list.
