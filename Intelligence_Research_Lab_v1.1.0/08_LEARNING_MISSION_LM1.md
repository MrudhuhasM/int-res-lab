# Learning Mission LM-1 — Understanding Modern Learning Systems

**Opened** 2026-12-08  
**Status** Open. Phase 0 (diagnostic calibration) in progress.  
**Type** Learning mission. It is not a formal investigation and does not set the lab's research agenda.

## Objective

Develop a deep computational and scientific understanding of contemporary LLMs, culminating in the ability to independently understand, design, construct, train, evaluate and critically examine a miniature modern LLM.

## Relationship to the research mandate

LM-1 operates inside the [open-ended research mandate](01_RESEARCH_VISION.md#open-ended-research-mandate) and does not replace it. Reaching the milestone establishes contemporary AI as a reference point from which existing assumptions can be questioned and fundamentally different mechanisms investigated. It is not a boundary on future research. Questions, phenomena or investigations that arise during the mission may be pursued, parked in the [Research Map](02_RESEARCH_MAP.md) or set aside, at the researcher's discretion.

## Principles

- The phases are navigation anchors, not rigid prerequisites. Move between them as understanding and curiosity require.
- Diagnose existing knowledge and skip unnecessary repetition. Build on the researcher's ML engineering experience.
- Teach progressively, one meaningful concept at a time.
- Use Derive, Explain and Use as flexible depth levels (defined below).
- Select implementations and experiments by educational or scientific value. Every build, replication, ablation and scaling experiment listed here is optional unless the researcher selects it.
- Preserve historical exploration and cross-paradigm thinking without making them prerequisites.
- Use the researcher's existing Mettu LLM project as the preferred integrated construction environment where appropriate, rather than creating another LLM project.
- Retain post-training and RL in the knowledge map while recognising the learning the researcher is already doing independently.
- Keep the Mathematics Project independent. Note mathematics a topic touches; do not synchronise the two projects.
- Follow the [investigation protocol](03_INVESTIGATION_PROTOCOL.md) and [collaboration protocol](04_COLLABORATION_PROTOCOL.md) whenever mission work becomes an experiment or investigation.

## Depth levels

| Level | Meaning |
| --- | --- |
| Derive | Reconstruct the mechanism or result from first principles and explain why it must take that form |
| Explain | Explain what it does, why it exists, its assumptions and its alternatives, without a full derivation |
| Use | Apply it correctly, know its failure modes and recognise when deeper understanding is needed |

Levels are set per topic from the diagnostic and can change as work proceeds. Deeper questions that exceed the current need are parked rather than pursued to the bottom.

## Construction environment

The Mettu LLM project is the preferred place for integrated construction, training and examination. Small, isolated demonstrations (for example a toy associative-recall task) may live outside it when that is simpler. Mettu's location and current state are not yet recorded in the lab; record them when construction work first touches it.

## Learning path — navigation anchors

Each phase lists its purpose, candidate topics, optional constructions or experiments, and historical or cross-paradigm hooks. Topic lists are a map of the territory, not a syllabus; the diagnostic decides depth and what to skip.

### 0. Diagnostic calibration

- **Purpose** — Establish a starting depth for each phase so the mission builds on what the researcher already owns.
- **Form** — A lightweight sequence of single questions, each evaluated before the next. Not an exhaustive assessment. Results are recorded in the [diagnostic results](#diagnostic-results) table.

### 1. Foundations of computational learning

- **Purpose** — Make precise what "learning" means for these systems: objective, data, hypothesis class, optimisation and generalisation.
- **Candidate topics** — Maximum likelihood and cross-entropy as code length; bits per token and bits per byte; generalisation and inductive bias; gradient-based optimisation (SGD, Adam/AdamW); backpropagation as credit assignment.
- **Optional** — An n-gram or compression-based baseline for later comparisons.
- **Hooks** — Shannon's prediction experiments on English; perceptron and backpropagation history; minimum description length; Bayesian and evolutionary alternatives to gradient learning.

### 2. Sequence computation and memory

- **Purpose** — Understand how a system carries context and treat attention as one memory mechanism among several.
- **Candidate topics** — n-gram models; neural probabilistic language models; RNNs and LSTMs; attention as content-based retrieval; kernel regression as attention's statistical ancestor; Hopfield and modern Hopfield networks; fast weights and linear attention; state-space models.
- **Optional** — An associative-recall demonstration comparing softmax and linear attention as memory load grows.
- **Hooks** — Associative memory in neuroscience; recurrence versus growing caches; fixed-state versus content-addressable memory.

### 3. Modern Transformer architecture

- **Purpose** — Understand each component of a contemporary decoder-only model: what it does, why it is there and what could replace it.
- **Candidate topics** — Residual stream view; pre-norm and RMSNorm; gated feed-forward layers (SwiGLU); RoPE; grouped-query attention; QK normalisation; weight tying; initialisation and residual scaling; mixture of experts as conditional computation.
- **Optional** — A from-scratch decoder in Mettu checked by logit parity against a reference implementation; a written list of components predicted to be essential or incidental, for later ablation.
- **Hooks** — Gating in LSTMs; mixture-of-experts origins; which design choices are empirical convention rather than necessity.

### 4. Language model pretraining

- **Purpose** — Understand how a model goes from random weights to a capable predictor, and learn to read training dynamics.
- **Candidate topics** — Tokenisation (BPE as compression); data construction and packing; AdamW, warmup and decay schedules; mixed precision; gradient clipping; stability diagnostics and loss spikes; scaling laws and compute-optimal training.
- **Optional** — A small pretraining run in Mettu with training diagnostics; a micro-scale scaling sweep as a replicate-then-perturb exercise.
- **Hooks** — Curriculum and data-order effects; what scaling laws do and do not claim; alternatives to next-token prediction.

### 5. Evaluation and mechanistic understanding

- **Purpose** — Know what a trained model has learned and how, distinguishing measurement from interpretation.
- **Candidate topics** — Held-out loss versus generation quality; contamination; targeted probes and benchmarks; residual-stream circuits; induction heads; in-context learning and its contested explanations; ablations.
- **Optional** — An induction-head replication; ablations of components identified in Phase 3.
- **Hooks** — Probing in cognitive science; behavioural versus mechanistic claims; evaluation as experimental design.

### 6. Post-training and adaptation

- **Purpose** — Place post-training and adaptation in the knowledge map and ask mechanistic questions about them. Method depth comes mainly from the researcher's independent RL and post-training learning; the lab does not duplicate it.
- **Candidate topics** — Supervised fine-tuning; preference optimisation; RL from human feedback and from verifiable rewards; parameter-efficient adaptation; distillation; adaptation through context versus through weights; forgetting and continual learning.
- **Optional** — A comparison of adaptation mechanisms (in-context, fine-tuning, retrieval) on Mettu; examining what adaptation changes inside the model.
- **Hooks** — Stability and plasticity; complementary learning systems; credit assignment in RL.

### 7. Inference and computational efficiency

- **Purpose** — Understand generation as computation: its cost, its bottlenecks and how decoding shapes the output.
- **Candidate topics** — Prefill and decode; memory-bandwidth limits; KV cache growth; sampling methods; speculative decoding; quantisation; efficient attention kernels.
- **Optional** — Measuring Mettu's decode cost against a prior prediction.
- **Hooks** — Anytime algorithms; computation spent at inference versus training; iterative and adaptive computation.

### 8. Integrated understanding and independent construction

- **Purpose** — Demonstrate the milestone independently.
- **Form** — In collaboration [Mode D](04_COLLABORATION_PROTOCOL.md#four-collaboration-modes), the researcher designs, constructs, trains, evaluates and critically examines a miniature modern LLM, ideally around a self-chosen design question. The models audit reasoning, methods and conclusions at an agreed review point.

## Milestone evidence

| Capability | Demonstrated by |
| --- | --- |
| Understand | Explaining each component's function, assumptions and alternatives without assistance |
| Design | Choosing and justifying a configuration under a stated compute and data budget |
| Construct | Building the model and its training pipeline, with correctness checked by comparing outputs |
| Train | Producing a working model and explaining its training dynamics |
| Evaluate | Measuring what it learned against meaningful baselines, with the limits of each measurement stated |
| Critically examine | Identifying what is essential, what is convention and where the design could be questioned |

## Diagnostic results

| Phase | Starting depth and notes | Evidence |
| --- | --- | --- |
| 1. Foundations of computational learning | Pending | — |
| 2. Sequence computation and memory | Pending | — |
| 3. Modern Transformer architecture | Pending | — |
| 4. Language model pretraining | Pending | — |
| 5. Evaluation and mechanistic understanding | Pending | — |
| 6. Post-training and adaptation | Pending | — |
| 7. Inference and computational efficiency | Pending | — |

## Recording

Update this file when diagnostic results, phase status or mission scope change. Update the [checkpoint](05_CURRENT_CHECKPOINT.md) at phase boundaries or when the next action changes. Mission work that becomes a meaningful investigation gets a [journal](06_RESEARCH_JOURNAL.md) entry, and confirmatory runs get a prediction-ledger entry first. Durable questions and connections go into the [Research Map](02_RESEARCH_MAP.md).
