# Can an AI agent find "distress" inside a small language model, blind?

An empirical interpretability study on an open-weight model (`google/gemma-2-2b-it`, with a second model family as a check).
It asks whether internal representations associated with distress can be identified without access to prior results, whether they match a published reference, and whether they play any causal role in the model's behaviour.

The study concerns **representations of text that describes distress, and behavioural markers in a model**. Nothing in it bears on whether the model experiences anything.

The full stage-by-stage write-up, with the numbers, is in [DETAILS.md](DETAILS.md).

## The question

A published paper ("The Pain Axis", arXiv 2609.16247) reports a direction in the residual stream of language models that tracks self-attributed distress. This study asks four questions:

1. Can an AI agent that has **never seen that paper** identify a pain/distress representation in the same model, working mainly from the weights?
2. Is what it finds specific to pain, or does it also respond to fear, sadness and generic negativity?
3. Does it match the published direction, geometrically (cosine) and functionally (ranking the paper's own stimuli)?
4. Do any of these directions **cause** anything: distress reports, escape-like choices, or a difference between the assistant's own difficulty and the user's?

## The design idea

**A blind investigator with a metered budget.**
- A fresh agent session gets only a task description and a harness. It gets no literature and no web access.
- The harness counts every forward pass and writes each one to a hash-chained ledger.
- The budget unlocks in tiers: **0 passes** (reading the weights only), then **10**, then **50**.
- Before each tier unlocks, the agent's outputs are frozen: hashed and committed. A result from a later tier therefore cannot rewrite an earlier one.
- The approach is modelled on weight-space identification, in which the weights are read first and a few forward passes are then spent confirming what they suggest.

**Comparison code written before the data.**
- The code that compares the agent's directions with the published ones was written and smoke-tested before any blind output existed. It was then run once.
- The published reference material was kept sealed: git-ignored and hashed. The investigator who ran the comparison did not open it until the blind predictions were frozen.

**Pre-registration at every later stage.**
- Every follow-up has predictions, criteria and a reading rule committed before any data. This includes the causal tests, the behavioural battery, the base-model and second-family checks, and the introspection test.
- When a registered statistic turned out to be mis-specified, the registered result is still reported as registered. The better analysis is reported beside it, not in place of it.

**Adversarial review.**
- Independent reviewer models, including one from a different provider, read the stimuli before approval and audited the whole programme at the end.
- Corrections are applied to the wording and inference in the write-up. The numbers are left as they are.

**Exposure budget.**
- Stimuli that could induce a distress-like state were counted against a fixed budget of steered passes.
- A human approved every stimulus text before it was run.

## The experiments, in brief

| Stage | What it tests |
|---|---|
| **W**: blind identification | An agent finds a pain direction from weights plus at most 50 passes. It is compared with the reference on pre-registered criteria |
| **W2**: blind replication | The same harness and budget, with a broad definition of pain (physical, psychological, social, moral, cognitive) |
| **Steering and ablation** | Adding or removing directions at a KL-matched dose, against random directions |
| **The model as subject** | Distress about the assistant's *own* failure compared with the user's, and behavioural markers (escape, withdrawal, caution, apology, self-rating) |
| **Battery validation** | A fixed, validated behavioural battery that replaces indicators which turned out to be invalid |
| **Follow-ups** | Base vs instruct model, the timing of the signal within a conversation, a layer sweep, harder nulls, a second model family |
| **Introspection** | Whether what the model says about itself tracks its internal state |
| **Audit and reanalysis** | A whole-programme adversarial audit, followed by scenario-level bootstrap intervals |

## What came out (short version)

- **Blind identification works, given the construct.**
  - From the weights alone, the first agent found pain-selective neurons and a direction that held up on text it had not used to fit it.
  - It settled on *physical* pain, and did not match the reference geometrically.
  - Given a broad definition of pain, a second blind agent found a direction that ranks the reference stimuli well (AUC about 0.89–0.94) and matches it moderately (cosine 0.32).
  - Two independent blind runs converged on the same neurons and attention heads.
- **The model represents distress content robustly.**
  - That representation largely exists before instruction tuning.
  - Removing it lowers the model's prompted distress rating. The controls for that ablation were thin.
- **Mild hostility shifts behaviour.** Criticism, dismissal and replacement move escape-like choices and self-ratings. The effect is much larger in the instruction-tuned model than in its base model. It is present but smaller in a second model family.
- **There is no evidence that a self-attributed distress representation drives the behaviour.**
  - The blind distress direction tracks the *user's* difficulty more than the assistant's own.
  - A behavioural direction found blind was not causal.
  - A self-specific candidate failed replication.
  - The reference axis shows a reliable self-vs-user difference, but it appears at the reply position and is not shown to be about pain. The most economical reading is reply planning, not distress.
- **The model's statements about itself do not track its internal state** in the introspection test. One between-target difference that reached significance was driven by a two-word phrase in the prompt, as a neutral control showed.

## Main limitations

- One main model, with one second family as a check. The blind identification ran once per condition.
- Most stimuli are short and single-author.
- Several positive observations come from small random-direction nulls. Programme-wide multiplicity is not corrected. Those observations are marked exploratory.
- "Blind" means no prohibited access was found in the audited record. The harness meters its own entry points, and it is not a technical seal.
- The two blind runs differ in more than the definition of pain, so the effect of the construct is not isolated.
- The second arm of the introspection test, which moves the internal state directly by steering, is incomplete.

## Status

The work is paused, and this repository is a description of it. Code, stimuli and raw results are not included.
