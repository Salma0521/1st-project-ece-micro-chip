# Technical Documentation - ECE Microchips Website

## Overview
This document explains the technical structure, design choices, and logic used in the ECE Microchips marketing website.

## Tech Stack
- **HTML5**: Semantic structure.
- **CSS3**: Custom styling with Flexbox/Grid, CSS Variables, and CSS Animations.
- **JavaScript (Vanilla)**: DOM manipulation for interactivity.
- **FontAwesome**: Scalable vector icons.
- **Google Fonts**: Typographic styling (Orbitron for headers, Inter for body).

## Architecture

### 1. File Structure
- `index.html`: The single-page application entry point.
- `style.css`: Contains all visual styles, variables, and responsive rules.
- `script.js`: Handles user events (clicks, scrolls, form submits).

### 2. Design System (`style.css`)
We used CSS Custom Properties (`:root`) to maintain a consistent "Cyber-Dark" theme:
- **Colors**:
  - Background: ` #0a0a12` (Deep Navy/Black) for contrast.
  - Primary: `#00f0ff` (Neon Cyan) for calls-to-action and highlights.
  - Secondary: `#7000ff` (Neon Purple) for gradients and accents.
- **Typography**:
  - `Orbitron`: Used for headings to give a futuristic/hardware feel.
  - `Inter`: Used for body text for high readability.
- **Layout**:
  - **Flexbox**: Used for the Navigation bar and center alignments.
  - **CSS Grid**: Used for `features-grid` and `products-grid` to ensure responsive column wrapping.

### 3. JavaScript Logic (`script.js`)
- **Mobile Menu**: Toggles the `.active` class on the nav-links list when the hamburger icon is clicked. It also swaps the icon from `fa-bars` to `fa-times`.
- **Smooth Scroll**: Intercepts clicks on `a[href^="#"]`. Calculates the target section's position minus the fixed header height to ensure the title isn't hidden behind the nav bar.
- **Sticky Header**: Listens to `window.scroll` event. Adds a solid background and shadow to the header when scrolled down (`scrollY > 50`).
- **Form Handling**: Prevents default submission. Simulates a network request with `setTimeout` and shows a browser alert to confirm "submission".

## Customization
To customize the product list, edit the `<section id="products">` in `index.html`. Each product is a `.product-card` div.
To change colors, simply modify the variables in the `:root` section of `style.css`.
