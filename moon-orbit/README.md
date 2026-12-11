# Moon Orbit CSS Animation

A beginner front-end project built with HTML and CSS that animates a moon orbiting around a centered Earth.

## About This Project (Beginner Notes)

I am more familiar with `@keyframes`, animations, transforms, and accessibility rules, so this project helped me practice how layout, rotation order, and motion preferences work together:

- Centering the viewport with Flexbox (`display: flex`, `justify-content: center`, `align-items: center`, `height: 100vh`).
- Positioning elements with `position: absolute`, percentage offsets (`top: 50%`, `left: 50%`), and `transform: translate(-50%, -50%)` to keep `.earth` and `.orbit` centered.
- Ordering transform functions inside `@keyframes orbit` (`translate(-50%, -50%) rotate(...)`) so `.orbit` pivots cleanly around the center instead of drifting off-center.
- Adjusting the moon's orbit distance from Earth using a negative `top` offset on `.moon` while keeping `.orbit` at `200px` by `200px`.
- Respecting motion sensitivity with `@media (prefers-reduced-motion: reduce)` to disable the animation (`animation: none`) for users who prefer reduced motion.

## How It Works

- **`body`**: Uses Flexbox and `100vh` height to center the scene in the browser window.
- **`.space`**: A `200px` by `200px` relative container holding the scene.
- **`.earth`**: A circular blue planet (`#2b7fff`) centered inside `.space`.
- **`.orbit`**: A `200px` by `200px` centered container that rotates continuously over `5s` with a `linear` timing function (`animation: orbit 5s linear infinite`).
- **`.moon`**: A circular light gray moon (`#d9dde8`) positioned along the top edge of `.orbit` (with a negative `top` offset to sit farther from Earth) so it revolves around the center as `.orbit` spins.
- **Reduced Motion**: `@media (prefers-reduced-motion: reduce)` stops `.orbit`'s animation when reduced motion is requested.
