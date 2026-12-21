# TVA Anomaly Files: Redistribution of the Multiverse

An interactive 3D explorer for **13 rare bivariate distributions**, each filed as a Marvel-themed "anomaly" with its real statistical name beneath it. Bend the parameters, slice the surface, sample from it, and see its CDF, moments, MGF and characteristic function.

**[Live demo](https://shaijusarah-sys.github.io/tva-anomaly-files/)** · Single HTML file · No install, no build step

<!-- Add a screenshot or GIF: ![Preview](preview.png) -->

Made for the **ST2CT0324 Multivariate Distributions** assignment, *Two Variables, One Picture*, at Rajagiri College of Social Sciences.

## What every distribution shows

| Required item | Where to find it |
|---|---|
| Joint PDF, surface and contour | 3D surface and contour print |
| Joint CDF F(x, y) = P(X ≤ x, Y ≤ y) | Joint CDF panel |
| MGF M(t₁, t₂) = E[e^(t₁X + t₂Y)] | MGF panel |
| CF φ(t₁, t₂) = E[e^(i(t₁X + t₂Y))] | CF panel, showing \|φ\| |
| Marginals of X and Y | f_X(x) and f_Y(y) panels |
| Conditionals Y given X = x, and X given Y = y | f(y \| x₀) and f(x \| y₀) panels, each with its own slider |
| Means, variances and covariance | Moments panel |
| Correlation ρ | Moments panel and live readout |
| Effect of the parameters | Parameter sliders, with every plot updating live |
| Suitable references | Notes and references panel, plus the Lineage tab |

**Existence is handled honestly.** Some of these distributions have no MGF or no moments:

- **Cauchy conditionals:** no mean, variance, covariance or MGF. The CF is shown.
- **Johnson S_U:** no MGF. The CF is shown.
- **Lomax and Inverted Dirichlet:** the MGF is shown only for t ≤ 0. The mean, variance and covariance show "does not exist" when the shape parameter is too small.
- **Exponential conditionals:** the MGF is shown only where it exists.

In these cases the page says so instead of showing a misleading number.

**Exact or numerical?** Moments are exact where a closed form is known (Lomax, Inverted Dirichlet, Gumbel Type II, and the means and variances of the copulas). Otherwise they are computed numerically over the plotted window. Gumbel Type II also shows its closed-form MGF.

## Views

| View | What it does |
|---|---|
| **Showcase** | Gallery of all 13 distributions with live heat-map thumbnails |
| **Lab** | Full workspace for one distribution |
| **Face-Off** | Compare any two distributions side by side |
| **Cinema** | Full-screen auto-orbit with pulse mode, a tour of all five themes, and PNG export |

**Lab tools**
- Parameter sliders with numeric input and reset
- Three render modes: Strata, Clay, Draft
- Slice plane at x₀ and y₀
- Highest-density-region pruning ("keep densest p%")
- Sample dropper and stream, with points overlaid on the surface and contours
- Live readouts: mass in window, correlation, mode, entropy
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
- Marginals come from numerical integration. Conditionals are a slice of the joint density divided by the marginal at that point.
- The joint CDF is a cumulative sum of the gridded density.
- The MGF and CF are numerical sums of e^(t·x) and e^(i t·x) over the grid, normalised so that φ(0) = 1.
- Spiky densities (Joe, Pearson II, Kotz, Inverted Dirichlet) are capped for display only. The statistics use the raw values.
- Samples are drawn from the gridded density by inverse-CDF sampling.

**Built with** vanilla JavaScript and [Plotly.js](https://plotly.com/javascript/) 2.35.

## References

- Kotz, Balakrishnan & Johnson (2000), *Continuous Multivariate Distributions, Vol. 1*, 2nd ed., Wiley.
- Nelsen (2006), *An Introduction to Copulas*, 2nd ed., Springer.
- Arnold, Castillo & Sarabia (1999), *Conditional Specification of Statistical Models*, Springer.
- Fang, Kotz & Ng (1990), *Symmetric Multivariate and Related Distributions*, Chapman & Hall.
- Plackett (1965), JASA. Ali, Mikhail & Haq (1978), JMVA. Gumbel (1960), JASA. Joe (1997), *Multivariate Models and Dependence Concepts*. Mardia (1962). Johnson (1949), Biometrika. Arnold & Strauss (1988), JASA. Tiao & Guttman (1965), JASA.

## Author

**Sarah**, 1st Year M.Sc. Statistics (Data Science), Rajagiri College of Social Sciences, Kochi
[LinkedIn](https://www.linkedin.com/in/sarah-shaiju) · [GitHub](https://github.com/shaijusarah-sys)

## Disclaimer

Marvel names and colour themes are fan-made tributes for education. This project is not affiliated with or endorsed by Marvel or Disney.
