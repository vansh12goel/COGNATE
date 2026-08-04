# Project COGNATE — Day 1–42 Master Timeline

This schedule is the source of truth for the six-week build. Each day ends with committed evidence, each Sunday is a gate, and unfinished mandatory work displaces optional work rather than moving the final deadline.

## Fixed operating cadence

- **Daily kickoff, 15 minutes:** State the day's single output, assign blockers, and confirm that no restricted data will enter Git or external services.
- **Daily close, 15 minutes:** Commit or link evidence, update the experiment/logbook entry, and name the first task for the next day.
- **Code review:** No data or model pull request is self-approved. Vansh and Bhavya cross-check domain assumptions; Arjun approves gate-critical changes.
- **Test-set rule:** Test labels stay sealed until Day 23. Any later protocol change creates an explicitly exploratory result and does not erase the locked result.
- **Scope rule:** Mandatory artifacts come before covariates, additional atlases, extra solvers, dashboards, or visual polish.

## Week 1 — Rules, data, graph, and foundation

**Weekly objective:** End with a legally usable, documented cohort; a verified DK-68 connectome; a frozen evaluation regime; and a synthetic end-to-end data path.

| Day | Non-negotiable work | Evidence required by close |
|---:|---|---|
| **1** | Freeze the research question, role boundaries, six-week scope, success criteria, and claim language. Submit or verify ADNI access; collect the Data Use Agreement; contact the fair SRC/adult sponsor about retrospective de-identified data requirements. Initialize Git, issue labels, branch rules, `.gitignore`, and a decision log. | Signed scope note, access-status record, compliance question sent, initial repository commit, and six-week board. |
| **2** | Create the environment, package skeleton, configuration convention, tests, and synthetic 68-node fixtures. Bhavya writes the source-table checklist and literature/prior-art matrix; Arjun reviews independence and compliance boundaries. | Environment lock file, passing CI/local smoke test, synthetic fixture, data checklist, and cited prior-art table. |
| **3** | Inspect the approved ADNI tau tables and data dictionaries without manual editing. Select candidate tracer/processing streams. Download the ENIGMA DK structural matrix and labels, preserving provenance and license. | Schema report, source-file hashes, candidate-processing decision note, graph files, and provenance record. |
| **4** | Implement canonical DK label normalization and the visit-level ingestion path. Derive exact elapsed years, identify duplicates, and produce a subject/visit attrition draft. | Automated schema/label tests, canonical `dk68_labels` artifact, interval test cases, and first attrition table. |
| **5** | Freeze the primary tracer, resolution/release, reference region, PVC policy, inclusion/exclusion rules, and duplicate resolution. Implement QC and produce descriptive distributions without examining future model results. | Versioned data manifest, cohort specification, QC report, missingness/value plots, and reviewer approval. |
| **6** | Verify the 68 × 68 graph, construct the chosen Laplacian, and validate diffusion on synthetic signals. Complete the real-data first/last-pair builder and prove subject separation mechanically. | Graph heatmap/degree plot, Laplacian tests, mass/shape sanity checks, pair summary, and leakage test. |
| **7** | Run the data gate. Choose 70/15/15 subject split for at least 100 eligible subjects or five-fold grouped CV for 50–99; freeze the manifest. Finish a cohort card and an end-to-end dummy prediction through the evaluation loader. | Signed gate decision, split-manifest hash, cohort card, all Week 1 tests green, and working synthetic/real loader smoke test. |

**Week 1 gate:** Do not begin neural modeling without an approved data definition, an exact 68-label match, and a subject-level split. If the gate is red, activate the simulation/alternative-data fallback described in the feasibility assessment.

## Week 2 — Baselines and evaluation harness

**Weekly objective:** End with all three required baselines trained and scored through one locked, tested evaluation pipeline.

| Day | Non-negotiable work | Evidence required by close |
|---:|---|---|
| **8** | Implement the no-change baseline and a common prediction interface. Independently hand-check MAE, RMSE, change MAE, and spatial correlation on tiny arrays. | Baseline predictions, unit tests with known answers, and metric definitions in the methods log. |
| **9** | Implement pure network diffusion with a non-negative training-only diffusion coefficient and exact target times. Compare matrix-exponential and numerical solutions on toy graphs. | Fitted diffusion baseline, equivalence test, learned coefficient record, and diagnostic plot. |
| **10** | Implement the discrete GNN annualized-rate baseline using the same graph and interval, with synthetic overfit tests and parameter-count reporting. | Model/config file, overfit-small-batch proof, parameter count, and training-curve artifact. |
| **11** | Finish production data loaders, train-only transforms, subject-balanced sampling rules, checkpointing, deterministic seeding, and run metadata. | Loader and leakage tests, transform-state artifact, reproducible two-run smoke result, and checkpoint reload test. |
| **12** | Implement the complete evaluation harness: inverse transforms, per-subject and per-region outputs, horizon bins, invalid-output checks, and bootstrap code. | Machine-readable metric schema, bootstrap test, subgroup count table, and one generated dummy report. |
| **13** | Train/tune baselines using training and validation data only. Bhavya performs anatomical residual QC; Arjun reviews fairness and prevents test inspection. | Validation comparison table, residual heatmaps, tuning ledger, and baseline review note. |
| **14** | Freeze baseline architectures, budgets, metrics, horizon bins, and primary comparison. Tag the baseline release and rehearse a repository rerun from configuration. | `baseline-v1` tag or equivalent commit, frozen experiment protocol, rerun log, and Week 2 gate sign-off. |

**Week 2 gate:** The no-change, diffusion, and discrete GNN baselines must produce identically shaped predictions and pass the same evaluator. A Graph NODE result is not interpretable until this is true.

## Week 3 — Continuous-time Graph NODE

**Weekly objective:** End with a stable, tested COGNATE model that overfits a tiny batch, trains on the real training cohort, and is frozen for final experiments.

| Day | Non-negotiable work | Evidence required by close |
|---:|---|---|
| **15** | Write the derivative design note and implement the minimum hybrid derivative: non-negative diffusion plus a two-layer graph residual. Add solver configuration and exact start/target time handling. | Reviewed equation-to-code note, derivative module, shape/device tests, and config schema. |
| **16** | Add derivative sanity tests: zero state, constant state under diffusion, permutation/label consistency, gradient flow, short-time identity, and fixed-seed determinism. | Passing numerical test suite and a documented tolerance for each test. |
| **17** | Train on synthetic diffusion and diffusion-plus-residual trajectories, then overfit 4–8 real training samples. Fix implementation defects before changing capacity. | Synthetic recovery plot, tiny-batch loss near its attainable floor, and defect log. |
| **18** | Run the first real training job with fixed-step RK4 and direct backpropagation. Compare learning curves and runtime with the discrete GNN under matched budgets. | Training/validation curves, runtime/function-evaluation log, checkpoint, and comparison note. |
| **19** | Diagnose NaNs, stiffness, exploding gradients, implausible outputs, or excessive solver work. Add gradient clipping and reduce capacity/step size as justified; use adjoint mode only if memory requires it. | Stability report, invalid-output count, solver sensitivity table on validation data, and resolved blocker list. |
| **20** | Run the small predeclared hyperparameter grid and three seeds on train/validation. If stable, test the optional Fisher–KPP reaction term; otherwise keep the diffusion-residual minimum. | Validation grid, seed dispersion, selected configuration rationale, and reaction-term go/no-go decision. |
| **21** | Freeze COGNATE and the learned-only Graph NODE ablation. Tag the model release and produce a methods-ready architecture diagram and parameter table. | `model-v1` tag or equivalent commit, frozen configs, architecture figure, parameter table, and Week 3 sign-off. |

**Week 3 gate:** The model must pass synthetic recovery, tiny-batch overfit, gradient, and stability checks. A complex reaction term is cut if it threatens those requirements.

## Week 4 — Locked experiments and analysis

**Weekly objective:** End with immutable primary results, ablations, uncertainty estimates, and an evidence-based answer to all three hypotheses.

| Day | Non-negotiable work | Evidence required by close |
|---:|---|---|
| **22** | Create the final experiment registry, verify commit/config/split/data hashes, run a dry reproduction, and obtain Arjun's authorization to unseal the test evaluation on Day 23. | Signed run manifest, clean dry-run log, storage check, and test-unseal approval. |
| **23** | Execute the locked primary evaluation for no change, diffusion, discrete GNN, learned-only Graph NODE, and full COGNATE. Do not tune from these results. | Immutable raw prediction files, aggregate metric files, run logs, and checksum list. |
| **24** | Complete remaining fixed seeds or grouped-CV folds using the same protocol. Investigate only execution failures, never disappointing scores. | Complete seed/fold matrix, failure/retry log, and pooled prediction artifact. |
| **25** | Run mandatory ablations and matched sensitivity checks approved before test access. Any newly proposed analysis is labeled exploratory. | Ablation table, parameter/runtime table, and primary-versus-exploratory registry. |
| **26** | Generate per-region, subject, and horizon analyses. Bhavya maps errors to anatomical regions and checks whether patterns could reflect PET artifacts or baseline persistence. | Regional error map, horizon plot with counts, subject error distribution, and biological annotation notes. |
| **27** | Compute subject-level bootstrap confidence intervals and paired model differences. Audit all aggregations independently and check that reported units are SUVR. | Confidence-interval table, paired-difference plot, independent audit checklist, and corrected scripts if needed. |
| **28** | Hold the results gate: answer H1–H3, document nulls and contradictions, freeze the final tables/figures, and prohibit reruns except reproducibility repair. | Signed results memo, frozen `results-v1` directory/checksums, claim-evidence matrix, and Week 4 sign-off. |

**Week 4 gate:** Results are frozen whether positive or negative. The team may explain results after this point but may not move the target by changing the primary metric, cohort, split, or baseline.

## Week 5 — Paper, poster, figures, and repository

**Weekly objective:** End with a complete paper draft, poster draft, reproducible public-safe repository, and every claim tied to a frozen artifact.

| Day | Non-negotiable work | Evidence required by close |
|---:|---|---|
| **29** | Produce publication-quality cohort, method, main-result, horizon, and regional-error figures directly from frozen outputs. Standardize colors, units, captions, and sample counts. | Final figure set, generation scripts, caption draft, and visual QA checklist. |
| **30** | Finalize tables, cohort attrition, connectome description, biological interpretation, limitations, ethics language, and fair-compliance acknowledgements. | Final table set, limitations memo, cohort diagram, and data/mentor acknowledgement text. |
| **31** | Draft title, abstract placeholder, introduction, related work, research question, methods, and reproducibility sections. Avoid writing numerical claims from memory. | Paper sections with citations and artifact-linked placeholders. |
| **32** | Draft results and discussion from the frozen claim-evidence matrix; distinguish confirmatory, secondary, and exploratory results. | Complete paper first draft with all main figures/tables and no unsupported claim. |
| **33** | Finish repository documentation, public synthetic example, environment setup, one-command run targets, licenses, and restricted-data instructions. Run secret/data scans. | Public-safe README, passing tests, synthetic demo, clean scan report, and reproduction instructions. |
| **34** | Build the poster draft and a simple live/static demonstration using aggregate or synthetic data only. The poster must foreground the question, controls, result, and limitations. | Full poster draft, source file, export, demo script, and display-safety checklist. |
| **35** | Conduct a red-team review of science, code, statistics, novelty, independence, and readability. Convert every defect into a Week 6 issue with owner and severity. | Review report, prioritized issue list, complete paper/poster draft, and Week 5 sign-off. |

**Week 5 gate:** A stranger must be able to understand the experiment from the draft and reproduce the code path without receiving ADNI data. Missing prose cannot be deferred beyond Day 37.

## Week 6 — Reproduction, finalization, and judging readiness

**Weekly objective:** End with a cleanly reproduced repository, final paper/poster/submission package, documented contributions, and a team able to defend every decision.

| Day | Non-negotiable work | Evidence required by close |
|---:|---|---|
| **36** | Reproduce the primary pipeline from a fresh environment and fresh output directory using the frozen configuration. A non-author follows the instructions. | Reproduction log, environment capture, matching checksums/metric tolerance report, and fixed setup defects. |
| **37** | Resolve scientific and statistical review issues, finalize the paper, write the abstract last, and verify every citation, number, unit, and limitation. | Final paper source/export, citation audit, number-consistency check, and signed author review. |
| **38** | Finalize poster layout, figure readability, captions, acknowledgements, and display compliance; print a scaled proof or inspect at intended size. | Final poster source/export, size proof, compliance checklist, and typo pass. |
| **39** | Finalize the aggregate/synthetic demo, logbook, contribution statement, repository release, and backup/archive structure. Remove all restricted or identifying material. | Release candidate, contribution matrix, logbook index, clean data/secret scan, and two backups. |
| **40** | Run two mock judging rounds: one technical and one general-science. Vansh derives the model and explains code; Bhavya defends data/biology; both explain limitations and mentor support. | Question bank, scored feedback, revised 60-second and 5-minute pitches, and remaining issue list. |
| **41** | Fix only high-severity issues, rehearse the final display and recovery plan, verify submission fields/files, and freeze all deliverables. | Submission checklist, final checksums, offline copy, contingency plan, and final freeze tag. |
| **42** | Submit or assemble the submission-ready bundle, archive evidence, record the final retrospective, and stop changing results. | Complete bundle, receipt or readiness sign-off, archived repository/results/docs, and project retrospective. |

**Week 6 gate:** The project is complete only when another person reproduces the frozen result within tolerance, the submission contains no restricted data, and both student researchers can explain the full experiment without Arjun answering for them.

## Definition of the final bundle

- Final paper and abstract in the required format.
- Final poster source and print-ready export.
- Public-safe repository release with license, environment lock, tests, synthetic demo, and data-access instructions.
- Frozen aggregate result tables, figures, checksums, and run manifest.
- Research plan, compliance/SRC records, ADNI acknowledgements, and mentor-support disclosure.
- Dated logbook and contribution statement for Vansh, Bhavya, and Arjun.
- One-minute overview, five-minute explanation, technical appendix, and mock-judge question bank.
- Two independent backups, one offline.

## Scope recovery rule

If the project falls behind, cut optional covariates, reaction terms, extra atlases, extra solvers, and exploratory subgroups in that order. The three baselines, subject-level leakage controls, frozen primary result, uncertainty analysis, clean reproduction, paper, and poster remain non-negotiable.
