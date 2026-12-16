# GCB Bank PLC Web Showcase

A React + Vite + Tailwind CSS + Firebase web application for GCB Bank PLC featuring Personal & Business banking navigation, App Store & Google Play download showcase, October 2026 tariff notices, indicative FX converter, searchable branch/ATM directory, PDF document library, and Live Chat with customer support & verified admin management.

## Deploying to GitHub Pages from a branch

The production build is prepared for GitHub Pages to publish the committed `docs/` folder directly from a branch. No GitHub Actions workflow is used. Each time you update the site, build and commit the updated `docs/` output along with your source changes.

1. Install dependencies and build the static site:
   ```bash
   npm install
   npm run lint
   npm run build
   ```
   Vite writes the production site to `docs/`.
   On Windows, if npm cannot run scripts from a folder whose path contains `&`, use:
   ```powershell
   node .\node_modules\typescript\bin\tsc --noEmit
   node .\node_modules\vite\bin\vite.js build
   ```

2. If you have not created a GitHub repository yet, create an empty repository, then initialize and push this folder:
   ```bash
   git init -b main
   git add .
   git commit -m "Prepare site for GitHub Pages"
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
   For an existing Git repository, commit and push the source and generated site to the branch you want to publish:
   ```bash
   git add .
   git commit -m "Update GitHub Pages site"
   git push
   ```

3. In the GitHub repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select your branch and the `/docs` folder, then save.

4. To use Google Sign-In or Firebase Authentication on the published site, add the GitHub Pages hostname (for example, `<your-username>.github.io`) under **Firebase Console → Authentication → Settings → Authorized domains**. GitHub Pages serves static files only; Firebase services must be configured and secured separately.

## Local Development

```bash
npm install
npm run dev
```

Typecheck and build:

```bash
npm run lint
npm run build
```
