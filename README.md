# Moamen Hassan

Undergraduate student in **Data Science and Business Analytics** focused on mathematical statistics, probabilistic modelling, scientific computing, and complex systems.

This portfolio collects my independent computational implementations, numerical reproducibility studies, exploratory statistical simulations, and data-engineering projects.

---

## Academic Background

- **Degree:** Undergraduate in Data Science and Business Analytics

---

## Research Interests

My work sits at the intersection of mathematical modelling and numerical verification. I am particularly interested in:

- **Mathematical statistics and statistical learning** — estimation efficiency, identifiability, selective inference, and finite-sample generalization bounds.
- **Probabilistic modelling and Bayesian inference** — latent-state filtering, hidden Markov models, Markov chain Monte Carlo diagnostics, and posterior-predictive model falsification.
- **Scientific computing and numerical methods** — spectral collocation, fractional differential equations, and clean-room verification of published numerical schemes.
- **Complex systems and computational modelling** — agent-based opinion dynamics, network diffusion, and nonlinear collective transitions.

---

## Selected Projects

### 1. [Fractional_Cable_Research](https://github.com/momenkhaledhassan2006-sudo/Fractional_Cable_Research) — *Numerical PDE Reproduction & Scientific Audit*
Independent clean-room Python implementation and mathematical audit of a 2D/3D nonlinear time-fractional cable equation solver combining BDF2–WSGD temporal discretization with Legendre–Gauss–Lobatto spectral collocation and isoparametric multi-block Finite Block Methods (reproducing Ghoreyshi, Abbaszadeh, & Dehghan, *Eng. Anal. Bound. Elem.*, 2027). The solver reproduces all 36 rows of the 2D rectangular tables (Tables 3, 4, and 7) to `3.31e-5` relative discrepancy after resolving two undocumented conventions in the paper, and adds decoupled temporal and spatial convergence tests across 305 runs and 21 deterministic figures. Exact benchmark parity on 3D rectangular tables (Tables 5, 6, and 8) and nonrectangular domains ($\Omega_1$–$\Omega_6$) remains explicitly marked blocked where the source paper omits discrete norm definitions or mesh coordinates; an audit PR (`portfolio-audit-improvements`) is open with portability and report corrections.

### 2. [hidden-dissent-abm](https://github.com/momenkhaledhassan2006-sudo/hidden-dissent-abm) — *Agent-Based Modelling of Private Beliefs & Public Expression*
Stylized Mesa 3.5 agent-based model investigating how private beliefs and public expressions diverge, persist, or tip across networks under strict non-observability of private states. The implementation separates epistemic and normative directed influence over asymmetric trust and symmetric tie-strength graphs, decouples multi-hop signal diffusion, and compares Hill versus analytically slope-matched logistic conformity curves across 100/200 matched-seed experiments. Parameters are synthetic rather than empirically calibrated, and an open review PR (`portfolio-audit-improvements`) synchronizes zero-signal `NaN` metrics in saved CSVs and tightens configuration validation.

### 3. [reversal-learning-models](https://github.com/momenkhaledhassan2006-sudo/reversal-learning-models) — *Probabilistic Cognitive Modelling & Model Comparison*
Simulation-validated implementation comparing model-free Rescorla–Wagner reinforcement learning against a Bayesian hidden-state observer (`Bayes` and `Bayes-fixedP`) on a two-armed probabilistic reversal-learning task. The four-stage pipeline covers parameter recovery, $(p, \beta)$ identifiability diagnostics via 2D profile likelihoods and 4-chain rank-normalized split-$\hat{R}$ / bulk ESS MCMC, model recovery (AIC, BIC, 5-fold contiguous CV), closed-loop posterior-predictive checks, and a best-$\beta$ adaptation frontier. Current results are evaluated on synthetic cohorts rather than empirical behavioural data; an open PR (`portfolio-audit-improvements`) refines the post-reversal `late_acc` mask and custom `p_high` handling.

### 4. [regime-hmm-engine](https://github.com/momenkhaledhassan2006-sudo/regime-hmm-engine) — *From-Scratch Log-Space Gaussian HMM Engine*
Independent pure-PyTorch (`float64`) implementation of a full-covariance multivariate Gaussian Hidden Markov Model with batched Cholesky emissions, log-space forward–backward recursions, Baum–Welch EM, causal forward filtering, offline smoothing, Viterbi decoding, BIC, and Hungarian state alignment. Benchmarked on two contrasting inference regimes: strictly causal out-of-sample `SPY` market regime filtering (train-only z-scoring, 1-day lagged signal) and offline unsupervised PhysioNet Sleep-EDF EEG staging (`subject=0, night=1`). Limitations include heavy-tailed volatility features, overlapping 10-day realized-volatility autocorrelation, single-night EEG evaluation, and an open PR (`portfolio-audit-improvements`) fixing M-step log-count clamping and covariance validation.

### 5. [Statistical-learning-simulations--OIST](https://github.com/momenkhaledhassan2006-sudo/Statistical-learning-simulations--OIST) — *Exploratory Statistical Learning & Neural Coding Simulations*
Compact collection of standalone Python proof-of-concept scripts exploring Poisson population coding and the Cramér–Rao lower bound, data-splitting post-selection inference with HSIC-Lasso, and mutual-information generalization bounds for noisy gradient dynamics. The default branch contains the initial exploratory scripts; an open review PR (`portfolio-audit-improvements`) addresses a subgaussianity violation in the original SGLD script, speeds up HSIC permutation testing, corrects the permutation p-value threshold, and adds automated tests.

### 6. [apex-ecosystem](https://github.com/momenkhaledhassan2006-sudo/apex-ecosystem) — *Market-Data Ingestion & Observability Spine (Phase 0 Engineering)*
Foundational data-engineering monorepo (Phase 0) for validating raw LOBSTER limit order book message CSVs against fixed-point `Int64` schemas (`apex_contracts`), writing Hive-partitioned Zstandard Parquet lakes, querying execution VWAP via Polars lazy streaming (`core-ingest`), and emitting microsecond OpenTelemetry spans to Arize Phoenix (`apex_telemetry`). Downstream quantitative modules sketched in `ROADMAP.md` are planned future phases rather than implemented services, and an open PR (`portfolio-audit-improvements`) fixes decorator shadowing, LOBSTER trading-halt handling, OTLP exception recording, and Docker packaging.

---

## Technical Toolkit

- **Programming & Scientific Computing:** Python, NumPy, SciPy, PyTorch (`float64` probabilistic/numerical algorithms), Matplotlib
- **Statistical & Probabilistic Modelling:** Maximum likelihood estimation, Bayesian filtering, Hidden Markov Models (Baum–Welch, Viterbi), adaptive Metropolis MCMC, split-$\hat{R}$ / bulk ESS diagnostics, posterior-predictive checks, permutation testing, scikit-learn
- **Numerical Analysis & Complex Systems:** BDF2–WSGD fractional PDE solvers, LGL spectral collocation, isoparametric finite block methods, Newton–GMRES, SymPy & `mpmath` (verification), Mesa 3.5, NetworkX, MNE
- **Data Engineering & Reproducible Workflows:** Polars (LazyFrame & streaming execution), Parquet / Zstd, Pydantic, OpenTelemetry, Docker Compose, `pytest`, Git

---

## Current Academic Direction

I am building deeper foundations in mathematical statistics, stochastic processes, and numerical analysis, with the goal of contributing to undergraduate research internships and graduate-level work in statistical machine learning, probabilistic modelling, and computational science. Across new projects, I prioritize verifying theoretical assumptions numerically, writing clean-room implementations to test methods from first principles, and documenting negative results and limitations transparently.

---

## Links

- **GitHub:** [https://github.com/momenkhaledhassan2006-sudo](https://github.com/momenkhaledhassan2006-sudo)
