# Bike Car Count

Know which Caltrain bike car has room before your train pulls in.

Built for the Peninsula Innovation Hackathon.

**[Try the live demo](https://misterantoniochow-gif.github.io/bike-car-count/)**

## The problem

Every Caltrain electric train has two bike cars with 36 racks each. On the platform, you can't tell which car is full until the doors open. Pick the wrong door and you're turned away, then you wait for the next train.

## What it does

- **Platform view:** pick your station and direction. The app shows how many racks will be open in each bike car when the next train arrives, tells you which door to wait at, and lists the next few trains.
- **On board view:** riders tag the stop where they get off (a digital version of Caltrain's paper bike tag), so riders further down the line know when a rack opens up. Riders can also take a photo of the racks, and an object detector counts the bikes right in the browser.
- **Line view:** every bike car on the line, filling and emptying station by station, plus a table of which trains overflow and how many riders get bumped with and without the app.

## What's real and what's simulated

- **Real:** Caltrain station names and order, and the two-bike-car, 36-racks-per-car layout of the electric trains.
- **Simulated:** the timetable (sample trains S1 to S8 and N1 to N8, not real train numbers) and the riders. The bump numbers come from that simulation.

The app is an independent student project and is not affiliated with Caltrain.

## Run it locally

The page loads the model files with `fetch`, so it needs a local web server (opening `index.html` directly from disk won't load the detector).

```bash
cd bike-car-count
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Put it on GitHub Pages

1. Push this folder to a GitHub repository (all files at the repository root).
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<username>.github.io/<repository-name>/`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles, simulation and photo counting |
| `tf.min.js` | TensorFlow.js 4.22.0 |
| `coco-ssd.min.js` | COCO-SSD 2.2.3 object detection wrapper |
| `model.json` and `group1-shard*of5` | COCO-SSD model weights (about 18 MB), loaded the first time someone counts a photo |

## Built with

- Plain HTML, CSS and JavaScript (no build step)
- TensorFlow.js and the COCO-SSD model for on-device bike detection
- Barlow and Barlow Condensed fonts from Google Fonts

See `THIRD_PARTY_NOTICES.md` for licenses of the bundled libraries and model.
