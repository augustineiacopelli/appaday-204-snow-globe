# Snow Globe | AppADay 204

A calm, shakeable winter scene in a single web page. Shake your phone, tap the glass, or press Space and hundreds of flakes swirl around a cabin, a country church, or a snowman, then drift down over roughly ten to fifteen seconds and pile lightly on the ground. When the air clears, a quiet message fades in and the animation goes to sleep.

**Live app:** https://augustineiacopelli.github.io/appaday-204-snow-globe/

**Portfolio:** https://augustineiacopelli.github.io/appaday/

Category I (Interactive), accent #5B4BC4.

## How to use

Tap anywhere on the globe to shake it. Flakes burst away from the spot you tapped, and the swirl turns in the direction of your tap. On a desktop, click the globe or press Space. On a phone, shake the device itself. iPhone asks for motion permission first, so tap Enable Shake once and allow access. Tilting the phone steers the falling snow up to 45 degrees off vertical, just like a real globe.

Choose Cabin, Church, or Snowman below the globe. The gear button opens Settings, where you can turn on a soft three note chime (off by default), turn the calm message off or on, and pick Light (250), Normal (450), or Heavy (700) snow. Every choice is remembered on the device.

The calm messages rotate through All is calm, all is bright; Be still, and know that I am God; Breathe.; and Let it settle.

## How it works

Everything is drawn on one canvas in globe units, where the glass is a circle of radius 1. The sky, moon, trees, scene, and snow mound are painted once into an offscreen back layer, and the glass highlights and wooden pedestal with its brass band are painted into front and base layers, so each frame only draws three images plus the flakes.

Each flake lives in typed arrays for position, velocity, size, drag, wobble phase, and amplitude. Gravity pulls each flake toward its own terminal velocity of 0.12 to 0.2 units per second, a decaying swirl field (2.5 second time constant) stirs the water after a shake, flakes reflect off the inside of the glass, each flake also flutters on its own random walk that grows stronger while the water is stirred, and a flake that reaches the ground settles there and raises a 48 bin heightmap, which is how the snow builds up. A shake lifts every flake and knocks most of the buildup loose.

Phone shakes are detected from DeviceMotion acceleration above 14 m/s2 with a 250 ms cooldown, falling back to acceleration including gravity when a device reports no linear acceleration. Device orientation becomes a filtered gravity direction, adjusted for screen rotation. If no motion data arrives within a second, the hint switches to the click and Space instructions.

The animation loop sleeps once every flake has settled and the calm message has shown, and it pauses when the tab is hidden. With prefers-reduced-motion set, the app starts on Light snow and halves the swirl.

## Storage

Settings are saved in localStorage under appaday-204-scene, appaday-204-sound, appaday-204-message, and appaday-204-amount. Nothing leaves the device.

## Tech

One ASCII clean index.html with inline CSS and vanilla JavaScript, Canvas 2D, Web Audio, and the DeviceMotion and DeviceOrientation APIs. No libraries and no build step. Device motion requires HTTPS, so test shaking on the published GitHub Pages URL rather than a local file.

Part of AppADay, one complete web app shipped every day.
