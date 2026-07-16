# Notice and attribution

## Project context

This repository is a personal portfolio copy of coursework completed for
**ME-467 — Turbulence** at **EPFL** during the Spring 2026 semester, taught by
**Prof. Tobias Schneider**.

The computational project was developed collaboratively by:

- **Stefano Bernasconi**
- **Francesco Derme**
- **Alex Dell'Orto**
- **Sofia Sannino**

The original collaborative repository was maintained by **Sofia Sannino**.
Its Git history has been preserved so that the development of the project and
the authorship of individual commits remain visible.

Publication of this portfolio copy under Stefano Bernasconi's account does not
imply exclusive authorship or ownership of the collaborative work.

## Individual report

The report included at

`report/stefano_bernasconi_me467_report.pdf`

was written individually by **Stefano Bernasconi**. It acknowledges the
collaborators with whom code, numerical results, and interpretations were
discussed.

## Course-provided starter code

The codebase was not developed entirely from scratch. Some MATLAB files were
supplied wholly or partially as starter material by the ME-467 teaching staff.

### Part I — Turbulence-data analysis

The supplied material included:

- basic data-loading utilities;
- a preliminary Fourier-spectrum routine;
- a partially completed autocorrelation routine;
- interfaces for the velocity-increment, Gaussian-fit, and structure-function
  routines;
- templates for the eight required analysis sections.

The student work included completing the missing routines, selecting and
applying the physical normalizations, computing turbulent scales and
dissipation estimates, generating the plots, fitting intermittency models, and
interpreting the results.

### Part II — Kuramoto–Sivashinsky equation

The supplied infrastructure included:

- construction of the physical and Fourier domains;
- conversion between physical fields and reduced state vectors;
- spectral de-aliasing;
- an ETDRK4 time integrator;
- energy, production, and dissipation projections;
- a shooting-based periodic-orbit search routine;
- a placeholder for the Jacobian of the flow map;
- partially completed task scripts.

The student work included completing the Jacobian and task scripts, running
the simulations, computing Lyapunov exponents and Floquet multipliers,
continuing periodic solutions, detecting unstable periodic orbits, producing
the final figures and tables, and interpreting the observed dynamics.

The inclusion of a source file does not imply that every line of that file was
written from scratch by the student authors.

## Portfolio additions

This portfolio version adds:

- a complete project README;
- explicit authorship and code-provenance documentation;
- the individual final report by Stefano Bernasconi;
- selected figures for presentation;
- information about the omitted experimental dataset;
- a clearer public-facing repository structure.

## Use and rights

This repository is published for academic documentation and portfolio
presentation. It is not presented as an open-source release.

Course-provided starter material is included with permission for this academic
and portfolio purpose and remains subject to any applicable course or
institutional terms.

The collaborative code, individual report, and selected figures remain
attributed to their respective authors and other relevant rights holders.
This portfolio copy does not grant additional permission to reuse,
redistribute, modify, sublicense, or relicense the contents, except where
permitted by applicable law or authorized separately by the relevant rights
holders.
