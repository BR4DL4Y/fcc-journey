# Human Psychology Technical Documentation

A responsive technical documentation page on human psychology Responsive Web Design certification.

## Overview

The page presents core psychological concepts—including cognition, memory systems, behavioral conditioning, cognitive biases, and emotional regulation—using structured sections, code-style mental models, lists, and a fixed sidebar navigation menu on larger viewports.

## Features

- **Fixed Sidebar Navigation (`#navbar`):** Stays anchored on the left side on desktop screens with smooth scrolling (`scroll-behavior: smooth`) to each section.
- **Responsive Layout:** Adapts from a fixed sidebar + main content column on wider screens to a stacked layout on smaller viewports.
- **Card-Based Sections (`.main-section`):** Grouped content blocks with dark-mode contrast (`#181a1f` background, `#22262e` cards, and `#4ade80` link accents).

## Viewport & Breakpoint Guide (`max-width` / Screen Sizes)

Your current stylesheet uses a mobile breakpoint at `max-width: 768px`. Here is how common viewport sizes and `max-width` media queries map across device categories if you expand or refine responsiveness:

| Device / Screen Type | Typical Width | Media Query Approach | Layout Behavior |
| :--- | :--- | :--- | :--- |
| **Small Phones (Portrait)** | `320px` – `480px` | `@media (max-width: 480px)` | Stacked layout (`#navbar` static at top, `#main-doc` with `0` left margin); compact padding and font sizing to prevent horizontal overflow. |
| **Mobile & Small Tablets** | `481px` – `768px` | `@media (max-width: 768px)` *(current)* | `#navbar` switches to `position: static; width: 100%; height: auto;` and `#main-doc` resets `margin-left: 0`. |
| **Large Tablets / Small Laptops** | `769px` – `1024px` | `@media (max-width: 1024px)` | Fixed left sidebar (`280px`) remains active; adjust `#main-doc` left spacing/padding so text has comfortable breathing room without crowding. |
| **Standard Desktop** | `1025px` – `1440px` | Default desktop styles | Fixed `280px` sidebar on the left and main documentation column offset to the right. |
| **Wide / Ultrawide Monitors** | `1441px+` | `@media (min-width: 1441px)` or `max-width` container cap | Optional `max-width` on text/content blocks so long lines of text stay easy to read on large displays. |

### Example Breakpoint Snippets

```css
/* Mobile & small screens */
@media (max-width: 768px) {
  #navbar {
    position: static;
    width: 100%;
    height: auto;
  }

  #main-doc {
    margin-left: 0;
  }
}

/* Extra-small screens */
@media (max-width: 480px) {
  body {
    font-size: 0.95rem;
  }
}
```

