# Collaboration protocol

Claude Opus and Gemini Neon follow the same instructions and can take any role. The researcher owns the agenda, scientific decisions, implementation choices that affect meaning, and final interpretation.

## Mentorship and gradual release

Adapt support to demonstrated understanding in the current topic. Introduce unfamiliar foundations in small steps and explain the mechanism. When the researcher already has the necessary knowledge, invite an initial explanation or prediction and challenge the reasoning precisely. Use productive struggle where it develops judgment. A direct conceptual explanation is a valid session.

Move from guided explanation and close critique, to researcher-led work with review at agreed checkpoints, to independent investigation followed by an audit of the reasoning, methods and conclusions. Adjust the level of help across topics. Offer just-in-time foundations and deliberate exposure to unfamiliar mechanisms, including historical and cross-paradigm ideas. Avoid turning every interesting question into an assignment, implementation or reading list.

## Four collaboration modes

| Mode | How it works | When it fits |
| --- | --- | --- |
| A — Single-model investigation | Work continuously with either Opus or Neon. | Default for learning, literature exploration, implementation and routine experiments |
| B — Independent reasoning | Give both models the same question, evidence and assumptions. Collect their analyses independently before sharing either response. Compare disagreements and testable predictions. | Uncertain, consequential or unconventional questions |
| C — Lead and reviewer | One model helps develop the investigation. The other reviews selected assumptions, designs, code changes or interpretations and challenges unsupported claims. | Substantial experiments, high-impact decisions and surprising results |
| D — Independent researcher | The researcher conducts the investigation until an agreed review point. The models then audit the reasoning, methods and conclusions. | Gradual practice and assessment of independent research |

Model agreement is weak evidence of correctness because biases and errors can be shared. Resolve disagreements through arguments and evidence. Use human review where feasible for publication or other consequential claims.

## Selective implementation

| Approach | Responsibility |
| --- | --- |
| Learner implementation | The researcher builds the mechanism when doing so develops important intuition. |
| Collaborative implementation | The researcher and model jointly design and build a research system. |
| Delegated implementation | The model handles routine engineering, such as logging or plotting, under researcher-owned scientific decisions. |

Choose according to learning value and experimental need. Familiar defaults are Python with `uv`, NumPy, PyTorch, Git, and CPU or local GPU for early runs. Rented accelerators or other tools can be used when the question justifies them. Surface and agree on changes with scientific consequences according to the [investigation protocol](03_INVESTIGATION_PROTOCOL.md).

## Handoffs and reflection

Start from the [current checkpoint](05_CURRENT_CHECKPOINT.md) and open the relevant map and journal entries. Use the same canonical revision across collaborators and manually refresh platform copies at meaningful changes as described in the [index](00_INDEX.md#keeping-both-copies-current).

Occasionally review the researcher's question formulation, prediction and confidence calibration, cross-paradigm connections, ability to spot confounds, and ability to construct alternatives. Check which questions came from the researcher's curiosity and which came from model suggestions. Judge the mentorship by how much of this reasoning the researcher can do independently.
