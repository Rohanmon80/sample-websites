# AVENOR — Real Estate
A fictional luxury real estate website concept by Crafnex.

## Run in VS Code / Antigravity
Extract the ZIP and open the AVENOR folder containing index.html. Run:
```powershell
python -m http.server 5500 --bind 127.0.0.1
```
Open http://127.0.0.1:5500. Stop the server with Ctrl+C.
No npm installation or additional dependencies are required.

## Add to your sample-websites Git repository
Copy AVENOR into your existing repository, alongside AUREL, VELORA and BRIGHTNEST.
From the repository root:
```
git add AVENOR
git commit -m "Add Avenor real estate demo"
git push origin main
```
For Vercel, import the same repo as a new project. Root directory AVENOR, preset Other, empty overridden build command, output directory ".". Choose a plan that permits your intended use.

## Features
Buy/rent tabs, location and keyword search, type, price and bedroom filters, price sorting, persistent favourites using browser localStorage, viewing appointment preview. All properties, prices and neighbourhood descriptions are fictional; all images are generated. No actual listings, backend, payments or appointment requests.
