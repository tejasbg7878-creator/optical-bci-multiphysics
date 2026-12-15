# Optical BCI Multiphysics Simulation (`v0.1`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tejasbg7878-creator/optical-bci-multiphysics/blob/main/Untitled5.ipynb)


An end-to-end computational biophotonics benchmark modeling non-invasive optical Brain-Computer Interfaces (BCIs)—spanning light transport through human head layers, time-gated neural sensing, 3D diffuse optical tomography, and optogenetic thermal safety.

## What This Notebook Simulates

1. **Layered Tissue Attenuation & Wavefront Shaping (`[1&2]`):** Models light propagation through scalp, skull, CSF, and cortex, calculating acousto-optic (AO) guide-star phase conjugation and speckle decorrelation (`alpha`).
2. **Time-Gated SPAD fNIRS & Physiological Noise Removal (`[3]`):** Simulates picosecond photon time-of-flight gating and uses short-channel linear regression to strip out Mayer waves, respiration, and cardiac noise.
3. **3D Diffuse Optical Tomography (`[4]`):** Solves the ill-posed inverse problem using Tikhonov regularization to localize cortical absorption changes and measure spatial resolution (PSF FWHM).
4. **UCNP Optogenetics & Pennes Bioheat Safety (`[5]`):** Couples upconversion nanoparticle (UCNP) emission with DENAQ ion-channel activation while solving the time-dependent 1D Pennes bioheat PDE to ensure peak tissue heating stays safely under **+1.0 °C**.

## Quick Start

Click the **Open in Colab** badge at the top to run the full simulation and generate the 3-panel visualization dashboard directly in your browser with zero installation.

## Disclaimer
*This is an early-stage (`v0.1`) educational and research proof-of-concept using analytical diffusion approximations. It is intended for computational exploration only and not for clinical or medical device use.*
