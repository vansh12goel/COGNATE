# Week 3 Sprint — Continuous-Time Graph NODE

**Days:** 15–21  
**Sprint objective:** Implement, stabilize, validate, and freeze the minimum COGNATE architecture.  
**Gate owner:** Arjun

## Vansh's tasks

### Day 15 — Equation-to-code implementation

- Write a design note mapping every equation symbol to a tensor, shape, unit, parameterization, and configuration field.
- Implement the minimum rate-of-change function by combining non-negative graph diffusion with a learned graph residual. Use one or two graph layers and no hidden temporal encoder.
- Make batch handling explicit: the graph may be shared, but each subject has its own state and target time. Group or loop unequal target times correctly; never replace them with a batch mean.
- Add RK4 solver settings with a maximum step measured in years and expose method/step size without allowing the final test command to tune them.

### Day 16 — Numerical and structural tests

- Test tensor shapes, device/dtype transfer, gradient flow to every learned parameter, and finite outputs across the observed training/validation interval range.
- With the neural residual disabled, verify equivalence to the diffusion baseline within numerical tolerance.
- Test the short-time identity, constant-signal behavior under diffusion, zero-state behavior, and label/permutation consistency.
- Run a gradient check or finite-difference directional check on a tiny double-precision problem.
- Log the number of derivative evaluations and assert an upper limit in smoke tests so runaway solver behavior fails visibly.

### Day 17 — Synthetic recovery and tiny-batch fit

- Generate synthetic trajectories from known diffusion coefficients at irregular times and show that the physics-only configuration recovers both the predictions and approximately the original diffusion coefficient.
- Generate synthetic diffusion-plus-local-nonlinearity trajectories and show the hybrid beats diffusion after training without accessing real validation/test results.
- Overfit 4–8 real training records with transforms and the production loader. Save the loss curve and predicted-versus-target plot.
- Treat failure to overfit as a bug in data, gradients, loss, or solver until disproved; do not add layers reflexively.

### Days 18–19 — Real training and stability

- Run the first full train/validation job with fixed-step RK4 and direct backpropagation. Match optimizer, early-stopping logic, and training budget to the discrete GNN.
- Record train/validation metrics, runtime, memory, gradient norms, derivative evaluations, learned diffusion coefficient, residual scale, and invalid outputs per epoch.
- Diagnose NaNs, exploding gradients, high solver cost, implausible extrapolation, or stalled validation. Apply the smallest justified fix: lower learning rate, gradient clipping, state normalization, smaller hidden width, residual scaling, or smaller step.
- Compare two fixed step sizes on validation to show that conclusions are not a coarse-integration artifact. Use adaptive or adjoint methods only if a documented need remains.

### Day 20 — Bounded model selection

- Run only the predeclared small grid over hidden width, learning rate, residual scale/regularization, and at most two solver step sizes.
- Run three fixed seeds for the leading configuration and report mean/dispersion on validation.
- Implement the learned-only Graph NODE by disabling the explicit physics term with no other architecture change.
- Add the Fisher–KPP reaction component only if the minimum model is stable and the schedule remains green. Keep the reaction coefficient non-negative, derive carrying capacity from training data only, test the addition on synthetic trajectories, and retain it only if validation and stability justify it.

### Day 21 — Freeze and document

- Select the full and learned-only configurations from validation evidence, freeze them, and save immutable config files.
- Generate the architecture diagram from the actual implementation, including dimensions, solver, and the exact role of elapsed time.
- Export parameter counts and a solver-sensitivity summary. Tag the release and make test evaluation inaccessible until Day 23.

## Bhavya's tasks

### Days 15–16 — Physics and biological constraints

- Review the derivative term by term and write what diffusion, local reaction, and learned residual mean—and do not mean—at regional PET scale.
- Check units: with time in years, diffusion and reaction coefficients are per-year quantities after the chosen graph normalization; normalized-state dynamics must be converted carefully before interpretation.
- Define plausible-value diagnostics from training/validation data and PET documentation. Use them as flags, not as post-hoc clipping designed to improve one model.
- Verify that the residual passes messages along structural edges and that covariates, if used, are baseline-only.

### Day 17 — Synthetic scientific checks

- Independently inspect synthetic impulse propagation. Confirm neighboring connected regions respond before weakly connected/distant regions under the model's graph convention.
- Check whether diffusion conserves the appropriate graph-weighted mass under the exact Laplacian choice; if it does not, ensure the team does not claim conservation.
- Review the recovered coefficient only as a software sanity check, not as a biological estimate from synthetic data.

### Days 18–20 — Validation interpretation

- Inspect training/validation regional residuals and learned trajectories for negative/implausible SUVRs, bilateral discontinuities, and changes dominated by known off-target regions.
- Compare no change, diffusion, discrete GNN, learned-only Graph NODE, and full model on validation by horizon and regional composites, keeping all test data sealed.
- If a reaction term is proposed, verify its carrying capacity derivation uses training data only and that the paper will not call a fitted mathematical saturation level a cellular mechanism.
- Draft the biological rationale for the final chosen derivative and a paragraph on the normative-connectome limitation.

### Day 21 — Methods package

- Review labels and captions in the architecture diagram so a neuroscience judge can follow baseline tau → graph dynamics → exact-time prediction.
- Finalize the symbol glossary and plain-language model explanation.
- Sign the model choice only if the stable minimum is preferable to an unnecessarily complex variant under the frozen validation protocol.

## Arjun's tasks

### Days 15–17 — Architecture and calculus review

- Review the equation-to-tensor design before approving implementation. Check sign conventions, broadcasting, batched unequal intervals, non-negative parameterization, and whether `g_theta` is state-dependent during integration.
- Code-review the derivative and solver wrapper, then independently test diffusion equivalence, short-time behavior, gradients, and label permutation.
- Inspect synthetic recovery and tiny-batch overfit. Require a root-cause analysis for failure and prevent architectural expansion from masking a broken pipeline.

### Days 18–20 — Numerical review and scope control

- Review gradient norms, solver evaluations, step-size sensitivity, training curves, and runtime against the discrete baseline.
- Challenge any claim that the adjoint method is automatically more accurate or faster; approve it only for a measured memory constraint and revalidate gradients if adopted.
- Enforce the bounded hyperparameter grid and reject test-driven choices or dozens of unlogged runs.
- Make the Fisher–KPP go/no-go call. Default to the diffusion-residual minimum if the reaction term adds instability, weak identifiability, or more tuning than the schedule permits.

### Day 21 — Model gate

- Verify that full COGNATE and learned-only ablation differ only in the intended physics component, and that the discrete GNN remains parameter/budget matched.
- Review the architecture diagram, configuration freeze, parameter table, solver-sensitivity evidence, and release tag.
- Sign the gate only if synthetic recovery, real tiny-batch overfit, finite gradients, deterministic smoke runs, and stable validation training all pass.

## Required shared artifacts

- Reviewed equation-to-code design and symbol glossary.
- Minimum hybrid Graph NODE plus learned-only ablation.
- Numerical, gradient, diffusion-equivalence, and label-consistency tests.
- Synthetic recovery and real tiny-batch overfit evidence.
- Real train/validation stability report with runtime and solver evaluations.
- Bounded tuning ledger, fixed seeds, frozen configurations, and architecture diagram.
- Tagged model release.

## Successful end-of-week outcome

Week 3 succeeds when COGNATE reliably evolves a 68-region state to each sample's exact target time, reproduces diffusion when its residual is disabled, learns a known synthetic residual, overfits a tiny real training batch, and trains stably under a frozen validation-selected configuration. Full and learned-only versions are ready for locked evaluation without further design changes.

The week fails if unequal times are averaged, gradients are unverified, solver instability is hidden by output clipping, the model cannot overfit a tiny batch, or the final architecture was selected from test performance.
