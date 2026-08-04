# Week 4 Sprint — Locked Experiments and Statistical Analysis

**Days:** 22–28  
**Sprint objective:** Execute the frozen protocol once, quantify uncertainty, and lock an honest answer to the hypotheses.  
**Gate owner:** Arjun

## Vansh's tasks

### Day 22 — Final run registry and dry reproduction

- Create a run registry listing B0 no change, B1 diffusion, B2 discrete GNN, A1 learned-only Graph NODE, and M1 full COGNATE for every required seed or grouped fold.
- For every run, record commit, environment, data-manifest version, split hash, preprocessing state, config path, seed/fold, expected output files, and hardware.
- Start from a fresh output directory and reproduce training/validation selection without touching the test loader. Resolve only reproducibility or execution defects.
- Make prediction artifacts append-only or checksum them immediately, and arrange enough storage for checkpoints, logs, and outputs.

### Days 23–24 — Primary execution

- Run the locked primary evaluation on the sealed test subjects, or generate all out-of-fold predictions under grouped CV. Use the exact frozen config and checkpoint-selection rule.
- Execute every required seed/fold. A failed job may be rerun only with the same configuration after documenting the operational cause.
- Save transformed and SUVR-scale predictions, targets, intervals, model diagnostics, aggregate sums/counts, runtime, and invalid-output flags in restricted local storage.
- Generate de-identified aggregate summaries with model names hidden or randomized for Bhavya's independent metric audit where practical.
- Do not begin new tuning, delete bad seeds, or redefine a horizon bin after seeing a result.

### Day 25 — Ablations and approved sensitivities

- Run learned-only versus full COGNATE and confirm the physics-only result is the frozen diffusion baseline.
- Run any solver-step sensitivity or reaction-term comparison that was explicitly approved before test unsealing; label everything else exploratory in filenames and tables.
- Export parameter count, training time, inference time, derivative evaluations, and invalid-output counts for complexity comparison.
- Verify that every model predicted the same subject-region targets in the same order by joining on internal keys and asserting equality.

### Days 26–27 — Figures and uncertainty

- Generate subject-wise, region-wise, and horizon-wise metric tables from one prediction source of truth.
- Implement at least 1,000 subject-level bootstrap resamples over pooled test/out-of-fold predictions. Use paired resamples for model differences and preserve all 68 regions within each sampled subject.
- Report the primary MAE and 95% interval for every model, plus the paired MAE difference and relative improvement between COGNATE and the strongest baseline.
- Generate predicted-versus-observed, per-subject error, region error, horizon error, and paired-difference plots with sample counts and units.
- Run consistency checks: recompute metrics from raw predictions, compare global sums to subgroup sums, confirm no NaNs were dropped silently, and confirm test transforms came from training.

### Day 28 — Results freeze

- Create a machine-readable claim-evidence table linking H1, H2, and H3 to exact metrics/figures, direction, uncertainty, and status (`supported`, `not supported`, or `inconclusive`).
- Move final aggregate artifacts into a versioned read-only results release, write checksums, and tag the code/config state.
- Preserve negative and failed results; do not rerun because a conclusion is disappointing.

## Bhavya's tasks

### Day 22 — Analysis checklist

- Verify that the run registry matches the frozen biological cohort, region mapping, horizon bins, composite definitions, and SUVR reference convention.
- Prepare a blinded audit worksheet that recomputes MAE/RMSE from exported predictions and checks subject/region counts without relying on Vansh's aggregate table.
- Write expected interpretations for possible outcomes: no-change wins, diffusion wins, discrete GNN wins, full model wins, or models tie within uncertainty.

### Days 23–25 — Independent audit and run integrity

- Confirm every required subject and all 68 regions appear exactly once in the primary first/last sample for every model, with identical intervals and targets.
- Recompute a random sample of prediction errors and the full aggregate metrics independently. Resolve discrepancies before figures are produced.
- Check that no model-specific clipping, exclusions, inverse transform, or failed-run removal changes the comparison.
- Review learned diffusion/reaction parameters as model parameters, not biological discoveries; flag values that indicate an unstable or non-identifiable fit.

### Day 26 — Anatomical and horizon analysis

- Annotate regional errors using the canonical labels and predeclared composites. Distinguish regions associated with early tau patterns from regions prone to off-target or low-signal measurements where supported by sources.
- Interpret horizon curves with their sample counts and interval distributions. Do not call a noisy subgroup trend evidence of continuous-time superiority.
- Compare absolute follow-up error with change error. A model can correlate strongly with the target by copying the baseline spatial pattern while failing to predict progression.
- Select two or three representative aggregate visualizations that explain the result without showing identifiable subject data.

### Days 27–28 — Claims and limitations

- Review bootstrap design at the subject level and verify that confidence intervals are not incorrectly treating 68 regions as independent people.
- Draft results statements with exact effect sizes and uncertainty, including null or contradictory findings.
- Update limitations based on observed evidence: sample size, horizon imbalance, normative graph, processing stream, PET noise, regional heterogeneity, and absence of external validation.
- Sign the claim-evidence matrix and the biological interpretation memo.

## Arjun's tasks

### Day 22 — Authorization

- Audit the repository tag, frozen model/baseline configs, split/data hashes, run registry, dry reproduction, and test-loader boundary.
- Approve test unsealing only after confirming no unresolved implementation defect could invalidate the run.
- Record that performance-driven tuning ends when the test is opened.

### Days 23–25 — Controlled execution review

- Monitor run completeness and operational failures without suggesting performance-based changes.
- Compare sample keys and evaluator configuration across models. Reject a table if any model saw different targets, transforms, horizons, or covariates.
- Review every retry and decide whether it is a legitimate repair or an undeclared experiment.
- Verify mandatory ablations isolate one component and that newly invented analyses are marked exploratory.

### Days 26–27 — Statistical review

- Inspect bootstrap code, paired resampling, fold pooling, aggregation denominators, relative-improvement calculation, and confidence-interval extraction.
- Independently recompute the primary comparison from the frozen prediction file with a minimal script or manual subset.
- Challenge claims based only on point estimates, spatial correlation, or cherry-picked regions. Require sample counts and uncertainty on every subgroup plot.
- Verify all numbers are reported in SUVR units after inverse transformation.

### Day 28 — Results gate

- Chair a results review in which Vansh explains computation, Bhavya explains biology/data, and each hypothesis receives one evidence-backed status.
- Freeze primary figures and tables, record any unresolved anomaly as a limitation, and approve only reproducibility repairs after the gate.
- Sign the result release and claim-evidence matrix.

## Required shared artifacts

- Immutable experiment registry and authorization record.
- Complete predictions and logs for every mandatory model/seed/fold.
- Same-sample/order assertions and independent metric audit.
- Mandatory ablation and complexity tables.
- Subject-bootstrap intervals and paired model differences.
- Region, horizon, change, and invalid-output analyses with sample counts.
- Frozen results release, checksums, and claim-evidence matrix.

## Successful end-of-week outcome

Week 4 succeeds when the team has one immutable primary result for every model on identical held-out subjects, paired subject-level uncertainty, required ablations, and a written answer to each hypothesis that remains valid whether COGNATE wins or loses. Every number in the result memo can be regenerated from frozen predictions and traced to a run manifest.

The week fails if the test set drives tuning, regions are treated as independent subjects, failed seeds are removed selectively, comparisons use different samples, or the team changes the hypothesis after seeing results.
