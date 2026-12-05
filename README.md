# Calculate π via Monte Carlo

Estimate π by throwing random darts at a square: an animated Monte Carlo simulation that runs in your browser and works on phones.

**▶ Live demo: https://mikeiem.github.io/CalculatePi-MonteCarlo/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. Open the live link, or download the file and double-click it.

## How it works

Darts land at random, evenly spread across a 2 × 2 square. The square holds a circle of radius 1.

- The square has area 4 and the circle has area π, so a dart lands inside the circle with probability **π / 4**.
- After *n* darts, of which *inside* hit the circle:

  **π ≈ 4 × inside ÷ total**

- This is the same as the classic version, which uses a unit square and a quarter circle; only the picture is bigger.
- The error shrinks roughly like **1/√n**, so about 100× more darts gives one more correct digit. The convergence chart shows the estimate settling on π inside the expected ±2σ band (±3.28/√n).

Darts inside the circle are blue and darts outside are red. Darts within a hair of the circle line (|x² + y² − 1| < 0.001) are yellow, and each one still counts as in or out by the side it falls on.

## Controls

| Control | What it does |
|---|---|
| **Run Simulation** | Starts a new run. While running it becomes **Pause**; when paused it becomes **Resume**. |
| **Clear Screen** | Stops the run and wipes the board, counts and chart. |
| **Exit** | Stops the simulation and closes the page, or shows a "stopped" screen if the browser won't close the tab. |
| **Tap / click the board** | Run, pause or resume. |
| **# Iterations** | How many darts to throw (commas are added as you type). Presets: 100K, 1M, 10M, 100M, 1B. |
| **Speed** | How many darts are thrown each second: Very Slow 100, Slow 1,000, Fast 20,000, Very Fast 250,000, Light Speed 4 million, Ludicrous Speed as fast as your device can go. You can change it while it runs. |
| **Slow start** | Starts at about 60 darts a second and doubles every ¾ s, until it reaches the chosen Speed, so you can watch the first darts land. |

| Key | Action |
|---|---|
| `Space` / `R` | Run / Pause / Resume |
| `Enter` | In the # Iterations box: start the run |
| `C` | Clear Screen |
| `Q` | Exit |
| `1` – `6` | Speed: Very Slow … Ludicrous Speed |
| `[` / `]` | Speed one step slower / faster |
| `W` | Slow start on / off |
| `?` | Show help |
| `Esc` | Close help |

If your device has **Reduce motion** turned on, the board and numbers refresh in calm one-second steps while the simulation keeps running at the chosen Speed.

## About

This is a web version of my original **VB.NET Windows Forms** app, *Calculate PI via Monte Carlo Method*. It was rebuilt as a single responsive web page so it runs on any phone, tablet or computer.

## License

[MIT](LICENSE)
