# Sketches

Creative coding experiments in [p5.js](https://p5js.org/): flocking, fractals, recursion and random walks. Several follow Daniel Shiffman's *The Nature of Code*. I started these in 2022–23 and added boids and rotating circles in October 2026, after a Processing meetup in New York.

**Gallery:** https://aldrinjenson.github.io/sketches/

| | |
| :---: | :---: |
| ![Boids flocking in 2D](docs/boids.gif) | ![Boids flocking inside a 3D box with an orbiting camera](docs/boids-3d.gif) |
| **[Boids](boids/)**: Craig Reynolds' flocking rules (separation, alignment, cohesion), with sliders for each. Click to add boids, or press `F` and click to drop obstacles. | **[Boids 3D](boids-3d/)**: the same flock in a 3D box (WEBGL). Drag to orbit the camera and scroll to zoom. |
| ![Three rotating circles joined by coloured lines that twist into a weave](docs/rotating-circles.gif) | ![A fractal tree growing a new generation of branches on each click](docs/grow-fractal-tree.gif) |
| **[Rotating Circles](rotating-circles/)**: three circles with matching points joined by lines. Give the circles different speeds and the lines twist and weave. `T` turns on trails. | **[Fruity Fractal Tree](grow-fractal-tree/)**: each click grows another generation of branches, and every fifth generation adds fruit. |
| ![A recursive tree whose branch angle sweeps with a slider](docs/fractal-tree.gif) | ![Circles drawn recursively inside circles](docs/circle-recursion.gif) |
| **[Fractal Tree](fractal-tree/)**: recursive branching, with the angle set by a slider. | **[Circle Fractal](circle-recursion/)**: every circle draws three smaller circles inside it. Sliders set the radius and the shrink factor. |
| ![A Perlin-noise walker tracing a smooth path](docs/perlin-walker.gif) | |
| **[Perlin Noise Walker](perlin%20noice%20-%20walker/)**: a walker steered by Perlin noise instead of pure randomness, so its path is smooth. | |

The [gallery](https://aldrinjenson.github.io/sketches/) has the rest: random walkers, random rectangles with uniform and custom distributions, a normal distribution, a bouncing vector ball, an accelerated mover, raycasting and some tic-tac-toe experiments.

## Running locally

Each sketch is a self-contained folder with its own `index.html`, `sketch.js` and a copy of p5. Open any folder's `index.html` in a browser, or serve the whole repo:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```
