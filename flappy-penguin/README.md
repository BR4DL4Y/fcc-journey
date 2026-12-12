# Flappy Penguin

## What I Learned / CSS Tricks Used

### 1. CSS custom properties
The `:root` custom properties store reusable colors for the penguin's face, beak, and skin. Updating one variable changes the color everywhere it is used.

### 2. Layering with `position` and `z-index`
Absolutely positioned mountains, facial features, and body parts create the illustration from simple elements. `z-index` controls which scenery and penguin parts appear in front.

### 3. Shapes with `border-radius` and gradients
Rounded corners form the penguin's head, face, eyes, body, and feet. `linear-gradient()` adds color and shading to the penguin and landscape.

### 4. Transforms and animation
`transform: rotate()`, `skew()`, and `scale()` shape and animate the illustration. The `@keyframes wave` animation moves the penguin's left arm, while `:active` scales the penguin when pressed.
