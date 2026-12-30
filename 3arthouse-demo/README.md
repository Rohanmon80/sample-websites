# 3 Art House — Crafnex concept demo

A fully responsive, independent front-end design concept for the arts and culture venue. It is **not** the official website. Branding is a pitch reference, photography is AI-generated concept imagery, and all events, dates and prices in this prototype are illustrative. Replace these with approved content before a public launch.

## Run locally (Windows)
1. Extract the ZIP.
2. Open the extracted `3arthouse-demo` folder in VS Code.
3. Open `index.html` in your browser, or use the Live Server extension.
4. Alternatively, in PowerShell from the folder, run `python -m http.server 5500` and open http://localhost:5500.

No npm install or build step is required.

## Deploy to Vercel
Push the contents of this folder to a GitHub repository. Import the repository in Vercel, select the **Other** framework preset, leave build command empty, and deploy the folder containing index.html.

## Features
- Responsive navigation and original editorial UI.
- Event category filters, search, expandable event catalogue and date selection.
- Interactive ticket quantity and illustrative GST/service-fee calculation.
- Simulated checkout with local browser booking history.
- Artist showcase, partnership offers, contact enquiry preview, directions and Instagram links.
- Keyboard-accessible navigation and modal dialogs; reduced-motion support.

## Production integration
No live booking, payment, authentication, seat inventory, email, or admin dashboard is connected. Contact and checkout forms intentionally do not transmit personal information. The browser stores only sample ticket metadata, not name or email. Replace illustrative fees and events with the venue's actual data. To go live, obtain approval to use the venue's brand and imagery, connect its Wix event system or a custom backend, and configure validated payment webhooks, inventory and email services.
