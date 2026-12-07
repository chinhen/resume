# Maung Chin Hen — Portfolio

A one-page personal portfolio. No build step: just `index.html` + `photo.jpg`.

## Run locally (VS Code)
1. Open this folder in VS Code (File → Open Folder).
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server**.

## Host on GitHub Pages
1. Create a new public repository on GitHub, e.g. `portfolio`.
2. Upload `index.html` and `photo.jpg` (Add file → Upload files → Commit),
   or from the VS Code terminal:
   ```
   git init
   git add .
   git commit -m "Portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/portfolio/`.

## Editing
- Text and data (experience, projects, skills, certifications, FAQ) are in the `<script>` near the end of `index.html`.
- To change the photo, replace `photo.jpg` with a square image of the same name.
# resume
