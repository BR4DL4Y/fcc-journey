# Magazine Layout — First Time with CSS Grid

A responsive editorial magazine page as my **first hands-on project using CSS Grid**. The page features a multi-column editorial article ("Our New Curriculum"), social links, a chronological curriculum history list, an image and quote showcase, and responsive breakpoints for smaller screens.

## About This Project

This project marks my first time building a layout with **CSS Grid** (`display: grid`). Instead of relying on floats or manual positioning for page structure, I used CSS Grid to organize:

- **Main page layout (`main`):** A centered content column flanked by flexible side gutters using `grid-template-columns: minmax(2rem, 1fr) minmax(min-content, 94rem) minmax(2rem, 1fr)`.
- **Header & metadata (`.heading`):** A 2-column grid for author info and social icon links, paired with a full-width hero header (`grid-column: 1 / -1`).
- **Social links (`.social-icons`):** A 5-column horizontal grid (`repeat(5, 1fr)`) for Font Awesome social icons.
- **History + media split (`.text-with-images`):** A `1fr 2fr` grid pairing the "A Brief History" timeline list on the left with a multi-item image and quote grid (`.image-wrapper`) on the right.

## Responsive Breakpoints

Media queries adjust grid tracks and typography scale across screen sizes:

- **`max-width: 720px`:** Collapses `.image-wrapper` into a single column (`1fr`).
- **`max-width: 600px`:** Stacks `.text-with-images` into a single column (`1fr`).
- **`max-width: 550px`:** Scales down `.hero-title`, `.hero-subtitle`, `.author`, `.quote`, `.list-title`, `.social-icons`, and `.text` font sizes.
- **`max-width: 420px`:** Further adjusts `.hero-title` to `4.5rem` for small mobile screens.

## Built With

- **HTML5** (`<main>`, `<section>`, `<header>`, `<article>`, `<aside>`, `<blockquote>`, `<ul>`)
- **CSS3** (CSS Grid, `minmax()`, `rem` scaling with `html { font-size: 62.5%; }`, multi-column text via `column-width`, media queries)
- **Google Fonts:** `Anton`, `Baskervville`, and `Raleway`
- **Font Awesome** (v5.8.2 social icons)

## What I Learned

- How `grid-template-columns` and `minmax()` control responsive track sizing.
- How `grid-column: 1 / -1` lets an element span across all grid tracks.
- How nested grids (like `.heading`, `.social-icons`, `.text-with-images`, and `.image-wrapper`) work together to build an editorial layout.
- How `rem` units behave when `html` sets `font-size: 62.5%` (making `1rem` equal `10px` at default browser font size).

