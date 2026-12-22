# Put the portfolio on GitHub Pages (Windows cmd)

Your site will live at https://amine1889.github.io

1. On github.com, create a NEW public repository named exactly: Amine1889.github.io
   (no README, no .gitignore).

2. Unzip this folder, then in cmd, inside it:

git init
git add index.html
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/Amine1889/Amine1889.github.io.git
git push -u origin main

3. On GitHub: repo Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.

4. Wait 1-2 minutes, then open https://amine1889.github.io

Before you share the link, check that these repo links on the page open:
- https://github.com/Amine1889/soc-sentinel
- https://github.com/bichiouyahya/wazuh-banking-cti
- https://github.com/bichiouyahya/devsecops-project
