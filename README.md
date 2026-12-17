# WASP-18b Exoplanet Transit Analysis Using TESS Data

## Aim

This project analyzes space-telescope light curves of the ultra-short-period Hot Jupiter **WASP-18b** to measure its orbital period ($P$), transit depth ($\\delta$), planet-to-star radius ratio ($R\_p / R\_\*$), and transit duration ($T\_{14}$) with $1\\sigma$ uncertainties using Python.

## Data Source

* **Mission:** NASA Transiting Exoplanet Survey Satellite (TESS)
* **Archive:** Mikulski Archive for Space Telescopes (MAST), accessed via `astroquery`
* **Product:** 2-minute cadence (`120 s`) SPOC light curve FITS files (`PDCSAP\_FLUX`), covering Sector 2 for the single-sector pipeline and Sectors 2, 3, and 29 for the multi-sector extension.

\---

## Theoretical Concepts

### 1\. Why is detrending necessary?

Even after NASA's `PDCSAP\_FLUX` processing, a star's measured brightness still drifts slowly over hours or days due to spacecraft temperature changes, pointing jitter, rotating starspots, and tidal stretching of the star by WASP-18b's gravity. **Detrending** models this slow background wave (using a Savitzky-Golay filter) and divides it out so the normal, out-of-transit baseline sits flat at `1.0`. Without detrending:

* The Box Least Squares (BLS) periodogram loses sensitivity to the transit dips.
* Phase-folded transits smear vertically instead of stacking cleanly.
* `curve\_fit` produces biased depth ($\\delta$) measurements and inflated error bars because the transit model assumes a flat baseline of `1.0`.

### 2\. What does the BLS periodogram show?

The **Box Least Squares (BLS) periodogram** plots **BLS Power** ($\\Delta \\chi^2$ improvement over a flat line) against thousands of trial orbital periods. Because planetary transits are sharp, periodic, box-shaped drops rather than smooth sine waves, BLS slides a repeating rectangular box across the light curve at each trial period:

* The **tallest spike** marks the true orbital period ($P \\approx 0.94145\\text{ days}$), where every transit dip lines up simultaneously.
* **Smaller secondary peaks** are harmonics (integer multiples like $2P, 3P$) or multi-year gap aliases, which capture fewer transits and therefore score lower.

### 3\. Why does transit depth give approximately $R\_p / R\_\* = \\sqrt{\\delta}$?

When a dark spherical planet of radius $R\_p$ passes completely in front of a uniformly bright spherical star of radius $R\_\*$, the fractional drop in starlight (the **transit depth**, $\\delta$) equals the ratio of their projected circular areas:

$$\\delta = \\frac{\\Delta F}{F\_0} \\approx \\frac{\\pi R\_p^2}{\\pi R\_*^2} = \\left(\\frac{R\_p}{R\_*}\\right)^2$$

Taking the square root of both sides gives:

$$\\frac{R\_p}{R\_\*} \\approx \\sqrt{\\delta}$$

For WASP-18b, $\\delta \\approx 0.01$ ($1%$), which immediately tells us $R\_p / R\_\* \\approx 0.10$ (the planet is roughly $10%$ as wide as its host star).

### 4\. Why was the period-search range selected?

* **Single-Sector Search (`0.5` to `5.0` days):** A single TESS sector lasts \~27.4 days. Searching `0.5` to `5.0` days covers the typical orbital periods of Hot Jupiters while guaranteeing multiple transits inside one sector and keeping the search fast.
* **Multi-Sector Search (`0.9410` to `0.9420` days):** Stitching Sectors 2, 3, and 29 extends the time baseline $T$ from \~27 days to \~750+ days. Because the required frequency spacing shrinks as $\\Delta f \\propto 1/T$, running a wide search across multiple years would test hundreds of thousands of periods and hang the notebook. Narrowing the grid around the single-sector estimate (\~`0.941` days) finishes in a few seconds while locking in $P$ to **6–7 decimal places**.

\---

## Installation

1. Clone this repository:

```bash
   git clone https://github.com/manan-keshwani7710/wasp18b-tess-transit-analysis.git
   cd wasp18b-tess-transit-analysis
   ```

2. Install the required Python libraries:

```bash
   pip install -r requirements.txt
   pip install jupyter
   ```

## How to Run

1. Launch Jupyter Notebook:

```bash
   jupyter notebook TESS\_WASP\_DATA.ipynb
   ```

2. Run **Cells 1–9** sequentially inside `TESS\_WASP\_DATA.ipynb`.

   * The notebook automatically downloads the required TESS FITS files into a local `data/` folder.
   * To run the multi-sector analysis (Sectors 2, 3, and 29), execute the multi-sector loop, multi-sector plot, and zoomed BLS cells at the bottom of the notebook.

\---

## Results

*(Replace the placeholder values below with your exact printed outputs from Cell 9.)*

|Parameter|Symbol|Measured (This Work)|Published Literature|
|-|:-:|:-:|:-:|
|Orbital Period|$P$|`0.94145 days`|$0.9414522\\text{ days}$|
|Transit Depth|$\\delta$|`\~0.95 - 1.00 %`|$\\approx 0.94% - 1.00%$|
|Radius Ratio|$R\_p / R\_\*$|`\~0.097 - 0.100`|$\\approx 0.097 - 0.100$|
|Transit Duration|$T\_{14}$|`\~2.15 hours`|$\\approx 2.15\\text{ hours}$|

\---

## Limitations

* **Limb Darkening:** The trapezoid model assumes the star's disk is uniformly bright, producing a flat bottom. Real stars are brighter at the center than at the edges (**limb darkening**), creating a slightly U-shaped transit bottom that requires a physical model (e.g., Mandel \& Agol 2002) for higher accuracy.
* **Detrending Bias:** Applying a Savitzky-Golay filter without masking the transits first can slightly absorb a small fraction of the transit depth into the baseline trend.
* **Constant Period Assumption:** Phase-folding across multiple years assumes $P$ is constant and does not measure potential tiny transit timing variations (TTVs) from tidal orbital decay.

