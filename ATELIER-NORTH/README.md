# ATELIER NORTH — Modern essentials

An original fictional fashion store demo for Crafnex. AI-generated product imagery and sample USD prices.

## Run locally
Open ATELIER-NORTH in VS Code or Antigravity. Run:
```powershell
python -m http.server 5500
```
Visit http://localhost:5500. Press Ctrl+C to stop.

## GitHub
Copy ATELIER-NORTH into your existing sample-websites repository. From the repository root:
```powershell
git add ATELIER-NORTH
git commit -m "Add Atelier North ecommerce demo"
git push origin main
```

## Vercel
Import sample-websites as a new project. Name: crafnex-atelier-north. Root Directory: ATELIER-NORTH. Application Preset: Other. No build command; output directory "." if required.

## Implementation
Buildless HTML, CSS, JS and local WebP assets; Google Fonts optional with fallbacks. Product search, category and saved filters, price sorting, size-level stock, sold-out products, cart, shipping calculation, simulated checkout and browser-local order history. A successful sample order decrements local stock. Use Reset demo data at the bottom to restore initial stock. No personal data or payment is collected.

## Production upgrade
This is frontend-only and not a production ecommerce platform. The inventory, cart and orders live in one browser's localStorage. Do not treat client-side stock or totals as authoritative. For a real shop, replace them with a database and server-side API, authenticated customer/admin roles, atomic stock reservation, order creation and server-side payment verification through a legitimate payment provider. Never collect card numbers or trust a browser's payment success flag.
