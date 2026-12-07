# Nurat Lawal portfolio

Static site: `index.html` (no build step) plus `Nurat_Lawal_CV_DevOps.docx`.

## 1. Fill in your links
Open `index.html`, find `CONFIG` near the bottom, and add your GitHub profile, the Zuri Market repo URL, and links to the architecture diagram and Grafana screenshots. Empty values show as "Link to be added" (or are hidden), so nothing broken goes live.

## 2. Preview locally
Double-click `index.html`, or run `python3 -m http.server` in this folder and open http://localhost:8000.

## 3. Deploy (GitHub Pages)
1. Create a public repo, e.g. `nurat-portfolio`, and push these files to `main`.
2. Repo Settings > Pages > Deploy from branch > `main` / root.
3. Your site appears at `https://<username>.github.io/nurat-portfolio/`.
Netlify also works: drag this folder onto app.netlify.com/drop.

## 4. Custom domain (optional)
Buy a domain, then add it under Pages > Custom domain (GitHub) or Domain management (Netlify) and follow the DNS prompts.

## Notes
- The contact form checks the fields, then opens the visitor's email app. To receive messages without that step, connect a form service (e.g. Formspree) later.
- The CV file contains your phone number. Remove it from the CV, or delete the Download CV link, if you don't want it public.
