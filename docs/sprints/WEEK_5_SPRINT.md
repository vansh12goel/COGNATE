# Week 5 Sprint — Interpretation, Figures, Paper, and Poster Draft

**Days:** 29–35  
**Sprint objective:** Convert the frozen experiment into a complete, accurate, reproducible scientific story.  
**Gate owner:** Arjun

## Vansh's tasks

### Day 29 — Figure production

- Build scripts that read frozen aggregate artifacts and generate the cohort/interval plot, method diagram inputs, main model comparison, paired improvement, horizon performance, regional error map, and training/stability supplement.
- Use one model-color dictionary, accessible contrast, readable labels, SUVR units, confidence intervals, and sample counts. Avoid 3D effects or decorative brain graphics that obscure quantitative comparisons.
- Store plot data next to each figure and assert that plotted values match the final results table.
- Export vector formats where possible and high-resolution raster versions for tools that require them.

### Days 30–32 — Technical writing

- Write the implementation detail for repository structure, software versions, hardware, seed handling, solver, step size, architecture dimensions, optimizer, early stopping, transforms, and parameter counts.
- Draft the methods subsections for split-before-pair construction, model interfaces, baselines, COGNATE derivative, training, evaluation, and bootstrap analysis.
- Supply exact table/figure references for results, and write the computational results without causal or clinical language.
- Create a compact pseudocode block showing baseline state + graph + exact interval → ODE solve → follow-up prediction.
- Work with Bhavya to describe the Graph NODE at two levels: mathematically precise for the paper and plain-language for the poster.

### Day 33 — Public-safe repository

- Write the root README with project question, repository map, environment setup, synthetic quick start, configuration usage, tests, reproduction commands, expected outputs, and instructions for authorized users to place ADNI files locally.
- Add a data card/template manifest that describes fields and transformations without redistributing source data or subject-level summaries.
- Add licenses/attributions for code and connectome assets, a citation file, and an acknowledgements template.
- Run tests in a fresh environment, run a secret scanner and filename/content checks for ADNI identifiers/data, and remove notebook outputs that could expose rows.

### Day 34 — Poster and demonstration

- Implement the poster layout with a clear visual path: question → irregular-time problem → graph/ODE solution → fair controls → primary result → limitations.
- Build a robust aggregate/synthetic demonstration that lets a viewer choose a forecast interval and observe a simulated 68-region trajectory; it must not need network access or restricted data.
- Prepare static screenshots so the project does not depend on the live demo at judging.

### Day 35 — Technical red team

- Give Arjun a clean checkout/reproduction path and resolve high-severity code/documentation defects found in review.
- Cross-check every paper/poster number against the frozen metric JSON/CSV and every architecture statement against the actual config/code.
- Convert unresolved issues into Day 36–41 tickets with owner, severity, evidence, and acceptance condition.

## Bhavya's tasks

### Days 29–30 — Biological figures and cohort reporting

- Finalize the cohort attrition diagram, visit-count/interval distribution, DK/connectome description, and regional label legend.
- Review every regional map for correct hemisphere, label order, color direction, and sample count. A left/right reversal or reordered vector must block publication.
- Write figure captions that state what is plotted, the unit, aggregation, uncertainty, cohort size, and whether the analysis is primary or secondary.
- Finalize the cohort table and methods language for tracer, processing resolution/release, reference region, PVC policy, QC, and inclusion/exclusion rules.

### Days 31–32 — Scientific writing and interpretation

- Draft the biological motivation and related-work sections, explicitly citing prior graph-diffusion, physics-informed GNN, and personalized tau-modeling work.
- Write the data and connectome methods in enough detail that a reader understands what the 68 node values and edge weights represent.
- Draft results and discussion from the claim-evidence matrix, distinguishing prediction from mechanism and follow-up SUVR accuracy from clinical progression.
- Explain errors by region/horizon cautiously, separating supported observations from plausible hypotheses.
- Write the limitations section covering retrospective selection, modest longitudinal sample, processing/reference choices, normative young-adult graph, measurement noise/off-target binding, no external cohort, and lack of clinical validation.

### Day 33 — Ethics and acknowledgements

- Verify required ADNI wording, data-use restrictions, source citations, connectome attribution, fair compliance documentation, and mentor contribution disclosure.
- Review the public repository and poster for participant identifiers, exact dates, subject-level tables, restricted values, or language implying a diagnostic product.
- Draft the data-availability statement: access is governed by ADNI; the repository supplies code, configurations, synthetic fixtures, and aggregate outputs only as permitted.

### Days 34–35 — Poster narrative and judge-facing explanation

- Reduce the biological background to what a judge needs to understand the question and why connectivity/irregular time matter.
- Create a 60-second explanation of tau PET, DK-68 nodes, the normative connectome, diffusion, and the learned residual without overselling causality.
- Review the demo's anatomy labels and state clearly that its interactive subject is synthetic or aggregate.
- Conduct a citation and novelty-language audit of the paper and poster.

## Arjun's tasks

### Days 29–30 — Evidence and visual review

- Review figure generation for frozen-input provenance, correct uncertainty, axis integrity, color accessibility, and no unsupported smoothing or cherry-picking.
- Check the cohort/interval/connectome figures against source manifests and the signed label map.
- Approve a minimal figure set that answers the question; move diagnostic plots to the supplement instead of overcrowding the poster.

### Days 31–33 — Paper and reproducibility review

- Review the paper for a focused question, honest novelty, replicable methods, matched baselines, correct statistics, evidence-backed conclusions, and explicit limitations.
- Trace every numerical statement to a frozen artifact and every method choice to a configuration or decision-log entry.
- Perform a clean repository review: install, tests, synthetic quick start, configuration run, missing-data error, and restricted-data/secret scan.
- Ensure mentor contributions are disclosed and the student contribution statement matches the logbook/commit history.

### Days 34–35 — Poster and red-team gate

- Review the poster at intended viewing size for a 60-second scan and a five-minute technical discussion.
- Attempt to break the demo offline and require a static fallback.
- Run a red-team session covering novelty, leakage, baseline fairness, solver accuracy, sample size, uncertainty, biological meaning, clinical overclaiming, and reproducibility.
- Rank all defects by whether they could invalidate the science, misstate the result, block reproduction, or merely affect polish.

## Required shared artifacts

- Script-generated final figure and table candidates with underlying aggregate plot data.
- Complete first paper draft with citations, methods, results, discussion, limitations, and ethics.
- Complete poster draft and offline aggregate/synthetic demo with static backup.
- Public-safe README, environment, synthetic example, tests, licenses, data-access instructions, and acknowledgement text.
- Citation, number, label-order, privacy, and novelty audits.
- Prioritized Week 6 issue list from a formal red-team review.

## Successful end-of-week outcome

Week 5 succeeds when a technically literate reader can understand the question, reproduce the public code path, verify every reported number against a frozen artifact, and see exactly how COGNATE differs from prior work. The paper and poster are complete drafts rather than outlines, contain honest limitations, and reveal no restricted data.

The week fails if figures are edited manually, numbers are copied from memory, novelty ignores prior tau GNN work, the repository needs undocumented local knowledge, or the poster implies diagnosis or causal proof.
