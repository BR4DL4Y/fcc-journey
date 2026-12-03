# Piano (Responsive Web Design)

A hands-on practice project built with **HTML** and **CSS** as part of the **freeCodeCamp** curriculum (*Design a Piano*). This is my first time using **media queries** (`@media`), combining multiple classes on a single element, and working with classic layout properties like `float` and `position: relative`.

## What This Project Covers

- **HTML Structure (`index.html`):** Main `#piano` container, `.keys` wrapper, and individual `.key` elements, using a second class (`black--key`) to distinguish the black keys in their proper positions.
- **Key Positioning (`.key`):** Using `float: left` to align keys side by side horizontally and `position: relative` to preserve their base position while setting up the layout for the black keys.
- **Responsive Design (`@media`):** Adjusting the widths of `#piano`, `.keys`, and `.logo` across different screen sizes:
  - **Small screens (`max-width: 768px`):** `#piano` set to `358px`, `.keys` to `318px`, and `.logo` to `150px`.
  - **Medium screens (`min-width: 769px` and `max-width: 1199px`):** `#piano` set to `675px` and `.keys` to `633px`.
  - **Large screens (`1200px` and above):** Uses the default base styles defined outside the `@media` blocks.

## Key Takeaways

- A single `class` attribute can hold multiple space-separated values (e.g., `class="key black--key"`).
- Media queries let you apply conditional CSS rules based on the viewport width (`min-width` / `max-width`).
