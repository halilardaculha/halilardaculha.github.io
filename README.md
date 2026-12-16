# Halil Arda Çulha — Portfolio Website (GitHub Pages)

Bilingual (**EN / TR**) static portfolio website designed for **GitHub Pages** (`https://halilardaculha.github.io`).

## Publish to GitHub Pages (Free Forever)

1. Go to [github.com/new](https://github.com/new) and create a **public** repository named exactly:
   ```
   halilardaculha.github.io
   ```
2. Open PowerShell inside this `portfolio_site` folder and run:
   ```powershell
   git init
   git branch -M main
   git add .
   git commit -m "Initial portfolio site"
   git remote add origin https://github.com/halilardaculha/halilardaculha.github.io.git
   git push -u origin main
   ```
3. Within ~1–2 minutes, your portfolio will be live at:
   **`https://halilardaculha.github.io`**

## Updating EduDuel Screenshots

Replace the PNG files inside `assets/eduduel/` with fresh screenshots from the latest UI (keep the same filenames):
- `home.png` — Home Dashboard
- `duel.png` — Live 1v1 Duel
- `analysis.png` — Post-Match Analysis
- `stats.png` — Performance Analytics
- `topics.png` — Curriculum Topic Picker
- `admin.png` — Flutter Web Admin Panel

Then push the update:
```powershell
git add assets/eduduel
git commit -m "Update EduDuel screenshots"
git push
```
