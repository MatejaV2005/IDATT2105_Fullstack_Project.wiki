# Universal design (WCAG)
## Overview
The application follows many of the Universal Design principles and WCAG 2.1 guidelines. This document outlines the accessibility features currently implemented in the application.

---

### Semantic HTML

The application uses proper semantic HTML elements throughout, providing meaningful structure for assistive technologies:

- `<nav>` for navigation regions
- `<main>` for primary content
- `<header>` for page headers
- `<article>` and `<section>` for content grouping
- Native `<button>`, `<label>`, and `<form>` elements for interactive and form content

### ARIA Support

Interactive elements include appropriate ARIA attributes:

- **`aria-label`** - Descriptive labels for buttons and controls
- **`aria-expanded`** - Indicates state of expandable components like dropdowns
- **`aria-hidden="true"`** - Hides decorative icons from screen readers
- **`role="img"`** - Marks custom icons appropriately for assistive technology

### Screen Reader Compatibility

- **`.visually-hidden` class** - Provides accessible hiding for content that should be announced by screen readers but remain invisible
- **Alt text** - All images and logos include descriptive `alt` attributes
- **Label associations** - Form inputs are properly associated with `<label>` elements using `id` and `for` attributes

### Focus Management

- **Custom focus styles** - All interactive elements have visible `:focus` states with `outline-offset: 2px` for clear visibility
- **Focus is never removed** - Keyboard users can always see which element is focused
- **Styled on all variants** - Focus indicators exist for primary, secondary, danger, ghost, and icon button variants

### Visual Accessibility

- **Semantic color system** - CSS variables with meaningful names (`--color-danger`, `--color-success`, `--color-warning`)
- **Text scaling support** - All typography uses `rem` units for proper scaling when users adjust browser font size
- **Font smoothing** - Optimized rendering for better text legibility

### Responsive Design

The application adapts to different screen sizes while maintaining accessibility:

- **Separate mobile and desktop layouts** - Optimized experiences for each context
- **View mode switcher** - Users can manually toggle between desktop and mobile views

### Technical Stack Supporting Accessibility

- **Vue 3** with TypeScript provides component-based architecture with proper HTML semantics
- **Custom CSS** with CSS variables enables consistent theming and easier contrast adjustments
- **Lucide icons** include proper accessibility attributes

---

### Known Limitations

- Color contrast ratios have not been formally verified against WCAG AA/AAA standards
- No automated accessibility testing currently integrated into the CI/CD pipeline
- Dynamic content updates are not announced via ARIA live regions