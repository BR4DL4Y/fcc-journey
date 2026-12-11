# Ferris Wheel CSS Animation

A beginner front-end project built with HTML and CSS that creates an animated Ferris wheel with rotating spokes and cabins.

## About This Project

I am new to CSS `@keyframes`, animations, so this project was a hands-on way for me to learn how motion and positioning work together in CSS. Building it helped me practice:

- Setting up a circular container with `border-radius: 50%` and responsive sizing (`vw`, `max-width`, `max-height`).
- Positioning spoke lines (`.line`) and cabins (`.cabin`) around a circle using `position: absolute`, percentage offsets (`top`, `left`, `right`), and `:nth-of-type(...)`.
- Changing rotation pivot points with `transform-origin`.
- Defining step-by-step animation states using `@keyframes` (`0%`, `25%`, `50%`, `75%`, `100%`).
- Controlling animations with properties like `animation-name`, `animation-duration`, `animation-iteration-count`, `animation-timing-function`, and the `animation` shorthand.

## How It Works

- **`.wheel`**: The main circular frame that rotates continuously (`0deg` to `360deg`) over `10s` with a `linear` timing function and `infinite` loop.
- **`.line` (`span`)**: Six spoke lines angled every `60deg` around the center (`transform-origin: 0% 0%`).
- **`.cabin` (`div`)**: Six cabins positioned around the wheel perimeter that counter-rotate (`0deg` to `-360deg`) and cycle background colors (`red` -> `yellow` -> `purple` -> `yellow` -> `red`) over `10s` using `ease-in-out`.
