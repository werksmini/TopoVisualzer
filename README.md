# Contour Tray

A minimalist topographic sand table for the phone. It boots to a black-and-white contour map you can sculpt. Hold the button to flood the sealed tray, then tilt the phone to slosh the water around.

**Play:** https://werksmini.github.io/TopoVisualzer/ (open in Safari, tap once to allow motion access, then Share → Add to Home Screen for full-screen)

**Bare version:** https://werksmini.github.io/TopoVisualzer/bare/ is just the map, with no sliders or buttons. Press to raise, two fingers to lower, double-tap to flood it halfway, tilt to pour.

## Controls
- Press and hold the map to raise terrain; two fingers lower it
- Tap the round button to switch raise/lower; hold it to turn water on or off
- Size and Pressure set the brush; Level sets the water height
- Tilt the phone to move the water. Tap the level bubble (top right) to re-level, or drag it to tip by hand
- Desktop: arrow keys tilt, `0` re-levels, `W` water, `M` mode

## How it works
- Terrain is a 120-column heightfield; contours are drawn per-pixel in a WebGL 2 shader (index contour every 5th line)
- Water is a virtual-pipe shallow-water simulation with sealed edges; tilt adds a slope term to the water surface
- Everything lives in `index.html`, no build step
