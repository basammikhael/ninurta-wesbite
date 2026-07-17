# Ninurta — Business Website

A modern, responsive single-page website for Ninurta, built with plain HTML, CSS, and JavaScript — no build step or dependencies required.

## Structure

```
index.html      — page content (all sections)
css/style.css   — styling (colors, layout, responsive rules)
js/main.js      — interactions (mobile menu, scroll animations, counters)
```

## Run locally

Open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customize

- **Business details** — edit the text in `index.html`. Placeholders to replace:
  - Email: `hello@ninurta.example` (appears in the Contact section and form)
  - Phone: `+1 (000) 000-0000`
- **Colors** — change the CSS variables at the top of `css/style.css` (`--gold-400`, `--navy-950`, etc.).
- **Contact form** — currently uses a `mailto:` action. For real submissions, point the form `action` at a service like Formspree or your own backend.

## Deploy

Works out of the box on GitHub Pages, Netlify, Vercel, or any static host. For GitHub Pages: repository **Settings → Pages → Deploy from branch**, select the branch and `/ (root)`.
