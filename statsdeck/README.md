# The number is never alone

An interactive presentation on why statistical understanding matters, told through ten live experiments. Every chart on screen is a simulation running in the browser, not a picture of one.

**The narration is an AI-generated voice.**

## How to watch

Watch it at https://brianisbrian.github.io/statsdeck/ or download this folder and open `index.html` in a browser.

Press **Play** and the deck presents itself: a narrator reads each step and the slides advance on their own. On a phone, turn it sideways first.

| Control | What it does |
|---|---|
| Play button, or P | Start or pause the narrated run-through |
| Arrow keys, or the arrow buttons | Step forward and back by hand |
| Sound button, or M | Turn music and sound effects on or off |
| R | Rerun the current experiment with new random data |
| N | Show speaker notes |
| F | Full screen |

Sound starts after the first tap or key press, because browsers do not allow a page to play audio before that.

## The ten experiments

1. **Chance has a shape.** Thousands of balls fall through pegs and pile into a bell curve.
2. **Averages.** Drag one person's income to a billion dollars and watch the mean leave while the median stays.
3. **Small samples.** 300 towns with the same true rate. The best and worst are all tiny.
4. **Base rates.** A test that catches 90% of cases, where a positive result means a 9% chance.
5. **Survivorship.** Bullet holes on returning bombers, and the hits nobody counted.
6. **Aggregation.** A trend that points up in total and down inside every group (Simpson's paradox).
7. **Regression to the mean.** The top and bottom scorers retest and drift back toward the middle.
8. **Multiple comparisons.** 100 studies of a pill that does nothing. A handful look significant.
9. **Uncertainty.** 60 polls drawn as ranges, with a slider for sample size.
10. **Denominators.** "Risk doubles" beside "one extra case per 10,000."

The deck closes with four questions to ask of any number.

## About the data

All data is simulated in the page for illustration. Nothing here is a real dataset. The cholesterol and exercise figures in the aggregation slide are invented to show the effect. The bomber slide follows the well-known account of Abraham Wald's work with the Statistical Research Group in 1943.

## What is in this repository

| File | Purpose |
|---|---|
| `index.html` | The whole presentation: slides, simulations, music, and sound effects |
| `00-00.mp3` to `11-04.mp3` | Recorded narration, one clip per click, named by slide and step |
| `narration_script.txt` | The full narration script, labeled to match the clips |

The MP3 files must stay in the same folder as `index.html`.

## How it works

- One HTML file with no libraries, no build step, and no fonts or images to download.
- The music and sound effects are synthesized by the page with the Web Audio API. There are no music files.
- The page makes no network requests while the recorded clips play.
- If a clip is missing or cannot play, the page falls back to the browser's own text-to-speech voice. In Microsoft Edge that fallback voice is an online one, so the narration text for that step is sent to Microsoft to be spoken.

## Accessibility

The on-screen text is real text and the deck can be driven from the keyboard. The experiments are drawn on a canvas and do not yet have text descriptions for screen readers, and the background animation has no pause control. The deck has not been tested against WCAG.
