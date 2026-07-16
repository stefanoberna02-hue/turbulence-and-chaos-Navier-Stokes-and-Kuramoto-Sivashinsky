# Turbulence at Finite Reynolds Number and the Skeleton of Chaos

Collaborative coursework completed for **ME-467 — Turbulence** at **EPFL**
during the **Spring 2026 semester**, taught by **Prof. Tobias Schneider**.

This repository studies two related aspects of turbulence and nonlinear
dynamics:

1. intermittency corrections to Kolmogorov's K41 theory using an experimental
   turbulent velocity signal;
2. the transition to chaos and the unstable periodic-orbit skeleton of the
   Kuramoto–Sivashinsky equation.

This is a portfolio copy of the original collaborative repository maintained
by **Sofia Sannino**. The original Git history has been preserved so that the
development of the project and the authorship of individual commits remain
visible.

## Authors

The computational project was developed collaboratively by:

- **Stefano Bernasconi**
- **Francesco Derme**
- **Alex Dell'Orto**
- **Sofia Sannino**

This portfolio copy is maintained by **Stefano Bernasconi** and includes his
individual final report. Its publication under his account does not imply
exclusive authorship of the collaborative work.

## Part I — Intermittency corrections to K41

<p align="center">
  <img src="figures/k41_energy_spectrum.png" width="900"
       alt="Energy spectrum of an experimental turbulent velocity signal compared with K41 and intermittency-corrected scaling laws">
</p>

<p align="center">
  <em>
    Energy spectrum of the experimental velocity signal, showing the raw and
    logarithmically smoothed spectra together with the K41, beta-model, and
    bifractal scaling predictions.
  </em>
</p>

The first part analyses an experimental turbulent velocity signal within the
framework of Kolmogorov's 1941 theory.

Taylor's frozen-flow hypothesis is used to interpret the temporal measurements
as a spatial velocity signal. The analysis then considers:

- turbulence intensity and spatial autocorrelation;
- correlation and integral length scales;
- the kinetic-energy spectrum and its normalization;
- inertial- and dissipative-range estimates;
- dissipation rates and Reynolds numbers;
- longitudinal velocity increments and their probability distributions;
- second- and third-order structure functions;
- the four-fifths law;
- flatness and hyperflatness;
- intermittency corrections based on the beta-model and a bifractal model.

The results are broadly consistent with the principal K41 scaling predictions
inside the finite inertial range, including an approximately `k^(-5/3)` energy
spectrum. The scale-dependent tails of the increment distributions, flatness,
and hyperflatness nevertheless reveal intermittency and the limitations of
simple K41 self-similarity at finite Reynolds number.

The experimental velocity dataset is not included in this portfolio copy.
See [`Part1-K41/data/README.md`](Part1-K41/data/README.md).

## Part II — Chaos and its periodic-orbit skeleton

<p align="center">
  <img src="figures/kse_chaotic_attractor_upos.png" width="850"
       alt="Three-dimensional projection of the chaotic Kuramoto–Sivashinsky attractor and five unstable periodic orbits">
</p>

<p align="center">
  <em>
    Projection of the chaotic attractor onto energy, production, and
    dissipation coordinates, together with five unstable periodic orbits
    forming part of its dynamical skeleton.
  </em>
</p>

The second part studies the Kuramoto–Sivashinsky equation using a spectral
representation and an ETDRK4 time-integration scheme.

The numerical investigation covers:

- fixed-point, periodic, chaotic, and hyperchaotic regimes;
- sensitivity to initial conditions and empirical decorrelation times;
- computation of the leading Lyapunov exponents;
- identification of neutral and unstable state-space directions;
- continuation of a periodic orbit as the hyperviscosity is varied;
- Floquet multipliers and the loss of stability of the limit cycle;
- detection of unstable periodic orbits;
- comparison between local Floquet instabilities and the global Lyapunov time.

The computed unstable periodic orbits are embedded in the same regions of
state space visited by the chaotic trajectory. They therefore form part of the
recurrent dynamical skeleton around which the chaotic motion can temporarily
organize.

## Code provenance

The codebase was not developed entirely from scratch.

Some MATLAB utilities and analysis templates were supplied by the ME-467
teaching staff as course starter code.

For Part I, the supplied material included data-loading utilities, a
preliminary spectral routine, a partially completed autocorrelation routine,
function interfaces, and templates for the required analyses. The student
group completed the missing implementations, physical normalizations, scale
estimates, statistical analyses, intermittency models, and visualizations.

For Part II, the supplied infrastructure included the spectral state
representation, de-aliasing utilities, the ETDRK4 integrator, projection
utilities, and a shooting-based periodic-orbit search routine. The student
work included completing the Jacobian and the main analysis scripts,
configuring the numerical experiments, computing stability quantities, and
interpreting the resulting dynamics.

The inclusion of a source file does not imply that every line of that file was
written from scratch by the student authors. A detailed account is provided
in [`NOTICE.md`](NOTICE.md).

## Repository structure

```text
.
├── README.md
├── NOTICE.md
├── figures/
│   ├── k41_energy_spectrum.png
│   └── kse_chaotic_attractor_upos.png
├── report/
│   └── stefano_bernasconi_me467_report.pdf
├── Part1-K41/
└── Part2-Chaos/
```

Generated numerical outputs are excluded from version control. The selected
portfolio figures are stored separately in `figures/`.

## Requirements

The numerical programs were developed in **MATLAB**.

The periodic-orbit search uses `fsolve` and therefore requires the MATLAB
**Optimization Toolbox**. Part I additionally requires the experimental
velocity dataset, which is not redistributed with this repository.

## Report

The complete methodology, numerical results, and interpretation are available
in:

- [`report/stefano_bernasconi_me467_report.pdf`](report/stefano_bernasconi_me467_report.pdf)

The report was written individually by Stefano Bernasconi and is the primary
reference for the numerical parameters and detailed discussion.

## Original repository

The original collaborative repository was maintained by Sofia Sannino:

- [Original repository](https://github.com/sofiasannino/Deterministic-Chaos)

## Attribution and licensing

This repository combines collaborative student work, course-provided starter
material, an individual report, and selected portfolio figures. No single
license is asserted for the repository as a whole.

The verbatim MIT notice inherited from the original repository is preserved
at
[`LICENSES/MIT-original-repository.txt`](LICENSES/MIT-original-repository.txt).
It remains applicable only to the material that it validly covered in the
original repository.

See [`NOTICE.md`](NOTICE.md) and [`LICENSES/README.md`](LICENSES/README.md)
for provenance and licensing details.
