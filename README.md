# sun-and-moon-tracker

Hold up your phone to see the paths of the sun and moon over the live camera view, with rising and setting times for any date.

Everything is in `index.html`. There is nothing to install or build.

## Run it

The camera, compass and location need an `https://` address. In this repo, go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. Open the link it gives you in Safari or Chrome on your phone.

## Choose a place

The app asks you to turn on location when it opens. You can also search for a place or enter coordinates, and change it later in **Info**. Your choice is saved only on your phone.

Place search uses the free [Open-Meteo](https://open-meteo.com) geocoding service with GeoNames data. It covers towns, suburbs and landmarks, not street addresses. The free service is for [non-commercial use](https://open-meteo.com/en/terms).

## The screen

There are three views, on the opening screen and at the top of every view. The one you are in is gold.

- **Camera:** the paths over the live camera view.
- **Whole sky:** a flat chart of the full paths, without the camera.
- **Compass:** shows which way the phone points, from true north and as a magnetic compass reads it, with dots for the sun and moon. Hold the phone flat or upright. It uses the same direction as the camera view, so **Align** corrects both.

**Info** (rising, setting, daylight and moon phase) and **Settings** open over any view; tap the view to close them. The arrow in the bottom bar hides the sliders. **Home**, or your phone's Back button, returns to the opening screen and turns the camera off.

## Move through time

- **Play:** runs through the chosen day at one hour a second, and repeats until you pause it.
- **Time slider:** drag it and the sun and moon follow.
- **Month slider:** jumps a month at a time, up to a year either way, keeping the same day of the month. The arrows step one month and can go further.
- **Date:** pick an exact date to see its paths as solid lines and today's as dashed lines, with the differences listed in **Info**. Turn the comparison off in **Settings**.
- **Season:** shows the season on the chosen date and how far through it you are, for the hemisphere of your place. Seasons start on 1 December, March, June and September.
- **Rising and setting times:** tap one, in the picture or in **Info**, to go to that moment. Both show the pass on screen, which is the next one when the sun or moon is down.
- **Now:** returns to the current time.

## Line it up

**Align** is a button in the camera and compass views. It has two steps, each with a **Reset**:

1. **Direction:** drag until the marker sits on the real sun or moon, to correct compass error.
2. **Zoom:** if the overlay moves faster or slower than the scene, use **Match zoom**: tap a distant object, turn the phone, and tap it again. **Switch lens** changes rear camera. The app starts on the main one where the phone identifies it.

**iPhone:** hold the phone flat for a moment at the start to set the compass. Do it again every few minutes, because the direction slowly drifts.

**Settings** lists the exact direction and height of the sun and moon, for checking against another app.

Times assume a flat horizon. Never look straight at the sun: watch the screen.

## Libraries

Bundled in `index.html`: [Astronomy Engine](https://github.com/cosinekitty/astronomy) (sun and moon positions) and [geomagnetism](https://github.com/naturalatlas/geomagnetism) (compass correction).
