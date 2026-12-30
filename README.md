# SSM Power Analysis Toolkit

## December 30, 2026

This source version corresponds to [ssmpower 1.2.0.9002](https://github.com/kimberlyjg/ssmpower). The hosted app may differ. This repository does not deploy the app.

Amplitude power and sample size calculations are paused. Please revisit previous estimates before relying on them. Elevation measures a different feature of the profile. Elevation projections assume k = 0.60 and can vary with inter-octant correlations. Check that assumption for the intended measure and population.

The default is now two-sided with effect 0.11. Power curves preserve the chosen allocation, sample size plots include the requested effect, and the table and heatmap share the same inputs.

Run locally with `shiny::runApp(".")` after installing shiny, bslib, ggplot2, scales and DT. See [Gilbert (2026), Assessment](https://doi.org/10.1177/10731911261444969). Amplitude recommendations are under review.
