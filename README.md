# The 2025×2025 Tiling Visualizer

> _Sometimes you don't truly understand a math problem until you write an algorithm to render all 4.1 million of the grid's cells at 60 FPS._

An interactive visualizer for IMO 2025 Problem 6, built to make the optimal tiling construction explorable rather than purely abstract.

The main case is a 2025 × 2025 grid, but the visualizer also supports smaller perfect-square instances so the construction can be inspected at a human scale.

![Demo](Demo.gif)

## Origin Story

It started while I was falling down a rabbit hole of International Mathematical Olympiad (IMO) questions. I stumbled across **Problem 6 from 2025**, which asks you to cover a massive $2025 \times 2025$ grid with rectangular tiles such that _every single row and column contains exactly one empty unit square_.

Solving for a tiny board is a fun spatial puzzle, but as dimensions grow, it quickly becomes clear that brute-forcing the boundaries isn't feasible. The optimal solution requires weaving $2025$ holes through a beautifully complex diagonal lattice of $1936$ large square tiles, wrapped in a 176-tile pinwheel staircase.

Unraveling the geometry solves the problem, but leaving a structure this massive buried in pure theory felt like stopping halfway. So, I did what any developer would do: **I built a high-performance visualizer to render the math.**

## Problem Statement

> <i>Consider a $2025 \times 2025$ grid of unit squares. Matilda wishes to place on the grid some rectangular tiles, possibly of different sizes, such that each side of every tile lies on a grid line and every unit square is covered by at most one tile. Determine the minimum number of tiles Matilda needs to place so that each row and each column of the grid has exactly one unit square that is not covered by any tile.</i>

**The answer?** 2,112 tiles. But _seeing_ how those 2,112 tiles fit together without overlapping is the real magic.

## Arrangement at a Glance

For the general perfect-square case $N = m²$:

| Component      |                 Formula |     For $m = 45$ |
| -------------- | ----------------------: | ---------------: |
| Holes          |                   $m^2$ |          $2,025$ |
| Central Tiles  |             $(m - 1)^2$ |          $1,936$ |
| Boundary Wings |              $4(m - 1)$ |            $176$ |
| **Total**      | $\mathbf{m^2 + 2m - 3}$ | $\mathbf{2,112}$ |

## Features

- **Interactive Canvas:** Pan, zoom and explore the massive grid with a fluid experience, powered by an optimized HTML5 Canvas (The tile renderer draws generated rectangles and holes rather than individually rendering all cells. When grid lines are enabled and zoomed in, it additionally draws the $N+1$ horizontal and vertical grid lines.)
- **Algorithmic Row/Col Verifier:** Don't take my word for it. Click the "Verify" button to trigger an animated visual scan paired with a row/column counting-array verifier.
- **Dynamic Cell Inspector:** Hover over any cell to instantly see if it's a hole, a core lattice tile, or part of the outer staircase wings.
- **Live Calculation Breakdown:** Toggle the grid size and watch the construction formulas, dimensions and area verification tables recalculate in real-time.
- **Light/Dark Mode:** Designed for comfortable viewing in any environment.

## Tech Stack

- **Frontend:** Vanilla JavaScript, HTML5 Canvas, Tailwind CSS
- **Math Rendering:** MathJax v3
- **Architecture:** Static HTML/JS with pure client-side generation.

## The Math Behind the Code

The construction is parametric over any $N = m^2$ grid (with $m = 45$ for the official 2025 instance). The generator builds the tiling in three phases, each driven by closed-form coordinate formulas.

**Phase 1 (Holes):** For each index pair $(i, j)$ with $0 \le i, j < m$, an uncovered unit square is placed at $x = im + j$ and $y = jm + (m - 1 - i)$.

Because both coordinates are quotient-remainder decompositions of distinct integers in $\\{0, \ldots, N-1\\}$, each row and column gets exactly one hole.

**Phase 2 (Central Tiles):** $(m-1)^2$ square tiles of size $m \times m$ are placed at positions derived from the hole lattice. For $0 \le u, v < m-1$, each tile starts at $(um + v + 1,\ vm + (m - 1 - u))$. The +1 column offset shifts each tile one cell to the right of its nearest hole, preventing overlap with both the holes and adjacent tiles.

**Phase 3 (Boundary Wings):** The central tiles leave four staircase-shaped uncovered strips along the grid edges. These are filled by $4(m - 1)$ rectangular wing tiles, with one family per edge, whose heights (or widths) decrease from $m - 1$ down to $1$, forming a pinwheel pattern that interlocks with the hole positions at the boundaries.

Every tile is stored as an `(x, y, w, h)` rectangle and written into a flat `Int32Array` occupancy buffer, giving $O(1)$ lookup for the cell inspector.

### How the Verification Math Works

The **"Verify Rows & Cols"** button doesn't just display a hardcoded success message, it executes a programmatic check of the generated hole coordinates.

The verifier counts holes per row and per column using two zero-filled arrays, then confirms every count across all $N$ rows and columns is exactly 1.

Note: It does not independently verify tile overlap, complete tile coverage or the optimality proof.

_See the complete mathematical details in [`MATHEMATICS.md`](MATHEMATICS.md)._

## Getting Started

Since it's built with Vanilla JS and requires no package installation or build step, getting it running is frictionless.

1. Clone the repository:
   `git clone https://github.com/akshatrathore1/imo-2025-p6-visualizer.git`
2. Open `imo_2025_p6_visualizer.html` in any modern web browser.
3. Start exploring the grid!

Note: Because Tailwind CSS and MathJax are loaded from CDNs, network access is required when the page loads.

## Contributing

Found a way to optimize the canvas rendering loop? Want to add Dilworth's Theorem to the UI? Pull requests are highly welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.

## References

[International Mathematical Olympiad (2025 Problems)](https://www.imo-official.org/problems/2025/)
