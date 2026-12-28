# Mandelbrot Flight

Fly over the Mandelbrot set on a flat plane, tilt the camera, and dive into the spirals along its boundary. Select **Seahorse Valley** for a close-up at 512×. Pause to let the view sharpen.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Fly | W, A, S, D or Shift + drag | Drag |
| Tilt | Drag vertically | Slide two fingers up or down together |
| Rotate | Drag horizontally | Twist two fingers clockwise or counterclockwise |
| Dive or ascend | Scroll, E / Q or + / − buttons | Pinch or use + / − |
| Return to the opening view | R or Reset | Reset |

Flick to coast for several seconds after you lift your fingers. Tilt and zoom slow down sooner than flight and rotation. Tap the view to stop, or pause briefly before releasing for a precise stop. The app skips momentum when your device requests reduced motion.

## Run locally

The app is a single HTML file with no external dependencies or build step. From the project directory, run `python3 -m http.server 3000` and open [localhost:3000](http://localhost:3000).

## Rendering

The camera projects each screen row onto the complex plane. Web Workers compute tiles at several resolutions. During flight the renderer blends nearby colors and adjusts the number of pixels to keep up with movement. Once the camera stops, it samples the visible plane directly for a sharper image.
