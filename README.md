# Numerical Simulations of Interacting Particle Systems

This repository contains notebooks and presentation materials for an Illinois Mathematics Lab project on numerical simulations of interacting particle systems. The project studies stochastic particle models from the Kardar-Parisi-Zhang (KPZ) universality class and compares Monte Carlo simulations with predicted limiting shapes and fluctuation laws.

The main focus is on exclusion and zero-range particle systems, including TASEP, ASEP, SSEP, TAZRP, and q-TAZRP. The notebooks build simulations from elementary update rules, visualize empirical height and density profiles, and compare scaled fluctuation data with the Tracy-Widom distribution.

## Project Goals

- Simulate interacting particle systems with step and related initial conditions.
- Study hydrodynamic-scale height and density profiles.
- Numerically test fluctuation predictions for KPZ-type models.
- Compare empirical probability density functions and cumulative distribution functions with Tracy-Widom laws.
- Improve simulation speed using event-driven updates and Numba compilation.

## Repository Contents

| File | Description |
| --- | --- |
| `iml 1 draft.ipynb` | Early simulations for SSEP, ASEP, and TASEP height functions under step initial data. |
| `iml 2 draft.ipynb` | TASEP height simulations and initial experiments with rescaled fluctuations. |
| `iml 3 draft.ipynb` | Refinements of the TASEP fluctuation simulation, including optimized implementations. |
| `iml 4 draft.ipynb` | TASEP simulations compared with Tracy-Widom distributions using PDF and CDF plots. |
| `iml 5 draft.ipynb` | Additional TASEP ensemble simulations and scaling experiments. |
| `iml 6 draft.ipynb` | Simulations related to colored particle systems and theorem-based experiments. |
| `iml 7 draft.ipynb` | TAZRP density and height simulations. |
| `iml 8.ipynb` | q-TAZRP simulations with Numba acceleration and Tracy-Widom comparisons. |
| `iml 9.ipynb` | Further q-TAZRP height simulations and distributional experiments. |
| `iml_project_plan.pdf` | Project proposal and initial plan. |
| `IML_midtermpresentation_sp26_Numerical_Simulations_of_Interacting_Particle_Systems_.pdf` | Midterm presentation slides. |
| `IML_poster_sp_26_Numerical_Simulations_of_Interacting_Particle_Systems.pdf` | Final project poster. |

## Models

### SSEP, ASEP, and TASEP

The exclusion-process notebooks simulate particles on a one-dimensional lattice. Each site can contain at most one particle, and particles attempt to jump according to model-specific rules:

- **SSEP**: symmetric simple exclusion process.
- **ASEP**: asymmetric simple exclusion process with right and left jump probabilities.
- **TASEP**: totally asymmetric simple exclusion process, where particles move only in one direction.

These simulations are used to generate height functions and compare empirical macroscopic profiles with expected limiting shapes.

### TAZRP and q-TAZRP

The zero-range-process notebooks simulate systems where multiple particles may occupy a site and jump rates depend on the site occupation number. The q-TAZRP experiments include density profiles, target height measurements, intersection-finding utilities, and fluctuation comparisons.

### Tracy-Widom Comparisons

Several notebooks rescale simulated height fluctuations and compare the resulting empirical distributions with the Tracy-Widom distribution, especially the GUE Tracy-Widom law. Visual comparisons include histograms, kernel density estimates, and CDF plots.

## Requirements

The notebooks are written in Python and use common scientific-computing packages:

```bash
pip install numpy matplotlib scipy numba TracyWidom
```

Depending on your Python environment, the Tracy-Widom package may be imported as either `TracyWidom` or `tracy_widom`. The notebooks include both import styles in different experiments.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/williamwyh/Numerical-Simulations-of-Interacting-Particle-Systems.git
   cd Numerical-Simulations-of-Interacting-Particle-Systems
   ```

2. Install dependencies:

   ```bash
   pip install numpy matplotlib scipy numba TracyWidom
   ```

3. Open the notebooks:

   ```bash
   jupyter notebook
   ```

4. Run the notebooks in order if you want to follow the development of the project:

   ```text
   iml 1 draft.ipynb
   iml 2 draft.ipynb
   ...
   iml 9.ipynb
   ```

Some simulations use large values such as thousands of time steps and many Monte Carlo trials. These cells may take a while to run. For quick testing, reduce parameters such as `L_time`, `L`, `t_macro`, `n_trials`, or `num_trials`.

## Notes

- The notebooks are exploratory research notebooks rather than a packaged Python library.
- Later notebooks generally contain more optimized and polished versions of earlier experiments.
- Numba-accelerated cells may take longer on the first run because functions must be compiled.
- The included PDFs summarize the project motivation, progress, and final results.

## Acknowledgments

This work was developed as part of an Illinois Mathematics Lab project on numerical simulations of interacting particle systems.
