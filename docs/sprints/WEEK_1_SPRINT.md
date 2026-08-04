# Week 1 Sprint — Data, Graph, Rules, and Reproducible Foundation

**Days:** 1–7  
**Sprint objective:** Establish the legal, scientific, and technical foundation before any neural model is built.  
**Gate owner:** Arjun

## Vansh's tasks

### Day 1 — Repository and execution contract

- Initialize Git with protected `main`, short-lived feature branches, pull-request review, issue templates, and labels for `data`, `model`, `experiment`, `paper`, `blocked`, and `gate`.
- Add a Python package under `src/cognate`, `tests`, `configs`, `data/README.md`, and a `.gitignore` that rejects `data/external`, `data/interim`, `data/processed`, checkpoints, environment secrets, and common ADNI filename patterns.
- Create `docs/DECISIONS.md` and record the frozen question, primary metric, required baselines, six-week scope, and the rule that test subjects remain sealed.
- Create the Day 1–42 issue board and assign each mandatory item to an owner and day.

### Day 2 — Environment, configuration, and synthetic fixtures

- Create a reproducible environment with pinned Python, PyTorch, graph, ODE, data, plotting, and test dependencies; record CPU/GPU information with a small diagnostic script.
- Add a configuration loader with explicit paths, seed, model, solver, split, and preprocessing fields. Reject unknown or missing critical fields.
- Generate a synthetic fixture with 12 subjects, irregular visit times, 68 named nodes, a symmetric graph, and simulated diffusion trajectories. It must contain no copied ADNI values or identifiers.
- Add a smoke command that loads the fixture, creates subject-level partitions, runs a dummy prediction, and computes MAE.

### Days 3–5 — Schema and cohort pipeline

- Implement a read-only source inspector that reports filenames, hashes, row counts, column names/types, missingness, duplicate-key counts, tracer/processing values, and candidate region columns without printing subject rows.
- Build a schema adapter driven by the documented source table, with required-column assertions and a clear error when a table version changes.
- Implement canonical visit records, date parsing, interval calculation using 365.25 days per year, duplicate handling hooks, and a pure-function DK column rename/reorder step.
- Translate Bhavya's written inclusion/exclusion and processing-stream decision into versioned code; generate an attrition table and data-quality summary from the pipeline, not by manual spreadsheet editing.

### Days 6–7 — Graph, forecast pairs, and frozen split

- Load the normative connectome with its label file, apply the reviewed one-to-one mapping, and assert shape, uniqueness, finiteness, symmetry policy, non-negative weights, diagonal policy, and connected components.
- Implement the configured adjacency normalization and Laplacian. Test diffusion of a unit impulse and a constant signal on toy graphs with analytically expected behavior.
- Build the primary first-eligible-to-last-eligible forecast pair only after subject assignment; assert that no subject appears in more than one partition.
- Implement the selected Day 7 regime—70/15/15 partition or five grouped folds—with a fixed seed and save a manifest containing only permitted IDs locally plus a public hash/summary.
- Demonstrate a complete loader-to-dummy-prediction-to-metric pass on both synthetic data and the restricted cohort without committing restricted outputs.

## Bhavya's tasks

### Day 1 — Access and compliance

- Submit or verify the ADNI application, preserve the application/approval status and Data Use Agreement, and tell the team the earliest lawful download date.
- Ask the adult sponsor/fair Scientific Review Committee in writing whether this use of restricted, retrospective, de-identified medical data is exempt and what certification/forms they require. Preserve the response.
- Write a privacy handling note covering local storage, who may access source data, what can enter Git, and how subject-level outputs will be kept off the poster and public repository.

### Day 2 — Prior art and data checklist

- Build a one-page prior-art matrix covering Graph Neural ODEs, irregular-time ODE models, tau network diffusion, the 2020 physics-informed tau GNN, and the 2025 personalized ADNI graph model.
- For each paper, record data, graph, time treatment, model, baselines, metrics, and the exact difference from COGNATE. Draft the safe novelty sentence for Arjun to approve.
- Write the download checklist: tau table, data dictionary, processing methods, QC table if available, visit/date fields, tracer, reference-region values, PVC status, diagnosis/amyloid fields if permitted, and required acknowledgements.

### Days 3–5 — Processing choice and biological QC

- Read the selected ADNI table dictionary and PET-method document completely enough to identify what each regional number represents. Record tracer, resolution/release, FreeSurfer atlas/version, reference-region convention, PVC status, and known off-target or longitudinal caveats.
- Enumerate candidate 68 cortical ROI columns and construct the canonical left/right DK label crosswalk with ENIGMA labels. Manually audit temporal, entorhinal, cingulate, and similarly named regions where mapping errors are easy.
- Propose one primary processing stream and a deterministic duplicate-resolution rule. Do not combine streams to increase sample size.
- Define inclusion/exclusion rules before viewing model performance. Specify acceptable missingness, required visits/regions, positive interval, QC use, and whether extreme values are excluded or retained; every threshold needs a source or a sensitivity plan.
- Review distributions and longitudinal deltas by region, interval, tracer/processing category, and diagnosis if permitted. Investigate suspicious spikes as data issues before calling them disease progression.

### Days 6–7 — Connectome and cohort card

- Independently compare every graph label to every PET label and sign the 68-row mapping. Review the connectome heatmap, degree strengths, components, and hemisphere pattern for biological plausibility.
- Derive and explain the network-diffusion equation, the role of the graph Laplacian, and what diffusion can and cannot mean biologically at PET resolution.
- Produce the cohort card: source/version, attrition at every rule, unique subject count, visit-count distribution, interval distribution, regional missingness, selected processing stream, partition sizes, and limitations.
- Recommend green/amber/red status at the Day 7 gate based on eligible subject counts and data quality.

## Arjun's tasks

### Days 1–2 — Scope, independence, and architecture review

- Approve one primary research question, the first/last-visit sample, MAE as the primary metric, the three baselines, and the narrow novelty language. Reject claims of being the first physics-informed tau GNN.
- Review the compliance request and ensure experimentation does not begin on data until access and fair requirements are understood.
- Review the repository boundary so raw/derived ADNI records, credentials, and subject-level outputs cannot be pushed or sent to third-party trackers.
- Approve the package/config/test structure and require synthetic fixtures for all public tests.

### Days 3–6 — Data and mathematical review

- Review the source-schema report, processing-stream decision, duplicate rule, exclusion rules, and region crosswalk. Ask Bhavya to support biological decisions and Vansh to turn them into deterministic tests.
- Code-review the interval derivation, split-before-pair construction, transform boundary, and graph assertions. Try deliberately injecting a duplicate subject across partitions and a swapped hemisphere label; the tests must fail.
- Check the adjacency normalization and Laplacian sign convention by hand on a three-node graph. Confirm the implemented diffusion moves a localized signal toward neighbors instead of anti-diffusing.
- Verify that notebooks are exploratory only and that production cohort logic resides in tested source code.

### Day 7 — Data gate

- Audit the cohort card and split manifest without inspecting future model errors.
- Choose and record the evaluation regime using the predeclared thresholds. If red, activate the methods/synthetic fallback instead of letting the team quietly weaken cohort rules.
- Sign the Week 1 gate only after the exact 68-label mapping, subject isolation, source manifest, synthetic smoke test, and compliance record exist.

## Required shared artifacts

- ADNI access/compliance record and privacy plan.
- Approved novelty/prior-art matrix.
- Repository skeleton, pinned environment, configuration schema, and synthetic fixture.
- Source data manifest with hashes and processing definitions.
- Canonical 68-region label list and signed graph crosswalk.
- Cohort specification, attrition table, cohort card, and frozen split/fold hash.
- Passing schema, interval, graph, diffusion, and leakage tests.

## Successful end-of-week outcome

Week 1 succeeds when the team can take an authorized source table through deterministic ingestion to one model-ready first/last forecast per eligible subject, with exact elapsed years, a verified 68-node graph, and no subject overlap. Arjun has recorded a green or amber gate, the evaluation regime is frozen, and a dummy model can produce metrics through the same loader the real models will use.

The week fails if data access/compliance is unresolved, processing streams are mixed, the region order is uncertain, the cohort size is unknown, or the split is made after visit pairs.
