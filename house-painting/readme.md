# House Painting (CSS Illustration & Layout Practice)

An HTML and CSS practice project based on the **freeCodeCamp** *House Painting* lab, adapted as an experimental sandbox to practice positioning, visual layering, and pure CSS geometric detailing.

## Project Overview

A house illustration built entirely with HTML `div` elements and pure CSS, featuring:
- A main container (`#house`) centered on the screen using Flexbox and `100vh`.
- A chimney (`#chimney`) and smoke elements (`#chimney-smoke-*`) styled with layer control (`z-index`) and opacity.
- A roof (`#roof`) with angled crossbars (`transform: rotate()`) clipped cleanly via `overflow: hidden`.
- Windows (`#window-1`, `#window-2`) with internal dividers and glass reflection details.
- A door (`#door`) anchored to the bottom edge (`bottom: 0`) with a handle detail (`#door-handle`).

## What I Practiced Here

- **CSS Positioning:** Using `position: relative` on the parent container and `position: absolute` on child elements, understanding how coordinate references and units (`px`, `%`, `right`, `bottom`) behave.
- **Layering & Clipping:** Managing stacking order with `z-index` and containing overflowing shapes with `overflow: hidden`.
- **Class vs. ID Organization:** Moving away from repetitive, ID-only styling toward grouping shared styles into reusable classes (such as `.window` or `.smoke`) while keeping IDs for specific positions and variations.
- **UI Patience vs. Core Logic:** Experiencing firsthand that pure CSS illustration requires precision and trial-and-error, and recognizing that while styling builds clean interfaces, **programming logic** (such as JavaScript) is what drives real-world applications.

> [!IMPORTANT]
> I know it doesn't look great, I know. Lots of things I could've done, but I'm not unsatisfied with my performance, I did this all by myself. (and I won't be building houses out there, lol)
