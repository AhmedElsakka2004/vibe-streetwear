# ⚡ VIBE Streetwear — Full-Featured E-Commerce Web Application

![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Language](https://img.shields.io/badge/Bilingual-Arabic%20%7C%20English-emerald?style=for-the-badge)

A modern, high-performance, and responsive e-commerce web platform for trendy youth streetwear apparel (**VIBE Streetwear**). Built with **React.js**, **Tailwind CSS**, and **Vite**, featuring seamless **Arabic (RTL)** and **English (LTR)** bilingual support, state management, and direct WhatsApp checkout integration.

---

## ✨ Key Features

* **🌐 Dual-Language Support (Bilingual)**: Instant toggle between **Arabic (RTL)** and **English (LTR)** layouts, translating all product details, categories, UI elements, and invoices on the fly.
* **🛍️ Interactive Shopping Cart**: Slide-over drawer cart with real-time quantity modifiers, item removal, and persistent state using `LocalStorage`.
* **🚚 Free Shipping Calculator**: Dynamic progress bar informing customers of the remaining amount needed to unlock free delivery.
* **🏷️ Promo Code System**: Built-in coupon engine supporting instant discount validation (e.g. `VIBE2026` for 15% off).
* **❤️ Product Wishlist**: Save favorite items to a dedicated wishlist drawer and transfer them directly to the cart.
* **🔍 Quick View Modal**: Interactive product showcase featuring image galleries, color pickers, size selectors, stock status, and customer reviews.
* **📱 Automated Checkout & WhatsApp Integration**: Complete order placement workflow generating unique invoice IDs (`#VIBE-XXXXX`) and instant one-click order dispatch to WhatsApp.
* **🎨 Modern Streetwear Aesthetic**: Sleek dark theme with neon emerald/purple accents and custom scrollbars optimized for mobile and desktop screens.

---

## 🛠️ Tech Stack & Architecture

* **Frontend Library**: [React.js](https://reactjs.org/) (Functional Components, Hooks)
* **Styling & UI**: [Tailwind CSS v3](https://tailwindcss.com/) (Utility-first, Glassmorphism, Responsive Grid)
* **Build Tool**: [Vite](https://vitejs.dev/) (Fast HMR & Optimized Production Bundling)
* **State Management**: React Context API (`CartContext.jsx`)
* **Persistence**: Web Storage API (`localStorage`)
* **Typography**: Google Fonts ([Cairo Font](https://fonts.google.com/specimen/Cairo))

---

## 📂 Project Structure

```text
th/
├── public/
├── src/
│   ├── components/
│   │   ├── CartDrawer.jsx       # Shopping cart drawer & free shipping progress
│   │   ├── Categories.jsx       # Category filters, size pickers & sorting
│   │   ├── CheckoutModal.jsx    # Checkout form, payment method & WhatsApp invoice
│   │   ├── Footer.jsx           # Store footer, links & newsletter
│   │   ├── Hero.jsx             # Hero banner with promo tags & showcase
│   │   ├── Navbar.jsx           # Header, search bar, language switcher & cart badges
│   │   ├── ProductCard.jsx      # Product grid item card
│   │   ├── ProductModal.jsx     # Quick view modal dialog
│   │   ├── Toast.jsx            # Notification toast popups
│   │   └── WishlistDrawer.jsx   # Favorited products drawer
│   ├── context/
│   │   └── CartContext.jsx      # Global state (Cart, Wishlist, Coupon, Language)
│   ├── data/
│   │   └── products.js          # Product database, bilingual dictionary & coupons
│   ├── App.jsx                  # Main application component & product filtering
│   ├── index.css                # Tailwind CSS directives & custom styles
│   └── main.jsx                 # React root entry point
├── index.html                   # HTML template
├── package.json                 # Project dependencies & scripts
├── tailwind.config.js           # Tailwind CSS theme configuration
└── vite.config.js               # Vite configuration (Port 3000)
```

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally on your machine:

### Prerequisites
Make sure you have **Node.js** (v18 or higher) installed on your system.
* Download Node.js: [https://nodejs.org/](https://nodejs.org/)

### 1. Clone or Download the Repository
```bash
git clone https://github.com/your-username/vibe-streetwear.git
cd vibe-streetwear
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Run the Development Server
```bash
npm run dev
```

Open your browser and navigate to:
👉 **`http://localhost:3000`**

### 4. Build for Production
To generate a production-ready optimized build in the `dist/` folder:
```bash
npm run build
```

---

## 💳 Test Coupon Codes

Use these discount codes in the cart drawer to test coupon functionality:

| Coupon Code | Discount | Description |
| :--- | :--- | :--- |
| **`VIBE2026`** | **15% OFF** | 15% Youth Discount Coupon |
| **`WELCOME10`** | **10% OFF** | 10% Welcome Discount for New Customers |

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  Crafted with ❤️ for <strong>VIBE Streetwear</strong>
</div>
