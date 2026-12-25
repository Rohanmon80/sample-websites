# BRIGHTNEST — Cleaning Services
Fictional cleaning business showcase by Crafnex.

## Open in VS Code or Antigravity
Extract the ZIP and open the BRIGHTNEST folder.
Run the following in the terminal:
```powershell
python -m http.server 5500 --bind 127.0.0.1
```
Open http://127.0.0.1:5500. Stop the server with Ctrl+C.
No npm install or additional packages are required.

## Deploy via GitHub and Vercel
Copy the BRIGHTNEST folder alongside AUREL and VELORA in your existing repository.
From the repository root run:
```
git add BRIGHTNEST
git commit -m "Add Brightnest cleaning demo website"
git push origin main
```
Create a separate Vercel project importing the same repository. Select the BRIGHTNEST root folder containing index.html, preset Other, override build command to empty, output directory ".". Ensure the hosting plan permits your intended commercial use.

## Demo
The calculator uses fictional base rates, extra costs and frequency discounts (base price only).
The booking preview uses a chosen date/time and the quote total. No data is saved or submitted to a business, no backend, payment gateway or real booking. All photos are generated concept assets.
