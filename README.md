# National Art Museum of Ukraine — Landing Page

🔗 **[Live Demo](https://y-kotvitskiy.github.io/art-museum-landing-page/)**  
🎨 **[Figma Design](<https://www.figma.com/file/cRBCqE06cDrY3s4jX7h3iY/%D0%9D%D0%90%D0%9C%D0%A3-(Edit)?node-id=0%3A1>)**

---

## Introduction

This project is a responsive landing page created as an educational web development assignment for the National Art Museum of Ukraine. Built around an **intricate, grid-based layout**, the website offers a visually engaging structure that smoothly guides visitors through its core sections: **Exhibitions & Events**, **Gallery**, **About Us**, and **Contacts & Working Hours**.

---

## ✨ Key Features

- **Complex CSS Grid Architecture:** Asymmetric and multi-column grid placements for visual hierarchy and modern editorial aesthetics.
- **Asymmetric Header:** Clean design with subtle asymmetry and a neat **Tickets** button action in the header.
- **Pure CSS Hamburger Menu (`:target`):** A structurally complex navigation menu with smooth transitions powered by the CSS `:target` pseudo-class, working across screen sizes without JavaScript.
- **Pure CSS Gallery Carousel:** An interactive, smooth-scrolling image slider featuring anchor links for direct navigation to each artwork.
- **Exhibitions & Events Showcase:** Structured layout highlighting current and upcoming museum events.
- **Pixel-Accurate Form Design:** Custom-styled newsletter subscription input in the footer matching the exact design specifications.

---

## 🧩 Challenges & Solutions

- **Intricate Responsive Design:** Adapting a non-standard grid layout across mobile, tablet, desktop, and intermediate screen breakpoints required careful planning and precise media queries to maintain visual balance everywhere.
- **Pure CSS Hamburger Menu:** Implementing a multi-layered, smoothly animated menu via `:target` without JavaScript required careful anchor handling and CSS transitions so open and close states behaved predictably across viewports.
- **Pure CSS Gallery Slider:** Building a smooth, interactive carousel using modern CSS properties (such as scroll-snap and anchor links for individual slides) provided native-like performance without external libraries.
- **Responsive Images (`srcset`):** To balance image sharpness and loading speed, images were provided in multiple resolutions for different displays using `srcset`.
- **Custom Form Styling:** Achieving pixel-perfect accuracy for the newsletter subscription input field across different default browser styles.
- **Cross-Browser & Cross-Device Compatibility:** Ensuring faithful adherence to the design mockup required thorough testing across multiple browsers and viewport sizes.

---

## 💡 Lessons Learned

Working through the complexity of an asymmetric CSS Grid layout significantly deepened my understanding of building advanced responsive architectures. Furthermore, challenging myself to implement interactive components—such as the hamburger menu and gallery slider—using **pure CSS** not only improved the website's loading speed and performance, but also gave me a much stronger command of modern CSS capabilities.

---

## Tech Stack & Practices

- **HTML5 & SCSS** — Semantic markup with responsive `srcset` images, modular architecture, variables, and mixins
- **BEM** — Class naming methodology for scalable and maintainable styles
- **Gulp** — Task automation, compilation, and build workflow
- **Stylelint** — Linting and code quality enforcement for CSS/SCSS

---

## Getting Started

1. Clone the repository and enter the project folder.
2. Install dependencies.
3. Start the local development server.

```bash
git clone https://github.com/Y-Kotvitskiy/museum_final.git
cd museum_final
npm install
npm start
```
