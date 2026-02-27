# Omnifood — AI-Powered Food Subscription

Omnifood is a premium, high-performance landing page for a fictional AI-driven meal service. This project serves as a comprehensive demonstration of modern CSS architecture, responsive design principles, and a deep understanding of the front-end box model—built entirely without heavy UI frameworks to showcase raw technical proficiency.

## 🔗 Live Demo
**[View Live Project Here](https://omnifood-mokhtar.netlify.app/)**

---

## 🛠️ Technical Deep Dive

This project was engineered with a focus on **clean code**, **maintainability**, and **performance**. Key technical implementations include:

### 1. Advanced CSS Layout Systems
* **CSS Grid (2D Layouts):** Implemented for complex structural grids like the 12-image photo gallery, the feature cards, and the asymmetrical "How it Works" section. Used `grid-template-columns: repeat(3, 1fr)` and various span techniques for alignment.
* **Flexbox (1D Layouts):** Used for navigation bars, pricing headers, and icon-text alignments where precise spacing and centering were required.
* **Sticky Positioning:** Engineered a performant sticky navigation bar that stays in view during scroll, enhancing user experience.

### 2. Custom Design System
Instead of using external libraries, I built a custom design system from scratch (documented in `general.css`):
* **Fluid Typography:** Scaled the root font size to a percentage of 16px to allow for easier `rem` unit calculations and responsive scaling.
* **Color Architecture:** Used a primary brand color (`#e67e22`) with a calculated system of tints and shades to maintain visual hierarchy.
* **Spacing Scale:** Implemented a mathematical spacing system (2px to 128px) to ensure consistent rhythm across the entire UI.

### 3. Mobile-First Responsive Design (RWD)
This project is fully responsive and optimized for every screen size using custom media queries (found in `queries.css`):
* **Breakpoints:** Specifically tuned for Desktop (1344px+), Landscape Tablets (1200px), Portrait Tablets (944px), and Mobile (704px and below).
* **Adaptive Components:** The 3-column meal grid automatically collapses to 2-columns on tablets and 1-column on mobile to preserve readability.
* **Custom Mobile Navigation:** A full-screen overlay menu triggered by a custom-coded hamburger icon with smooth CSS transitions.

### 4. Performance & Modern Standards
* **SEO Optimized:** Used semantic HTML5 tags (`<header>`, `<main>`, `<section>`, `<address>`) for better accessibility and search engine ranking.
* **PWA Ready:** Includes a `manifest.webmanifest` file and Apple-specific icons for high-resolution rendering on mobile home screens.
* **Visual Assets:** Leveraged WebP-optimized images and integrated Ionicons via modern ES modules.

---

## 📂 Project Structure

```text
├── css/
│   ├── general.css   # Typography, Colors, and Reusable Components
│   ├── style.css     # Section-specific page layouts
│   └── queries.css   # All Media Queries (Responsive Logic)
├── img/              # Optimized high-resolution photography
├── index.html        # Semantic HTML5 content structure
└── manifest.webmanifest # PWA configuration for mobile integration
