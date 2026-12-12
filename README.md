# Mandelbrot Flight

Fly over the Mandelbrot set on a flat plane, tilt the camera, and dive into the spirals along its boundary. Select **Seahorse Valley** for a close-up at 512×. Pause to let the view sharpen.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Fly | W, A, S, D or Shift + drag | Drag |
| Rotate and tilt | Drag | — |
| Dive or ascend | Scroll, E / Q or + / − buttons | Pinch or use + / − |
| Return to the opening view | R or Reset | Reset |

## Run locally

The app is a single HTML file with no external dependencies or build step. From the project directory, run `python3 -m http.server 3000` and open [localhost:3000](http://localhost:3000).

## Rendering

The camera projects each screen row onto the complex plane. Web Workers compute tiles at several resolutions. During flight the renderer blends nearby colors and adjusts the number of pixels to keep up with movement. Once the camera stops, it samples the visible plane directly for a sharper image.
