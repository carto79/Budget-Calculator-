# 📖 Deployment Guide

Complete instructions for hosting your Taitt Fin Budget Calculator.

---

## Table of Contents

1. [GitHub Pages (Free)](#github-pages-free)
2. [Netlify (Free)](#netlify-free)
3. [Vercel (Free)](#vercel-free)
4. [Traditional Web Hosting](#traditional-web-hosting)
5. [Local Development](#local-development)
6. [Troubleshooting](#troubleshooting)

---

## GitHub Pages (Free)

GitHub Pages is the easiest free option for hosting static websites.

### Prerequisites
- A GitHub account (free at [github.com](https://github.com))

### Step-by-Step Instructions

#### 1. Create a New Repository

1. Log in to GitHub
2. Click the **+** icon in the top right corner
3. Select **New repository**
4. Fill in the details:
   - **Repository name**: `budget-calculator` (or your preferred name)
   - **Description**: "Taitt Fin Budget Calculator - Your Wealth Snapshot"
   - **Visibility**: Public (required for free GitHub Pages)
   - Do NOT initialize with README (we have our own)
5. Click **Create repository**

#### 2. Upload Your Files

1. On your new repository page, click **uploading an existing file**
2. Drag and drop these files from your computer:
   - `index.html`
   - `logo.png`
   - `README.md`
   - `LICENSE`
   - `QUICKSTART.md`
   - `DEPLOYMENT_GUIDE.md`
   - `FILE_PLACEMENT_GUIDE.md`
3. Add a commit message: "Initial upload of budget calculator"
4. Click **Commit changes**

#### 3. Enable GitHub Pages

1. Go to your repository's **Settings** tab
2. In the left sidebar, click **Pages**
3. Under "Build and deployment":
   - **Source**: Deploy from a branch
   - **Branch**: Select `main`
   - **Folder**: Select `/ (root)`
4. Click **Save**

#### 4. Access Your Live Site

After 1-2 minutes, your site will be available at:
```
https://[your-username].github.io/[repository-name]/
```

Example: `https://taittfin.github.io/budget-calculator/`

---

## Netlify (Free)

Netlify offers free hosting with automatic deployments.

### Steps

1. Go to [netlify.com](https://www.netlify.com) and sign up
2. Click **Add new site** → **Deploy manually**
3. Drag and drop a folder containing:
   - `index.html`
   - `logo.png`
4. Your site is instantly live!
5. (Optional) Click **Site settings** to customize your URL

---

## Vercel (Free)

Vercel is another excellent free hosting option.

### Steps

1. Go to [vercel.com](https://vercel.com) and sign up
2. Click **Add New** → **Project**
3. Import from GitHub or upload directly
4. Click **Deploy**
5. Your site is live with a custom URL

---

## Traditional Web Hosting

For hosts like GoDaddy, Bluehost, HostGator, etc.

### Steps

1. Log in to your hosting control panel (cPanel, Plesk, etc.)
2. Open **File Manager**
3. Navigate to `public_html` (or your web root)
4. Upload:
   - `index.html`
   - `logo.png`
5. Access via your domain name

### FTP Upload

1. Connect via FTP client (FileZilla, Cyberduck, etc.)
2. Upload files to your web root directory
3. Ensure both files are in the same folder

---

## Local Development

### Running Locally

Simply double-click `index.html` to open in your default browser.

Or right-click → **Open with** → Select your browser

### Local Server (Optional)

For a more realistic server environment:

**Python 3:**
```bash
cd /path/to/your/files
python -m http.server 8000
```
Then visit: `http://localhost:8000`

**Node.js:**
```bash
npx serve
```

---

## Troubleshooting

### Logo Not Showing

✅ **Check**: Both `index.html` and `logo.png` must be in the same folder

✅ **Check**: File name is exactly `logo.png` (lowercase)

✅ **Check**: File was uploaded successfully (refresh the page)

### Page Not Loading on GitHub Pages

✅ **Check**: Repository is set to **Public**

✅ **Check**: GitHub Pages is enabled in Settings → Pages

✅ **Check**: Wait 1-2 minutes for deployment

✅ **Check**: The file is named exactly `index.html` (lowercase)

### Excel Download Not Working

✅ **Check**: Allow pop-ups if your browser blocks them

✅ **Check**: The page is loaded via `http://` or `https://`, not `file://`

### Styling Looks Wrong

✅ **Check**: Clear your browser cache (Ctrl+Shift+R or Cmd+Shift+R)

✅ **Check**: You're using a modern browser (Chrome, Firefox, Safari, Edge)

---

## Custom Domain (Optional)

### GitHub Pages Custom Domain

1. Go to **Settings** → **Pages**
2. Under "Custom domain", enter your domain
3. Click **Save**
4. Add these DNS records with your domain registrar:
   - **A Record**: Point to GitHub's IPs (185.199.108-111.153)
   - **CNAME**: Point `www` to `[username].github.io`

### Netlify Custom Domain

1. Go to **Site settings** → **Domain management**
2. Click **Add custom domain**
3. Follow the DNS configuration instructions

---

## Need Help?

- **GitHub Pages Docs**: https://docs.github.com/pages
- **Netlify Docs**: https://docs.netlify.com
- **Vercel Docs**: https://vercel.com/docs

---

Powered by **Taitt Fin** — *Your Wealth Snapshot*
