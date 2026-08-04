# Project COGNATE — Feasibility and Novelty Assessment

**Assessment date:** 2 August 2026  
**Decision:** Conditional go

COGNATE is executable in six weeks as a rigorous proof-of-concept because it starts from regional CSV measurements instead of raw images. It is competitive for IRIS/INSEF only if the team makes a narrow claim: the contribution is an evaluation of a physics-guided, continuous-time graph model for subject-level tau forecasting across irregular visit gaps, not the invention of Graph Neural ODEs or physics-informed tau modeling.

## 1. Novelty verdict

### What is already known

Several parts of the proposal have clear prior art:

- Graph Neural ODEs were introduced as continuous-depth/dynamical graph models before this project. The concept of parameterizing an ODE derivative with graph operations is therefore established.
- A 2020 MICCAI study already combined a GNN, longitudinal tau PET, structural connectivity, and Fisher–KPP physics regularization, and compared it with an unregularized GNN and an ODE solver.
- Network-diffusion models have already been fitted to longitudinal ADNI tau PET.
- A 2025 PLOS Biology study used processed ADNI regional tau PET, a DK connectome, and personalized graph reaction–diffusion models to forecast tau progression.

Calling the project “the first physics-informed graph model for tau” would be incorrect and would weaken the submission as soon as a judge finds these papers.

### What can still be a defensible contribution

The project can make a focused methodological contribution if all four elements are actually tested:

1. **Exact continuous-time forecasting.** The solver integrates from each subject's baseline to the real follow-up interval, rather than rounding visits into annual bins or treating every pair as one identical step.
2. **A hybrid derivative.** The derivative combines graph diffusion or reaction–diffusion with a deliberately small learned graph residual, so the model can represent deviations from the mechanistic prior without discarding it.
3. **An irregular-gap experiment.** Performance is reported by forecast horizon, including a direct test of whether the continuous-time model degrades less than a discrete GNN as visit intervals vary.
4. **Leakage-safe, matched evaluation.** Every split is by subject; normalization and parameter fitting use training subjects only; all baselines receive the same input visits, graph, covariates, and elapsed time.

That combination is a meaningful student research question even if each component exists in isolation. The scientific claim must be “we tested whether this combination improves irregular-gap forecasting on this cohort,” followed by the measured result.

### Fit for IRIS/INSEF

The fit is **promising but not guaranteed**. Official science-fair criteria emphasize a focused question, sound methodology, systematic analysis, creativity, student independence, and the ability to explain limitations. COGNATE naturally scores well on relevance and technical depth, but sophistication alone will not compensate for weak controls, a tiny test cohort, or mentor-written work.

The project becomes fair-competitive when the submission contains:

- a preregistered primary comparison and frozen test set;
- three working baselines evaluated by the same code path;
- an ablation that removes the physics term and one that removes the learned residual;
- subject-level bootstrap confidence intervals or an equivalent paired uncertainty analysis;
- a reproducible repository with no restricted ADNI data committed;
- a logbook showing what Vansh and Bhavya personally designed, implemented, tested, and learned;
- a precise limitations section that says “research forecasting model,” not “diagnostic tool.”

Arjun's role should remain mentorship, review, and debugging. Any substantive mentor contribution must be disclosed, and both student researchers must be able to derive the diffusion term, explain the split strategy, and trace a sample through the code. ISEF-style judging gives substantial weight to the interview and degree of independence.

## 2. Six-week feasibility verdict

### Realistic scope

Six weeks is enough for a complete proof-of-concept with one locked cohort, one 68-node population graph, three required baselines, one compact Graph NODE, a small ablation set, and a paper/poster package. It is not enough for raw-image processing, multiple atlases, individualized tractography, extensive multimodal modeling, clinical validation, or a broad neural architecture search.

Skipping 3D processing removes registration, segmentation, PET-to-MRI alignment, FreeSurfer execution, and image QC from the critical path. ADNI already distributes numerical regional SUVR summaries in CSV format and documents that its PET pipeline uses MRI-based FreeSurfer parcellation to produce DK measurements, so the team's job becomes cohort construction and harmonization rather than image analysis.

### Non-negotiable feasibility conditions

The plan stays viable only if these conditions hold:

- **Data access is initiated on Day 1.** ADNI says applications are generally reviewed within two weeks. If the team does not already have approved access, this is the largest schedule risk.
- **A usable cohort is confirmed by Day 7.** The team needs a documented count of subjects with at least two valid tau PET visits after selecting one tracer/processing stream. A model should not be designed around an assumed sample size.
- **The population connectome and PET table use the same DK-68 region order.** Every label must be mapped and asserted; silent left/right or naming mismatches can produce plausible but meaningless results.
- **The test boundary is frozen before model training.** Visits from one person can never cross train, validation, and test sets.
- **The model remains small.** With tens to low hundreds of longitudinal subjects, a large latent model will overfit regardless of optimizer quality.

## 3. Major technical bottlenecks and controls

| Bottleneck | Why it matters | Required control | Deadline |
|---|---|---|---|
| ADNI approval and fair paperwork | ADNI access can consume up to two of the six weeks, and restricted retrospective medical data may require fair SRC documentation even when de-identified. | Apply on Day 1, retain the Data Use Agreement and de-identification documentation, and ask the fair SRC to determine exemption before experimentation. | Day 1 |
| Small longitudinal cohort | Recent ADNI mechanistic work had only modest numbers of subjects with three or more tau scans, so a three-visit-only design may collapse the sample. | Use subjects with at least two visits for the primary pairwise forecast; reserve three-plus-visit trajectory analysis as a secondary experiment. | Day 7 |
| PET processing heterogeneity | Mixing tracers, 6 mm/8 mm releases, reference regions, or partial-volume-corrected and uncorrected values creates artificial longitudinal change. | Select one documented primary tau table and processing stream; record tracer, resolution, reference region, PVC status, and table version in a data manifest. | Day 5 |
| Region-order mismatch | A permuted connectome causes messages and diffusion to move tau between the wrong anatomy while producing no software error. | Maintain a canonical 68-label file and unit test exact one-to-one matching, hemisphere, matrix symmetry, diagonal, and dimensions. | Day 6 |
| Leakage from repeated visits | Randomly splitting visit pairs lets the model see the same person's biology during training and testing. | Split unique subject IDs first, construct pairs second, and fit all transforms on training subjects only. | Day 7 |
| Numerical instability | Adaptive solvers can take many function evaluations, amplify stiff dynamics, or produce NaNs. | Begin with direct backpropagation and fixed-step RK4 on normalized values; log function evaluations and gradients; add the adjoint method only if memory requires it. | Day 19 |
| Weak baseline fairness | A continuous model can appear better simply because competing models were denied elapsed time. | Give the discrete GNN the exact interval by predicting an annualized rate and multiplying by the interval; match parameter counts and training budgets. | Day 14 |
| Confusing fit with clinical utility | Regional SUVR prediction from retrospective data does not establish diagnosis, prognosis in clinics, or causal tau transport. | Use forecasting language, quantify uncertainty, and state the cohort, normative-connectome, PET-noise, and external-validation limitations. | Throughout |

## 4. Scope gates and fallback decisions

### Day 7 data gate

- **Green:** At least 100 eligible subjects with two or more visits. Use a stratified 70/15/15 subject split and keep the test set sealed.
- **Amber:** 50–99 eligible subjects. Use five-fold subject-grouped cross-validation and report fold dispersion; keep hyperparameter search minimal.
- **Red:** Fewer than 50 eligible subjects, or ADNI access is still unavailable. Do not claim a patient-level generalization result. Continue software validation with synthetic graph diffusion and either obtain a legally usable alternative table or reframe the project as a methods/simulation study with ADNI evaluation listed as future work.

These counts are planning thresholds, not claims that a sample is clinically representative.

### Features cut first if the schedule slips

1. Additional clinical covariates beyond age, sex, diagnosis, or amyloid status.
2. Three-visit latent encoders and individualized graphs.
3. Alternative atlases, connectomes, or ODE solvers.
4. Extra baselines beyond the three required models.

Never cut subject-level splitting, the no-change baseline, evaluation uncertainty, or the reproducibility run.

## 5. Final feasibility call

Proceed, but freeze the research claim and data rules before coding the Graph NODE. The six-week project is credible as a compact, carefully controlled forecasting study; it stops being credible if the team overstates novelty, mixes PET processing streams, lets subjects leak across splits, or substitutes model complexity for evidence.

## Evidence consulted

- [IRIS submission guidelines, including research and human-participant rules](https://www.irisnationalfair.org/images/Guidelines_IRIS_Submissions.pdf)
- [INSEF project guidance](https://sciencesociety.in/insef/INSEF_tips.pdf)
- [Regeneron ISEF Grand Award judging criteria](https://www.societyforscience.org/isef/grand-award/criteria/)
- [Regeneron ISEF human-participant and de-identified-data rules](https://www.societyforscience.org/isef/international-rules/human-participants/)
- [ADNI data access process](https://adni.loni.usc.edu/data-samples/adni-data/)
- [ADNI PET numerical-data and processing overview](https://adni.loni.usc.edu/data-samples/adni-data/neuroimaging/pet/)
- [Graph Neural Ordinary Differential Equations](https://arxiv.org/abs/1911.07532)
- [Latent ODEs for Irregularly-Sampled Time Series](https://papers.nips.cc/paper/2019/hash/42a6845a557bef704ad8ac9cb4461d43-Abstract.html)
- [Physics-informed geometric learning for pathological tau spread](https://pmc.ncbi.nlm.nih.gov/articles/PMC7700821/)
- [Network diffusion modeling of longitudinal tau PET](https://pmc.ncbi.nlm.nih.gov/articles/PMC8260445/)
- [Personalised regional modelling predicts tau progression](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3003241)
- [ENIGMA Toolbox DK structural-connectivity data](https://enigma-toolbox.readthedocs.io/en/stable/pages/05.HCP/index.html)
- [Official `torchdiffeq` implementation and solver guidance](https://github.com/rtqichen/torchdiffeq)
