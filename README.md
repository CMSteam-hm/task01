# Accessible Semantic Page — Example Site

This small demo shows a basic HTML5 page using semantic tags, accessibility best practices, and beginner-friendly SEO.

Files added
- `index.html` — The page using semantic elements, ARIA attributes, skip link, and JSON-LD structured data.
- `styles.css` — Minimal accessible styles, visible focus outlines, responsive grid.

Accessibility features
- `lang` attribute on the `html` element so screen readers use the correct language.
- Skip link (`.skip-link`) to jump to main content for keyboard users.
- Proper heading hierarchy: one `h1`, then `h2`/`h3` as needed.
- Form controls have associated labels; navigation landmarks (`nav`, `main`, `header`, `footer`, `aside`) are used.
- Descriptive `alt` text on images and `aria-label`/`aria-labelledby` where applicable.

SEO features
- Descriptive `<title>` and `<meta name="description">`.
- `<link rel="canonical">` to avoid duplicate content issues.
- Basic Open Graph meta tags for social previews.
- JSON-LD structured data describing the page.

How to preview locally (PowerShell)

Open PowerShell and run one of the commands below from this folder to serve the page locally.

# If you have Python 3 installed (recommended):
python -m http.server 8000; # then open http://localhost:8000 in your browser

# If you have Node.js and npm installed, you can use serve:
npx serve -l 8000 .; # then open http://localhost:8000

Notes and next steps
- Add real content and update the canonical URL to your site before publishing.
- Consider adding aria-live regions for dynamic updates and more detailed structured data for organization or articles.
