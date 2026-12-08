# Numerical Simulations of Interacting Particle Systems

This repository contains notebooks and presentation materials for an Illinois Mathematics Lab project on numerical simulations of interacting particle systems. The project studies stochastic particle models from the Kardar-Parisi-Zhang (KPZ) universality class and compares Monte Carlo simulations with predicted limiting shapes and fluctuation laws.

The main focus is on exclusion and zero-range particle systems, including TASEP, ASEP, SSEP, TAZRP, and q-TAZRP. The notebooks build simulations from elementary update rules, visualize empirical height and density profiles, and compare scaled fluctuation data with the Tracy-Widom distribution.

> Theoretical background below is paraphrased in our own words from the course notes on particle processes (the newer 10-page notes are used as the reference; the older notes number the same TASEP results as Theorems 2.1–2.4). The notes themselves are not included in this repository, and their text is not reproduced here.

## Theoretical Background

### Simulation engine: exponential clocks

Each particle (or site) carries an independent exponential clock of rate 1. Two facts make the continuous-time simulation work:

- The minimum of independent exponential clocks is again exponential, with rate equal to the sum of the rates. So the time to the next event is exponential with total rate equal to the number of movable particles/sites.
- The memoryless property means a clock that has already waited tells us nothing about how much longer it will wait, so the process can be advanced event by event without keeping waiting-time history.

Notebooks 02–09 use this directly: pick the next event time from an exponential distribution with the total rate, choose a movable particle/site uniformly, perform the jump, and repeat.

### Exclusion processes and the height function

On the lattice $\mathbb{Z} + \frac12$, each site holds at most one particle:

- **SSEP**: a particle attempts to jump left or right with equal probability.
- **ASEP**: it attempts right with probability $p$ and left with probability $q$, $p+q=1$, $p \ne q$.
- **TASEP**: $p=1$, $q=0$, so particles only attempt to jump right. A jump is blocked if the target site is occupied.

The notebooks use **step initial conditions**: every site $x < 0$ is occupied and every site $x > 0$ is empty. The configuration is also tracked through a **height function** $h(t,x)$, which steps down at a particle and up at a hole. For step initial conditions $h(0,x)=|x|$, and each particle jump flips a corner of the height function upward by 2. The integrated current $N_x(t)$ — the number of particles that have crossed $x$ by time $t$ — is $(h(t,x)-h(0,x))/2$, so at $x=0$ current fluctuations and height fluctuations are the same thing.

### TASEP: hydrodynamic limit and Tracy–Widom fluctuations

**Hydrodynamic limit (Theorem 3.1 in the notes).** After scaling space and time by $L$ and height by $L$, the height function converges to a deterministic limit shape:

$$\lim_{L\to\infty} \frac{1}{L} h(tL, xL) = \begin{cases} \dfrac{x^2+t^2}{2t}, & |x| \le t, \\ |x|, & |x| > t. \end{cases}$$

Inside $|x| \le t$ the limit is quadratic; outside it the initial $|x|$ shape is unchanged.

**Fluctuations (Theorem 3.2 in the notes).** The deviation from that limit is of order $L^{1/3}$, not $L^{1/2}$. With the rescaled height

$$h_L(t,x) = \frac{1}{L^{1/3}} h(Lt, L^{2/3}x) - L^{2/3}\frac{t}{2},$$

the fluctuations at $x=0$, $t=1$ converge to the GUE Tracy–Widom law:

$$\lim_{L\to\infty} P(h_L(1,0) \ge -s) = F_{\mathrm{GUE}}(s).$$

$F_{\mathrm{GUE}}$ is also written $F_2$. The same type of result holds away from $x=0$. The notebooks test this by histogramming many independent runs, smoothing with a kernel density estimate, and overlaying the theoretical $F_2$ density and CDF. The conversion between the simulated height and the standard $F_2$ scale uses the constant $c = 2^{-1/3}$.

Two related results from the notes are background only and are not simulated here: the rightmost particle has Gaussian (central-limit) fluctuations (Theorem 3.3), and Bernoulli product initial conditions are stationary under TASEP, with a linear hydrodynamic limit and Gaussian fluctuations away from the characteristic line (Theorems 3.4–3.6).

### Multispecies TASEP: the speed process

With several particle colours, a higher colour takes precedence: it can swap places with a lower-colour particle to its right, while a lower colour is blocked by any particle and a colour is blocked by its own colour.

**Theorems 4.1–4.2 in the notes.** With one colour-1 particle initially at $0$ and colour-2 particles packed to its left, its long-time speed $x_1(t)/t$ converges almost surely to a uniform random variable on $[-1,1]$. More generally, with colours $1, 2, 3, \dots$ in step order, the $n$-th particle's limiting speed $U_n$ is also uniform on $[-1,1]$. The collection $\{U_n\}$ is the **TASEP speed process**; the $U_n$ are not independent of each other.

### TAZRP and q-TAZRP

In the **totally asymmetric zero-range process (TAZRP)**, a site may hold any number of particles. Each site has a rate-1 clock; when it rings, one particle (if any) jumps one step right. The jump rate depends only on the site itself, not on neighbours.

The step analogue here is a **reservoir**: infinitely many particles at a single site just left of $0$ and no particles to the right. The TAZRP height function is defined differently from the TASEP one — a site with $k$ particles contributes a segment of slope $-k$, with $h(t,x) \to 0$ as $x \to \infty$ — and it can be coupled to TASEP by reading off gaps between particles, or blocks of particles between holes.

**Hydrodynamic limit (Theorem 5.1 in the notes).** From the reservoir initial condition,

$$\lim_{L\to\infty} \frac{1}{L} h(tL, xL) = \begin{cases} \dfrac{1-\sqrt{x/t}}{\sqrt{x/t}}, & 0 < x \le t, \\ 0, & \text{otherwise}. \end{cases}$$

Notebook 07 checks this formula directly against simulation, then studies fluctuations around it.

In **q-TAZRP**, a site with $k$ particles has total jump rate $(1-q^k)/(1-q)$, with $q \in [0,1)$. At $q=0$ this reduces to ordinary TAZRP. Because the maximum rate is $R_{\max} = 1/(1-q)$, the notebooks simulate it by rejection sampling: propose events at rate $R_{\max}$ and accept a jump with probability $1-q^k$.

The notebooks look at fluctuations at the point $x^*$ where the simulated height curve crosses the diagonal $y=x$. After rescaling by $L^{1/3}$, those fluctuations are compared with the Tracy–Widom $F_2$ law, either with the lecture-notes scaling used as-is or after an affine (mean-and-variance) matching. Varying $q$ shifts the crossing point and the fluctuation scale, which Notebook 08 explores explicitly.

The notes also state a multispecies TAZRP speed result (Theorem 5.2) and a discrete-time multispecies process; neither is simulated in this repository.

## Project Goals

- Simulate interacting particle systems with step and related initial conditions.
- Study hydrodynamic-scale height and density profiles.
- Numerically test fluctuation predictions for KPZ-type models.
- Compare empirical probability density functions and cumulative distribution functions with Tracy-Widom laws.
- Improve simulation speed using event-driven updates and Numba compilation.

## Repository Contents

| File | Description |
| --- | --- |
| `01-exclusion-processes-ssep-asep-tasep-height-functions.ipynb` | Early simulations for SSEP, ASEP, and TASEP height functions under step initial data, with a whole-curve fit to the hydrodynamic limit shape. |
| `02-tasep-theorem-3-2-kpz-scaling-tracy-widom.ipynb` | TASEP height simulations in continuous time and first experiments with the Theorem 3.2 KPZ rescaling toward Tracy–Widom (GUE). |
| `03-tasep-theorem-3-2-numba-refinements.ipynb` | Refinements of the Theorem 3.2 simulation, including Numba-accelerated implementations, aligned histogram bins, and a Gamma-moment approximation to $F_2$. |
| `04-tasep-vs-tracy-widom-f2-pdf-cdf.ipynb` | TASEP simulations compared with the true Tracy–Widom $F_2$ distribution from the `TracyWidom` package, using PDF and CDF plots, the scaling constant $c=2^{-1/3}$, and a fast $O(1)$ local-update algorithm. |
| `05-tasep-best-results-ensemble-hydrodynamic-limit.ipynb` | The best-performing TASEP setup, plus ensemble-averaged height curves and the rescaled hydrodynamic limit $H(X)=(X^2+1)/2$, with jitter, affine matching, and exact empirical CDFs. |
| `06-colored-tasep-theorems-4-1-4-2-speed-process.ipynb` | Coloured-particle simulations for Theorems 4.1 and 4.2: the colour-1 particle speed and the TASEP speed process, both approximately uniform on $[-1,1]$. |
| `07-tazrp-theorem-5-1-height-density-fluctuations.ipynb` | TAZRP density and height simulations, a direct check of the Theorem 5.1 hydrodynamic limit, fluctuations around it, and fluctuations at the $y=x$ crossing point. |
| `08-q-tazrp-numba-density-target-height.ipynb` | q-TAZRP simulations with Numba acceleration, density profiles, the $y=x$ crossing point, target-height fluctuations, and how the results change with $q$. |
| `09-q-tazrp-rejection-sampling-affine-matching.ipynb` | Further q-TAZRP height simulations using rejection sampling with $R_{\max}=1/(1-q)$, automatic calibration of the crossing point $x^*$, and affine matching to Tracy–Widom $F_2$. |
| `00-project-plan.pdf` | Project proposal and initial plan. |
| `midterm-presentation-sp26.pdf` | Midterm presentation slides. |
| `final-poster-sp26.pdf` | Final project poster. |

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
   01-exclusion-processes-ssep-asep-tasep-height-functions.ipynb
   02-tasep-theorem-3-2-kpz-scaling-tracy-widom.ipynb
   03-tasep-theorem-3-2-numba-refinements.ipynb
   04-tasep-vs-tracy-widom-f2-pdf-cdf.ipynb
   05-tasep-best-results-ensemble-hydrodynamic-limit.ipynb
   06-colored-tasep-theorems-4-1-4-2-speed-process.ipynb
   07-tazrp-theorem-5-1-height-density-fluctuations.ipynb
   08-q-tazrp-numba-density-target-height.ipynb
   09-q-tazrp-rejection-sampling-affine-matching.ipynb
   ```

Some simulations use large values such as thousands of time steps and many Monte Carlo trials. These cells may take a while to run. For quick testing, reduce parameters such as `L_time`, `L`, `t_macro`, `n_trials`, or `num_trials`.

## Notes

- The notebooks are exploratory research notebooks rather than a packaged Python library.
- Later notebooks generally contain more optimized and polished versions of earlier experiments.
- Numba-accelerated cells may take longer on the first run because functions must be compiled.
- The included PDFs summarize the project motivation, progress, and final results.
- The two course-notes PDFs you supplied are the theorem reference for this README. The newer notes are the canonical numbering used above; the older notes state the same TASEP results as Theorems 2.1–2.4 and do not cover TAZRP. Neither PDF is included in the repository.

## Acknowledgments

This work was developed as part of an Illinois Mathematics Lab project on numerical simulations of interacting particle systems.
