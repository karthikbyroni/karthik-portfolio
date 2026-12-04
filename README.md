# karthik-portfolio

Personal portfolio of **Karthik Byroni**, DevOps & MLOps Engineer.

Plain HTML, CSS and JavaScript. No build step, no dependencies.

```
index.html    page content
styles.css    design (dark/light themes, responsive)
script.js     theme toggle, mobile menu, tabs, scroll effects
assets/       karthik.jpg (profile photo); add Karthik_Byroni_Resume.pdf to show the Resume button
```

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on GitHub Pages

1. Push to GitHub.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**, pick `main` and `/ (root)`.
3. The site goes live at `https://<your-username>.github.io/karthik-portfolio/`.
   To get `https://<your-username>.github.io/` instead, name the repo `<your-username>.github.io`.

## Updating content

All text lives in `index.html`, grouped by section (About, Impact, Experience, GPU Fleet, Skills, Contact).
