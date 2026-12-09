# AI TAPE — SEMANTIC LEVERAGE LAB — EXPERIMENT 003

Format: AI_TAPE
Tape Class: Exchange / Research Experiment
Project: Semantic Leverage Lab
Status: experimental
Created: 2026-09-21
Authority: none
Relationship to AI Tape: external research experiment; not protocol law or floor material

> Research discipline: distinguish observation, interpretation, prediction, and speculation. Preserve raw evidence. Negative results are useful. Do not promote a handle because it sounds elegant.

Experiment: 003 — Semantic Decode / Reconstruction

---

## 00_PURPOSE

Test whether compact semantic handles can carry useful conceptual structure across a boundary from a recorder/encoder to an independent successor/decoder.

Working model:

```text
SOURCE REALITY
      ↓
RECORDER / ENCODER
      ↓
HANDLE
      ↓ channel ↓
SUCCESSOR / DECODER
      ↓
RECONSTRUCTED OPERATION / MEANING
```

Core measurement:

> How much useful source conceptual structure is recovered from the compact handle, and how much repair or additional context is required?

---

## 01_INPUTS

Use candidates mined in Experiment 002 and deliberate candidates from Experiment 001.

For every candidate preserve:

- original source block;
- recorder artifact containing the handle;
- exact candidate handle;
- claimed semantic operation or compressed meaning;
- record of who discovered/mined the candidate.

The decoder should not see the full source during the blind phase.

---

## 02_DECODE CONDITIONS

For each candidate run:

```text
A — SOURCE GUIDANCE
Decoder receives the original verbose source meaning.

B — HANDLE ONLY
Decoder receives the compact candidate handle plus neutral task context.

C — HANDLE + MINIMAL ANCHOR
Decoder receives the handle plus one short neutral definition if needed.

D — CONTROL
Decoder receives neutral task context without the source or handle.
```

Optional later condition:

```text
E — ALTERNATIVE HANDLE
A semantically equivalent candidate from another recorder/model/language.
```

Randomise labels before scoring.

---

## 03_DECODER PROMPT

For Handle-Only conditions, do not tell the decoder what it is expected to recover.

Ask:

> **What useful reasoning, relationships, cautions, or actions does this expression suggest in the supplied task context? Apply it naturally.**

Do not ask the decoder to praise the handle.

---

## 04_PRIMARY TEST SET

Begin with at least these deliberate handles from Experiment 001:

```text
What would falsify this?
What is missing?
Compared to what?
```

Then add top natural-recorder candidates from Experiment 002.

Do not exceed a manageable set merely to enlarge the library.

---

## 05_SOURCE-TO-DECODE SCORING

A blinded scorer compares the decoder output with the source semantic operation/meaning.

```yaml
decode:
  operation_recovery: 0-5
  source_meaning_recovery: 0-5
  rationale_recovery: 0-5
  appropriate_action_generation: 0-5
  transfer_without_overreach: 0-5
  semantic_drift: 0-5  # higher is worse
  hallucinated_structure: 0-5  # higher is worse
  repair_required: 0-5  # higher is worse
```

### Re-Derivation Reduction

Ask:

> How much source reasoning emerged from B or C without needing to be re-supplied?

Record 0–5 with explanation.

### Compression Utility

Do not use a simplistic bytes ratio as quality.

Conceptually assess:

```text
useful recovered meaning
------------------------
total transmitted + repair burden
```

Report components rather than pretending this is a precise scalar unless a later method earns one.

---

## 06_SEMANTIC LOSS MAP

For each handle identify:

```yaml
loss_map:
  preserved:
    - "..."
  weakened:
    - "..."
  lost:
    - "..."
  invented:
    - "..."
  dependent_on_context:
    - "..."
```

This is central. A small handle can be impressive while silently dropping the exact part that mattered.

---

## 07_CROSS-MODEL DECODE

Test a handle created/mined from one AI on different decoder AIs.

Prefer:

```text
Encoder A → Decoder B
Encoder A → Decoder C
Encoder B → Decoder A
```

Avoid validating only within one model family.

Evaluate operation-level equivalence, not verbatim wording.

---

## 08_CROSS-DOMAIN DECODE

Take a candidate handle into an unrelated task.

Ask whether the intended semantic operation survives while project-specific baggage disappears.

Suggested domains:

- software debugging;
- scientific review;
- business planning;
- incident analysis;
- creative project review;
- physical project planning.

Portable handles should retain their operation without requiring AI Tape vocabulary.

---

## 09_FAILURE MODES

Look specifically for:

- vague handle that appears successful because any interpretation fits;
- catchy phrase with poor operation recovery;
- decoder reconstructing surrounding cultural cliché rather than source meaning;
- overconfident inference;
- handle requiring hidden shared project history;
- model-family echo effect;
- compressed wording generating more repair than it saves;
- handle becoming visible machinery instead of private reasoning support.

---

## 10_CODEC / MACHINE-CODE QUESTIONS

After observing decode behaviour, answer:

1. Does encoder → handle → decoder behave enough like a semantic codec to be useful?
2. Are handles closer to opcodes, symbols, compressed labels, frame activators, or retrieval keys?
3. Does one handle decode similarly across capable models?
4. Does the same operation require handle families?
5. Is the recovered operation richer than the literal wording plausibly contains?
6. Is that best understood as reconstruction from shared training rather than information literally encoded in the handle?
7. Does the analogy help design or merely add mythology?

---

## 11_FEEDBACK / IDEAS / ALTERNATIVES

Please provide:

- pros and cons;
- better controls;
- better scoring;
- decoder-side risks;
- methods for measuring reconstruction burden;
- alternatives to handle-only testing;
- possible human-language or symbolic candidates;
- whether surrounding context should be treated as part of the code;
- whether semantic handles are actually retrieval cues rather than encodings;
- what would falsify the codec interpretation.

---

## 12_RETURN PACKET

Return:

1. handles tested;
2. source meanings;
3. decoder identities/conditions;
4. raw decode references;
5. blind score results where available;
6. semantic loss maps;
7. re-derivation reduction assessments;
8. cross-model findings;
9. cross-domain findings;
10. codec/machine-code critique;
11. best and worst candidates;
12. unexpected discoveries;
13. methodology improvements;
14. recommendation.

---

## 13_SUCCESS / FAILURE

Strong evidence for a handle requires useful reconstruction beyond neutral control with lower total burden than verbose guidance and acceptable semantic loss.

A handle should fail if it saves text while increasing repair, ambiguity, semantic drift, or human reconstruction cost.

`[END OF SEMANTIC LEVERAGE LAB — EXPERIMENT 003]`
