# ÉLYRA — Fine Jewelry
Fictional luxury jewelry storefront concept by Crafnex.

## Run locally
Open ELYRA in VS Code. Run `python -m http.server 5500` and open http://localhost:5500/.
No dependencies or build are required. Stop with Ctrl+C.

## Publish to GitHub and Vercel
Move ELYRA into the sample-websites repository. From its root:
```powershell
git add ELYRA
git commit -m "Add Elyra jewelry demo"
git push origin main
```
Import the repository as a new Vercel project; set Root Directory to ELYRA, preset Other, Build Command empty, Output Directory . if needed. No environment variables.

## Files
index.html, style.css, app.js, assets/ (generated jewelry imagery).

This is a client-side demonstration. Products, prices and branding are fictional, carts and wishlists use local storage. Checkout is simulated; no orders, payment, customer details, real stock or shipping are processed. To use commercially, add verified product data, real checkout, inventory, backend and a verified contact/WhatsApp number.
