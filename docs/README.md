# GitHub Pages — DriveReady KSA privacy policy

The privacy policy lives at `docs/privacy/index.html`.

## Publish (first time)

1. Create a **public** GitHub repository (for example `driveready-ksa-privacy` or use your main app repo).
2. Push this `docs/` folder to the `main` branch.
3. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/docs**
4. After a minute or two, the URL is usually:
   - `https://<username>.github.io/<repo-name>/privacy/`

Use that URL in Google Play Console (**App content → Privacy policy**) and in the app store listing.

## Push only the docs folder (separate privacy repo)

```powershell
cd path\to\driving\docs
git init -b main
git add privacy README.md
git commit -m "Add DriveReady KSA privacy policy"
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## This environment

GitHub CLI (`gh`) is not installed here, and the main project has no `git remote` configured, so automated publish was not run from the agent. Install [GitHub CLI](https://cli.github.com/) and run `gh auth login`, or push manually as above.