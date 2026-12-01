# Constrained X-Ray Reflectivity Analysis Using Reflectorch

## Motivation

During thin-film growth, consecutive scans are not independent: they follow the same film over time. I explored whether this information could improve the analysis.

### My Questions

1. Can simple, well-known assumptions about growth make the fitted parameters more reliable? I tested these three conditions:
    * the substrate does not change
    * the film only gets thicker
    * the surface roughness does not change abruptly

2. Which of these help, and which hurt when they do not match the real growth?

3. Can these facts be built into the model itself, rather than added as penalty terms?
A Kalman filter estimates each scan from the previous ones, allowing each parameter to change only within physical limits. Since it needs only past scans, it could run in real time during an experiment.

