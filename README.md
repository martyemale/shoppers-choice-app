# Shopper's Choice

A mobile-first web app for running stock, sales and suppliers at a family distribution business in Nigeria. It's one HTML file: no server, no install, no build step.

> **All data in this app is sample data.** The products, prices, quantities, suppliers and activity are made up for demonstration. None of it is real business data.

![Screenshot placeholder: add screenshot here](docs/screenshot.png)

## Features

- **Home:** total stock value, today's sales, a low-stock count, and recent activity
- **Products:** searchable product list with selling price and a LOW/OK stock tag based on each item's reorder level
- **Record a sale:** pick a product and quantity, see available stock and a running total in naira, then confirm
- **Insights:** best sellers, slow movers, staples, seasonal stocking prompts, and monthly trends
- **Suppliers:** distributors and what each one supplies
- **Customers who owe money:** placeholder screen for tracking sales on credit (not built yet)

## Run it

**Locally:** download `index.html` and open it in any browser. It works offline once loaded.

**GitHub Pages:**
1. Repo **Settings** → **Pages**
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)` → **Save**
3. The site appears at `https://martyemale.github.io/shoppers-choice-app/`

## Limits

- Sales you record last only for the session. Reloading the page restores the sample data.
- There's no login, no backend, and no sync between devices.

## Stack

HTML, CSS and vanilla JavaScript in a single file. No dependencies.
