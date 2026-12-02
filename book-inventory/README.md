# Book Inventory

A personal styling and layout take on the **Book Inventory** exercise, built first to satisfy the core structure and then pushed into my own sandbox direction.

## About This Project

This started out as a guided exercise, but once the requirements were covered, I was free to take it wherever I wanted—so I treated it as my own mini-project and went in the direction that made sense to me. Rather than leaving it as a bare table, I experimented with visual hierarchy, spacing, color contrast, and rating indicators.

It is still a small, personal shelf: there are plenty of books missing that I haven't added yet, and plenty of room to keep growing the list over time.

## What I Learned About CSS Selectors

Working through the rating indicators and table states forced me to pay much closer attention to how CSS selectors match elements and win specificity wars:

* **Attribute selectors (`[class^="..."]`, `[class~="..."]`, `[class="..."]`):** Using prefix (`^=`) and whitespace-separated word (`~=`) matchers let me target elements cleanly based on how their classes were structured, like `span[class^="rate"]` and `span[class~="one"]` / `two` / `three`.
* **Descendant vs. element-level matching:** One of the biggest lessons was realizing that `selector:first-child` and `selector :first-child` (with a space) do not target the same thing. Putting the space targets the first descendant inside the element rather than styling the container itself when I meant to fill an inner indicator.
* **Child and `:nth-child()` selectors:** Combining `>` for direct child `span` elements with `:nth-child(-n+2)` made it clear how to highlight a subset of rating pips without repeating clutter everywhere.
* **Specificity and cascade order:** Stacking selectors like `tr[class="read"] span[class="status"]` showed how more specific rules override broader ones, and why keeping rules clean and non-redundant matters as a stylesheet grows.

## Improvements Over the Base Exercise

Beyond the initial setup, I iterated on the layout and styling in a sandbox environment:

* **Horizontal rating alignment:** Switched the rating container to `inline-flex` so the rating pips stay on a single horizontal line instead of wrapping awkwardly when space gets tight.
* **Breathing room in the table:** Added `box-sizing: border-box`, adjusted table sizing and `border-spacing`, and gave `th` and `td` proper padding so text and status badges don't feel cramped against borders.
* **Color-coded statuses and contrast:** Paired soft pastel gradients on rows (`read`, `to-read`, `in-progress`) and status pills with a darker background and subtle shadows so the table stands out cleanly while keeping text readable.

## Next Steps

* Add more books across different genres and statuses as my reading list expands.
* Keep refining responsive spacing and small visual polish details as I revisit the repo.
