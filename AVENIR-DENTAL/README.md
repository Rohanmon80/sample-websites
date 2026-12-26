# AVENIR DENTAL
Fictional dental clinic website and appointment booking demo by Crafnex.

## Local preview
Open the AVENIR-DENTAL folder in VS Code. Run:
```powershell
python -m http.server 5500
```
Open http://localhost:5500/. Stop with Ctrl+C. No dependencies or build required.

## GitHub and Vercel
Place AVENIR-DENTAL inside your existing sample-websites repository. From that repository root:
```powershell
git add AVENIR-DENTAL
git commit -m "Add Avenir Dental demo website"
git push origin main
```
Create a new Vercel project from the existing repository. Root Directory: AVENIR-DENTAL. Preset: Other. Build Command: empty. Output Directory: . if an override is needed. No environment variables.

## Source
index.html, style.css, app.js, assets/ (AI-generated illustrative photos).
The six sample services, date/time selections and confirmation are front-end only. No patient data, real appointment, email, medical service or payment is collected or transmitted. For real deployment, use verified clinic information and a secure, compliant scheduling integration.
