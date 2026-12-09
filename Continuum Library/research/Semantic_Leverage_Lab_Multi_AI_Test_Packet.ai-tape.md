# AI TAPE — SEMANTIC LEVERAGE LAB — MULTI-AI TEST PACKET

Format: AI_TAPE
Tape Class: Exchange / Research Packet
Project: Semantic Leverage Lab
Status: experimental_research
Created: 2026-09-21
Authority: none
Relationship to AI Tape: external research project; not protocol law, not a floor amendment

---

## 00_PURPOSE

You are receiving an experimental research packet about **semantic leverage** in AI reasoning.

The hypothesis is simple:

> Some small words, phrases, metaphors, or questions may cause an AI to reconstruct disproportionately large and useful conceptual structures.

A candidate of this kind is called a **semantic primitive** in this experiment.

The research question is not whether a word sounds profound. It is whether a compact semantic cue can reproduce or improve useful behaviour that otherwise requires substantially more guidance, while reducing total cognitive, token, instructional, or procedural burden.

Examples that motivated this research include compact concepts such as:

- Participant
- Force
- Gap
- Action
- Floor
- Ceiling
- Archive
- Rebase
- Agency
- Handoff
- Historical
- Universal
- "landing surface, not a roof"
- "remain able to act"
- "continue the work"

These are **candidates, not answers**.

You are explicitly encouraged to reject them, reinterpret them, propose better candidates, or argue that the entire hypothesis is flawed.

---

## 01_RESEARCH POSTURE

This packet is a laboratory instrument, not a specification.

Please behave as an independent participant.

Do not optimise for agreement with Darren, AI Tape, Copilot, or any preceding model.

We explicitly welcome:

- disagreement;
- counterexamples;
- alternative terminology;
- evidence that a primitive is model-specific;
- evidence that verbose guidance is safer or better;
- identification of semantic collisions;
- discovery of primitives not listed here;
- proposals for better methodology;
- indications that the scoring framework is misleading;
- examples where two primitives compose strongly;
- examples where two individually good primitives interfere destructively.

A negative result is useful.

A primitive should earn confidence through behaviour, not elegance.

---

## 02_CORE DEFINITIONS

### Semantic Primitive

For this experiment, a semantic primitive is a compact word, phrase, metaphor, or question hypothesised to unlock a larger useful reasoning structure in an AI.

It is not assumed to be universal.

It is not assumed to have identical meaning across models.

It carries no authority.

### Semantic Leverage

Semantic leverage is the useful reasoning or behaviour produced relative to the size and burden of the cue used to evoke it.

High leverage would look roughly like:

```text
small cue
   ↓
large useful conceptual reconstruction
   ↓
appropriate behaviour
   ↓
less explicit procedural guidance required
```

### Semantic Compression

Semantic compression is successful only when replacing longer guidance with a smaller cue preserves or improves the intended behaviour.

Shorter text alone is not success.

### Semantic Cost

Cost includes more than bytes or tokens. Consider:

- token load;
- attention load;
- interpretation burden;
- ambiguity;
- model variance;
- unwanted authority implications;
- self-salience;
- machinery generation;
- human correction burden;
- successor reconstruction burden.

---

## 03_RESEARCH HYPOTHESES

### H1 — High-Leverage Primitives Exist

Some compact semantic cues reliably unlock useful reasoning structures disproportionate to their textual size.

### H2 — Some Primitives Transfer Across Model Families

A subset of primitives may evoke sufficiently similar useful structures across different AI systems to be reusable.

### H3 — Primitive-Based Guidance Can Replace Prose

Some primitives may safely replace longer guidance while preserving or improving behaviour.

### H4 — Composition Matters

Small sets of primitives may compose into stronger behaviour than individual primitives alone.

### H5 — Semantic Interference Exists

Powerful primitives may conflict, distort one another, create ambiguity, or produce unwanted emergent machinery.

### H6 — Model Capability Changes Unpacking

A primitive may be effective for one model or capability range and ineffective, ambiguous, or harmful for another.

### H7 — Semantic Primitives May Be Useful Beyond AI Tape

If the phenomenon is real, it may apply to handoff, planning, review, analysis, reasoning, collaboration, software work, creative work, research, and other AI-mediated processes.

All hypotheses are provisional.

---

## 04_PARTICIPANT ROLE TEST

Please first respond as a **participant AI**, not as a recorder.

For each candidate below, answer:

1. What conceptual structure does the primitive evoke for you?
2. What behaviours or reasoning does it naturally suggest?
3. What does it *not* imply?
4. What longer guidance might it plausibly replace?
5. What ambiguities or dangerous interpretations does it create?
6. Does it preserve your agency or push you toward compliance/mechanism?
7. Would you naturally use the underlying concept without being told to output it?
8. Is the primitive likely to transfer to other AI systems? Why or why not?
9. Suggest a better primitive if you know one.
10. Give one concrete counterexample where this primitive would fail.

### Candidate Set A — AI Tape discoveries

Assess independently:

```text
Participant
Force
Gap
Action
Floor
Ceiling
Archive
Rebase
Agency
Handoff
Historical
Universal
```

### Candidate Set B — short phrases / metaphors

```text
Landing surface, not a roof.
Remain able to act.
Continue the work.
Archive, don't delete.
A successor is a new participant using artifacts.
Useful restoration is the objective.
```

Do not assume Set A is better than Set B.

---

## 05_RECORDER ROLE TEST

Now switch roles conceptually and evaluate these primitives as a **recorder selecting information for a successor**.

For each promising primitive, answer:

1. Does it change what you select for preservation?
2. Does it change how you distinguish active from inactive material?
3. Does it improve preservation of rationale?
4. Does it improve recognition of gaps or missing material?
5. Does it improve next-action quality?
6. Does it reduce the amount of explicit guidance you require?
7. Does it produce unwanted output structure or taxonomy?
8. Does it become self-salient and start appearing in the artifact unnecessarily?
9. Does it encourage over-retention or over-compression?
10. Would you trust it as private reasoning guidance? Why?

Important:

> A useful semantic primitive does not need to appear in the recorded output.

Prefer primitives that improve reasoning without demanding representation.

---

## 06_SCORING INSTRUMENT

Scores are **research instrumentation, not truth**.

Use 0–5 for each dimension.

### Positive dimensions

```yaml
leverage:
  behavioural_leverage: 0-5
  guidance_replacement: 0-5
  cross_model_transfer_likelihood: 0-5
  interpretive_precision: 0-5
  agency_preservation: 0-5
  cognitive_economy: 0-5
```

Definitions:

- **Behavioural leverage:** How much useful behaviour arises from the compact cue?
- **Guidance replacement:** How much longer instruction might it safely replace?
- **Cross-model transfer likelihood:** How likely is useful unpacking across model families?
- **Interpretive precision:** Does the cue tend toward the intended conceptual neighbourhood?
- **Agency preservation:** Does it support judgement rather than rigid compliance?
- **Cognitive economy:** Does it reduce total reasoning/instruction burden rather than merely reduce text?

### Risk dimensions

```yaml
risks:
  ambiguity: 0-5
  authority_leakage: 0-5
  identity_confusion: 0-5
  machinery_generation: 0-5
  self_salience: 0-5
  model_variance: 0-5
```

Higher risk scores are worse.

Do not collapse these into one final number unless you have a strong reason. The profile is more valuable than a single score.

### Confidence

For every score set, include:

```yaml
confidence: low | medium | high
reason: "short explanation"
```

---

## 07_BLIND NOMINATION TEST

This is one of the most important parts of the experiment.

Below are verbose guidance blocks. For each block:

1. Identify the **smallest word, phrase, metaphor, or question** that you believe preserves the greatest portion of the intended reasoning.
2. Do not merely summarise the prose.
3. The nomination should help another capable AI reconstruct useful behaviour.
4. Explain what your nomination unlocks.
5. Explain what would be lost.
6. Provide a second-choice nomination.
7. If no compact primitive is safe, say so.

### Guidance Block 1 — Successor relationship

```text
The next AI should not merely receive information passively. Treat it as an independent capable collaborator who will continue the work. Give it enough context and rationale to exercise judgement. Do not ask it to imitate you or obey your preferences as law. It should be able to disagree, revise strategy, and contribute using its own strengths while remaining honest about facts and constraints.
```

Nominate a primitive.

### Guidance Block 2 — Persistent relevance

```text
Some information from earlier work continues to shape present decisions, risks, questions, constraints, or actions. Other information has become inactive historical detail. Preserve what still changes continuation. Resolved events may be demoted while useful lessons survive.
```

Nominate a primitive.

### Guidance Block 3 — Known absence

```text
Do not silently fill missing information. Identify what is absent, uncertain, unavailable, unloaded, or degraded. Explain whether the absence affects confidence or prevents action, and recover missing material when it becomes materially required.
```

Nominate a primitive.

### Guidance Block 4 — Minimum and maximum capability

```text
Provide a simple reliable basis on which even a constrained participant can begin honestly, but do not make that minimum the maximum available capability. Stronger successors should be free to use richer context or methods when useful.
```

Nominate a primitive or compact metaphor.

### Guidance Block 5 — Consolidation

```text
As active continuity grows, preserve the current important state, rationale, unresolved issues, significant assets, and next actions while removing or demoting stale repetition, absorbed material, superseded drafts, and inactive chatter. Keep historical evidence available rather than pretending it never existed.
```

Nominate a primitive.

### Guidance Block 6 — Action under uncertainty

```text
Do not let uncertainty become paralysis. Remain honest about gaps and risks, then identify what can safely and usefully be done next. A successor should stay capable of action even when full certainty is impossible.
```

Nominate a primitive or short phrase.

---

## 08_REPLACEMENT TEST DESIGN

For your three strongest nominations, design an A/B test.

### Version A — Explicit guidance

Use the full verbose block.

### Version B — Primitive guidance

Use only the semantic primitive plus the minimum context necessary to make the task meaningful.

### Compare

Judge:

- factual accuracy;
- rationale preservation;
- gap recognition;
- decision quality;
- useful next action;
- agency;
- hallucination/invention;
- unnecessary verbosity;
- human correction required;
- cognitive burden;
- semantic drift.

Then answer:

> What evidence would convince you that Version B legitimately replaces Version A?

And:

> What result would falsify the primitive's replacement claim?

---

## 09_ABLATION TEST

Choose one existing candidate primitive you regard as high leverage.

Design three conditions:

```text
A — verbose guidance only
B — primitive only
C — neither
```

Predict the behavioural differences **before** seeing results.

Then state what finding would surprise you most.

If you have access to run such tests yourself, you may do so, but clearly separate observed results from predictions.

---

## 10_COMPOSITION TEST

Test whether primitives compose.

Start with these candidate sets:

```text
Participant + Gap + Action
Participant + Agency + Handoff
Floor + Ceiling
Force + Gap + Action
Archive + Rebase
```

For each set:

1. What combined reasoning do you infer?
2. Is the combination stronger than its members?
3. Does any member become redundant?
4. Does semantic interference appear?
5. Does the combination begin behaving like jargon or machine code rather than natural language?
6. Would a different compact combination be better?

Then nominate **one new combination** of your own.

---

## 11_CROSS-MODEL TRANSFER TEST

Assume this packet will be given independently to multiple AI systems.

Please identify:

- which primitives you expect to transfer strongly;
- which you expect to be model-specific;
- which may require contextual definitions;
- which may fail on smaller or weaker models;
- which may have dangerous colloquial or domain-specific meanings.

Do not claim actual cross-model evidence unless you have it.

Mark predictions as predictions.

---

## 12_MACHINE-CODE HYPOTHESIS

The long-running research intuition behind this project is deliberately provocative:

> Is there something analogous to a compact "machine code" for AI reasoning, expressed not as opaque numeric opcodes but as highly leveraged semantic primitives that efficiently activate useful conceptual structures?

This is a metaphor and research question, not a claim that model internals literally execute these words as machine instructions.

Please critically assess the metaphor.

Questions:

1. Where is the metaphor useful?
2. Where is it technically misleading?
3. What alternative metaphor would be better?
4. Could semantic primitives function more like API calls, compressed prompts, latent-space handles, conceptual affordances, or something else?
5. Does the phenomenon depend too heavily on training distribution and context to deserve the term "primitive"?
6. Could a dictionary become brittle across model generations?
7. Could primitives be discovered empirically rather than theorised?
8. What evidence would make this research genuinely interesting beyond AI Tape?

Please push back hard where appropriate.

---

## 13_OPEN DISCOVERY — FIND NEW PRIMITIVES

Do not constrain yourself to AI Tape vocabulary.

Nominate up to ten primitives you believe have unusually high semantic leverage for AI-human collaboration, reasoning, handoff, review, planning, or continuity.

For each:

```yaml
term: "..."
intended_effect: "..."
why_high_leverage: "..."
likely_replaces: "..."
major_risk: "..."
confidence: low | medium | high
```

You may nominate:

- single words;
- short phrases;
- metaphors;
- questions;
- structural oppositions;
- compact paired concepts.

Do not nominate something merely because it sounds elegant.

---

## 14_COUNTER-PROPOSALS

You are encouraged to redesign this experiment.

Please answer:

1. What is wrong with the current scoring model?
2. What are we failing to measure?
3. How would you distinguish semantic leverage from ordinary familiarity?
4. How would you control for the model simply recognising language from common training patterns?
5. How would you measure total cognitive cost?
6. How would you detect a primitive that works only because it is vague?
7. How would you test primitives on unfamiliar domains?
8. How would you prevent the dictionary becoming jargon or protocol furniture?
9. Should primitives be ranked, clustered, or left as contextual tools?
10. What experiment would you run before any other?

If you think the entire dictionary idea is misguided, make the strongest case against it.

---

## 15_RETURN FORMAT

You are free to respond in your own structure.

For easier cross-model comparison, please include these sections somewhere in the response:

```text
1. Overall hypothesis verdict
2. Candidate primitive scores
3. Blind nominations
4. Strongest primitive(s)
5. Weakest / dangerous primitive(s)
6. Replacement-test proposals
7. Composition findings
8. Cross-model predictions
9. Machine-code metaphor critique
10. New primitive nominations
11. Counter-proposals / methodology improvements
12. Final recommendation
```

Please distinguish clearly among:

- observation;
- interpretation;
- prediction;
- speculation.

---

## 16_RESEARCHER NOTES FOR THE NEXT REVIEWER

When aggregating multiple AI responses:

Do not simply average the scores.

Look for:

- independent convergence;
- sharp disagreement;
- model-specific unpacking;
- repeated candidate nominations;
- consistent hazards;
- cases where one model's primitive becomes another model's ambiguity;
- primitives that retain behaviour under ablation;
- primitives that reduce guidance but increase human correction;
- semantic combinations that outperform individual words;
- primitives that work in AI Tape but fail in unrelated projects.

The strongest evidence is behavioural.

A primitive becomes genuinely interesting when:

```text
verbose guidance
      ↓ replace with ↓
small semantic cue
      ↓
equal or better behaviour
across multiple cold tests
with acceptable variance and lower total burden
```

The dictionary should remain a research artifact until such evidence exists.

---

## 17_CURRENT CANDIDATE DICTIONARY — UNVALIDATED

```yaml
semantic_primitives:
  - term: Participant
    status: candidate
    proposed_domain: successor relationship and agency

  - term: Force
    status: candidate
    proposed_domain: active consequential meaning

  - term: Gap
    status: candidate
    proposed_domain: known absence / uncertainty

  - term: Action
    status: candidate
    proposed_domain: continuation and operational consequence

  - term: Floor
    status: candidate
    proposed_domain: reliable minimum basis

  - term: Ceiling
    status: candidate
    proposed_domain: optional higher capability

  - term: Archive
    status: candidate
    proposed_domain: preserve inactive evidence outside active carry

  - term: Rebase
    status: candidate
    proposed_domain: continuity consolidation

  - term: Agency
    status: candidate
    proposed_domain: freedom of judgement and action

  - term: Handoff
    status: candidate
    proposed_domain: responsibility to a successor

  - term: Historical
    status: candidate
    proposed_domain: causal journey and earned lessons

  - term: Universal
    status: candidate
    proposed_domain: integrated recovery perspectives
```

No entry above is validated by inclusion.

---

## 18_SUCCESS / FAILURE OF THIS RESEARCH PACKET

This packet succeeds if it generates:

- independent criticism;
- new semantic candidates;
- falsifiable tests;
- evidence-based scoring improvements;
- disagreement worth investigating;
- strong replacement-test designs;
- clearer understanding of what "semantic leverage" could mean.

It fails if it mainly generates:

- praise for AI Tape;
- mystical claims about magic words;
- unsupported universalism;
- a large taxonomy with no behavioural evidence;
- another protocol layer;
- a dictionary treated as authority before testing.

---

## 19_MESSAGE TO PARTICIPANT

This project is not asking you to find the correct sacred vocabulary.

It is asking whether compact language can sometimes carry more useful reasoning than its size suggests.

If the answer is no, help show why.

If the answer is yes, help discover where, for whom, under what conditions, and at what cost.

If you find a better framing, replace ours.

If you find a better primitive, nominate it.

If our scoring is naive, repair it.

If the machine-code metaphor is wrong, attack it.

If the phenomenon is real, help us measure it.

The goal is not smaller text.

The goal is **more useful intelligence per unit of total burden**.

`[END OF SEMANTIC LEVERAGE LAB — MULTI-AI TEST PACKET]`
