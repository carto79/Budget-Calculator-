# 📁 File Placement Guide

This guide shows exactly where each file goes and what it does.

---

## Repository Structure

```
Your GitHub Repository (Root Directory)
│
├── index.html              ← Main calculator (REQUIRED)
├── logo.png                ← Taitt Fin logo (REQUIRED)
├── README.md               ← GitHub homepage display
├── LICENSE                 ← MIT License protection
├── QUICKSTART.md           ← Fast setup instructions
├── DEPLOYMENT_GUIDE.md     ← Detailed deployment help
└── FILE_PLACEMENT_GUIDE.md ← This file
```

---

## File Details

### 🔴 Required Files (Must Have)

| File | Purpose | Notes |
|------|---------|-------|
| `index.html` | The budget calculator | Must be named exactly `index.html` |
| `logo.png` | Taitt Fin branding logo | Must be in same folder as index.html |

### 🟡 Recommended Files

| File | Purpose | Notes |
|------|---------|-------|
| `README.md` | Displays on GitHub repository homepage | Explains what the project is |
| `LICENSE` | Legal protection | MIT License allows free use |

### 🟢 Optional Documentation

| File | Purpose | Notes |
|------|---------|-------|
| `QUICKSTART.md` | Fast setup guide | For quick reference |
| `DEPLOYMENT_GUIDE.md` | Detailed instructions | For troubleshooting |
| `FILE_PLACEMENT_GUIDE.md` | This file | File structure reference |

---

## Important Rules

### ✅ DO

- Keep `index.html` and `logo.png` in the **same folder**
- Use **exact filenames** (case-sensitive on some servers)
- Upload to the **root** of your repository (not in a subfolder)

### ❌ DON'T

- Don't rename `index.html` to something else
- Don't put `logo.png` in a different folder
- Don't use uppercase (e.g., `INDEX.HTML` or `Logo.PNG`)

---

## Visual Directory Map

```
📂 budget-calculator/          ← Your repository
│
├── 📄 index.html              ← THE calculator
│       └── References → logo.png
│
├── 🖼️ logo.png                ← Logo image
│       └── Used by → index.html
│
├── 📝 README.md               ← Shown on GitHub
├── 📜 LICENSE                 ← Legal stuff
├── 📝 QUICKSTART.md           ← Quick help
├── 📝 DEPLOYMENT_GUIDE.md     ← Full help
└── 📝 FILE_PLACEMENT_GUIDE.md ← You are here
```

---

## Minimum Required Files

If you want the **absolute minimum** setup, you only need:

```
📂 your-folder/
├── index.html
└── logo.png
```

That's it! Everything else is documentation.

---

## Hosting Location Examples

### GitHub Pages
```
https://github.com/[username]/[repo]/
├── index.html
├── logo.png
└── (other files)

Live at: https://[username].github.io/[repo]/
```

### Netlify
```
Your upload folder/
├── index.html
└── logo.png

Live at: https://[random-name].netlify.app/
```

### Traditional Web Host
```
public_html/
├── index.html
└── logo.png

Live at: https://yourdomain.com/
```

---

## Verification Checklist

Before going live, verify:

- [ ] `index.html` is in the root folder
- [ ] `logo.png` is in the same folder as `index.html`
- [ ] File names are lowercase
- [ ] Files are not inside any subfolder
- [ ] Repository is public (for GitHub Pages)

---

## Still Having Issues?

See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for troubleshooting tips.

---

Powered by **Taitt Fin** — *Your Wealth Snapshot*
