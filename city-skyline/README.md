# city skyline

responsive css cityscape that shifts from day to night based on viewport width. picked up a bunch of new tricks along the way.

**new tricks learned:**
- **html & structure:** nested containers and multi-section buildings (`bb1`–`bb4`, `fb1`–`fb6`) to layer backgrounds, roofs, and window grids cleanly
- **css variables (`:root`):** centralizing building and window colors, then overriding them dynamically inside a `@media` query to flip from day to night
- **gradients:** `radial-gradient` (`closest-corner circle at 15% 15%`) for the sun/sky and `repeating-linear-gradient` (angled and horizontal) for windows and facade patterns
- **border trick:** using `border` and `transparent` edges to pull off triangles and trapezoids on building tops without extra markup
- **layout & media queries:** combining flex alignment with viewport breakpoints so the scene adapts as the screen resizes

we're getting there.
