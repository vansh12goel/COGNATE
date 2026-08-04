# Week 6 Sprint — Reproduction, Final Materials, and Judging Preparation

**Days:** 36–42  
**Sprint objective:** Prove reproducibility, finalize the submission bundle, and make Vansh and Bhavya able to defend every scientific and technical decision.  
**Gate owner:** Arjun

## Vansh's tasks

### Day 36 — Fresh reproduction

- Provide only the README, authorized local data placement, environment lock, and frozen config to a non-author reproducer; do not coach around undocumented steps.
- Recreate the model-ready cohort, baseline/full predictions, primary metrics, and final figures in a fresh output directory. If full retraining is too slow, reproduce from frozen checkpoints and separately verify a training smoke run, documenting the distinction.
- Compare regenerated outputs with frozen checksums or declared numerical tolerances and explain any nondeterminism.
- Fix setup/reproduction defects in code and documentation, then rerun the failed step from scratch.

### Day 37 — Final technical audit

- Cross-check equations against source code one last time, including Laplacian sign, interval units, transform inversion, solver method, and full-versus-ablation switches.
- Verify every paper and poster number with an automated consistency script.
- Produce the final architecture/configuration appendix, repository commit/release identifier, environment summary, and reproduction log.

### Days 38–39 — Poster, demo, release, and archive

- Apply only approved content fixes to the poster; preserve the frozen results and regenerate figures from scripts.
- Finalize the offline synthetic/aggregate demo and static walkthrough. Test on the actual presentation machine without network access.
- Create the release candidate, run the full test suite and restricted-data/secret scan, remove local paths from public logs, and verify license/attribution files.
- Package code release, paper, poster, aggregate results, configs, checksums, logbook index, and compliance documents in a versioned archive; create two backups, including one offline.

### Days 40–41 — Technical defense and final freeze

- Prepare to derive the ODE, diffusion solution, discrete baseline, training loss, MAE, and subject bootstrap on a whiteboard.
- Demonstrate how split-before-pair construction and train-only transforms prevent leakage using a concrete synthetic example.
- Answer questions about RK4 step size, gradient stability, parameter count, seed dispersion, failure cases, and why continuous evolution differs from multiplying one fixed annual rate by the elapsed years.
- Fix only severity-1/2 issues from mock judging, rerun affected tests, produce final checksums, and tag the final release.

### Day 42 — Submission and retrospective

- Verify uploaded/packaged files open correctly, record the submission receipt or readiness sign-off, and archive the exact submitted versions.
- Write a concise technical retrospective: what worked, what failed, what Vansh personally implemented, and the first experiment to run with more time/data.

## Bhavya's tasks

### Day 36 — Independent reproduction and data audit

- Act as the first non-author reproducer for data/cohort steps where permissions allow, following documentation without Vansh's intervention and logging every ambiguity.
- Recompute cohort attrition, interval distribution, region mapping checks, and primary metric from the reproduced outputs.
- Reconfirm that the reproduced sample matches the frozen processing stream and subject partition.

### Days 37–38 — Paper and poster finalization

- Verify the final title/abstract accurately state a retrospective regional tau forecasting study and do not imply clinical use or first-in-field novelty.
- Audit citations, ADNI/connectome acknowledgements, tracer/reference-region language, cohort counts, region labels, units, and confidence intervals.
- Inspect a poster proof at intended size, checking left/right anatomy, color legend, captions, author/mentor roles, and display rules.
- Ensure the abstract is written from the final result rather than from the original hypothesis.

### Day 39 — Logbook and contribution evidence

- Index access/compliance records, data decisions, mapping audits, QC reports, derivations, experiment reviews, negative findings, meeting notes, and drafts in chronological order.
- Finalize the contribution statement distinguishing Vansh's code/model work, Bhavya's data/biology/math work, and Arjun's mentoring/review.
- Run a final privacy review over the release, poster, demo, screenshots, and archive; block release if any restricted row, identifier, date, or credential appears.

### Days 40–41 — Scientific defense

- Prepare to explain tau biology, what SUVR measures, why the DK atlas has 68 cortical regions, how a normative structural connectome is constructed, and why edges are a prior rather than proof of transport.
- Defend processing-stream selection, inclusion/exclusion, cohort attrition, irregular time calculation, region mapping, diffusion math, metric choice, horizon analysis, and biological limitations.
- Practice interpreting every possible result honestly, including why no change or a simpler baseline might win.
- Resolve scientific wording issues from mock judging and sign the final submission checklist.

### Day 42 — Submission and retrospective

- Verify acknowledgements, data-availability statement, compliance attachments, and bibliography in the submitted bundle.
- Write a concise scientific retrospective: what Bhavya personally contributed, what the evidence supports, what it does not support, and what external cohort would be the best next validation.

## Arjun's tasks

### Day 36 — Reproduction adjudication

- Observe the fresh reproduction without supplying undocumented fixes. Classify mismatches as setup, nondeterminism, data-version, code, or analysis defects.
- Require affected stages to be rerun after a fix and approve a tolerance only with a technical reason.
- Sign the reproduction report when the primary metric and figures match the frozen result within the declared tolerance.

### Days 37–39 — Final scientific and release review

- Perform a line-by-line high-risk audit of abstract, conclusions, primary table, confidence intervals, novelty statement, limitations, data availability, and mentor disclosure.
- Verify the paper/poster/repository all name the same cohort, split regime, model, baseline definitions, metric, and result.
- Review the release scan, licenses, attributions, public-safe synthetic fixture, backups, and archive manifest.
- Confirm that substantive mentor-authored material is disclosed and that both students understand it; remove or rework any component they cannot defend independently.

### Day 40 — Mock judging

- Run two timed panels. The technical panel probes ODE calculus, graph Laplacians, solver error, leakage, bootstrap design, and prior art; the general panel probes the problem, evidence, impact, limitations, and independence.
- Score answers for accuracy, directness, evidence, and shared team understanding. Record missed questions instead of answering them for the students.
- Approve revisions to the 60-second overview, five-minute walkthrough, and question bank.

### Day 41 — Final gate

- Permit only corrections that resolve factual, compliance, reproduction, or severe readability issues. Reject new experiments and performance-driven changes.
- Verify every submission field, filename, export, link, backup, checksum, and display requirement.
- Sign the final freeze tag and submission checklist.

### Day 42 — Closeout

- Confirm the receipt or submission-ready bundle, preserve the final archive, and lead a retrospective focused on evidence, decisions, and future work.
- Record that results are closed and any later work begins as a new version rather than silently modifying the fair submission.

## Mock-judge questions that must be answerable

1. What is genuinely new here given the 2020 physics-informed tau GNN and prior graph-diffusion models?
2. Why is a continuous-time ODE better suited to irregular visits, and what result demonstrates that rather than merely asserting it?
3. How did you ensure that visits from one patient never appeared in training and testing?
4. Why is no change a strong baseline, and did your model beat it with uncertainty?
5. What exactly do the graph nodes, edges, and node values represent?
6. Does better prediction prove that tau traveled along structural connections?
7. How did you choose the ODE solver and show numerical error did not determine the result?
8. Why did you use MAE as the primary metric, and why is spatial correlation insufficient?
9. How large was the eligible cohort after every exclusion, and how does that limit the claim?
10. What work did each student do, what did Arjun do, and which outside resources were used?
11. Could this diagnose Alzheimer's disease or guide treatment today?
12. What single experiment would most strengthen the conclusion?

## Required shared artifacts

- Signed fresh-reproduction report and regenerated output comparison.
- Final paper, abstract, poster, captions, bibliography, and display-compliance record.
- Public-safe repository release, synthetic demo, static backup, test report, and scan report.
- Complete logbook index, contribution statement, access/SRC records, acknowledgements, and data-availability statement.
- Mock-judging scores, question bank, 60-second overview, and five-minute walkthrough.
- Final checksums, freeze tag, submission checklist/receipt, and two verified backups.

## Successful end-of-week outcome

Week 6 succeeds when a non-author reproduces the primary outcome within tolerance, the final paper/poster/repository agree on every material fact, no restricted data leave the authorized boundary, and Vansh and Bhavya can independently defend the model, data, statistics, novelty, limitations, and their own contributions. The submitted or submission-ready archive is frozen, checksummed, backed up, and complete on Day 42.

The week fails if reproduction requires undocumented intervention, the abstract overstates the evidence, mentor work is hidden, the demo exposes restricted data, either student cannot explain the core method, or results continue changing after the final gate.
