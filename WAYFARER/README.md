# WAYFARER — Curated Journeys
A fictional travel agency portfolio demo by Crafnex.

## Run locally
Open the WAYFARER folder in VS Code and run:
```powershell
python -m http.server 5500
```
Open http://localhost:5500/ in your browser. Stop with Ctrl+C.
No npm installation or build is required.

## GitHub and Vercel
Place the WAYFARER folder inside your existing sample-websites repository.
From the repository root:
```powershell
git add WAYFARER
git commit -m "Add Wayfarer travel demo"
git push origin main
```
Import the repository as a new Vercel project. Choose WAYFARER as Root Directory, Other as preset, leave Build Command empty, and set Output Directory to . if an override is needed. No environment variables are required.

## Source
- index.html: page content
- style.css: responsive visual design
- app.js: filters, itinerary dialog, saved trips and trip planner
- assets/: locally included generated scenic images

All packages, prices and enquiries are illustrative. There is no live booking, payment or backend and no personal data is sent. Saved journeys stay in local browser storage.
