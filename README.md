# sun-and-moon-tracker

Hold up your phone to see the paths of the sun and moon over the live camera view, with rising and setting times for any date.

Everything is in `index.html`. There is nothing to install or build.

## Run it

The camera, compass and location need an `https://` address. In this repo, go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. Open the link it gives you in Safari or Chrome on your phone.

## Line it up

- **Align:** drag until the marker sits on the real sun or moon, to correct compass error.
- **iPhone:** hold the phone flat for a moment at the start to set the compass.
- **Settings > Camera zoom match:** adjust if the overlay moves faster or slower than the scene.

Times assume a flat horizon. Never look straight at the sun: watch the screen.

## Libraries

Bundled in `index.html`: [Astronomy Engine](https://github.com/cosinekitty/astronomy) (sun and moon positions) and [geomagnetism](https://github.com/naturalatlas/geomagnetism) (compass correction).
