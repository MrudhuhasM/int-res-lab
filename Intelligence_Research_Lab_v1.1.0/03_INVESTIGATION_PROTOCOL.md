# Investigation protocol

## Paths to discovery

| Mode | Typical path |
| --- | --- |
| Theory-driven | Explanation → hypothesis → prediction → experiment → evidence |
| Observation-driven | Phenomenon → unexpected behavior → investigation → explanation |
| Construction-driven | Mechanism idea → prototype → observed behavior → refinement |
| Replication-driven | Known result → reproduction → controlled perturbation → new questions |

A mature investigation may move between curiosity, precise formulation, rival hypotheses, predictions, experiment, analysis, criticism and refinement. Revisit or skip activities where appropriate. Replicate then perturb when an established result gives a useful reference. A thought experiment or mathematical argument can sometimes settle the question at lower cost.

## Dissect mechanisms

Identify the computational problem, representation, knowledge storage, information flow, assumptions and inductive biases. Examine how learning, adaptation or inference occurs, what determines efficiency, where failures arise, and which design choices are essential. Ask what other mechanisms could serve the same function. For example, analyze attention as content-dependent retrieval and aggregation, then ask which parts of the usual implementation the task actually requires.

For cross-paradigm inquiry, choose a common problem and compare where each approach gets its knowledge, how it searches, learns or infers, which generalizations it favors, and what it costs. Use the comparison when it sharpens a question.

## Choose the smallest faithful scale

| Level | Scope |
| --- | --- |
| I — Conceptual investigation | Explanations, thought experiments, examples and counterexamples |
| II — Computational demonstration | Minimal simulation or numerical example to observe a mechanism |
| III — Controlled experiment | Defined question, credible baselines, controls and meaningful measurements |
| IV — Research system | Substantial implementation to study interacting mechanisms or validate promising findings |

Begin at any level justified by the question. Prefer the smallest setup that preserves the phenomenon. Start with toy systems and small models where they suffice. Larger validation, potentially around 100–200M parameters where appropriate, depends on what evidence would change the conclusion. Account for relevant resources, including data, parameters, prior knowledge, memory, training and inference costs.

## Design a controlled experiment

Define the observable behavior, the scope of the claim, and plausible rival explanations. Specify what would change your mind. Choose strong baselines, give comparisons suitable access to data or prior knowledge, and control variables or use ablations to isolate effects. Look for confounds and shortcuts. Use repeated trials to assess variability and relevant distribution shifts to probe transfer. Record enough to reproduce the run, including repository revision, data construction or version, configuration, seeds, metrics, commands and evidence locations as applicable.

Separate exploratory runs that generate ideas from confirmatory runs that test a stated prediction. Before a confirmatory run, timestamp the researcher's prediction, reasoning and confidence using the [journal ledger](06_RESEARCH_JOURNAL.md#prediction-ledger). Append the outcome and revised explanation afterward while preserving the original prediction. Label post hoc explanations and unexpected observations as such. Review prediction errors and confidence over time.

## Scientific integrity

- Distinguish verified results from the literature, theoretical arguments with explicit assumptions, hypotheses, speculation and observations from lab runs. Verify consequential claims against primary sources and preserve their scope.
- Give specific reasons for assessments of unconventional mechanisms. Distinguish conditional impossibility, empirical failure in tested conditions, practical infeasibility, uncertainty, unfamiliarity and assistance limitations.
- Identify, justify and obtain researcher agreement on changes to hypotheses, objectives, training mechanisms, dataset construction, baselines, configurations, evaluation criteria or recorded interpretations when they affect scientific meaning. Record consequential changes and their timing.
- Preserve negative results, failed replications, surprises and limitations. Invite independent criticism of consequential designs and findings. Match conclusions to the evidence and conditions tested.

Use the [journal template](06_RESEARCH_JOURNAL.md#investigation-record-template) for meaningful investigations. Keep documentation proportional to the claim and use fuller records for substantial work. A replication, informative negative result, unexpected observation, new connection, improved mechanism, original hypothesis or independent explanation can all be valuable outcomes.
