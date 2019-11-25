### This project utilizes the following technologies:
* `JavaScript` for render and user interaction logic
* `Three.js` to animate 3D computer graphics in a web browser (Three.js uses WebGL).
* `Web Audio API` to create audio visualization and apply spatial effects.
* `D3.js` to convert audio data to a `three.js` path.
* `Music-tempo.js` to track the beat and determine the tempo (BPM) of a song. It uses the algorithm "Beatroot" by Simon Dixon.
* `Webpack` to bundle `JavaScript` files.

There will be four scripts involved in this project:

* `Synth.js` will be the entry file that handles the rendering of elements to the DOM.
* `Soundwave.js` will house the constructor and update functions for the 3D Soundwave objects. Each object will contain a shape (circle, hexagon, or pentagon), render origin, and render direction.
* `Keyboard.js` will will handle the logic for user interaction updating the necessary `soundwave.js` elements for render.