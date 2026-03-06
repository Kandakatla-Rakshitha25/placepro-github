# 🔗 GitHub Setup Guide — PlacePro

Follow these steps to push PlacePro to GitHub and optionally deploy via GitHub Pages.

---

## Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Repository name: `placepro`
3. Description: `Responsive placement guidance website — HTML, CSS, JS`
4. Set to **Public** (required for free GitHub Pages)
5. ✅ Do NOT initialize with README (we already have one)
6. Click **Create repository**

---

## Step 2: Initialize Git Locally

Open terminal inside the `placepro/` folder:

```bash
cd placepro

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "feat: initial PlacePro release v1.0.0"

# Set branch to main
git branch -M main

# Link to your GitHub repo (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/placepro.git

# Push
git push -u origin main
```

---

## Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/src`
4. Click **Save**
5. Wait ~60 seconds
6. Your site is live at: `https://YOUR_USERNAME.github.io/placepro/`

---

## Step 4: Verify File Structure on GitHub

Your repo should look like:

```
placepro/
├── src/
│   └── index.html
├── assets/
│   ├── css/style.css
│   └── js/main.js
├── docs/
│   └── project-report.md
├── reports/
│   └── design-decisions.md
├── results/
│   └── performance-metrics.md
├── .gitignore
├── GITHUB_SETUP.md
└── README.md
```

---

## Step 5: Future Updates

Whenever you make changes:

```bash
git add .
git commit -m "fix: describe your change here"
git push
```

GitHub Pages auto-deploys on every push to `main`.

---

## Recommended GitHub Repo Settings

- **Topics/Tags:** `html`, `css`, `javascript`, `placement`, `career`, `responsive`
- **Description:** `Responsive placement guidance website for students`
- **Website:** Add your GitHub Pages URL
- **License:** MIT (go to Insights → Community → Add License)
