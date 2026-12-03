# Anis Halabi — GitHub Pages portfolio

A dependency-free HTML, CSS and JavaScript portfolio. No npm, build process, database, subscriptions or API keys needed. Open `index.html` locally for a preview.

## Publish at https://aniscoding.github.io/

1. Sign in to GitHub as AnisCoding. Create a new **public** repository named exactly `aniscoding.github.io` (if it already exists, inspect it before changing anything).
2. Extract this ZIP. Upload the extracted files and folders to the repository root. Preserve the `assets/` directory. Commit to `main`.
3. Open repository **Settings → Pages → Build and deployment**. Source: **Deploy from a branch**. Branch: `main` and `/ (root)`. Save.
4. When GitHub reports deployment success, open https://aniscoding.github.io/. The URL is not live until deployment finishes.

Official guide: https://docs.github.com/en/pages/quickstart

## Maintain

- `content.js` contains editable project descriptions, gallery filenames, skills, certificates and contact settings. To change the visible headline, experience or footer, edit `index.html`.
- Add your public-approved portrait to `assets/` and set `photo:'your-photo.jpg'` in `content.js`. The current AH monogram is a placeholder.
- The five project galleries use the 20 newly supplied WebP images, unchanged except for normalized filenames. Project 1, Project 2 and Project 3 are separate Power BI galleries grouped under professional experience. Shopper and Roblox are independent galleries. Review all images for public-use permission and personal identifiers before publishing.
- The supplied CV and two certificates are included as PDFs. Review them for phone numbers, credential identifiers, personal email and other information before publishing. IC3 is listed without a PDF. The ISS internship is listed by year because CV/LinkedIn dates differ.
- Theme is saved in the visitor's browser. There is no server database or private admin login. Update content directly through GitHub's file editor and commit changes for automatic redeployment.
- A different root `.github.io` hostname requires a matching GitHub account or organization name. GitHub Pages project paths are also supported, for example `aniscoding.github.io/portfolio/`.
