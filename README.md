# Shop Obote — Design Prototype

Mobile-first UI prototype for client review (not a live store).

## Live demo (GitHub Pages)

After deployment, the site is available at:

**https://YOUR-GITHUB-USERNAME.github.io/REPO-NAME/**

(Replace with your GitHub username and repository name.)

## Deploy once

### 1. Create a GitHub repository

On GitHub: **New repository** → name it e.g. `shopoboteprototype` → leave empty (no README).

### 2. Push this project

```bash
cd /path/to/shopoboteprototype
git init
git add index.html images/ .github/ README.md .gitignore
git commit -m "Add Shop Obote prototype for GitHub Pages"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/shopoboteprototype.git
git push -u origin main
```

### 3. Enable GitHub Pages

In the repo on GitHub:

1. **Settings** → **Pages**
2. **Build and deployment** → Source: **GitHub Actions**
3. Wait for the **Deploy to GitHub Pages** workflow to finish (Actions tab, green checkmark)

### 4. Share the link with your client

Open the URL from **Settings → Pages** (or the workflow summary).

## What’s included

- `index.html` — full prototype
- `images/` — product photos (required; site breaks without them)

## Notes

- Checkout and M-Pesa are **mocked** for the demo.
- Cart and wishlist are stored in the browser only.
