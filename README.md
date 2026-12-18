# Hemendra Patidar — Personal Branding Website

A responsive, single-page personal portfolio built with plain HTML, CSS and JavaScript. No framework, package installation, build step or subdirectories are required.

## Files (all in the project root)
- `index.html` — page structure and content
- `styles.css` — responsive visual design
- `script.js` — mobile navigation, copy-email interaction and current year
- `hemendra-photo.jpg` — supplied profile portrait
- `Hemendra-Patidar-CV.pdf` — supplied CV for download

## Preview locally
Open `index.html` in a browser. For a local server, run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Deploy to GitHub + Vercel
1. Create a new GitHub repository (for example, `hemendra-patidar-portfolio`).
2. Upload all six files directly into the repository root. Do not place them in a folder.
3. In Vercel, choose **Add New → Project**, import the repository.
4. Use **Other** as the framework preset. Leave Build Command and Output Directory empty (or use `.` as the output directory if Vercel requires a value). No install command is needed.
5. Deploy. Vercel will serve `index.html` as a static site.
6. For future changes, edit the files in GitHub and commit; Vercel will redeploy automatically.

## Recent update — IIM Lucknow programme
The Continuous Learning section now highlights that Hemendra is currently pursuing the Strategic Program in Project Management & Leadership at the Indian Institute of Management Lucknow. It explains the professional capabilities he is aiming to strengthen alongside his SAP experience: strategic project thinking, leadership and stakeholder alignment, planning and governance, and change and decision management. These are presented as development goals, not as claims of completed programme outcomes.

## Before publishing
- The supplied CV lists ALIMCO as the current employer from 03 Dec 2025. The LinkedIn text supplied separately lists JBF Bahrain as current. The website uses the CV timeline and flags this for verification in the experience section. Confirm the current role and dates before making the site public.
- Review the phone number and email shown in the contact section before publishing.
- The website intentionally excludes sensitive personal details from the CV (date of birth, passport number, family details and home address).
- The IIM Lucknow programme is presented as currently in progress. Confirm the official programme title and current status before publishing.
- The portfolio does not claim SAP certifications beyond the learning achievements visible in the supplied LinkedIn text.

## Customisation
Edit text directly in `index.html`. Update colours near the top of `styles.css` in the `:root` block. Keep all assets at the repository root so the site remains free of subdirectories.
