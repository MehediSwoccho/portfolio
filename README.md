# Md. Mehedi Hasan — Portfolio

A single-file portfolio site (`index.html`, self-contained, no build step needed).

## Option A — GitHub Pages (recommended, uses your existing GitHub)

1. Go to https://github.com/new
2. Repository name: `MehediSwoccho.github.io` (must exactly match your GitHub username, replace if different)
3. Set it to **Public**, click **Create repository**
4. On the new repo page, click **Add file → Upload files**
5. Drag in `index.html` from this folder, then **Commit changes**
6. Wait 1–2 minutes, then visit: `https://mehediswoccho.github.io`
   - Your live portfolio link is now that URL — put it on your CV, LinkedIn, and email signature.

If you'd rather use a project repo instead of the special `username.github.io` one:
1. Create any repo name, e.g. `portfolio`
2. Upload `index.html`
3. Go to **Settings → Pages**, under "Build and deployment" set **Source: Deploy from a branch**, branch: `main`, folder: `/ (root)`, then **Save**
4. Your link will be `https://mehediswoccho.github.io/portfolio`

## Option B — Vercel (fastest, no GitHub required)

1. Go to https://vercel.com/new
2. Drag and drop this folder (or just `index.html`) onto the page
3. Click **Deploy**
4. You'll get a live link like `https://mehedi-portfolio.vercel.app` within seconds

## Option C — Netlify Drop (no account needed for a quick link)

1. Go to https://app.netlify.com/drop
2. Drag `index.html` onto the page
3. Get an instant live link (create a free account to make it permanent/editable later)

## Updating the site later

Just edit `index.html` directly (or ask Claude to make changes) and re-upload/re-commit it. All three hosts above auto-detect the change and redeploy — GitHub Pages takes ~1 minute, Vercel/Netlify redeploy near-instantly if connected via git, or you can just re-drag the file for a manual redeploy.
