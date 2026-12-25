# Aayushi Hadiya — Portfolio

A responsive portfolio built with HTML, CSS and JavaScript.

## Publish with GitHub Pages

1. Create a public repository named `aayushi-portfolio` under `ahiraayushi19`.
2. From this folder in PowerShell, initialize Git and push the portfolio:

   ```powershell
   git init -b main
   git add index.html style.css script.js resume.pdf assets .github README.md
   git commit -m "Build portfolio website"
   git remote add origin https://github.com/ahiraayushi19/aayushi-portfolio.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
4. The workflow deploys the site on every push to `main`. Its URL appears in the workflow run and under **Settings → Pages**.
