# Lunar Walk

**[Play it here](https://f0rfunz.github.io/lunar-walk/)**

A first-person walk across the Moon that runs in the browser. Cross the regolith, climb down a lava tube to a sunlit crystal chamber, then swim through a flooded passage and out into a hidden lake.

Everything is in `index.html`: no libraries, image files, build step or network requests. Open the file in a browser with WebGL 2 (current Chrome, Edge, Firefox or Safari).

## Controls

| Input | Action |
| --- | --- |
| W A S D, Shift | Walk or swim, faster |
| Mouse | Look |
| Space | Jump, hold for thrusters, swim up |
| C | Swim down |
| F / M | Headlamp / sound |
| Esc | Pause and jump to a site |

On a phone or tablet, drag on the left to move and on the right to look.

## How it works

- **Terrain:** the GPU generates the height map once at load, and physics reads the same data. It is drawn as a quadtree of tiles that gain detail near you.
- **Caves:** tapered capsules with noise define the tunnels, which are meshed at load with surface nets.
- **Light:** long terrain shadows are baked at load. Rocks, the lander and your suit cast real-time shadows. Surfaces use a lunar reflectance model rather than Lambert shading.
- **Speed:** render resolution adapts to your frame rate.

Gravity is the Moon's 1.62 m/s². The lake, its wildlife and Earth's enlarged size in the sky are artistic licence.

## Tuning

In `index.html`, `SUN` sets the sun's direction, `WATER` the lake level, `G` gravity, and `SEG` the cave layout.

## Hosting

GitHub Pages serves the root of the `main` branch, so every push updates the live page.
