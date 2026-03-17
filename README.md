# 🪡 Virasat Textiles — WhatsApp Shop

A clean, mobile-first single-page shopping website built with pure HTML, CSS & Vanilla JavaScript.
No backend. No frameworks. Deployable on GitHub Pages in minutes.

## ✨ Features
- 90 dummy products across 9 textile categories
- Quantity selector (+/−) per product
- Order via WhatsApp — pre-filled message + redirect
- Live search bar (filters by name, description, or category)
- Category filter pills + sticky top nav
- Toast notification on order click
- Wishlist toggle (UI only)
- Mobile-first responsive layout
- Fallback images if local images are missing

## 📁 Folder Structure
```
textile-store/
├── index.html
└── assets/
    ├── scarves/          1.jpg … 10.jpg
    ├── sarees/           1.jpg … 10.jpg
    ├── dress-materials/  1.jpg … 10.jpg
    ├── handkerchiefs/    1.jpg … 10.jpg
    ├── scrunchies/       1.jpg … 10.jpg
    ├── bedsheets/        1.jpg … 10.jpg
    ├── pillow-covers/    1.jpg … 10.jpg
    ├── curtains/         1.jpg … 10.jpg
    └── shirts/           1.jpg … 10.jpg
```

## 📱 WhatsApp Setup
In index.html find:
```js
const WA_NUMBER = '91XXXXXXXXXX';
```
Replace with your number including country code (no +, no spaces).
Example: 919876543210

## 🚀 Deploy to GitHub Pages

1. Create a PUBLIC GitHub repo named `textile-store`
2. Run:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/textile-store.git
git push -u origin main
```
3. Go to repo → Settings → Pages → Source: main / (root) → Save
4. Live at: https://YOUR_USERNAME.github.io/textile-store/

## 🛠 Add Your Images
Place product images as 1.jpg through 10.jpg inside each assets/<category>/ folder.
Until then, Unsplash fallback images display automatically.
