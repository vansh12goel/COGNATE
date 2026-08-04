# Week 2 Sprint — Baselines and Evaluation Harness

**Days:** 8–14  
**Sprint objective:** Build the controls that make the Graph NODE result scientifically interpretable.  
**Gate owner:** Arjun

## Vansh's tasks

### Day 8 — Common interface and no-change baseline

- Define one prediction-batch contract containing baseline tau, target tau, exact interval, graph, covariates/mask if used, subject key, and split/fold metadata.
- Define one model interface that returns follow-up predictions plus diagnostics; every baseline and COGNATE must conform without special-case evaluation code.
- Implement no change as an immutable baseline and hand-test its MAE, RMSE, change MAE, and invalid-output rate on a tiny known example.
- Implement metric functions that return global sums/counts as well as aggregates so fold pooling cannot accidentally average averages.

### Day 9 — Pure diffusion

- Implement pure graph diffusion so the baseline tau vector evolves over the connectome for the exact elapsed time. Use `softplus` or bounded search to keep the diffusion coefficient non-negative.
- Fit the diffusion coefficient on training observations only and select it from validation data or the training objective according to the frozen protocol.
- On two- and three-node graphs, compare the matrix-exponential result with a high-accuracy numerical solve at several intervals and assert tolerance.
- Log the coefficient, Laplacian configuration, objective, runtime, and transform state with every run.

### Day 10 — Discrete GNN

- Implement a compact graph-convolution or message-passing model that predicts each region's annual change. Calculate the follow-up forecast by adding the predicted annual change, scaled by the elapsed years, to the baseline value.
- Match the learned residual planned for COGNATE in layer count, hidden width, activation, covariates, and approximate parameter count.
- Prove the model can overfit a tiny synthetic and real training batch. If it cannot, fix the data/optimization path before adding depth.
- Add tests for interval broadcasting, zero-interval identity as a mathematical diagnostic, gradient flow, checkpoint save/load, and CPU/GPU parity within tolerance.

### Days 11–12 — Training and evaluation infrastructure

- Finish train-only normalization with serialized state and assert that validation/test rows never enter its fit.
- Add deterministic seed handling, early stopping, best-validation checkpoint selection, gradient clipping, run directories, configuration snapshots, and environment/commit logging.
- Implement subject-balanced loss if more than one pair per subject enters a secondary training analysis.
- Implement inverse-transform evaluation in SUVR units, per-subject and per-region errors, horizon bins, spatial correlation with constant-vector handling, and invalid-output counts.
- Add subject-level bootstrap resampling with a configurable seed and tests showing all 68 regions for a sampled subject move together.
- Produce one machine-readable prediction file and summary report from the synthetic fixture without exposing real subject IDs publicly.

### Days 13–14 — Baseline runs and release

- Execute the small written tuning grid for the discrete GNN and training-only fit for diffusion. Use validation MAE only for selection.
- Generate comparable validation predictions for all three baselines and a table containing MAE, RMSE, change MAE, correlation, invalid outputs, runtime, and parameter count.
- Investigate discrepancies through code/tests, not by modifying the metric or cohort after seeing performance.
- Freeze configs, tag the baseline implementation, and run the full baseline command from a clean output directory.

## Bhavya's tasks

### Days 8–9 — Metric and diffusion validation

- Write plain-language definitions of no change, diffusion, MAE, RMSE, spatial correlation, and change MAE for the methods document and eventual poster.
- Hand-calculate a two-region example for no change and diffusion so the implementation can be checked against an independent derivation.
- Confirm the Laplacian sign convention, the diffusion coefficient's units, time in years, and the expected behavior of a constant or localized signal.
- Explain why no change may be difficult to beat when longitudinal PET change is small relative to noise; this becomes part of the interpretation plan rather than an excuse after results.

### Days 10–12 — Fairness and error-analysis definitions

- Review the discrete GNN input and confirm it receives the same baseline tau, graph, covariates, and exact interval available to COGNATE.
- Predefine anatomically meaningful summaries: all 68 ROIs plus a small set of documented temporal/Braak-related composites if the exact region membership is supported. Do not invent composites after seeing errors.
- Examine only training/validation distributions to define short, medium, and long horizon bins with adequate counts. Record bin boundaries before test access.
- Specify how missing/constant vectors affect spatial correlation and how implausible predictions will be counted. Avoid silently clipping only one model.
- Review transform behavior and confirm that final MAE/RMSE return to SUVR units.

### Days 13–14 — Residual QC and baseline narrative

- Review baseline validation residuals by hemisphere, region, baseline burden, and interval. Flag patterns consistent with mapping mistakes, processing artifacts, or baseline persistence.
- Build the baseline validation table independently from exported predictions and compare it with the evaluator's table.
- Draft the expected-strength/weakness statement for each baseline without referring to test performance.
- Sign the horizon bins, composite definitions, and biological QC note that become part of the frozen protocol.

## Arjun's tasks

### Days 8–10 — Mathematical and interface review

- Approve the common prediction interface and reject any model-specific evaluation path that could change sample order, transforms, or metrics.
- Derive the diffusion solution independently and compare it with Vansh's toy-graph tests, including what happens when no time has elapsed and when every region begins with the same value.
- Review the discrete baseline for fairness. It must receive elapsed time and a comparable learning budget, so any COGNATE advantage comes from continuous state evolution rather than missing information.
- Review tiny-batch overfit results and require implementation debugging before capacity changes.

### Days 11–13 — Leakage, bootstrap, and run review

- Attempt to break train-only transforms, subject balancing, checkpoint loading, seed reproducibility, and bootstrap grouping with adversarial tests.
- Verify that checkpoint selection reads validation metrics only and that test loaders cannot be invoked by the training command.
- Review the metric formulas, aggregation denominators, inverse transform, correlation edge cases, and horizon sample counts.
- Inspect baseline validation runs for comparable epochs, early-stopping rules, optimizer settings, and hardware logging.

### Day 14 — Baseline gate

- Approve a one-page frozen experiment protocol naming the primary sample, split/folds, primary and secondary metrics, horizon bins, mandatory models, seeds/folds, tuning budget, and positive-success threshold.
- Re-run one baseline from configuration and compare the regenerated metric file with the recorded artifact.
- Sign the gate only if all baselines share predictions, evaluator, samples, units, and time inputs.

## Required shared artifacts

- Common model/prediction interface and tested loaders.
- No-change, exact-time diffusion, and discrete annualized-rate GNN implementations.
- Train-only transform state, reproducible training loop, and checkpoint reload tests.
- Evaluation/subject-bootstrap package with known-answer tests.
- Validation comparison and residual-QC report.
- Frozen horizon bins, anatomy summaries, tuning budget, and experiment protocol.
- Tagged baseline release and clean rerun log.

## Successful end-of-week outcome

Week 2 succeeds when a single command can train or fit each required baseline, reload its chosen checkpoint/parameters, create predictions in the same subject-region order, and pass them through one evaluator in SUVR units. The team has a frozen protocol and can explain why each baseline is a fair control.

The week fails if the discrete GNN lacks elapsed time, diffusion is fitted on validation/test data, transforms leak, metrics are averaged inconsistently, or baseline selection used test performance.
