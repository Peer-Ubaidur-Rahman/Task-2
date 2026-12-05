# Personal Portfolio — Advanced CSS3 & Responsive Architecture

A multi-page personal portfolio website built with strict semantic HTML5 and transformed into a responsive, theme-adaptive interface using modern CSS3 layout architectures (CSS Grid, Flexbox, Custom Properties, and Media Queries).

---

## Key Features

- **CSS Custom Properties (`:root`):** Centralized design tokens for colors, fluid typography (`--FF`, `--FS`, `--FS-XL`), spacing (`--PADDING`), borders, and elevation shadows.
- **Dynamic Light & Dark Mode:** Automatic theme switching powered by `@media (prefers-color-scheme: dark)`, redefining `:root` color variables without duplicating layout styles.
- **Two-Dimensional CSS Grid Layouts:**
  - Page-level `grid-template-areas` (`header`, `main`, `footer`) for full-viewport structural alignment.
  - Asymmetric `2fr 1fr` desktop content grid with sticky secondary panels.
  - Responsive auto-fit card grids (`repeat(auto-fit, minmax(...))`) for skills and project highlights.
- **Localized Flexbox Alignment:** Clean horizontal and wrapped alignment for navigation menus, header branding, form inputs, and footer links.
- **Mobile-First Responsive Breakpoints:**
  - **Mobile (`< 48rem` / `< 768px`):** Single-column stacked layout with fluid `clamp()` typography.
  - **Tablet (`≥ 48rem` / `768px`):** Horizontal header/footer bars and two-column form fieldsets.
  - **Desktop (`≥ 64rem` / `1024px`):** Multi-column asymmetric CSS Grid layout.
- **WCAG Accessibility & SEO Ready:** Preserves keyboard skip links, high-contrast `:focus-visible` outlines, ARIA landmarks, and 100/100 Lighthouse Accessibility and SEO scores.

---

## Project Structure

```text
portfolio/
├── index.html       # Home, About, Skills & Featured Work
├── projects.html    # Project Case Studies & Audit Highlights
├── contact.html     # Accessible, Tab-Navigable Contact Form
├── style.css        # Responsive CSS3 Architecture, Grid, Flexbox & Theme Variables
└── README.md        # Project Documentation
