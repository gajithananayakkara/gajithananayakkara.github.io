# Personal website

A single-page site with **About**, **CV** and **Portfolio** sections. Plain HTML, CSS and JavaScript — no build step, no dependencies.

```
index.html        ← all your content lives here (search for "EDIT:" and "[...]")
css/style.css     ← look & feel (accent colour is --accent at the top)
js/main.js        ← dark mode, mobile menu, portfolio filters
assets/images/    ← photos used on the page
```

## Editing
1. Open `index.html`, search for `EDIT:` and replace every `[placeholder]`.
2. Images live in `assets/images/`. To offer a CV download, add `assets/cv.pdf` (remove `*.pdf` from `.gitignore`) and uncomment the buttons.
3. New project photos go in `assets/images/` (16:9 works best).
4. To add a project, copy an `<article class="card">` block. Its `data-category` must match a filter button.

Open `index.html` in a browser to preview.

## Publishing (free) with GitHub Pages
1. Create a repo named `<your-github-username>.github.io`.
2. Upload these files to it (or `git push`).
3. In the repo: **Settings → Pages → Deploy from branch → main / root**.
4. Your site is live at `https://<your-github-username>.github.io` in a minute or two.

Netlify or Cloudflare Pages also work: drag the folder onto their dashboard.
