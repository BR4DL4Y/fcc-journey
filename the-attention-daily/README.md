# The Attention Daily — Newspaper Layout (CSS Grid Practice)

A newspaper-style web layout built with HTML and CSS Grid, exploring how short-form video feeds like TikTok affect attention, dopamine, sleep, and focus.

## About This Project

I am new to CSS Grid, and building this newspaper layout helped the concepts start clicking little by little. At first, items felt scattered across rows and columns and grid behavior seemed confusing, but treating `grid-template-areas` like a visual canvas made it much easier to see how the whole page fits together.

## What I Built & Learned

- **Grid as a Canvas (`grid-template-areas`):** Mapping out rows and columns with named areas makes it clearer where each section belongs without guessing line numbers.
- **Connecting Elements (`grid-area`):** Assigning each class (`title`, `feature-article`, `cover-image`, `small-article1`, `small-article2`, `small-article3`, `secondary-article`) to its matching area in the layout map.
- **Flexible Rows (`auto` and `fr`):** Using `auto` where content needs natural height and `fr` fractions to divide space cleanly.
- **Editorial Styling & Spacing:** Adding subtle borders, padding, and alignment so the layout reads more like a newspaper than unstyled blocks.
- **Responsive Layout (`@media`):** Switching from a multi-column newspaper grid on desktop to a single stacked column on smaller screens.
