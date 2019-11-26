### This project utilizes the following technologies:
* `JavaScript` for render and user interaction logic
* `D3.js` to animate computer graphics in a web browser.
* `Web Audio API` to create audio visualization and apply spatial effects.
* `Music-tempo.js` to track the beat and determine the tempo (BPM) of a song. It uses the algorithm "Beatroot" by Simon Dixon.
* `Webpack` to bundle `JavaScript` files.

There will be four scripts involved in this project:

* `Synth.js` renders of synthesizer elements to the DOM.
* `Soundwave.js` will house the constructor and update functions for the 3D Soundwave objects. Each object will contain a shape (circle, hexagon, or pentagon), render origin, and render direction.
* `Keyboard.js` will will handle the logic for user interaction updating the necessary Soundwave objects for render.