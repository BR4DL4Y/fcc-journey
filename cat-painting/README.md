# Cat Painting

## What I Learned / CSS Tricks Used

### 1. Centering with `position: absolute` + `margin: auto`
On `.cat-head`, setting `position: absolute` together with `top: 0; right: 0; bottom: 0; left: 0;` and `margin: auto;` centers the element both horizontally and vertically inside its positioned parent without needing `transform: translate(...)`, Flexbox, or Grid.

### 2. Geometric shapes with transparent `border`s
To draw triangles and pointed shapes without `clip-path` or SVG, set element dimensions to zero and make side borders `transparent` while coloring one side:
- **Ears** (`.cat-left-ear`, `.cat-right-ear`) and **inner ears**: transparent `border-left` and `border-right` with a solid `border-bottom`.
- **Nose** (`.cat-nose`): a `border-bottom` triangle rotated with `transform: rotate(180deg)` to point downward, paired with asymmetric corner radii.

### 3. Elliptical and slash (`/`) `border-radius`
- Using percentages or separate horizontal/vertical radii (such as `border-radius: 190%/190px 150px 0 0;` on `.cat-mouth div`) creates organic curves and partial arcs.
- Pairing that with `border-color: black transparent transparent transparent;` keeps only the top curve visible to form the mouth.

### 4. `position: absolute` + `transform: rotate(...)`
Each facial feature (eyes, eye highlights, whiskers, and mouth) is placed with `top` and `left` inside `.cat-head`, then angled with `transform: rotate(...)` for natural tilt and expression.

### 5. `z-index` for stacking order
The ears (`.cat-left-ear`, `.cat-right-ear`) use `z-index: 1` to sit cleanly on top of overlapping layers without changing the HTML source order.

### 6. `linear-gradient` and `box-sizing: border-box`
- `box-sizing: border-box;` prevents borders and padding from inflating calculated element dimensions.
- `linear-gradient(#5e5e5e 85%, #45454f 100%)` adds subtle shading to `.cat-head` with a soft transition near the bottom.
