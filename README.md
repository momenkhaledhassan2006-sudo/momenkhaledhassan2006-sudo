# Moamen Hassan

Undergraduate in **Data Science and Business Analytics** working at the intersection of mathematical statistics, probabilistic modelling, numerical methods, and complex systems.

I build clean-room implementations of statistical, probabilistic, and numerical models to verify theoretical assumptions empirically, test published algorithms against independent code, and document limitations transparently.

---

## Academic Background

- **Degree:** BSc in Data Science and Business Analytics, **University of London** (awarding body), with academic direction from the **London School of Economics and Political Science (LSE)**.

---

## Research Interests

- **Mathematical statistics & statistical learning** — estimation efficiency, parameter identifiability, post-selection inference, and finite-sample generalization bounds.
- **Probabilistic modelling & Bayesian inference** — hidden Markov models, latent-state filtering, Markov chain Monte Carlo diagnostics, and posterior-predictive model checks.
- **Scientific computing & numerical analysis** — spectral collocation, time-fractional differential equations, and independent verification of published PDE solvers.
- **Complex systems & agent-based modelling** — network opinion dynamics, preference falsification, and nonlinear collective transitions.

---

## Selected Projects

### 1. [Fractional_Cable_Research](https://github.com/momenkhaledhassan2006-sudo/Fractional_Cable_Research) — *Numerical PDE Reproduction & Mathematical Audit*
Independent clean-room Python reproduction and audit of the 2D/3D BDF2–WSGD Legendre finite block solver for nonlinear time-fractional cable equations in Ghoreyshi, Abbaszadeh, & Dehghan (*Eng. Anal. Bound. Elem.*, 2027; DOI: [10.1016/j.enganabound.2026.107117](https://doi.org/10.1016/j.enganabound.2026.107117)). Reproduces all 36 rows of the 2D rectangular tables (Tables 3, 4, and 7) within `3.31e-5` relative discrepancy after documenting two undisclosed conventions in the paper, and verifies second-order temporal and spectral spatial convergence across 305 runs and 21 figures. Exact numerical parity on 3D tables (Tables 5, 6, and 8) and curved domains (Ω₁–Ω₆) remains explicitly marked blocked where the paper omits discrete norm definitions or block coordinates; an open review PR (`portfolio-audit-improvements`) improves portability and report consistency.

### 2. [hidden-dissent-abm](https://github.com/momenkhaledhassan2006-sudo/hidden-dissent-abm) — *Agent-Based Modelling of Private Beliefs & Public Expression*
Stylized Mesa 3.5 agent-based model studying how private beliefs and public expressions diverge, persist, or tip across social networks under strict non-observability of private states (inspired by preference-falsification theory, e.g., Kuran, 1995). Separates epistemic and normative directed influence over asymmetric trust and tie-strength graphs, decouples multi-hop signal diffusion, and compares Hill versus analytically slope-matched logistic conformity curves across 100/200 matched-seed experiments. Parameters are synthetic rather than empirically calibrated; an open review PR (`portfolio-audit-improvements`) synchronizes zero-signal `NaN` metrics, fixes SolaraViz scenario-switch slider carryover, and adds an orthogonal 2⁴ decoupled factorial experiment (Experiment 9).

### 3. [reversal-learning-models](https://github.com/momenkhaledhassan2006-sudo/reversal-learning-models) — *Probabilistic Cognitive Modelling & Model Comparison*
Simulation-validated pipeline comparing model-free Rescorla–Wagner reinforcement learning (Rescorla & Wagner, 1972) against a Bayesian change-point observer (`Bayes` and `Bayes-fixedP`) on a two-armed probabilistic reversal-learning task. Evaluates parameter recovery, (p, β) identifiability via 2D profile likelihoods and 4-chain rank-normalized split-R̂ / bulk ESS MCMC, model recovery (AIC, BIC, 5-fold contiguous cross-validation), closed-loop posterior-predictive checks, and a best-β adaptation frontier. Current results validate the methodology on synthetic cohorts rather than empirical behavioural datasets; an open review PR (`portfolio-audit-improvements`) refines the post-reversal `late_acc` mask and custom `p_high` handling.

### 4. [regime-hmm-engine](https://github.com/momenkhaledhassan2006-sudo/regime-hmm-engine) — *From-Scratch Log-Space Gaussian HMM Engine*
Pure-PyTorch (`float64`) implementation of a full-covariance multivariate Gaussian Hidden Markov Model with batched Cholesky emissions, log-space forward–backward recursions, Baum–Welch EM, causal filtering, offline smoothing, Viterbi decoding, BIC, and Hungarian state alignment. Benchmarked on strictly causal out-of-sample `SPY` market regime filtering and offline PhysioNet Sleep-EDF EEG staging (Kemp et al., 2000, DOI: [10.1109/10.867928](https://doi.org/10.1109/10.867928); dataset DOI: [10.13026/C2X676](https://doi.org/10.13026/C2X676)). Limitations on `main` include Gaussian emission tails, overlapping 10-day realized-volatility autocorrelation, and single-night EEG evaluation; open review PRs address M-step log-count clamping and multi-subject subject-independent EEG validation.

### 5. [Statistical-learning-simulations--OIST](https://github.com/momenkhaledhassan2006-sudo/Statistical-learning-simulations--OIST) — *Exploratory Statistical Learning & Neural Coding Simulations*
Compact collection of standalone Python scripts investigating Poisson population coding and the Cramér–Rao lower bound, data-splitting post-selection inference with HSIC-Lasso (Yamada et al., 2014, DOI: [10.1162/NECO_a_00537](https://doi.org/10.1162/NECO_a_00537)), and information-theoretic generalization bounds for noisy gradient dynamics (Xu & Raginsky, 2017, [arXiv:1705.07809](https://arxiv.org/abs/1705.07809); Pensia, Jog, & Loh, 2018, DOI: [10.1109/ISIT.2018.8437571](https://doi.org/10.1109/ISIT.2018.8437571)). The default branch holds the original exploratory scripts; an open review PR (`portfolio-audit-improvements`) preserves the original unbounded-MSE baseline while adding a bounded Geman–McClure minibatch SGLD experiment satisfying subgaussianity, faster exact HSIC permutation testing, and regression tests.

### 6. [apex-ecosystem](https://github.com/momenkhaledhassan2006-sudo/apex-ecosystem) — *Market-Data Ingestion & Observability Spine (Phase 0 Engineering)*
Foundational data-engineering monorepo (Phase 0) validating raw LOBSTER limit order book message CSVs against fixed-point `Int64` Pydantic schemas (`apex_contracts`), writing Hive-partitioned Zstandard Parquet lakes, computing execution VWAP via Polars lazy streaming (`core-ingest`), and emitting microsecond OpenTelemetry spans to Arize Phoenix (`apex_telemetry`). Downstream quantitative modules sketched in `ROADMAP.md` are planned future phases rather than implemented services; an open review PR (`portfolio-audit-improvements`) restores `@traced` instrumentation on the partitioner, adds trading-halt event handling, fixes OTLP exception recording, and updates Docker packaging (runtime Docker Compose execution awaits verification on a Docker-enabled host).

---

## Technical Toolkit

- **Programming & Scientific Computing:** Python, NumPy, SciPy, PyTorch (`float64` probabilistic/numerical algorithms), Matplotlib
- **Statistical & Probabilistic Modelling:** Maximum likelihood estimation, Bayesian filtering, Hidden Markov Models (Baum–Welch, Viterbi), adaptive Metropolis MCMC, split-R̂ / bulk ESS diagnostics, posterior-predictive checks, permutation testing, scikit-learn
- **Numerical Analysis & Complex Systems:** BDF2–WSGD fractional PDE solvers, LGL spectral collocation, isoparametric finite block methods, Newton–GMRES, SymPy & `mpmath`, Mesa 3.5, NetworkX, MNE
- **Data Engineering & Reproducible Research:** Polars (LazyFrame & streaming), Parquet / Zstd, Pydantic, OpenTelemetry, Docker Compose, `pytest`, Git

---

## Current Academic Direction

I am strengthening my foundations in mathematical statistics, stochastic processes, and numerical analysis to prepare for undergraduate research internships and graduate study in statistical learning, probabilistic modelling, and computational science. Across projects, I emphasize checking mathematical hypotheses directly in code, testing reproducibility from first principles, and stating negative results and scope limits plainly.

---

## Links

- **GitHub:** [https://github.com/momenkhaledhassan2006-sudo](https://github.com/momenkhaledhassan2006-sudo)
