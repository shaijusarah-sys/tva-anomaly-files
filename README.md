# TVA Anomaly Files: Redistribution of the Multiverse

An interactive 3D explorer for **13 rare bivariate distributions**, each filed as a Marvel-themed "anomaly" with its real statistical name beneath it. Bend the parameters, slice the surface, sample from it, and prune it down to its densest region.

**[Live demo](https://shaijusarah-sys.github.io/tva-anomaly-files/)** · Single HTML file · No install, no build step

<!-- Add a screenshot or GIF: ![Preview](preview.png) -->

## What you can do

| View | What it does |
|---|---|
| **Showcase** | A gallery of all 13 distributions with live heat-map thumbnails |
| **Lab** | Full workspace: 3D surface, contour print, both marginals and a conditional slice |
| **Face-Off** | Compare any two distributions side by side at default parameters |
| **Cinema** | Full-screen auto-orbit with a pulse mode, a tour of all five themes, and PNG export |

**Lab tools**
- Parameter sliders with numeric input and reset
- Three render modes: Strata, Clay, Draft
- Slice plane at x₀, with the conditional density f(y | x₀) plotted live
- Highest-density-region pruning ("keep densest p%")
- Sample dropper and stream, with points overlaid on the surface and contours
- Live readouts: mass in window, correlation, mode, entropy, f_X(x₀)
- Formula anatomy, real-world use and lineage for every distribution
- Six Infinity Stone colour palettes and four lighting finishes

## The 13 anomalies

| File | Marvel name | Distribution |
|---|---|---|
| TVA-001 | Sling Ring Gateway | Plackett Copula |
| TVA-002 | Pym Particle Link | Ali–Mikhail–Haq Copula |
| TVA-003 | Loki's Rivalry | Gumbel–Barnett Copula |
| TVA-004 | Ultron Swarm Spike | Joe Copula |
| TVA-005 | Infinity Stone Frailty | Mardia Bivariate Lomax |
| TVA-006 | Doom's Latveria Dome | Pearson Type II (Bounded Elliptical) |
| TVA-007 | Arc Reactor Ring | Kotz Type Distribution |
| TVA-008 | Bifrost Warp | Johnson S_U Bivariate |
| TVA-009 | Quantum Realm Fork | Normal Conditionals (Arnold) |
| TVA-010 | Civil War Hazard | Exponential Conditionals (Arnold–Strauss) |
| TVA-011 | Thanos Denominator | Inverted Dirichlet |
| TVA-012 | Tesseract Tether | Gumbel Type II Exponential |
| TVA-013 | Chaos Magic Cross | Cauchy Conditionals |

## Themes

Five fan-made colour palettes: **The Avengers**, **Age of Ultron**, **Infinity War**, **Endgame** and **Doomsday**.

## Run it

Open `index.html` in any modern browser. It needs an internet connection to load Plotly.js and Google Fonts.

To host it, enable **Settings → Pages → Deploy from a branch → main / root**.

## How it works

- Each density is evaluated on a grid, with sizes from 20×20 up to 64×64 depending on the view.
- Conditionally specified models (normal, exponential and Cauchy conditionals) are normalised numerically over the plotted window.
- Marginals come from numerical integration, and conditionals are the slice divided by f_X(x₀).
- Spiky densities (Joe, Pearson II, Kotz, Inverted Dirichlet) are capped for display only. The statistics use the raw values.
- Samples are drawn from the gridded density by inverse-CDF sampling.

**Built with** vanilla JavaScript and [Plotly.js](https://plotly.com/javascript/) 2.35.

## Author

**Sarah**, 1st Year M.Sc. Statistics (Data Science), Rajagiri College of Social Sciences, Kochi
[LinkedIn](https://www.linkedin.com/in/sarah-shaiju) · [GitHub](https://github.com/shaijusarah-sys)

## Disclaimer

Marvel names and colour themes are fan-made tributes for education. This project is not affiliated with or endorsed by Marvel or Disney.
