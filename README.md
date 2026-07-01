# Portfolio Website

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive design** — Works on desktop, tablet, and mobile
- **Dark / light theme** — Toggle with preference saved to localStorage
- **Smooth animations** — Scroll reveal, skill bars, and counter animations
- **Typed text effect** — Rotating role titles in the hero section
- **Project filtering** — Filter projects by category (Web, Mobile, Design)
- **Contact form** — Client-side form with success feedback
- **Interactive navigation** — Sticky header with active section highlighting

## Sections

1. **Hero** — Introduction with social links and call-to-action buttons
2. **About** — Bio, stats, and highlight cards
3. **Skills** — Progress bars and technology tags
4. **Projects** — Filterable project cards with hover overlays
5. **Contact** — Contact details and message form

## Getting Started

Open `index.html` in your browser, or serve locally:

```bash
# Python
python -m http.server 8000

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Customization

Edit `index.html` to update your name, bio, projects, and contact info. Adjust colors and styling in `css/style.css` via CSS variables at the top of the file.

## File Structure

```
├── index.html      # Main HTML structure
├── css/
│   └── style.css   # All styles and responsive breakpoints
└── js/
    └── main.js     # Interactivity and animations
```
