# Jameson PLLC – Hugo Site

## Commands

```bash
hugo server --buildDrafts   # dev server with drafts (live reload)
hugo build                  # production build → public/
hugo new content <path>     # create new content file
```

## Architecture

Single-page law firm site built with a custom theme (`themes/jameson`). All site content is defined in front matter — no markdown body is used on the home page.

- **`hugo.toml`** – site config, `[params]` for contact info/tagline, `[menus.main]` for nav links
- **`content/_index.md`** – all home page content in YAML front matter (`about.*`, `services.*`)
- **`themes/jameson/layouts/home.html`** – renders the three sections (hero, about, services) from `.Params`
- **`themes/jameson/layouts/_partials/`** – `header.html`, `footer.html`, `head.html` (Google Fonts), `head/css.html`, `head/js.html`
- **`themes/jameson/assets/css/main.css`** – all styles via CSS custom properties (tokens at `:root`)
- **`themes/jameson/assets/js/main.js`** – transparent→solid header on scroll

## Key Conventions

**Content lives in front matter, not markdown body.** The `_index.md` file uses structured YAML (`about.heading`, `about.body`, `services.items[]`) rendered by the home layout via `.Params`. New content sections should follow this same pattern.

**CSS tokens first.** All colors, fonts, spacing, and max-widths are defined as CSS custom properties in `:root`. Avoid hardcoding values elsewhere in the stylesheet.

**Fonts:** Cormorant (serif) for headings and display text, Lato (sans-serif) for body and UI. Loaded via Google Fonts in `head.html`.

**Color palette:**
- `--color-navy` `#1a2332` – primary backgrounds, header
- `--color-gold` `#b8975a` – accents, eyebrow labels, service card borders
- `--color-cream` `#f8f5f0` – about section background

**Section structure:** Each page section uses `.section-inner` (max-width constrained) with a `.section-eyebrow` label (uppercase, gold, small caps style) above the `<h2>`.

**JS is minimal.** Only the scroll-based header class toggle lives in `main.js`. Keep it that way — no frameworks.
