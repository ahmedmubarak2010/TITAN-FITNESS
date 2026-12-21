# Titan Fitness

A static website concept for a fictional fitness club, built from the original Google Stitch designs and organized for easy deployment.

## Pages

- `index.html` — desktop-first landing page (responsive layout).
- `mobile.html` — dedicated mobile landing-page concept.
- `assets/images/` — shared image assets used by both pages.
- `assets/titan-favicon.svg` — custom Titan Fitness browser tab icon.
- Iconify web component for interface icons.
- OpenStreetMap embed showing the general Shebin El-Kom area (no exact gym pin).

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

This is a static HTML project; no build command or package installation is required.

### GitHub Pages
1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. GitHub Pages will publish the site. The main page is `index.html`.

You can also import the repository into Vercel or Netlify as a static site. Use the repository root as the project directory and leave the build command empty.

## Notes

- This is a fictional portfolio/demo project. Gym details, plans, prices, testimonials, schedules and contact information are illustrative placeholders, not real business information.
- Tailwind CSS is loaded from its CDN, so an internet connection is needed for the styling.
