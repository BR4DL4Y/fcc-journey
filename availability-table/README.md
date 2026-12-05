
# Weekly Meeting Availability Schedule

A responsive, accessible weekly schedule built with **semantic HTML5** and **CSS3** to display time slots, routines, and availability levels using color-coded cells and a hard-stop gradient legend.

## Features

* **Semantic and Accessible HTML:** Uses `<table>`, `<caption>`, `<thead>`, `<tbody>`, `scope="col"` / `scope="row"` attributes, and `aria-label` values for screen readers.
* **6-Level Availability Scale (0–5):** Uses `:root` CSS variables (`--color0` to `--color5`) from busy (red) to free (green).
* **Hard-Stop Gradient Legend:** Renders a reference bar with `linear-gradient` using whole-number percentages and exact color stops.
* **Time-Slot Row Styling:** Separates on-the-hour rows (`.sharp` with a solid bottom border) from half-hour rows (`.half` with a dashed bottom border).
* **Interactive Hover States:** Highlights high-busy cells (`.available-0` and `.available-1`) on `:hover` for quick visual focus.

## Availability Scale

| Class | CSS Variable | State | Meaning |
| --- | --- | --- | --- |
| `.available-0` | `--color0` (`#c0392b`) | Very busy | 0 available / Critical block |
| `.available-1` | `--color1` (`#e74c3c`) | Busy | 1 available |
| `.available-2` | `--color2` (`#f39c12`) | Somewhat busy | 2 available |
| `.available-3` | `--color3` (`#f7dc6f`) | Moderate | 3 available |
| `.available-4` | `--color4` (`#82e0aa`) | Mostly free | 4 available |
| `.available-5` | `--color5` (`#2ecc71`) | Very free | 5+ available |

