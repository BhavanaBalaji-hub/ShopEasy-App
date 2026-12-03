# shopEasy India — Multi-Category E-Commerce Storefront

**shopEasy** is a responsive, zero-dependency Indian e-commerce storefront combining structured multi-department marketplace discovery (inspired by Amazon) with editorial beauty and lifestyle curation (inspired by Nykaa).

## Key Features

- **Brand & Currency**: Rebranded as **shopEasy** with GST-inclusive pricing in Indian Rupees (`₹`) formatted via `en-IN` (`₹1,299`).
- **All-Over Tamil Nadu Free Shipping**:
  - **₹0 shipping** on all Standard and Express orders anywhere in Tamil Nadu (no minimum order), automatically detected by Tamil Nadu state selection or 6-digit Tamil Nadu PIN codes (`600001`–`643253`) and toggleable in the Cart drawer/page.
  - Rest of India defaults to free Standard Delivery on orders `₹999+` (`₹79` below `₹999`) and free Express Air at `₹2,499+`.
- **32 Curated Products across 5 Departments**:
  - **Beauty & Skincare (7)**: 15% Vitamin C Serum, Velvet Matte Lip Crème, 5-Ceramide Barrier Cream, Invisible Zinc SPF 50+, Kashmiri Saffron Kumkumadi Night Glow Oil, Saffron & Dusk 6-Pan Eyeshadow Palette, 24H Intense Kajal & Gel Liner Duo.
  - **Electronics & Audio (7)**: Studio Pro ANC Headphones, Sonic Buds Pro 2 TWS, Pulse S4 AMOLED Smartwatch, Nova 75% Wireless Mechanical Keyboard, MagCore 10,000mAh Qi2 Power Bank, GaN-Pro 65W India-Plug Charger, Acoustic 360° Speaker.
  - **Home & Living (7)**: Handcrafted Kumbakonam Brass Filter Coffee Dabara Set, Stoneware Pour-Over Carafe, Precision Gooseneck Kettle, Halo Dimmer Lamp, Karur Handloom Cotton Honeycomb Throw, PureAir H13 HEPA Purifier, Travertine Diffuser.
  - **Fashion & Carry (6)**: 18L Weatherproof Tote-Pack, Pure Flax Linen Mandarin-Collar Kurta Shirt, CloudStride Knit Sneakers, Polarized Bio-Acetate Sunglasses, Cashmere-Merino Stole, RFID Leather Cardholder.
  - **Wellness & Care (5)**: Ionic Whisper Hair Dryer, Natural Cork & Rubber Alignment Yoga Mat, Ceremonial Matcha + Whisk Set, Pocket Percussion Massager, 750ml Ceramic-Lined Bottle.
- **Interactive Shopping Experience**:
  - Department-scoped live search with keyboard autocomplete, multi-facet filters (department, `₹` presets, rating, brand, stock/deals), grid/list toggle, and 3-item side-by-side comparison modal.
  - Product Detail Page with variant/shade switcher, 6-digit Indian PIN code delivery checker, Highlights/Specs/Reviews tabs, and customer review form.
  - Slide-over Cart Drawer + Full Cart Page + 4-Step Indian Checkout (Indian Address & PIN validation, Delivery Speed, **UPI / Cards / COD** payment options, and Order Confirmation `SE-2026-XXXXXX`).

## Sensible Defaults & Promo Codes

- **Persistence**: Cart, wishlist, order history, and reviews persist in `localStorage` (`shopeasy_india_state_v1`).
- **Promo Codes**: `SHOPEASY15` (15% off sitewide), `WELCOME250` (`₹250` off `₹999+`), `FESTIVE20` (20% off `₹2,499+`).

## Running Locally

```bash
python -m http.server 8080
```

Open `http://localhost:8080` in your browser (or open `index.html` directly).
