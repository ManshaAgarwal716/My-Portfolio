# Mansha Agarwal — Portfolio

A single-file static portfolio (new.html) showcasing projects, skills, and contact links. Clean, responsive, and minimal — built with semantic HTML and modern CSS.

## Overview
This portfolio presents:
- A hero section introducing the author
- About section describing background and interests
- Skills grouped by category
- Featured projects with links to GitHub
- Contact links (GitHub, LinkedIn, email)
- Minimal responsive layout and subtle UI effects

Purpose: act as a concise personal landing page to demonstrate frontend skills and link to code samples.

## Features
- Responsive layout (mobile-first adjustments)
- Gradient accents and soft shadows for visual hierarchy
- Project cards with tech badges and GitHub links
- Contact/social icons with accessible link targets
- Single-file distribution for simple hosting

## Tech / Tools
- HTML5
- CSS (modern features: custom properties, gradients, backdrop-filter)
- (Optional) Python `http.server` or any static host for local preview
- Git / GitHub for version control and hosting

## Getting Started (Local)
Prerequisites:
- Git (optional)
- A modern browser

Run locally:
1. Open the file:
   - Double-click `new.html` or open in browser.
2. Serve with Python (recommended for consistent relative paths):
   ```bash
   cd /Users/manshaagarwal/Desktop/newportfolio
   python3 -m http.server 8000
   # Open http://localhost:8000/new.html
   ```

## Project Structure
- new.html — main site (HTML + embedded CSS)
- README.md — project documentation

Consider splitting CSS into a separate file (styles.css) for maintainability.

## Deployment
- GitHub Pages: push repo and enable Pages in repo settings (branch: main / gh-pages).
- Netlify / Vercel: drag & drop the folder or connect the GitHub repo.

## Contributing
- Fork repo → create branch → make changes → PR.
- Keep markup semantic and CSS modular if extracting styles.
- Run accessibility checks (contrast, ARIA where necessary).

## Tests & QA
- Manual: open in Chrome/Firefox/Safari, test mobile widths.
- Lint: use HTML/CSS linters if added to the workflow.

## Accessibility & SEO Notes
- Add meaningful alt text for images (if any).
- Ensure color contrast meets WCAG AA for text.
- Add meta description and Open Graph tags for social previews.

## Suggested Improvements
- Extract CSS to styles.css and add a small JS file for interactivity (e.g., mobile nav).
- Add light/dark theme toggle persisted to localStorage.
- Add unit tests for any JS (if introduced) and a CI workflow (GitHub Actions) for linting and previews.

## License
Recommend: MIT — add a LICENSE file if you want permissive reuse.

## Contact
Mansha Agarwal — links available in the site footer and contact section.

---

Git: to add and push README
```bash
cd /Users/manshaagarwal/Desktop/newportfolio
git add README.md
git commit -m "Add detailed README"
# If you are on a detached HEAD, attach to main first:
# git fetch origin
# git checkout -b main origin/main
