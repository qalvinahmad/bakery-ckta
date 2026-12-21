<p align="center"><img src="images/icon.png" width="112" alt="BakeryOS icon"></p>

<h1 align="center">BakeryOS</h1>

<p align="center">One app to run a bakery: point of sale, kitchen board, orders, ingredient stock, recipes, staff, customers and WhatsApp.</p>

<p align="center"><img src="images/promo.gif" width="720" alt="BakeryOS preview"></p>

<p align="center"><a href="https://bakery-cashflow-oadi.vercel.app">Open the app</a> · <a href="images/promo.mp4">Watch the promo video (MP4)</a></p>

## Features

**Sales**
- **Point of sale.** Product catalog with photos, cart, discounts, cash, bank transfer, QRIS or custom payment methods, automatic change, loyalty points, and receipts that can be sent over WhatsApp.
- **Orders and pre-orders.** Walk-in, pre-order, custom and WhatsApp orders in one list, with filters, deposit or paid-in-full status, and a countdown to pickup.
- **WhatsApp.** Inbox, template replies, and messages that turn into orders in one step.

**Kitchen and stock**
- **Production board.** Waiting, Mixing, Proofing, Baking and Packing stages that advance on each stage's timer, per order or per batch, with a QC checklist.
- **Daily production plan.** How much of each item to bake, worked out from sales history and tomorrow's pre-orders.
- **Ingredient stock with FEFO.** Batches with expiry dates, low-stock alerts, stock counts, waste records, and draft purchase orders to suppliers.
- **Recipes and cost of goods.** Ingredients per product, unit cost, margin and shelf life.

**Store and team**
- **Staff.** Shifts, face and fingerprint attendance, leave, payroll and performance scores.
- **Customers.** Directory, loyalty points, deposits, campaigns and reviews.
- **Reports.** Sales, cost of goods, margin, waste, monthly report and XLSX export.
- **Multiple outlets.** A central kitchen and outlets, with stock transfers between them.
- **PWA and Android.** Installs on a cashier tablet or a phone.

## Screens

| | |
|---|---|
| ![Kitchen board](images/previews/preview-1.png) | ![Point of sale](images/previews/preview-2.png) |
| ![Order management](images/previews/preview-3.png) | ![Products, recipes and cost](images/previews/preview-4.png) |
| ![Ingredient stock and expiry](images/previews/preview-5.png) | ![Customers](images/previews/preview-6.png) |

The images and video were captured from the BakeryOS app running in a browser with sample data. The interface is in Indonesian, the language of the bakery it was built for. Product photos are the app's own. Customer, staff and order names and all sales figures are sample data, not a real store's records.

## Built with

React 19 · TypeScript · Vite · Zustand · Supabase (PostgreSQL, Auth, Storage) · GSAP · a separate WhatsApp server (Node.js) · face recognition for attendance · PWA and Android WebView · Vercel.

## Source code

This repository is the BakeryOS showcase. The source code lives in a private repository and can be shown on request.

![BakeryOS private repository](images/github-private.png)
