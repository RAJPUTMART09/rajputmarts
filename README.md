# RAJPUTMARTS — Full Stack Grocery Web App

A complete, ready-to-use web application for your grocery store **RAJPUTMARTS** with:
- 🛒 Customer online ordering (storefront)
- 🧾 Billing & invoices with auto invoice numbers
- 💳 Payment options: Cash on Delivery, UPI, Card (demo)
- 📱 Customer Mobile OTP Login + Forgot Password
- 🚚 Order tracking & live location sharing
- 📍 Owner Live Delivery Tracking Map
- 👨‍💼 Owner/admin panel (dashboard, products, orders, billing, customers, settings)
- 📱 PWA — Install as mobile app shortcut
- 💾 Data saved in browser (localStorage) — no setup required
- 🎨 Maroon + Beige traditional Indian grocery branding

---

## 📁 Folder Structure

```
RAJPUTMARTS/
├── index.html              ← Main App (open this — works immediately)
├── owner.html              ← Standalone Order-Focused Owner Dashboard
├── manifest.json           ← PWA Install Config
├── sw.js                   ← Service Worker (offline mode)
├── README.md               ← Instructions
├── images/                 ← Put your product photos here
│   ├── rice.jpg, atta.jpg, dal.jpg, milk.jpg, oil.jpg, etc.
│   └── (50+ product image placeholders ready)
├── brands/
│   ├── JaiFortune/         ← Jai Fortune brand variant
│   │   ├── index.html
│   │   ├── manifest.json
│   │   └── sw.js
│   └── Rakeshes/           ← Rakeshes brand variant
│       ├── index.html
│       │   manifest.json
│       │   sw.js
└── server/                 ← Optional Node.js backend
    ├── index.js
    ├── database.js
    ├── package.json
    └── routes/
```

---

## 🚀 Quick Start (Use Right Now)

1. Open the `RAJPUTMARTS/` folder
2. Double-click **`index.html`** — it opens in your browser and works immediately
3. No installation, no server, no database required

---

## 🔐 Login Details

| Role | Username | Password |
|------|----------|----------|
| **Owner (Admin)** | `admin` | `admin123` |
| **Customer** | Mobile + OTP | OTP based |

---

## 📞 Contact Details

- **Phones:** 7667817685 / 82949634490
- **Address:** Lakshmipur Biraul, Chikna Rowad PWD Chapram to Kalikapur Main Road

---

## 🛒 Complete Items List (50 Products — from mart_product_catalog_50_items.xlsx)

**Cooking Oil & Ghee:** Fortune Sunlite Refined Sunflower Oil, Fortune Kachi Ghani Pure Mustard Oil, Amul Pure Ghee
**Atta, Rice & Grains:** Aashirvaad Shudh Chakki Atta, Aashirvaad Select Sharbati Atta, India Gate Basmati Rice Classic, Daawat Rozana Super Basmati Rice
**Salt, Sugar & Jaggery:** Tata Salt Iodised, Uttam Sulphurless Refined Sugar
**Pulses & Dal:** Tata Sampann Unpolished Arhar (Toor) Dal, Tata Sampann Unpolished Moong Dal, Tata Sampann Unpolished Chana Dal, Fortune Besan (Gram Flour)
**Spices & Masala:** MDH Garam Masala, Everest Turmeric (Haldi) Powder, Everest Tikhalal Chilli Powder, Catch Coriander (Dhaniya) Powder
**Dairy & Bread:** Amul Taaza Homogenised Toned Milk, Amul Pasteurised Salted Butter, Amul Processed Cheese Slices, Amul Masti Dahi (Curd)
**Breakfast & Cereals:** Kellogg's Corn Flakes Original, Quaker Rolled Oats
**Breakfast & Spreads:** Kissan Mixed Fruit Jam
**Tea & Coffee:** Brooke Bond Red Label Tea, Tata Tea Gold, Nescafe Classic Instant Coffee
**Health Drinks:** Cadbury Bournvita Chocolate Health Drink
**Cold Drinks & Juices:** Real Fruit Power Mixed Fruit Juice, Coca-Cola Soft Drink
**Noodles & Pasta:** Maggi 2-Minute Masala Instant Noodles (Pack of 4)
**Sauces & Condiments:** Kissan Fresh Tomato Ketchup
**Biscuits & Cookies:** Parle-G Gold Glucose Biscuits, Britannia Good Day Cashew Cookies, Sunfeast Dark Fantasy Choco Fills
**Snacks & Namkeen:** Haldiram's Aloo Bhujia, Lay's India's Magic Masala Potato Chips
**Personal Care:** Dove Cream Beauty Bathing Bar (Pack of 3), Dettol Original Germ Protection Bathing Soap (Pack of 4), Colgate Strong Teeth Anticavity Toothpaste, Head & Shoulders Cool Menthol Anti-Dandruff Shampoo, Parachute 100% Pure Coconut Hair Oil, Nivea Soft Light Moisturising Cream
**Household & Cleaning:** Surf Excel Easy Wash Detergent Powder, Ariel Matic Top Load Liquid Detergent, Vim Dishwash Liquid Gel Lemon, Lizol Disinfectant Surface & Floor Cleaner Citrus, Harpic Power Plus Toilet Cleaner, Dettol Antiseptic Disinfectant Liquid, Good Knight Gold Flash Liquid Vaporiser Refill (Pack of 2)

---

## 📸 Add Your Product Photos

1. Create an `images/` folder inside `RAJPUTMARTS/`
2. Add your product photos with these names:
   - `rice.jpg`, `atta.jpg`, `dal.jpg`, `rajma.jpg`, `suji.jpg`
   - `potato.jpg`, `onion.jpg`, `tomato.jpg`, `vegetables.jpg`
   - `milk.jpg`, `dairy.jpg`, `eggs.jpg`
   - `oil.jpg`, `ghee.jpg`
   - `spices.jpg`, `sugar.jpg`, `jaggery.jpg`
   - `snacks.jpg`, `sweets.jpg`
   - `soap.jpg`, `care.jpg`
3. Image size: 300x300 or 500x500 pixels (.jpg, .jpeg, .png)
4. If no image found, placeholder image will show automatically

---

## 🔐 Owner (Admin) Panel

Click **Login / Owner** → Enter `admin` / `admin123`

From Owner Panel you can:
- View dashboard stats (total orders, sales, pending orders, products, customers)
- Manage all orders — change status (Pending → Delivered), mark paid/pending
- Add, edit, delete products with price, stock, image
- View/print billing invoices
- View all customer details, orders, total spent
- Track live deliveries on map
- View the **Activity Log** (logins, OTP requests, password resets, order placements, product changes)
- Change store settings (name, GST, tax, delivery charge, UPI ID)
- Reset all data (delete everything)

---

## ✏️ Change Item Rate / Stock

**Option 1 — In the app (easy):**
Owner login (`admin` / `admin123`) → **Products** → click **Edit** on the item → change **Price** and **Stock** → **Save**.
The change is saved in that browser immediately.

**Option 2 — In the code (permanent default):**
Open `index.html` and find `const DEFAULT_PRODUCTS = [` (around line 685). Each line
looks like:
```
{ id:1, cat:'Cooking Oil & Ghee', name:'Fortune Sunlite Refined Sunflower Oil', ..., price:135, stock:50, ... }
```
Change `price:` and `stock:` as needed. Make the same edit in
`brands/JaiFortune/index.html` and `brands/Rakeshes/index.html`, then re-run `deploy.ps1`.
Because the app remembers values in the browser's localStorage, use
Owner Panel → Settings → **Reset All Data** once after a code change to load the new defaults.

---

## 📱 Install as Mobile App (PWA)

After publishing online:
1. Open website in mobile Chrome
2. "Install RAJPUTMARTS App" button appears at bottom
3. Click → App installs to home screen like a real app

---

## 🌐 Publish Online (Get a Live Link)

### Option 0: 1-Click Auto Deploy (deploy.ps1)
1. [github.com/settings/tokens/new](https://github.com/settings/tokens/new) → Note: `rajputmarts`, Expiration: 30 days, scope **`repo`** tick karein → Generate → token copy karein
2. Is folder mein run karein:
   ```
   powershell -ExecutionPolicy Bypass -File deploy.ps1
   ```
3. Token paste karein → repo ban jayega, files upload hongi, Pages enable hoga
4. Live link: `https://<your-username>.github.io/rajputmarts/`

### Option 1: Netlify (Free — Easiest)
1. Go to [netlify.com](https://netlify.com) → Sign Up (Free)
2. "Add new site" → "Deploy manually"
3. Drag & drop your `RAJPUTMARTS/` folder
4. Live link: `rajputmarts-xyz.netlify.app`

### Option 2: GitHub Pages (Free — Permanent — Manual)
1. Go to [github.com](https://github.com) → Create repo `rajputmarts`
2. Upload all files (`index.html`, `manifest.json`, `sw.js`, `images/`, etc.)
3. Settings → Pages → Source: `main` branch
4. Live link: `yourname.github.io/rajputmarts/`

### Option 3: Vercel (Free)
1. Go to [vercel.com](https://vercel.com) → Sign Up
2. Import repo or upload folder
3. Live link: `rajputmarts.vercel.app`

---

## 🏢 Other Brands Included

Inside `brands/` folder:
- **JaiFortune/** — Complete Jai Fortune brand variant
- **Rakeshes/** — Complete Rakeshes brand variant

Each brand folder has its own `index.html`, `manifest.json`, and `sw.js` with different brand name, colors, and contact details.

---

## 💾 Data & Reset

- All data (products, orders, cart, settings, customers) saved in browser's **localStorage**
- To reset: Owner Panel → Settings → "Reset All Data"
- Or clear browser Local Storage keys starting with `rm_`

---

## 🖥️ Optional: Production Backend (Node.js)

A full Node.js/Express + SQLite backend is included in `server/` for real server with database and Stripe payments.

```bash
cd server
npm install
npm start
```

- Customer: `http://localhost:3000/customer`
- Admin: `http://localhost:3000/admin`
- Admin login: `admin@rajputmarts.com` / `admin123`

---

© 2026 RAJPUTMARTS. Built for your grocery business.
