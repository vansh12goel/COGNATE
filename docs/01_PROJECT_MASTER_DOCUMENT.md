# Project COGNATE — Project Master Document

**Full title:** Continuous-Time Graph Neural ODEs for Alzheimer's Tau Evolution  
**Project type:** Retrospective computational science study using de-identified regional PET measurements  
**Execution window:** 42 days  
**Student researchers:** Vansh and Bhavya  
**Mentor:** Arjun

## Executive summary

COGNATE asks whether a small, physics-guided Graph Neural Ordinary Differential Equation can forecast how regional tau PET signal changes across the brain when patient visits occur at irregular intervals. Each brain is represented as a fixed 68-node graph: nodes are Desikan–Killiany cortical regions, node values are regional tau standardized uptake value ratios (SUVRs), and weighted edges come from a normative structural connectome. The model learns a continuous derivative of the regional tau state and integrates that derivative for the exact number of years between two scans.

The primary experiment compares COGNATE against three controls under one subject-level split: no change, fitted network diffusion, and a discrete GNN that predicts an annualized change. The main outcome is mean absolute error at an unseen follow-up scan; RMSE, spatial correlation, region-level error, horizon-stratified error, and subject-bootstrap confidence intervals provide supporting evidence. The intended output is a reproducible research result, not a diagnostic system.

## 1. Scientific problem

### Biological problem

Tau pathology in Alzheimer's disease appears in spatial patterns that relate to disease stage and neural connectivity, but the observed PET signal reflects transport, local accumulation, measurement noise, off-target binding, and patient heterogeneity. A structural brain network is therefore a useful prior, but diffusion alone is unlikely to explain every regional change.

### Computational problem

For each subject, the model represents the brain at any time as a vector of 68 tau PET SUVR values, one value for each cortical region. Time is measured in years from that subject's first eligible tau scan. Because every subject has observations at different dates, a six-month gap and a 2.5-year gap cannot honestly be treated as the same transition.

The primary research question is:

> Given a baseline DK-68 tau vector, a fixed structural connectome, optional baseline covariates, and the exact elapsed time to follow-up, does a physics-guided Graph Neural ODE predict the held-out follow-up tau vector more accurately than no change, pure network diffusion, and a matched discrete GNN?

### Hypotheses

- **H1 — Forecast accuracy:** COGNATE will reduce follow-up MAE relative to the strongest baseline under a subject-level held-out evaluation.
- **H2 — Irregular-gap robustness:** Its relative advantage will be larger for longer or more variable visit gaps because it evolves the state through continuous time rather than applying one learned step.
- **H3 — Hybrid value:** Removing either the graph-physics term or learned residual will worsen performance, showing that the two components contribute complementary information.

A null or mixed result remains scientifically useful if the experiment is leakage-safe and the team explains why the continuous model did or did not help.

## 2. Proposed solution

COGNATE treats the baseline scan as the starting state of a continuous trajectory. At every point in time, the rate of change is calculated from three possible components:

- **Network diffusion:** Tau signal is allowed to spread between connected regions according to the graph Laplacian. A learned non-negative diffusion coefficient controls the strength of this process.
- **Local reaction:** An optional Fisher–KPP-style term represents local tau accumulation and saturation. A non-negative reaction coefficient controls its strength, while a fixed or training-derived carrying capacity sets the saturation level.
- **Learned graph residual:** A small GNN learns regional changes that the simplified physics does not explain. It passes messages only along the known structural graph and should contain no more than two graph-convolution or message-passing layers.

The ODE solver repeatedly evaluates these components from the baseline date to the exact follow-up date, producing the forecasted 68-region tau vector. The six-week minimum uses network diffusion plus the learned graph residual. The local reaction component is added only after that simpler model trains stably. All coefficients that must remain non-negative use a safe parameterization such as `softplus`.

## 3. Data architecture

### 3.1 Source tables

The primary data source is an approved ADNI download containing processed numerical tau PET measurements. ADNI distributes regional tau and amyloid SUVR summary data as CSV files after standardized PET preprocessing and MRI-based FreeSurfer parcellation. The restricted source files remain outside Git and under the Data Use Agreement.

The primary analysis must use one coherent tau-processing stream:

- one tau tracer, expected to be flortaucipir for the main longitudinal ADNI cohort;
- one documented processing release/resolution;
- one reference-region definition;
- either partial-volume-corrected or non-corrected regional values, never a mixture;
- one set of left/right DK cortical labels.

The exact ADNI table name and column definitions are recorded after download in `data_manifest.yaml`; the team must not guess them in code or in the paper.

### 3.2 Canonical entities

| Entity | Required fields | Purpose |
|---|---|---|
| Subject | de-identified subject ID; permitted baseline covariates | Defines the leakage boundary and optional conditioning variables. |
| Visit | subject ID, scan date or exam date, tracer, processing version, QC flags | Establishes ordering and eligibility. |
| Tau observation | subject ID, visit, 68 canonical regional SUVRs | Forms the graph node-state vector. |
| Forecast pair | subject ID, baseline visit, target visit, elapsed time in years, baseline vector, target vector | Unit consumed by models and metrics. |
| Connectome | 68 labels, 68 × 68 weighted adjacency, provenance | Defines graph edges and diffusion operator. |
| Split manifest | subject ID and train/validation/test or fold assignment | Makes leakage prevention auditable and repeatable. |

### 3.3 Canonical processing flow

```text
restricted ADNI CSVs
        ↓ schema checks and release filtering
eligible tau visits in long form
        ↓ canonical DK-68 label mapping and visit ordering
subject trajectories with exact elapsed years
        ↓ subject-level split (before pair construction)
train / validation / test forecast pairs
        ↓ train-only fitting of transforms and model parameters
predictions at each target's exact elapsed time
        ↓ paired metrics, uncertainty, figures, and error analysis
```

### 3.4 Cohort rules

**Include:** subjects with at least two eligible tau PET visits, all 68 required cortical regions at both visits, positive elapsed time, selected tracer/processing stream, and acceptable source QC.

**Exclude:** duplicate records that cannot be resolved by documented rules, mixed processing versions within a trajectory, missing required regions, impossible dates, a non-positive interval, or values rejected under a predeclared QC rule.

The primary sample uses each subject's first eligible visit as input and last eligible visit as target. This gives one equally weighted forecast per person and directly tests irregular horizons. Adjacent-visit pairs and three-plus-visit trajectories are secondary analyses; they must remain within the same subject partition.

### 3.5 Time definition

Compute elapsed time from actual dates when available: subtract the baseline date from the target date, then divide the number of days by 365.25 to convert the interval to years.

Use a documented month-code conversion only if exact dates are unavailable. Never replace all intervals with `1`, round to the nearest year, or derive time independently in different model scripts.

### 3.6 Structural connectome

The default graph is the ENIGMA Toolbox group-average HCP structural connectome in the 68-region Desikan–Killiany cortical parcellation. The team will preserve its provenance and license, extract the cortical 68 × 68 matrix, and map its labels to the PET column order.

Required checks are:

- shape exactly 68 × 68;
- 68 unique labels with a one-to-one match to tau columns;
- non-negative finite weights;
- an explicitly defined diagonal, normally zero;
- symmetry checked and any symmetrization documented;
- connected components and isolated nodes reported;
- normalization and Laplacian formula stored in configuration;
- a heatmap and degree-strength plot reviewed by Bhavya and Arjun.

The graph is a normative young-adult template, not each ADNI participant's anatomy. That limitation must appear in the paper.

### 3.7 Repository and privacy boundary

```text
COGNATE/
├── configs/                 # versioned experiment YAML files
├── data/
│   ├── README.md            # access and placement instructions only
│   ├── external/            # gitignored restricted/raw downloads
│   ├── interim/             # gitignored derived subject tables
│   └── processed/           # gitignored model-ready arrays
├── docs/                    # planning, methods, and sprint records
├── notebooks/               # numbered EDA only; no production logic
├── src/cognate/
│   ├── data/                # schema, cohort, split, loaders
│   ├── graph/               # label mapping and Laplacians
│   ├── models/              # baselines and Graph NODE
│   ├── training/            # loops, checkpoints, seeds
│   └── evaluation/          # metrics, bootstrap, figures
├── tests/                   # unit and integration tests
├── results/                 # aggregate tables and de-identified figures
├── paper/
└── poster/
```

No subject-level ADNI row, identifier, date, or raw/derived restricted table is committed, uploaded to experiment trackers, or shown on the poster. Repository fixtures use synthetic data.

## 4. Methodology

### 4.1 Split and preprocessing

1. Enumerate eligible unique subjects and summarize diagnosis/tau-status information if permitted.
2. Choose the evaluation regime at the Day 7 gate: stratified 70/15/15 subject split for at least 100 subjects, or five-fold grouped cross-validation for 50–99.
3. Freeze the split manifest before Graph NODE training.
4. Construct forecast pairs only after splitting subjects.
5. Fit any standardization, clipping bound, covariate encoding, carrying capacity, and diffusion coefficient using training data only.
6. Apply identical inverse transforms before computing metrics in SUVR units.

The first/last-visit primary sample uses one record per subject. If all forward pairs are later used for training, loss must be subject-balanced so subjects with more scans do not dominate.

### 4.2 Required baselines

#### Baseline 1 — No change

The predicted follow-up vector is simply copied from the baseline vector. In plain terms, this baseline assumes that no regional tau value changes between visits.

This is a strong medical-imaging control because true longitudinal changes can be small relative to measurement noise. Every learned model must beat it to justify added complexity.

#### Baseline 2 — Pure network diffusion

This baseline evolves the baseline tau vector using only passive diffusion over the structural graph. It fits one non-negative diffusion coefficient on the training data, then applies the diffusion process for the exact number of years between visits. This tests what the connectome and passive diffusion explain without a neural network.

#### Baseline 3 — Discrete GNN

The GNN predicts an annual rate of change for every region from the same baseline state, graph, and optional covariates. The final forecast is calculated as the baseline value plus the predicted annual change multiplied by the exact number of elapsed years.

This is a fair discrete control because it receives the exact interval but assumes a single constant-rate update instead of repeatedly evolving a state-dependent derivative. Its depth, hidden width, optimizer, covariates, and parameter count should be matched as closely as possible to the learned part of COGNATE.

### 4.3 COGNATE training

- Use PyTorch and a maintained differentiable solver such as `torchdiffeq`.
- Start with fixed-step RK4 and direct backpropagation; use one shared maximum integration step in years.
- Train on normalized values but compute reported errors after returning to SUVR units.
- Use MAE or Huber loss as the training objective, selected before final experiments.
- Use early stopping on validation MAE, a fixed maximum epoch budget, gradient clipping, and deterministic seeds where supported.
- Log train/validation loss, test access, learning rate, gradient norm, solver steps/function evaluations, runtime, configuration hash, code commit, and seed.
- Never choose a checkpoint, solver, architecture, or seed from test performance.

### 4.4 Minimum ablations

| Ablation | Model | Question answered |
|---|---|---|
| Physics only | Diffusion baseline, optionally reaction–diffusion | How much does the mechanistic prior explain alone? |
| Learned only | Graph NODE derivative without the explicit diffusion/reaction term | Does explicit physics improve generalization or stability? |
| Full hybrid | Physics term plus learned graph residual | Does the combination outperform either component? |
| Time neutralization | Evaluate with a common interval as a diagnostic only | Is performance actually using irregular elapsed time? |

The time-neutralized run is a diagnostic and must never replace the real-time primary result.

### 4.5 Statistical analysis

The unit of independence is the subject. Report paired differences because every model forecasts the same subjects and regions.

- Use at least 1,000 subject-level bootstrap resamples for the primary test set when a held-out split is available.
- Report the mean metric, 95% bootstrap confidence interval, and paired difference between COGNATE and the strongest baseline.
- For grouped cross-validation, report the pooled out-of-fold prediction metric and fold dispersion; bootstrap unique subjects over pooled predictions.
- Treat regional and horizon subgroup analyses as secondary and label small groups with their sample count.
- Do not run dozens of unplanned regional significance tests. Use effect sizes and confidence intervals, and label exploratory findings.

## 5. Success metrics

### Primary metric

**Follow-up MAE in SUVR units**, averaged over all held-out subjects and all 68 regions. For every predicted regional value, calculate the absolute difference from the observed value, then average those differences across the complete held-out set.

MAE is primary because it is interpretable in the measurement's units and less dominated by a few large errors than RMSE.

### Required secondary metrics

| Metric | Definition and role |
|---|---|
| RMSE | Penalizes large regional forecast errors and exposes unstable predictions. |
| Subject-wise spatial Pearson correlation | Tests whether the predicted regional pattern matches the observed pattern; report mean and distribution, but do not use it alone because high baseline pattern similarity can hide change error. |
| Change MAE | Compares the predicted SUVR change with the observed SUVR change, revealing whether the model captures progression beyond baseline persistence. |
| Region-wise MAE | Identifies anatomy where the model succeeds or fails; summarize all 68 and predeclared temporal/Braak-related composites. |
| Horizon-stratified MAE | Evaluates short, medium, and long gaps using bins frozen from the training/cohort distribution before test inspection. |
| Invalid-output rate | Counts NaN, infinite, or physiologically implausible outputs and reveals numerical failure hidden by aggregate metrics. |
| Runtime and parameter count | Quantifies the cost of added model complexity. |

If amyloid status or diagnostic group is available, subgroup metrics are exploratory unless sample counts support stable estimates.

### Three levels of success

**Completion success:** The repository recreates one locked cohort, all three baselines, the full model, aggregate tables, and figures from configuration and synthetic fixtures. Test predictions are generated once under the frozen protocol.

**Scientific success:** The experiment produces a valid answer, including a negative result. The team can show leakage prevention, matched inputs, uncertainty, solver tests, ablations, and limitations.

**Positive modeling success:** COGNATE achieves at least a 5% lower primary MAE than the strongest baseline and the subject-bootstrap 95% confidence interval for the paired MAE difference excludes zero in COGNATE's favor. This threshold is declared before the final run; missing it must be reported honestly.

Fair success cannot be reduced to a metric. Judges will also evaluate creativity, understanding, independence, evidence quality, and communication.

## 6. Experiment matrix

### Mandatory runs

| ID | Model | Uses exact elapsed time | Graph | Physics | Learned component |
|---|---|---:|---:|---:|---:|
| B0 | No change | Not needed | No | No | No |
| B1 | Network diffusion | Yes | Yes | Diffusion | No |
| B2 | Discrete GNN annualized-rate model | Yes | Yes | No | Yes |
| A1 | Learned-only Graph NODE | Yes | Yes | No | Yes |
| M1 | Full COGNATE | Yes | Yes | Diffusion; reaction if stable | Yes |

Run each learned model with three fixed seeds if the data/split regime permits. Hyperparameter selection happens on validation data using a small written grid; do not perform open-ended tuning.

### Optional runs, in priority order

1. Add the Fisher–KPP reaction term to the stable diffusion-residual model.
2. Compare first-to-last with adjacent-visit forecasts.
3. Add a small set of baseline covariates and report the delta over tau-only input.
4. Test an alternative Laplacian normalization.

## 7. Team responsibilities and decision rights

### Vansh — Lead coder

Vansh owns repository implementation, model code, training, experiment configuration, automated tests, and reproducible execution. He proposes modeling changes through short design notes and cannot change the frozen test protocol alone.

### Bhavya — Biology and data

Bhavya owns ADNI access coordination, table documentation, cohort construction rules, DK label mapping, PET-processing interpretation, biological QC, diffusion-baseline derivation, and anatomical interpretation of errors. Any exclusion or normalization rule needs a written biological/data rationale.

### Arjun — Mentor and reviewer

Arjun owns architecture review, mathematical and numerical sanity checks, code review, risk gates, experiment approval, scope control, and mock judging. He should unblock rather than replace student work, preserve a review trail, and ensure mentor contributions are disclosed accurately.

### Decision rule

- Data definitions are proposed by Bhavya, implemented by Vansh, and approved at the gate by Arjun.
- Model definitions are proposed and implemented by Vansh, checked for biological meaning by Bhavya, and approved by Arjun.
- No one changes the primary cohort, split, metric, or success threshold after test inspection without marking the result exploratory and preserving the original result.

## 8. Reproducibility and evidence requirements

Every result shown in the paper or poster must trace to:

- a Git commit;
- an immutable configuration file;
- a split-manifest hash;
- a data-manifest version without restricted contents;
- a seed and environment lock file;
- a machine-readable metrics file;
- a script that generates the table or figure.

The final clean run must start from a fresh environment, use synthetic data for public CI/tests, and use locally placed restricted ADNI files only for authorized evaluation. Manual spreadsheet edits are forbidden after ingestion; corrections belong in versioned code with a logged reason.

## 9. Ethics, claims, and fair compliance

ADNI data access requires approval and acceptance of its Data Use Agreement. Before analysis, the team must ask the relevant fair Scientific Review Committee whether its retrospective de-identified data use is exempt or needs documentation; restricted access should not be treated as automatically public.

The submission must say:

- the system forecasts research PET measurements and is not a clinical diagnosis or treatment tool;
- ADNI participant IDs and source data are never published;
- the connectome is normative rather than patient-specific;
- observational prediction does not prove that tau physically traveled along the inferred edges;
- PET preprocessing, reference-region choice, limited longitudinal sample size, and lack of external validation constrain generalization;
- all mentor and external support is disclosed.

## 10. Frozen six-week scope

The final project includes one cleaned cohort, one DK-68 graph, three required baselines, one learned-only ablation, one full COGNATE model, a fixed evaluation protocol, confidence intervals, a reproducible repository, a paper, a poster, a logbook, and a practiced presentation. Anything else is optional and cannot delay these outputs.

## Core references

- [ADNI PET data and processing overview](https://adni.loni.usc.edu/data-samples/adni-data/neuroimaging/pet/)
- [ADNI data access](https://adni.loni.usc.edu/data-samples/adni-data/)
- [ENIGMA Toolbox structural-connectivity data](https://enigma-toolbox.readthedocs.io/en/stable/pages/05.HCP/index.html)
- [Neural Ordinary Differential Equations](https://papers.nips.cc/paper/7892-neural-ordinary-differential-equations)
- [Latent ODEs for irregularly sampled time series](https://papers.nips.cc/paper/2019/hash/42a6845a557bef704ad8ac9cb4461d43-Abstract.html)
- [Graph Neural Ordinary Differential Equations](https://arxiv.org/abs/1911.07532)
- [Physics-informed geometric learning for tau spread](https://pmc.ncbi.nlm.nih.gov/articles/PMC7700821/)
- [Longitudinal predictive modeling of tau along the connectome](https://pmc.ncbi.nlm.nih.gov/articles/PMC8260445/)
- [Personalised regional tau progression model](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3003241)
- [`torchdiffeq` documentation](https://github.com/rtqichen/torchdiffeq)
