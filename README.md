# 🥕 Choice Market — Grocery Store Landing Page

A bright, responsive one-page website for **Choice Market**, an online grocery store in Samarkand. 🛒 It shows product categories, popular products with prices in UZS, the store's benefits, an about block with animated counters and a contact form, and every "order" button leads to Telegram. Light and dark themes are included. 🌙

Plain **HTML, CSS and JavaScript**. No build step, no frameworks, no packages. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font%20Awesome-6.5-528DD7.svg?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome 6.5">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [✏️ Customizing](#️-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- ⏳ **Branded loader** that fades out once the page has loaded.
- 🧭 **Sticky navbar** with smooth scrolling to every section and a hamburger menu on mobile.
- 🌙 **Light / dark theme** toggle, remembered in `localStorage`.
- 🔢 **Animated counters** (products, customers, orders) in the hero and about blocks.
- 🍎 **Six categories:** fruits & vegetables, bakery, dairy, meat, sweets and beverages.
- 🏷 **Product cards** with discount, sale, new and bestseller badges, star ratings and old/new prices in UZS.
- 🛒 **"Add to Cart" feedback:** the button turns green and says "Added!" for a moment.
- ✉️ **Contact form** with required name and phone fields and a "Sent!" confirmation.
- ✈️ **Telegram everywhere:** navbar button, hero, "More Products", contact card and a floating "Order via Telegram" button on phones.
- 🎞 **Scroll-reveal animations** for cards, plus a back-to-top button.
- 🖼 **Image fallbacks:** if a photo fails to load, a Font Awesome icon takes its place.
- 📱 **Responsive** from wide desktops down to 390 px phones.

## 📸 Screenshots

### 🖥 Desktop

| Hero | Loader |
| :---: | :---: |
| ![Hero](./screenshots/hero.png) | ![Loader](./screenshots/loader.png) |

| Categories | Popular products |
| :---: | :---: |
| ![Categories](./screenshots/categories.png) | ![Products](./screenshots/products.png) |

| Why Choice Market | About us with counters |
| :---: | :---: |
| ![Features](./screenshots/features.png) | ![About](./screenshots/about.png) |

| Contact | Footer |
| :---: | :---: |
| ![Contact](./screenshots/contact.png) | ![Footer](./screenshots/footer.png) |

### 🛒 Interactions

| "Add to Cart" pressed | Empty form: required field |
| :---: | :---: |
| ![Added to cart](./screenshots/add-to-cart.png) | ![Form validation](./screenshots/contact-error.png) |

| Message sent |
| :---: |
| ![Message sent](./screenshots/contact-sent.png) |

### 🌙 Dark theme

| Hero | Products | Contact |
| :---: | :---: | :---: |
| ![Dark hero](./screenshots/dark-hero.png) | ![Dark products](./screenshots/dark-products.png) | ![Dark contact](./screenshots/dark-contact.png) |

### 📱 Mobile (390 px)

| Hero | Menu | Categories |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-hero.png" alt="Mobile hero" width="240"> | <img src="./screenshots/mobile-menu.png" alt="Mobile menu" width="240"> | <img src="./screenshots/mobile-categories.png" alt="Mobile categories" width="240"> |

| Products | Contact | Dark theme |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-products.png" alt="Mobile products" width="240"> | <img src="./screenshots/mobile-contact.png" alt="Mobile contact" width="240"> | <img src="./screenshots/mobile-dark-products.png" alt="Mobile dark theme" width="240"> |

<details>
<summary>📜 The whole page in one picture</summary>

![Full page](./screenshots/full-page.png)

</details>

## 🧭 Page Sections

| Anchor | Section | What it shows |
| --- | --- | --- |
| `#home` | 🏠 Hero | Headline, three counters, "Shop Now" and Telegram buttons |
| `#categories` | 🗂 Categories | Six photo cards with product counts |
| `#products` | 🛍 Products | Six popular products with badges, ratings and prices |
| — | 💎 Benefits | Fast delivery, quality guarantee, best prices, 24/7 support |
| `#about` | ℹ️ About Us | Store story, checklist and four animated stats |
| `#contact` | 📞 Contact | Address, Telegram, working hours and a message form |

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-choice-market.git
cd html-choice-market
```

### 2️⃣ Run it

Open `index.html` in a browser. It works straight from disk.

Or serve the folder with any static web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

🌐 Product photos (Unsplash) and icons (Font Awesome CDN) load from the internet; offline, the image fallbacks show icons instead.

## ✏️ Customizing

- 🛍 **Products and categories** are plain HTML cards in `index.html` (`.category-card`, `.product-card`): change the photo, name, badge and price.
- ✈️ **Telegram link:** replace `https://t.me/choicemarket` in `index.html`.
- 🎨 **Colours** are CSS custom properties at the top of `assets/style.css`; the dark palette lives under `[data-theme="dark"]`.
- 📨 **The contact form** only shows a confirmation; connect it to your own backend or a Telegram bot to receive messages.

## 🗂 Structure

```
html-choice-market/
├── index.html          # The whole page: loader, navbar, hero, categories, products, benefits, about, contact, footer
├── assets/
│   ├── style.css       # Design tokens, light/dark themes, layout, animations, responsive rules
│   └── script.js       # Loader, theme toggle, mobile menu, smooth scroll, reveal, counters, cart and form feedback
├── screenshots/        # Pictures used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections and anchors.
- 🎨 **CSS3:** custom properties, Grid and Flexbox, keyframe animations, media queries.
- ⚙️ **Vanilla JavaScript:** no libraries, no build.
- 🔣 **[Font Awesome 6.5](https://fontawesome.com)** icons from cdnjs.
- 📷 **[Unsplash](https://unsplash.com)** product photos.

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🧺 a real cart with a counter and a Telegram order summary;
- 🔎 a product search and category filter;
- 🌍 an Uzbek / Russian language switch.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov. Photos: [Unsplash](https://unsplash.com/license). Icons: [Font Awesome Free](https://fontawesome.com/license/free).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
