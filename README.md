# Superellipse

A small, browser-based SVG and CSS shape generator for superellipses, squircles and smooth-corner rectangles.

**[Open the generator](https://ellipse.arnorichter.de/)**

## Features

- Mathematical superellipses with an adjustable exponent.
- Smooth-corner rectangles with adjustable radius and corner smoothing.
- Custom dimensions, aspect ratio locking and common icon presets.
- Live preview with a grid aligned to artwork coordinates.
- SVG downloads, normalized SVG clip paths and CSS `clip-path` exports.
- Responsive interface with automatic light and dark modes.

## Run locally

Clone or download this repository and open `index.html` in a browser. The generator is written in plain HTML, CSS and JavaScript. No dependencies, build tools or server are required; all shape calculations run locally.

Superellipse outlines are approximated with cubic Bézier curves. Smooth corners use a direct radius-and-smoothing construction inspired by Sketch-style corners. Platform icon presets are design approximations, not official system masks.
