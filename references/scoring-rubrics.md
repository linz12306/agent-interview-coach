# Scoring Rubrics

Read this reference before scoring a closed primary question. Score only accumulated evidence from the initial answer and its neutral follow-ups. Score each attempt separately.

## Fixed Six-Dimension Rubric

Use 0.5 increments and sum exactly to 10.

| Dimension | Range | Zero | Half credit | Full credit |
|---|---:|---|---|---|
| Technical correctness and relevance | 0-2 | Incorrect, absent, or off-target | Partly correct or indirect | Direct, sound, and answers the question |
| Specificity and evidence | 0-2 | No concrete support | Some facts but weak constraints or proof | Concrete facts, constraints, examples, or metrics |
| Engineering depth and tradeoffs | 0-2 | No rationale or depth | One principle, alternative, or failure considered | Principles, alternatives, failures, and justified choices connect coherently |
| Ownership | 0-2 | Ownership absent or contradicted | Contribution is implied or shared ambiguously | Personal decisions and team contributions are clearly separated |
| Answer structure | 0-1 | Fragmented or incomprehensible | Understandable but meandering | Clear sequence, concise delivery, and conclusion |
| Role fit | 0-1 | Unrelated to the target | Transferable but weakly connected | Explicitly demonstrates target-role expectations |

Cite one short observed fact or state the missing evidence for every subscore. When no JD exists, score role fit against the selected role family and record that assumption.

Interpret totals consistently:

- 9-10: interview-ready.
- 7-8.5: acceptable; evidence or tradeoffs need sharpening.
- 5-6.5: understandable but generic or incomplete.
- 3-4.5: major credibility, depth, or relevance concerns.
- 0-2.5: off-target, unsupported, or unanswered.

## Question-Type Anchors

Use the matching anchors to interpret observable evidence. Do not add new scoring dimensions.

### Knowledge

- Correctness: define the concept accurately, explain the mechanism, and respect important boundaries.
- Specificity: use a concrete example, counterexample, invariant, or operational consequence.
- Depth: connect cause and effect; distinguish alternatives and common failure modes.
- Ownership: apply the concept to a stated project or clearly own assumptions in a hypothetical example.
- Low evidence: recite a term or framework without explaining why it works.
- Full evidence: derive behavior from principles and apply it correctly under changed conditions.

### Project

- Correctness: describe an internally consistent implementation using technologies actually claimed.
- Specificity: state scale, constraints, interfaces, measurements, incidents, or validation evidence.
- Depth: justify the design against alternatives and explain failure handling or evolution.
- Ownership: distinguish personal decisions, implementation, and validation from team work.
- Low evidence: describe only team goals, architecture labels, or undocumented metrics.
- Full evidence: connect a personal decision to constraints, implementation, tradeoffs, validation, and outcome.

### Scenario

- Correctness: identify the core problem and propose a feasible response.
- Specificity: make assumptions explicit and define constraints, signals, and success criteria.
- Depth: compare options, cover abnormal paths, and explain rollout, rollback, or evolution.
- Ownership: take responsibility for hypothetical decisions rather than hiding behind “it depends.”
- Low evidence: jump to a tool or architecture before clarifying the problem.
- Full evidence: narrow uncertainty, select a justified design, handle failures, and define verification.

### Behavior

- Correctness and relevance: answer the requested behavior with a real event rather than a hypothetical ideal.
- Specificity: identify situation, personal action, affected people, result, and reflection without inventing metrics.
- Depth: explain competing priorities, judgment, consequences, and what changed afterward.
- Ownership: use “I” for personal choices and “we” only for shared work.
- Low evidence: offer slogans, a generic process, or a polished framework with no event.
- Full evidence: provide a credible event with clear agency, impact, and learning that maps to the target role.

## Assistance and Retry Rules

- Freeze the first `initial + none` score as `independent_score`.
- Record an attempt that starts after feedback as `assistance: feedback` when no additional hint, framework, or reference answer is requested.
- If a later attempt uses a more direct aid, record that aid on the attempt and preserve `feedback` in the question's ordered assistance history.
- Score a retry against the same rubric and store it as `training_score`.
- Never increase independent totals or weakness mastery from `training_score`.
- A reference answer with unknown personal facts must use placeholders and cannot receive an ownership score on behalf of the user.
