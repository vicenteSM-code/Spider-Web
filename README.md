# Attribute Player

A stand-alone web app (plain HTML, CSS and JavaScript, no build step). Set a point on each axis of a spiderweb and the matching audio stems blend over a steady foundation.

- Axes: Thoughtful (top), Confident (right), Informal / Playful (bottom), Creative (left). Each point runs from 0 to 5 and always starts at 0.
- The Foundation stem always plays. The four attribute stems play together at the levels you set.
- Drums (low, mid, high) follow the overall energy of the web. Auto, Off, Low, Mid and High overrides are in the Mix panel.
- The Sound Design Layer comes in at high energy, and the Transition FX fires when a different attribute becomes the strongest. Both can be switched off.
- All stems are 8-bar loops at 90 BPM (21.33 s, 48 kHz stereo) and start on the same clock.

## Run locally

Browsers block audio loading from `file://`, so serve the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish on GitHub Pages

1. Repository Settings, Pages.
2. Source: Deploy from a branch. Branch: `main`, folder `/ (root)`.
3. The app is then live at `https://<user>.github.io/<repo>/`.

## Files

- `index.html` is the whole app.
- `audio/` holds the ten stems (WAV, about 37 MB in total).
