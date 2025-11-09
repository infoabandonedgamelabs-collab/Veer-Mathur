# Veer Mathur — Portfolio

A one‑page portfolio built with Vite + React + Tailwind.

## Local setup
1. Install Node.js 18+
2. In the project folder, run:
   ```bash
   npm install
   npm run dev
   ```
   Open the dev URL shown in your terminal.

## Build
```bash
npm run build
npm run preview
```

## Deploy (choose one)

### (A) GitHub Pages (static)
1. Create a new GitHub repo and push this project.
2. Add this to `vite.config.js` if your repo is public at `https://<user>.github.io/<repo>`:
   ```js
   export default defineConfig({
     plugins: [react()],
     base: '/<repo>/',
   })
   ```
3. Commit and push. In GitHub, go to **Settings → Pages** and select **Deploy from a branch** using the `gh-pages` branch created by **Actions** below.
4. Add a workflow file `.github/workflows/gh-pages.yml` with:
   ```yaml
   name: Deploy Vite to GH Pages
   on:
     push:
       branches: [ main ]
   jobs:
     build-deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: 20
         - run: npm ci
         - run: npm run build
         - uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./dist
   ```

### (B) Netlify (recommended, zero config)
1. Create a Netlify account and click **Add new site → Deploy manually**.
2. Drag & drop the `dist/` folder (after running `npm run build`) or connect your Git repo.
3. Build command: `npm run build`  |  Publish directory: `dist`.

### (C) Vercel
1. Import the Git repo in Vercel.
2. Framework preset: **Vite**. Build command: `npm run build`. Output: `dist`.
3. Deploy.

## Updating your resume
Replace `public/Veer_Mathur_Resume.pdf` with your latest resume. The navbar **Resume** button will always point to it.

## Custom domain
- On Netlify or Vercel, add a custom domain in project settings and update DNS (CNAME or A records).

## Edit content
- Main page content is in `src/App.jsx`.
- YouTube channel is set in `channelUrl`.
- Featured film embed uses the YouTube video ID in the `<iframe>`.
