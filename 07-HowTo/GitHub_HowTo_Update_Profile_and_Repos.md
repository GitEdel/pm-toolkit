# Step-by-Step: Update GitHub Profile & Create Repos

## A) Create your Profile README
1. Go to GitHub → **New repository**.
2. **Repository name = your GitHub username** (exact match).
3. Set to Public, **Add README**, Create.
4. Open the new repo → edit `README.md` → paste content from `/00-Profile-README/README.md`.

## B) Create a PM Toolkit repository
1. New repository → name it `pm-toolkit`.
2. Add folders mirroring this kit (01-Templates, 02-Agile-Scrum, etc.).
3. Upload the files from the ZIP (drag & drop in the GitHub web UI) or use Git:
```bash
git clone https://github.com/<you>/pm-toolkit
cp -r <downloaded>/PM_GitHub_Starter_Kit/* pm-toolkit/
cd pm-toolkit
git add .
git commit -m "Add PM toolkit templates"
git push origin main
```

## C) Pin repositories to your profile
- Go to your profile → **Customize your pins** → pin `pm-toolkit` and your top projects.

## D) Optional: GitHub Pages (portfolio)
1. Create repo `yourusername.github.io`.
2. Add an `index.md` with a short bio and links to your toolkit.
3. Settings → Pages → Build from branch → `main`.

## E) Keep it fresh
- Update `Status_Report_Weekly.md` templates for active projects.
- Add screenshots (Power BI, MS Project views) under `/assets`.
