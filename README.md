# Personal Profile & Project Explorer

A responsive personal profile page built with vanilla HTML, CSS, and JavaScript. The project is intentionally self-contained in one HTML file, with no frameworks, package installs, or build step.

## Features

- Responsive profile card with placeholder name, professional role, and three technical skills.
- Light and dark themes with a toggle that saves the selected theme in the browser.
- Interactive project explorer with placeholder projects, technology filters, and an **All projects** reset.
- Crimson-red and black palette, keyboard focus styles, and support for reduced-motion preferences.

## Project structure

```text
.
├── index.html   # Page markup, styles, and interactive behavior
└── README.md    # Project overview and usage
```

The `<style>` block in `index.html` contains the page layout, responsive breakpoints, theme variables, and animations. The page markup defines the profile, skills, and project cards. The `<script>` block handles theme switching and project filtering.

## Run locally

Open `index.html` directly in a modern web browser. No server or dependencies are required.

To serve it locally with Python, run this command from the project directory:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Customize

Edit the placeholder name, role, and skill labels in the profile section of `index.html`. Update the project card markup and its `data-tech` values to add projects or technologies. Add a matching filter button to offer a new technology filter. Theme colors and related styling are defined by CSS custom properties near the top of the `<style>` block.
