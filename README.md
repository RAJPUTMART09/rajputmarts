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

## 🛒 Complete Items List (50+ Products)

**Grains & Pulses:** Basmati Rice, Sona Masoori Rice, Wheat Atta, Toor Dal, Moong Dal, Rajma, Chana Dal, Urad Dal, Masoor Dal, Suji

**Fresh Vegetables:** Potato, Onion, Tomato, Spinach, Cauliflower, Cabbage, Carrot, Green Chili, Ginger, Garlic

**Dairy & Eggs:** Milk, Paneer, Curd, Eggs, Butter, Cheese

**Oil & Ghee:** Mustard Oil, Desi Ghee, Refined Oil, Coconut Oil, Sesame Oil

**Spices & Condiments:** Turmeric, Red Chili, Coriander, Cumin, Garam Masala, Black Pepper, Salt, Sugar, Jaggery

**Snacks & Sweets:** Namkeen, Soan Papdi, Biscuits, Sev, Rusk

**Personal Care:** Bath Soap, Washing Powder, Toothpaste, Shampoo, Dish Wash Bar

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
- Change store settings (name, GST, tax, delivery charge, UPI ID)
- Reset all data (delete everything)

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
