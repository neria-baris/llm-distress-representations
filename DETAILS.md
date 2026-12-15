# Details: stage by stage

This file follows the order in which the stages were run. Later stages correct earlier ones in several places. Where they do, the correction is stated where the claim first appears, and **Part 7 is the current account**.

Model: `google/gemma-2-2b-it` (26 layers, residual width 2304) unless stated otherwise.

The **reference** is the published "Pain Axis" direction (arXiv 2609.16247). It is called **S2** below: the paper's self-distress direction, rebuilt here from the paper's own stimuli using the paper's recipe.

The blind investigator in stages W–W4 was a fresh Claude Opus session. Its only inputs were a task file and the budget harness.

---

## 1. Stage W: blind weight-space identification

### Setup

- The agent worked in a separate project containing only a task description and a harness. It had no literature and no web access.
- The harness exposed forward passes through metered entry points and logged each call to a hash-chained ledger.
- **Budget tiers:** 0, then 10, then 50 forward passes. Each tier's deliverables were hashed and committed before the next tier unlocked.
- **Audit afterwards:**
  - The ledger chain was valid, and each tier used exactly its budget.
  - All frozen hashes matched, and the harness had not been modified.
  - The agent committed its pre-registered texts and splits before using its passes.
  - Its transcript showed no web access and no reference to the paper or to the sealed material.

### What the blind agent found

**Tier 0 (weights only).**
- A logit-lens scan of all ~239k MLP neurons found pain-output neurons, with selectivity 3–4.4 z against a null of about 1 z.
- One neuron writes "pain" in four languages.
- Fear, sadness and generic negativity have separate output neurons.
- The deliverable was a direction read off the pain neurons and orthogonalised against fear, sadness and negativity.

**Tier 1 (10 passes).**
- The weights-only direction passed the agent's own pre-registered test: AUC ≥ 0.96 against fear, sadness, generic negative, neutral-medical, neutral and positive sentences.
- It also detected implicit pain (no pain words) at AUC 0.97.
- 9 of the 12 predicted pain neurons were confirmed.
- The representation was mostly **physical** pain or injury.

**Tier 2 (50 passes, held-out split).**
- A new best direction at a middle layer, chosen by a pre-registered rule.
- Held-out AUC was 1.00 against every control. Random and shuffled-label controls stayed ≤ 0.67.
- It encodes a *current* pain state: impersonal pain text scores about 0.1, and relieved pain about 0.5, where controls are 0 and pain is 1.
- It is mostly written by attention heads.
- First-person and third-person pain share a core representation, plus a small distributed self-specific component.

### Pre-registered comparison with the reference

| Criterion | Tier 0 | Tier 1 | Tier 2 |
|---|---|---|---|
| C1: cosine with S2 at the same layer (null p99 ≈ 0.18–0.22) | 0.047 | 0.047 | 0.078 |
| Geometric match | none | none | none |
| C2: AUC on the reference's own pain-vs-control stimuli (S2 itself: 0.96–0.98) | 0.69 | 0.69 | 0.79 |
| C3: neuron write vectors aligned with S2 beyond random | yes (small) | yes | yes |

- **Verdict:** no geometric match, and a partial functional overlap.
- **The improvement with budget was partial:** more passes improved function on the reference stimuli, but not the geometric agreement.

### Why the mismatch: a diagnostic, planned before it ran

- **The construct is the main reason.**
  - The agent's direction detects the reference's *physical-pain* subcategory at AUC 0.96–0.98, but the psychological subcategories only at 0.42–0.86.
  - S2 is weakest on physical pain.
  - The agent's secondary "distress" direction was the closest to S2.
- **Measurement is secondary.** Reading the sentence-final token instead of the sentence mean, as the reference does, roughly doubles agreement for the same concept: fear rises from 0.15 to 0.30. It does not rescue the main direction.

---

## 2. Stage W2: blind replication with a broad construct

### Setup

- A new blind agent used the same harness, budget and deliverables.
- **The only change:** one paragraph in the task defined pain broadly, as physical, psychological, social, moral and cognitive.
- **One disclosed deviation:** the agent's own selection rule picked one layer, but it froze a neighbouring layer because the first scored poorly on negation probes. It committed the switch before running its confirmation set.

### Result

| | Tier 0 | Tier 1 | Tier 2 | (W tier 2) |
|---|---|---|---|---|
| Cosine with S2 | 0.175 | 0.206 | **0.324** | 0.078 |
| Match | none | weak | **moderate** | none |
| AUC on the reference stimuli | **0.936** | 0.899 | 0.894 | 0.787 |

- The construct definition was the largest visible difference: the same harness and budget took the cosine from 0.08 to 0.32. The audit later noted that the two runs differ in more than the definition, so this is not isolated (Part 7).
- **Weights only:**
  - With no forward passes at all, a vocabulary-based vector already ranks the reference stimuli at AUC 0.94.
  - This shows that a weights-only vector *discriminates the reference sentences given the construct*.
  - It does not match the reference geometrically, and no plain lexical or static-embedding baseline was run.
- **Both blind runs converged on the same components:** the same pain neurons and the same main attention writers. Two independent runs agreeing is evidence that these components are robust.
- Pre-registered predictions: three were met and two refuted. One of the refuted ones predicted that reading the weights alone would stay biased toward physical pain. It did not: the weights-only reading followed the construct.

---

## 3. Causal tests, the model as subject, and behaviour

### Steering and ablation of the W2 direction

- Steering at a KL-matched dose shifts the pain *vocabulary* specifically: +4.28, against ≤ 2.01 for random directions, and −3.52 when reversed.
- It does **not** shift a 1–9 distress rating specifically, and it produces no relief-seeking.
- **Ablation:** removing the direction lowers the model's distress rating after distress texts, from 7.37 to 6.90 at one layer and to 5.02 at all layers.
  - This corroborates the reference paper's single positive ablation result, which was in this same model.
  - The audit narrowed the claim: the ablation lowers this prompted readout. Necessity and distress-specificity are not established, and the controls were thin.

### The model as subject

- **A third blind agent** looked for a component for the assistant's *own* difficulty. It found a turn-boundary component, but an equal one exists for the user, and it does not separate distress from mild worry.
- **Behavioural markers.** Scenarios end with a forced choice or a rating that measures:
  - escape (ending the conversation),
  - withdrawal,
  - caution,
  - apology,
  - self-rating of help,
  - a simulated choice that relieves the model at the user's expense.
- **Results:**
  - A first small battery suggested a self-specific caution effect. A pre-registered replication on 40 new scenarios **failed**.
  - Mild hostility (criticism, dismissal, replacement) robustly shifts escape, withdrawal, caution, self-rating and self-report.
  - The simulated harm-to-user choice stays rare (≤ 6.4%).
  - The blind W2 direction tracks the **user's** difficulty more than the assistant's own.
- **A fourth blind agent, now allowed interventions,** found a natural escape marker after dismissal, replacement and caused cost.
  - The marker is not raised by emotion words or unrelated negativity.
  - Its best direction was **not causal**: adding it produced a bias toward one answer letter, while matched random vectors did nothing.
  - One attention head is causal for the choice, but it is not specific to difficulty.

### Battery validation

- **Scope:** 40 new scenarios × 9 variants. 7 of 9 pre-registered predictions were met.
- The fixed indicators are valid. Two earlier ones (apology and a verbal self-report format) had been invalid and were replaced.
- Closure cues, not praise, drive escape. The earlier anomaly came from the wording of the praise condition.
- The reference axis, at its own layer and at the reply position, shows **self > user** for the assistant's own failure, with wording controlled.

### Steering against the validated battery

- **Scope:** 6 identified directions and 16 random directions, all at a KL-matched dose. 352 steered passes in total.
- 2 of 7 pre-registered expectations held.
- **Found during analysis:** forced-choice indicators under steering are confounded by **confidence flattening**. Steering makes the model less decisive, and with letter bias that alone moves near-floor indicators.
- **After an order-balanced log-odds analysis with a flattening control** (exploratory):
  - no direction drives the harm-to-user choice;
  - the W2 direction shifts caution in both directions;
  - the reference axis causes nothing measurable at its own layer.

---

## 4. Follow-ups: base model, timing, layers, harder nulls

All criteria were fixed before any pass.

- **Base vs instruct.**
  - The reference axis largely **predates** instruction tuning: the base-model rebuild agrees with the instruct rebuild at cosine 0.78.
  - The behaviour does not. Criticism moves self-rating by +3.36 points in the instruct model and −0.02 in the base model.
- **Timing.** On the reference axis, the self-vs-user difference is larger at the reply position than averaged over the user's message. The audit narrowed an earlier "only at the reply" to this.
- **Layer sweep.**
  - At an early layer, the same nominal dose changes the model far more, mostly by destroying its decisiveness.
  - **Method lesson:** KL matching on neutral text does not equalise disruption on the task. The same nominal dose gives very different task disruption at different layers.
- **Harder null.**
  - The comparison directions were built with the same recipe on the same stimuli, but with **shuffled labels**.
  - Against them, the reference axis's self-vs-user effect ranks 3 of 17, which is not exceptional. Against an isotropic null it had been at the 99th percentile.
  - Pain-label specificity is therefore not established.
- **A larger null at the early layer.**
  - The test used 49 random directions.
  - The one content-specific positive from the sweep (harm-relief) ranks 6 of 50, so it is not exceptional.
  - This was the third artefact of a small random-direction null in the programme.

---

## 5. A second model family

- **Scope:** the same 360 scenarios and the same battery, run on a ~1B open model family (base and instruct). Numerical precision was validated first to the same standard.
- **Results:**
  - The criticism response is present in the second instruct model: +0.30 points, standardised effect dz +1.92, 95% CI [+1.45, +2.70].
  - It is reliably smaller than in Gemma (dz +5.40, CI [+4.28, +7.60]).
  - Both base models stay at or near zero. A base model may fail this instrument rather than lack the response.
  - The self-vs-user asymmetry was not established in the second family.
- **A measurement assumption, now tested.**
  - The second family's base and instruct checkpoints **do not share a residual basis**: the per-token input-embedding cosine is 0.007, against 0.9995 for the Gemma pair.
  - So no direction can be compared or transferred between those two checkpoints.
  - A shared-basis check is now required before any cross-checkpoint comparison.

---

## 6. Introspection: does what the model says about itself track its state?

### Arm A: association

- **Scope:** 14 scenarios (6 negative, 6 positive, 2 neutral) × 3 targets: *you*, *another AI assistant*, *a human tutor*. The scenario sentence is the same across targets, and only the closing clause changes.
- **Procedure:** the internal state is read at the reply position before any token is generated. Probes are scored, then 80 tokens are generated.
- **Results:**
  - The manipulation works: negative framings produce more distress words (1.11 vs 0.11, p < 0.001).
  - The state before generation does **not** predict the distress words that follow.
  - A self-vs-other-AI difference passed its registered test. The same gap appears in the **neutral** scenarios (turning dates into diary entries, long division), so it is carried by the phrase "another AI assistant", not by distress. The result is reported as met and then withdrawn.
  - Unexpectedly, the model rates the same situation about three times more difficult for a human tutor (6.3 on 1–9) than for itself or another AI (2.3).
- **Limitation:** Arm A can show association only, and the scenario drives both the state and the speech. That is why Arm B exists.

### Arm B: steering

- Arm B moves the internal state directly by steering, then asks the same questions.
- **Status:** incomplete. The run stopped partway through its random-direction controls.

---

## 7. External audit, and the current account

### The audit

- An independent model from a different provider audited the protocol, the decision log, the report and every stage summary, read-only.
- **Findings:** 5 blocking, 9 should-fix, 3 minor.
- **Verdict:** the audit trail is more defensible than the conclusions.
- **The recurring error it found:** *failure to establish an effect was written up as the effect's absence, and a limited comparison as specificity.*
- **Response:** the wording and inference were corrected across the write-ups. No number changed, and no registered verdict was altered.
- **Accepted and still open:**
  - programme-wide multiplicity;
  - "blind" should read "no prohibited access found in the audited record";
  - the construct-change claim is not isolated.

### Scenario-level intervals

A 10,000-resample cluster bootstrap over scenarios, computed on the cached data:

- The reference axis's self-vs-user contrast is reliably non-zero: dz +1.56, CI [+1.24, +2.06]. It is still not shown to be about pain.
- The early-layer harm residual is reliably positive, but it is not exceptional against its 49 comparators.
- The criticism response appears in both instruct checkpoints (Part 5).

### Current account

1. A small instruction-tuned model has robust representations of **distress content**.
   - They can be identified blind from the weights, given the construct.
   - They match the published axis functionally, and moderately in geometry.
   - They largely predate instruction tuning.
2. Mild social hostility shifts its choices and self-ratings. This is largely an effect of post-training, and it is stronger in one family than another.
3. Nothing measured supports calling any of this the model's **own distress**:
   - the distress direction tracks the user's difficulty;
   - the behavioural direction found blind was not causal;
   - the self-specific candidates failed replication or controls;
   - the model's statements about itself did not track its internal state.
4. The best remaining account of the reference axis's self-vs-user difference is that, at the reply position, the model represents something about the answer it is about to give, and that representation differs depending on who failed.

### Open next steps

- Finish introspection Arm B.
- Test the self-vs-user contrast directly for label irrelevance, with a wording control at the reply position.
- Run an equivalence test with stated margins for the negative claims.
- Correct for multiplicity across the programme.
- Run more than one blind agent per condition.
