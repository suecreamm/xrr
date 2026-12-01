# Constrained X-Ray Reflectivity Analysis Using Reflectorch

## Motivation

During thin-film growth, consecutive XRR scans are not independent: they follow the same film over time. Neural networks such as Reflectorch, however, analyze each scan on its own. I explored whether simple facts about growth could make the fitted parameters more reliable:

- the substrate does not change
- the film only gets thicker
- the surface roughness does not change abruptly

I asked which of these help, which hurt when they do not match the real growth, and whether they can be built into the model itself (a Kalman filter) instead of being added as penalty terms.

## Results

Test series: DIP_3 (61 scans). Error = thickness MAE against the published reference fits.

**1. A better curve fit is not a better structure.** Adding a curve loss to the network lowered the curve error (0.47 to 0.41) but raised the thickness error from 85 to 318 Å.

**2. Growth assumptions as penalties help, but not all of them.**

| Step | Typical thickness error |
|---|---|
| Raw network | 37 to 318 Å |
| Curve fit only (P0) | 26 to 288 Å |
| + film only gets thicker (P1) | lower for 6 of 8 networks (e.g. 46 to 22 Å) |
| + substrate does not change (P2) | **about 6 Å** for the adapted networks |

<p align="center">
  <img src="./images/thickness_mae_by_stage.png" width="85%">
  <br><em>Thickness error for each starting network (NN) and after each penalty stage (P0 to P3).</em>
</p>

The roughness smoothness term (P3) made roughness smoother for every network, but made thickness worse for the best networks (about 6 to 20 Å). It flattens real changes, so it hurts when growth is not smooth.

<p align="center">
  <img src="./images/roughness_P2_vs_P3.png" width="75%">
  <br><em>Surface roughness over time. P3 (bottom) removes the jumps of P2 (top) but flattens the late-stage rise.</em>
</p>

**3. A Kalman filter works better than penalties, using only past scans.**

| | Median over 8 starting networks | Worst |
|---|---|---|
| Penalties, full series (P2) | 33 Å | 141 Å |
| Kalman filter, causal | **8 Å** | 15 Å |

It also recovered networks that were badly off (139 Å to 1.4 Å).

<p align="center">
  <img src="./images/kalman_trajectories.png" width="85%">
  <br><em>Kalman filter (blue, with 2 sigma band) vs network guess (grey) and joint penalty fit (orange). Top: network B, bottom: official checkpoint.</em>
</p>

In a real-time test (fit the first 80% of each series, predict the last 20% with no new data), the median forecast error was **0.7 to 6 Å**, compared with 14 to 32 Å for simply keeping the last value.

<p align="center">
  <img src="./images/forecast_last20.png" width="95%">
  <br><em>Forecast after the dotted line uses no new data. DIP_3 with network C (right) is the worst case.</em>
</p>


## Sources

- [Munteanu et al. (2024)](https://doi.org/10.1107/S1600576724002115)
- [Reflectometry dataset](https://github.com/schreiber-lab/reflectometry-dataset)
- [Reflectorch](https://github.com/schreiber-lab/reflectorch)
