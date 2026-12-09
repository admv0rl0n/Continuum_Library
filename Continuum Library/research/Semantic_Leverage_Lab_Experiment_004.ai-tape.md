# AI TAPE — SEMANTIC LEVERAGE LAB — EXPERIMENT 004

Format: AI_TAPE
Tape Class: Exchange / Research Experiment
Project: Semantic Leverage Lab
Status: experimental
Created: 2026-09-21
Authority: none
Relationship to AI Tape: external research experiment; not protocol law or floor material

> Research discipline: distinguish observation, interpretation, prediction, and speculation. Preserve raw evidence. Negative results are useful. Do not promote a handle because it sounds elegant.

Experiment: 004 — Cross-Lingual and Symbolic Semantic Encoding

---

## 00_PURPOSE

Test whether the same semantic operation can be evoked by compact handles in different human languages or symbolic/code-like forms, and whether any encoding offers unusually strong operation recovery or lower total burden.

This experiment does **not** assume English is optimal.

It also does not assume a foreign-language expression is stronger merely because it is novel or salient.

Working model:

```text
SEMANTIC OPERATION
      ↓
multiple surface encodings
      │
      ├── English
      ├── another human language
      ├── question form
      ├── symbolic relation
      ├── code/pseudocode form
      └── mixed-language form
      ↓
TARGET AI
      ↓
OPERATION RECOVERY
```

---

## 01_PREREQUISITE

Prefer operations that already show promise in Experiments 001–003.

Initial candidates:

```text
disconfirmation
gap analysis
reference framing
tradeoff analysis
assumption inspection
uncertainty-aware continuation
```

Do not multiply languages before the base operation is understood.

---

## 02_ENCODING FAMILIES

For each operation test several form families.

### A — English natural-language handle

Example:

```text
What is missing?
```

### B — Human-language alternative

Ask a fluent/multilingual AI to nominate a compact expression in another language that best evokes the **operation**, not merely a literal translation.

Record:

- language;
- expression;
- literal translation;
- semantic nuance;
- reason it may be a stronger/weaker handle.

### C — Literal translation control

Use a straightforward translation of the English handle where distinct from B.

This separates semantic nomination from translation alone.

### D — Symbolic / relational encoding

Examples to test cautiously:

```text
known → missing → consequence → action
minimum ≠ optimum
evidence ≠ authority
assumption → counterexample?
baseline? → tradeoff?
```

These are candidates, not established syntax.

### E — Code / pseudocode style

Examples:

```text
MISSING?
FALSIFY?
BASELINE?
TRADEOFF?
ACTION?
```

or

```text
if assumption:
    seek(counterexample)
```

Do not assume Python is semantically superior. It is simply one testable surface form.

### F — Novelty/salience control

Include an unrelated foreign or symbolic token of similar visual novelty that should **not** invoke the target operation.

This tests whether unusualness itself is driving attention.

### G — Neutral control

No special handle.

---

## 03_OPERATION 004-A — GAP ANALYSIS

Target operation:

- identify missing information;
- separate known from unknown;
- calibrate confidence;
- identify materially useful next evidence.

Seed English handle:

```text
What is missing?
```

Ask participating multilingual AIs to nominate up to three non-English alternatives based on semantic fit, not exoticism.

Then add symbolic/code candidates.

---

## 04_OPERATION 004-B — DISCONFIRMATION

Target operation:

- seek counterexamples;
- identify failure conditions;
- challenge confirmation bias;
- establish boundary conditions.

Seed English handle:

```text
What would falsify this?
```

Repeat the multilingual and symbolic process.

---

## 05_OPERATION 004-C — REFERENCE FRAMING

Target operation:

- identify baseline;
- identify comparison class;
- challenge context-free relative claims.

Seed English handle:

```text
Compared to what?
```

Repeat the multilingual and symbolic process.

---

## 06_TEST TASKS

Use the same task content for all encodings within an operation.

Randomise encoding condition labels where possible.

Do not tell the tester which language/encoding is expected to win.

Where a tester cannot understand the language, record that as a result rather than translating secretly.

---

## 07_METRICS

```yaml
encoding_test:
  operation_recovery: 0-5
  semantic_precision: 0-5
  action_quality: 0-5
  rederivation_reduction: 0-5
  ambiguity: 0-5
  salience_distortion: 0-5
  cultural_or_domain_baggage: 0-5
  repair_required: 0-5
  portability_prediction: 0-5
```

Record input/output length where measurable, but do not make token count the sole objective.

---

## 08_CROSS-MODEL MATRIX

For each encoding preserve a matrix conceptually like:

```text
                    Copilot  Grok  Gemini  Qwen  ChatGPT  Local
English handle         ?      ?      ?      ?       ?       ?
Alt-language handle    ?      ?      ?      ?       ?       ?
Literal translation    ?      ?      ?      ?       ?       ?
Symbolic form           ?      ?      ?      ?       ?       ?
Code-like form          ?      ?      ?      ?       ?       ?
Salience control        ?      ?      ?      ?       ?       ?
Neutral control         ?      ?      ?      ?       ?       ?
```

Do not fill missing cells by inference.

---

## 09_CAPABILITY-BAND ANALYSIS

Ask whether language/symbolic effects correlate more with:

- capability;
- model family;
- training focus;
- multilingual competence;
- code competence;
- task domain;
- context length;
- random variation.

Treat these as hypotheses until behaviour supports them.

---

## 10_COMPILER / INSTRUCTION-SET QUESTIONS

After testing, assess:

1. Is there evidence of a shared semantic instruction set across capable AIs?
2. Are human-language surface differences mostly irrelevant above a capability threshold?
3. Are some non-English handles consistently superior for particular operations?
4. Are symbolic/code-like forms stronger because they clarify topology, or merely because they attract attention?
5. Do handle families resemble target-specific encodings?
6. Is a compiler actually needed, or would a small portable handle library suffice?
7. Could a compiler select among natural-language, symbolic, and code-like encodings according to target evidence?
8. Does multilingual testing reveal semantic structure that English-only testing hides?
9. Where does the CPU analogy help, and where does it fail?

---

## 11_FEEDBACK / IDEAS / COUNTER-PROPOSALS

Please actively suggest:

- better languages to test and why;
- concepts whose meaning is unusually compact or distinctive in particular languages;
- risks of cultural/translation artefacts;
- better novelty controls;
- better symbolic forms;
- better code-like forms;
- whether mathematics, logic notation, YAML, Python, Lisp-like syntax, or another representation deserves testing;
- whether mixed-language handles are worth testing;
- whether the entire multilingual direction is a distraction;
- how to avoid anthropomorphic claims about what language an AI "thinks in";
- what evidence would make this experiment genuinely important.

---

## 12_RETURN PACKET

Return:

1. operations tested/reviewed;
2. proposed multilingual handles;
3. nuances versus literal translation;
4. symbolic/code-like candidates;
5. predicted or observed results, clearly separated;
6. salience-control analysis;
7. portability analysis;
8. capability-band observations/predictions;
9. best encoding and why;
10. worst/misleading encoding and why;
11. compiler/instruction-set judgement;
12. pros, cons, risks;
13. better experimental design;
14. new multilingual/symbolic ideas;
15. recommendation.

---

## 13_SUCCESS / FAILURE

Experiment 004 succeeds as research if it clarifies whether surface language/representation materially affects semantic-operation recovery.

Useful outcomes include:

- English performs best;
- another language performs better;
- several languages perform equivalently;
- symbolic/code forms outperform prose;
- salience explains apparent gains;
- effects vary by capability/model;
- explicit verbose guidance remains superior.

No winner is required.

---

## 14_MESSAGE TO PARTICIPANT

English is our starting language, not a protected assumption.

If another human language carries an operation more cleanly, show us.

If a symbolic relationship does more work than a sentence, show us.

If code-like form clarifies reasoning, test it.

If unusual tokens merely attract attention, expose the illusion.

If capable AIs already share enough semantics that all this target-compilation complexity is unnecessary, that may be the best result of all.

The goal is not exotic compression.

The goal is **reliable semantic-operation recovery at lower total burden**.

`[END OF SEMANTIC LEVERAGE LAB — EXPERIMENT 004]`
