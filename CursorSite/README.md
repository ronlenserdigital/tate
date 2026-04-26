# Tate Life Insurance — Marketing Site

A static, production-style landing page for **Tate Life Insurance**, styled for a premium carrier aesthetic (navy, gold, maroon, and accent red) and optimized for **GitHub Pages** or any static host.

## What’s included

- `index.html` — single-page layout (hero, value props, preparedness story, mission, about, quote form, resources, footer)
- `styles.css` — design tokens, responsive grid, motion (respects `prefers-reduced-motion`)
- `script.js` — mobile nav, scroll header, reveal-on-scroll, demo form handler
- `assets/` — your brand images (logo, hero, preparedness visual, flyer collage)

## Deploy on GitHub (drag-and-drop friendly)

1. Create a new repository on GitHub (no template required).
2. Upload **all** files from this folder — keep `index.html` at the **root** of the repo.
3. In the repo: **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose branch **`main`** (or `master`) and folder **`/ (root)`**, then save.
6. After a minute, the site will be live at `https://<username>.github.io/<repo>/` (or your custom domain if you add one).

**Tip:** For a user/organization site at `https://<username>.github.io`, name the repository `<username>.github.io` and push the same files to its root.

## Local preview

Open `index.html` in a browser, or run a quick static server:

```bash
npx --yes serve .
```

## Before you go live

- Replace placeholder phone `(555) 555-0100` and email `hello@tatelife.com` in `index.html`.
- Point the quote form to your backend: set `<form action="...">` to Formspree, Netlify Forms, your API, etc., and remove the demo `preventDefault` in `script.js` if you use a real endpoint.
- Add real links under **Resources** and **Compliance** in the footer.
- Optional: add `og:image` and Twitter card meta tags in `<head>` for social sharing.

## License

You own your content and branding. Use and modify freely for Tate Life Insurance.
