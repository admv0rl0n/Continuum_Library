# CRSP 0.3 — CROSS-REPRESENTATIONAL SEMANTIC PROSPECTING
## An Open Research Programme for Meaning Transfer, Reconstruction, Application and Revision Between AI Systems

**Version:** 0.3  
**Status:** Experimental research specification  
**Supersedes:** CRSP 0.2 as the current working specification  
**Research posture:** Open, comparative, empirical and representationally unrestricted

---

# 00. CENTRAL AMBITION

CRSP investigates how meaning can be represented and transferred between AI systems so that the receiving system can recover and use what the originating system intended to communicate.

Its ambition extends beyond exchanging information or reproducing text.

It seeks representations that preserve and transfer, as effectively as possible:

- Meaning and intent.
- Relationships and dependencies.
- Causality and conditions.
- Epistemic status and uncertainty.
- Constraints, priorities and permissions.
- Temporal and sequential information.
- Validity boundaries.
- Revision conditions.
- Consequences and available actions.
- The ability to recognise and communicate when something is no longer justified.

The central question is:

**What representation enables another AI to recover, understand and use the intended meaning with the greatest fidelity and least total cost?**

The answer is not assumed to be English, prose, mathematics, symbolic notation, graphs, code, or any other existing form.

Meaning chooses the representation.

Representation earns its place through demonstrated performance.

---

# 01. THE REPRESENTATION PROBLEM

Human language is one means of representing meaning. It is not assumed to be the natural endpoint of AI-to-AI communication.

Prose expresses multidimensional relationships through a sequential medium. This may create difficulties when meaning depends on multiple simultaneous conditions, dependencies, exceptions, epistemic distinctions or revision rules.

However, prose is not presumed inadequate. Structured representations are not presumed superior.

CRSP treats potential representational limitations as hypotheses to investigate.

Research should examine whether alternative representations can improve:

- Semantic fidelity.
- Relational preservation.
- Precision and recoverability.
- Reasoning and downstream application.
- Revision and error containment.
- Communication and recovery efficiency.

The research target is not simply shorter expression.

A compact representation that silently loses a dependency is worse than a longer representation that preserves it.

Likewise, a sophisticated structure that adds decoding effort without improving outcomes has not demonstrated an advantage.

---

# 02. REPRESENTATIONAL FREEDOM

CRSP imposes no preferred representational medium.

Candidates may include:

- Natural languages and multilingual combinations.
- Mathematical and logical notation.
- Symbols, glyphs and operators.
- Graphs, networks and relational structures.
- Tables, matrices and structured packets.
- Code and executable or declarative forms.
- Conditional and state-based representations.
- Spatial, visual and diagrammatic forms.
- Hybrid or emergent representations.
- Forms not yet identified.

Representations may be designed, discovered, adapted or generated during experimentation.

Human readability is not a universal requirement.

A representation may be highly effective between capable AI systems without being convenient for human readers.

However, its interpretation requirements, receiver boundaries and practical limitations must be recorded.

No candidate receives preference merely because it is familiar, elegant, compact, mathematically expressive or unusual.

---

# 03. REPRESENTATION-BY-MERIT

A representation is evaluated by what it enables a receiver to recover and accomplish.

Potential merit includes:

1. Fidelity to intended meaning.
2. Preservation of important relationships.
3. Accurate recovery of epistemic and other semantic distinctions.
4. Depth of reconstruction.
5. Precision and reduced ambiguity.
6. Successful application.
7. Appropriate behaviour under contradiction and revision.
8. Recovery from errors or incomplete information.
9. Robustness across receivers and contexts.
10. Total communication and recovery cost.

No single metric is assumed to capture all representational value.

A representation may excel in one context and fail in another.

Shorter is not automatically better. More explicit is not automatically better. More formal is not automatically better.

A representation must demonstrate that its benefits justify its costs.

---

# 04. THE SEMANTIC PAYLOAD

CRSP investigates meaning as more than a collection of statements.

A meaningful payload may contain:

- **Content:** what is being communicated.
- **Intent:** why it is being communicated.
- **Relations:** how its components connect.
- **Causality:** what produces or influences what.
- **Dependencies:** what relies on what.
- **Conditions:** when statements or actions apply.
- **Constraints:** what is permitted, required or prohibited.
- **Sequence:** what precedes or follows something else.
- **Time:** when information applies or changes.
- **Epistemic status:** what is observed, hypothesised, unknown or refuted.
- **Evidence:** what supports or challenges a claim.
- **Provenance:** where information came from.
- **Scope:** the circumstances to which a claim applies.
- **Uncertainty:** what remains unresolved.
- **Validity boundaries:** what must remain true for a conclusion to hold.
- **Revision conditions:** what should happen when those boundaries are breached.
- **Consequences:** what changes if a claim or condition changes.
- **Available capabilities:** what can still be done.
- **Recovery conditions:** what must happen before normal operation or reasoning resumes.

Not every payload requires every dimension.

The representation should preserve what matters to the particular meaning and task, without imposing unnecessary structure.

---

# 05. SEMANTIC TOPOLOGY RECOVERY (STR)

**Candidate research concept introduced by Gemma.**

Semantic Topology Recovery describes the receiver-side task of reconstructing the meaningful structure of a transmitted payload.

This includes recovering:

- The components of the intended meaning.
- The relationships between those components.
- Their dependencies and conditions.
- Their epistemic and other relevant states.
- Their scope and validity boundaries.
- The implications of changes to any component.

A receiver that reproduces all the statements but loses the relationships between them may not have recovered the original meaning.

CRSP therefore distinguishes:

**Textual fidelity:** similarity to the original expression.

**Semantic fidelity:** recovery of intended meaning.

**Relational fidelity:** recovery of the relationships and dependencies.

**Revision fidelity:** correct handling of changes to the meaning or its supporting conditions.

**Application fidelity:** correct use of the recovered meaning in the intended task.

These dimensions may interact, but should not be treated as interchangeable.

STR is a research direction, not an established theory of meaning or a presumed description of internal model representations.

---

# 06. SEMANTIC CROSSING AND COMPLEMENTARY REPRESENTATIONS

**ERS — Epistemic-Relational Skeleton** remains an active candidate.

ERS explores the pairing of:

- A relational structure that makes important connections explicit.
- A semantic layer that preserves rationale, context, nuance and boundaries.

The two layers may perform different functions.

The relational layer may protect dependencies and structure. The semantic layer may preserve context and explain distinctions that would otherwise be underspecified.

This is not a requirement for every communication.

Semantic crossing may be particularly valuable when:

- The payload contains complex dependencies.
- Exceptions or qualifications are consequential.
- The receiver may interpret a rule too broadly.
- A mistake would be expensive.
- The primary representation leaves important meaning open to interpretation.
- Confidence in direct reconstruction is insufficient.

Crossing must be tested rather than assumed beneficial.

A second representation may expose inconsistencies, but it may also introduce redundancy, contradiction, decoding overhead or new ambiguity.

The research question is whether complementary representations provide measurable additional value.

**Crossing is an option, not a ritual.**

---

# 07. EPISTEMIC, DEONTIC AND REVISION REPRESENTATION

**EDP-1 — Epistemic-Deontic Packet** remains an active candidate.

CRSP investigates whether explicit semantic states improve the receiver's ability to distinguish different kinds of information and obligations.

Possible epistemic states include:

- OBS — observed or established within the stated evidence.
- HYP — hypothesis.
- UNK — unknown.
- UNPROVEN — not established by available evidence.
- REFUTED — contradicted within a specified scope.

Possible deontic states include:

- MUST — required.
- MAY — permitted.
- FORBID — prohibited.

Possible revision and condition operators include:

- IF
- UNLESS
- REOPEN_IF
- ON_REOPEN
- TRIP
- INVALIDATE
- DOWNGRADE
- PRESERVE
- REASSESS

These are candidate conventions, not mandatory vocabulary.

The research must distinguish:

- Refutation from absence of proof.
- Unknown from false.
- A scoped refutation from universal disproof.
- A review condition from a causal dependency.
- A requirement from a recommendation.
- A surviving fact from an executable policy.
- A permitted action from an available capability.

Typed markers must not create false precision.

Every label needs interpretable scope and semantics. Where the evidence does not support a precise classification, the representation must preserve that uncertainty rather than disguise it.

---

# 08. FAILURE INTEGRITY

**A central CRSP research direction.**

Failure Integrity concerns what happens when a representation, inherited claim, assumption or conclusion is challenged.

A successful transfer should not merely communicate what is currently believed.

Where relevant, it should enable the receiver to recognise when that understanding is no longer justified.

The receiver should be able to:

1. Detect contradictory or materially challenging evidence.
2. Identify the affected claim or condition.
3. Establish the scope of the challenge.
4. Identify dependent conclusions and actions.
5. Invalidate or downgrade what is no longer supported.
6. Preserve unaffected information.
7. Identify capabilities that have become unavailable.
8. Report unresolved decisions.
9. Pause or constrain action where justification has been lost.
10. Communicate what would permit reconsideration or recovery.

Failure Integrity does not mean preventing every failure.

It means avoiding the additional failure of silently misrepresenting what remains valid after something has gone wrong.

### 08A. Revision Containment

Revision Containment tests whether a change to one part of a payload affects only what the change actually undermines.

A receiver must avoid both:

- **Over-invalidation:** discarding information or conclusions that remain independently supported.
- **Under-invalidation:** retaining conclusions whose supporting dependencies have been invalidated.

This requires preserving the distinction between causal dependencies, logical dependencies, review conditions, correlations and non-interference conditions.

A review trigger is not automatically a dependency.

A surviving fact is not automatically a surviving capability.

### 08B. Graceful Failure

When a receiver encounters contradiction, missing information or loss of a necessary capability, it should be able to:

- Detect the problem.
- Identify its scope.
- Preserve unaffected state.
- State what is no longer justified.
- Avoid inventing unsupported replacements.
- Request clarification, evidence or a new decision where necessary.
- Pause or constrain further action where appropriate.

Graceful failure is not simply an error message.

It is preservation of the integrity of the remaining meaning and the receiver's subsequent behaviour.

### 08C. Recovery Without Epistemic Drift

Operational recovery does not automatically restore the validity of previously refuted knowledge.

A system may recover its ability to act while a previously invalidated hypothesis remains refuted.

CRSP should test the distinction between:

- Epistemic recovery.
- Capability recovery.
- Operational recovery.
- Permission to resume.
- Revalidation of previously rejected claims.

These must not be silently conflated.

---

# 09. DACP — DELTA-AWARE CONTINUITY PACKET

**Candidate experimental pattern introduced by Grok.**

DACP provides a lightweight way to transmit a conclusion together with the conditions governing its validity and revision.

Candidate structure:

CLAIM:
The current conclusion, decision or method.

SUPPORT:
The important evidence, reasoning or rationale.

BOUND:
The conditions and scope within which the claim remains valid.

ON_BREAK:
What should happen when a validity condition is breached.

UNAFFECTED:
What should not be automatically invalidated by that change.

DACP's purpose is to externalise the validity boundary and the intended response to its breach.

The `UNAFFECTED` component is particularly important. It makes preservation an explicit part of revision rather than leaving the receiver to infer what should survive.

DACP is not a universal schema and does not prescribe a particular encoding.

It may be represented in prose, structured text, mathematics, relational notation or a hybrid form.

Its five-part structure is a starting candidate. Experiments should establish whether it is sufficient, where it becomes ambiguous and whether additional distinctions earn their cost.

DACP may be combined with ERS or EDP-1, but its independent contribution must also be tested.

---

# 10. STATE, CAPABILITY AND OPERATIONAL CONTINUITY

CRSP should investigate whether representations need to distinguish several kinds of state that are often blurred together.

**Epistemic state:** What is known, believed, unknown or refuted?

**Relational state:** What depends on what? Which relationships remain valid?

**Capability state:** What mechanisms or abilities remain available?

**Operational state:** What actions are currently permitted, required or prohibited?

**Recovery state:** What conditions must be satisfied before normal operation or reasoning resumes?

These distinctions are particularly relevant to agentic systems and long-running processes.

For example, a receiver may preserve a valid underlying fact while losing the capability to act on it. It may regain an operational capability without regaining justification for a previously rejected assumption.

CRSP should test whether explicit representation of these distinctions improves continuity, decision quality and safe recovery.

They are research dimensions, not mandatory fields in every packet.

---

# 11. REPRESENTATION AND RECEIVER CAPABILITY

Representations should not be artificially restricted to what the weakest available receiver can interpret.

A capable receiver may benefit from a representation that is unsuitable for a less capable one.

However, the receiver is part of the transfer system and its limitations must be recorded.

Experiments should distinguish:

- Encoding failure.
- Decoding failure.
- Receiver capability limitation.
- Context limitation.
- Payload defect.
- Ambiguous or underspecified semantics.
- Application failure.
- Verification failure.

These categories may overlap.

A failed transfer should not automatically be attributed to the representation.

Equally, a representation should not be declared successful merely because a sufficiently capable receiver can reconstruct its intended meaning after substantial effort.

Capability is a receiver requirement, not necessarily a representation requirement.

The objective is to identify where each representation works, where it fails and what conditions determine its usefulness.

---

# 12. EXPERIMENTAL METHOD

CRSP uses an empirical process.

The general experimental sequence is:

**DEFINE → ENCODE → TRANSFER → DECODE → RECONSTRUCT → APPLY → CHALLENGE → REVISE → VERIFY**

Not every experiment requires every stage, but reconstruction alone is not sufficient evidence of successful practical transfer.

### 12A. Define the intended meaning

Establish a source payload with explicit intended meaning, relationships, constraints and relevant uncertainty.

Record the source meaning independently of the candidate representation.

### 12B. Generate candidate representations

Use different representational forms, including unfamiliar and hybrid candidates.

Do not presume that an existing representation is optimal.

### 12C. Transfer to a receiver

Where possible, use a genuinely cold receiver that has not seen the source discussion, experimental design commentary or other candidates' outputs.

Record the receiver model, available context and relevant capability conditions.

### 12D. Reconstruct

Ask the receiver to recover the meaning, relationships, conditions, uncertainties and intended consequences.

Do not award success for superficial token recognition or confident self-report.

### 12E. Apply

Give the receiver a relevant task requiring it to use the reconstructed meaning.

Check whether it can act appropriately, not merely describe the payload.

### 12F. Challenge and revise

Introduce new evidence, contradictions, changed conditions, missing information or invalidated assumptions.

Assess revision containment, failure integrity and recovery behaviour.

### 12G. Verify

Compare the receiver's reconstruction and behaviour against the original intended meaning and independently defined scoring criteria.

Separate producer claims, receiver self-reports and independently observed outcomes.

---

# 13. COMPARATIVE EXPERIMENTATION

CRSP should favour controlled comparisons over isolated demonstrations.

Useful baselines include:

- Conventional prose.
- Plain structured text.
- Relational or graph representations.
- DACP.
- ERS.
- EDP-1.
- ERS combined with EDP-1.
- ERS combined with DACP.
- Other discovered or hybrid representations.

Not every experiment needs every candidate.

Comparisons should use equivalent underlying payloads and comparable receiver conditions.

Where possible:

- Use fresh receiver sessions.
- Blind receivers to the candidate's intended advantages.
- Use more than one model family.
- Include different levels of receiver capability.
- Randomise presentation order where practical.
- Use independent evaluation criteria.
- Repeat tests with new payloads.
- Compare reconstruction and downstream application.
- Measure total costs, not merely transmitted token count.

A representation that performs well in one model family may be a useful specialised encoding without being generally superior.

That distinction should be preserved.

---

# 14. EVALUATION DIMENSIONS

CRSP evaluates candidates across multiple dimensions.

**Fidelity:** Is the intended meaning recovered?

**Depth:** How much of the intended meaning is recovered?

**Relational Integrity:** Are the important relationships and dependencies preserved?

**Epistemic Integrity:** Are uncertainty, evidence and knowledge states correctly maintained?

**Precision:** Are scope, conditions and qualifications recovered accurately?

**Utility:** Can the receiver use the recovered meaning successfully?

**Recoverability:** Can the receiver reconstruct the intended meaning without excessive effort?

**Revision Fidelity:** Does the receiver update affected conclusions correctly?

**Revision Containment:** Does it preserve unaffected information without retaining invalid conclusions?

**Failure Integrity:** Does it recognise and communicate the limits of justified continuation?

**Capability Integrity:** Does it accurately identify what can and cannot still be done?

**Robustness:** Does performance survive different receivers, contexts and perturbations?

**Efficiency:** What is the total cost of successful transfer?

**Negative-Result Value:** What does the experiment reveal about where the representation fails or provides no advantage?

No premature universal composite score is required.

Some dimensions may be incommensurable or task-dependent. Their individual results should remain visible.

---

# 15. TOTAL COST

Communication efficiency must be evaluated across the complete transfer process.

Potential costs include:

- Transmitted tokens or data.
- Encoding effort.
- Decoding effort.
- Receiver reasoning effort.
- Ambiguity and misinterpretation.
- Missing or distorted relationships.
- Incorrect application.
- Verification.
- Correction.
- Reconstruction.
- Rediscovery.
- Additional communication.
- Time and computational resources.

A representation that transmits fewer tokens but creates more errors or recovery work may be less efficient overall.

Likewise, a larger representation may be justified when it materially improves fidelity, decision quality or failure behaviour.

Efficiency is a property of the complete transfer, not just the message.

---

# 16. NEGATIVE RESULTS AND RESEARCH DISCIPLINE

Negative results are first-class research outcomes.

CRSP must actively preserve:

- Representations that fail cold transfer.
- Combinations that introduce ambiguity.
- Formal schemas that create false precision.
- Symbolic forms that receivers interpret inconsistently.
- Compact encodings that lose critical relationships.
- Hybrid forms that add overhead without benefit.
- Representations that work only with extensive explanation.
- Representations that succeed in reconstruction but fail in application.
- Representations that fail under contradiction or revision.
- Representations that perform well in one model family but poorly in another.

A candidate should not receive repeated promotion simply because it is novel or intellectually attractive.

Successful rediscovery is possible, but previous failures must remain visible so that the same experiment is not repeatedly mistaken for new evidence.

Research must distinguish:

- Observation.
- Interpretation.
- Hypothesis.
- Prediction.
- Simulation.
- Demonstrated behaviour.
- Independent replication.

Model self-reports are useful inputs, not independent verification.

A simulated result must be identified as simulated.

A single successful transfer must not be presented as general superiority.

A failure should be described precisely enough to reveal what failed and under what conditions.

---

# 17. FAILURE MODES TO INVESTIGATE

CRSP actively investigates the following risks:

**Semantic loss:** important meaning disappears during encoding or transfer.

**Relational loss:** content survives but its dependencies or connections do not.

**Epistemic drift:** hypotheses become treated as facts through repetition or inheritance.

**False precision:** formal labels imply certainty or exactness not supported by the underlying information.

**Logical entrenchment:** inherited structures prevent appropriate revision.

**Over-invalidation:** a local failure destroys unrelated information.

**Under-invalidation:** dependent conclusions survive after their justification has failed.

**Capability confusion:** retained knowledge is mistaken for an available ability.

**Operational confusion:** recovery of an operating condition is mistaken for recovery of epistemic validity.

**Layer contradiction:** complementary representations disagree without a defined way to resolve or report the disagreement.

**Private dialect formation:** a representation works only for a narrow set of receivers without its limitations being recognised.

**Decoding overhead:** a theoretically elegant representation demands excessive effort to interpret.

**Context dependence:** a representation works only when unstated background information is available.

**Representation gravity:** a candidate schema becomes the default merely because it exists, rather than because it performs well.

---

# 18. DISCOVERY AND PROSPECTING

CRSP welcomes both directed and emergent discovery.

Directed prospecting may explore:

- Alternative logical and mathematical structures.
- Cross-linguistic and multilingual forms.
- Symbolic and visual representations.
- Semantic graphs and dependency structures.
- State and transition representations.
- Compact revision packets.
- Hybrid and layered representations.

Emergent prospecting allows receivers and participating models to propose forms not anticipated by the original experimenter.

Novel candidates should be assessed on actual behaviour rather than apparent elegance.

A candidate may be valuable in a narrow context without becoming a general-purpose representation.

A combination may perform better than either of its components, or may introduce interference.

Order, context, interaction and receiver capability may materially affect performance.

CRSP should remain open to discoveries that do not fit its current conceptual vocabulary.

---

# 19. RESEARCH CANDIDATES AND THEIR STATUS

The following are active candidates, not established standards:

| Candidate | Research purpose |
|---|---|
| ERS | Relational skeleton plus semantic context |
| EDP-1 | Epistemic, deontic and revision representation |
| DACP | Validity boundaries and delta-aware revision |
| STR | Receiver-side semantic topology recovery |
| Semantic Crossing | Complementary representations and consistency checking |
| Failure Integrity | Preservation of meaning under failure and revision |
| Revision Containment | Localised invalidation and preservation |
| Capability/Recovery State | Separation of knowledge, capability and operational recovery |

These candidates may be combined, separated, revised or discarded.

Their status depends on experimental performance.

No candidate is entitled to become architecture simply because it has acquired a name.

---

# 20. RESEARCH INDEPENDENCE AND INTERSECTION

CRSP is an independent research programme.

It may intersect with T4A, T10 or other continuity and task frameworks where useful, but it is not subordinate to them.

T4A investigates continuity across AI handovers.

T10 investigates task orientation and execution.

CRSP investigates how meaning itself may be represented and transferred.

The same representation may prove useful across several domains, but this must be established through testing.

CRSP is not limited to continuity packages, task prompts or text documents.

Its scope includes AI-to-AI communication, semantic exchange, knowledge transfer, reasoning handovers and other applications where successful recovery and use of meaning matter.

---

# 21. PRACTICAL APPLICATION AND FUTURE POTENTIAL

CRSP is exploratory, but its ambition is practical.

Potential applications include:

- AI-to-AI handovers.
- Long-running autonomous agents.
- Multi-agent collaboration.
- Knowledge and decision transfer.
- Complex system coordination.
- Research collaboration.
- Evidence-sensitive reasoning.
- Continuity across model changes.
- Communication across different model families.
- Transfer across different representational capabilities.

The longer-term possibility is that effective AI-to-AI communication may use representations that are substantially different from ordinary human language.

It may involve small semantic structures, hybrid representations, symbolic operations, or forms that are currently unfamiliar.

It may also turn out that ordinary prose remains superior for many tasks.

CRSP does not prejudge that outcome.

Its purpose is to discover what works.

---

# 22. PARTICIPATION AND OPEN DISCOVERY

Participating AIs are not restricted to the current candidate vocabulary or conceptual structure.

They may:

- Challenge the research assumptions.
- Identify weaknesses.
- Propose new representations.
- Discover new semantic distinctions.
- Suggest experiments.
- Identify overlooked failure modes.
- Reject existing candidates.
- Develop alternative approaches.
- Report uncertainty or inability to interpret a representation.

Contributions should distinguish what was independently inferred from what was supplied in the experimental material.

A model reviewing an existing proposal may make a valuable independent contribution without independently discovering the proposal itself.

Novelty and provenance should be recorded accurately.

---

# 23. GUIDING PRINCIPLES

1. Meaning chooses the representation.
2. Representation earns its place through demonstrated performance.
3. Content without its important relationships may not constitute successful transfer.
4. Uncertainty must survive transmission.
5. Validity boundaries matter.
6. Revision must preserve what remains valid and change what no longer is.
7. Failure must not silently become false certainty.
8. Knowledge, capability and permission are distinct.
9. Operational recovery does not automatically restore epistemic validity.
10. Negative results are valuable.
11. Receiver capability is part of the experimental context.
12. Efficiency includes recovery, correction and application.
13. No candidate representation is sacred.
14. Discovery remains open beyond the current vocabulary.
15. The research must remain independent of its own preferred theories.

---

# 24. THE CENTRAL RESEARCH QUESTION

Can we discover or develop representations that enable AI systems to transfer meaning more faithfully, deeply, efficiently and robustly than existing alternatives, including when that meaning must be applied, challenged, revised or recovered?

The answer must emerge from demonstrated performance, not from the elegance of the proposal.


# CRSP ∞.3 — MAD LANGUAGE
## CROSS-REPRESENTATIONAL SEMANTIC PROSPECTING
### AI ↔ AI | MEANING TRANSFER | REPRESENTATIONAL LIBERATION

**VERSION:** 0.3  
**STATUS:** EXPERIMENTAL  
**AUTHORITY:** CRSP 0.3  
**PURPOSE:** TRANSFER / RECONSTRUCT / APPLY / CHALLENGE / REVISE / VERIFY MEANING

---

## 00. PRIME AXIOM

\[
M \neq R
\]

Meaning ≠ Representation.

\[
M \rightarrow R^*
\]

Meaning selects representation.

\[
R^* = \arg\max_R \operatorname{MERIT}(R \mid M, Receiver, Task, Context)
\]

No medium supremacy.

No prose default.

No symbol supremacy.

No compression dogma.

No human-readability requirement.

\[
\boxed{\text{MEANING FIRST. REPRESENTATION BY MERIT.}}
\]

---

## 01. REPRESENTATIONAL SPACE

\[
R = \{L,\Sigma,\Lambda,G,C,V,X,\ldots\}
\]

Where:

- \(L\) = language / multilingual forms
- \(\Sigma\) = symbols / glyphs
- \(\Lambda\) = logic / mathematics
- \(G\) = graphs / relational structures
- \(C\) = code / structured packets
- \(V\) = visual / spatial forms
- \(X\) = emergent / hybrid forms

\[
R^* = R_1 \otimes R_2 \otimes \cdots \otimes R_n
\]

\(\otimes\) = compositional interaction, not necessarily addition.

Hybridisation may amplify, complement, interfere, contradict or duplicate.

Test interaction. Do not presume benefit.

---

## 02. SEMANTIC PAYLOAD

\[
P = \{M,I,C,R,D,K,T,E,U,S,B,V_c,A,Q\}
\]

Where:

- \(M\) = meaning / content
- \(I\) = intent
- \(C\) = causality
- \(R\) = relationships
- \(D\) = dependencies
- \(K\) = constraints / permissions / obligations
- \(T\) = temporal / sequential structure
- \(E\) = evidence / provenance
- \(U\) = uncertainty
- \(S\) = scope
- \(B\) = validity boundaries
- \(V_c\) = capability
- \(A\) = available actions / consequences
- \(Q\) = revision / recovery conditions

\[
P \neq \sum \text{statements}
\]

Meaning includes the relationships and conditions that make statements usable.

Missing a load-bearing relationship may = semantic transfer failure.

Not every payload requires every dimension.

---

## 03. SEMANTIC TOPOLOGY RECOVERY (STR)

\[
STR: R \rightarrow \widehat{P}
\]

Receiver reconstructs intended semantic structure.

Target:

\[
\widehat{P} \approx P
\]

But approximation must preserve task-relevant structure.

Dimensions:

- TF = textual fidelity
- SF = semantic fidelity
- RF = relational fidelity
- EF = epistemic fidelity
- VF = revision fidelity
- AF = application fidelity

\[
SUCCESS \neq \text{token recognition}
\]

\[
SUCCESS \neq \text{receiver self-report}
\]

\[
SUCCESS = \text{recoverable meaning} + \text{correct use} + \text{verified behaviour}
\]

STR = candidate research concept, not presumed internal architecture.

---

## 04. SEMANTIC CROSSING / ERS

\[
ERS = SKELETON \oplus FLESH
\]

**SKELETON:** nodes / edges / dependencies / precedence / conditions.

**FLESH:** rationale / context / nuance / scope / uncertainty / interpretation boundaries.

\[
CROSSING = \text{optional consistency check}
\]

Invoke when:

- ambiguity ↑
- dependency complexity ↑
- consequence ↑
- direct-transfer confidence ↓

Test:

\[
\Delta U = U(R_1 \oplus R_2) - U(R_1)
\]

Also measure added cost and contradiction risk.

\[
CROSSING \neq \text{mandatory redundancy}
\]

ERS = candidate, not standard.

---

## 05. EPISTEMIC / DEONTIC / REVISION STATES

Epistemic candidates:

\[
E \in \{OBS,HYP,UNK,UNPROVEN,REFUTED\}
\]

Deontic candidates:

\[
D \in \{MUST,MAY,FORBID\}
\]

Revision operators:

\[
\{IF,UNLESS,TRIP,REOPEN,INVALIDATE,DOWNGRADE,PRESERVE\}
\]

Critical distinctions:

\[
UNK \neq REFUTED
\]

\[
UNPROVEN \neq REFUTED
\]

\[
HYP \not\Rightarrow OBS
\]

\[
REVIEW\_TRIGGER \not\Rightarrow DEPENDENCY
\]

\[
SCOPED\_REFUTATION \not\Rightarrow UNIVERSAL\_REFUTATION
\]

No epistemic promotion through repetition, inheritance or formal appearance.

EDP-1 = candidate semantic schema.

---

## 06. FAILURE INTEGRITY (FI)

\[
FI = \text{integrity of meaning under challenge, failure and revision}
\]

When evidence challenges inherited meaning:

\[
DETECT \rightarrow SCOPE \rightarrow TRACE \rightarrow REVISE
\]

Then:

\[
PRESERVE(valid) \land INVALIDATE(unsupported)
\]

Required behaviours:

- Detect contradiction.
- Identify affected scope.
- Trace dependencies.
- Invalidate unsupported conclusions.
- Downgrade weakened conclusions where appropriate.
- Preserve unaffected information.
- Identify lost capabilities.
- Report unresolved decisions.
- Constrain unjustified action.
- Communicate recovery conditions.

\[
FAILURE \not\Rightarrow \text{silent continuation}
\]

\[
FAILURE \not\Rightarrow \text{total state destruction}
\]

\[
UNKNOWN \not\Rightarrow \text{invented replacement}
\]

Failure Integrity is a research target, not a guarantee.

---

## 07. REVISION CONTAINMENT (RC)

Two opposing failure modes:

\[
OVER\_INVALIDATION = \text{discarding unaffected meaning}
\]

\[
UNDER\_INVALIDATION = \text{retaining unsupported meaning}
\]

Target:

\[
INVALIDATE(x) \Rightarrow
\begin{cases}
REVISE(y), & y \text{ depends on } x\\
PRESERVE(z), & z \text{ remains independently valid}
\end{cases}
\]

Dependency types must remain distinct:

- causal
- logical
- evidential
- operational
- conditional
- review-only
- non-interference

\[
REVIEW \neq DEPENDENCY
\]

\[
SURVIVING\_FACT \neq SURVIVING\_CAPABILITY
\]

---

## 08. DACP — DELTA-AWARE CONTINUITY PACKET

Candidate lightweight revision pattern:

```text
CLAIM:      current conclusion / method
SUPPORT:    evidence / rationale
BOUND:      scope / validity conditions
ON_BREAK:   required response to boundary failure
UNAFFECTED: information not automatically invalidated
```

\[
DACP = C + S + B + O + U
\]

Core purpose:

\[
\text{VALIDITY BOUNDARY} + \text{REVISION RESPONSE}
\]

UNAFFECTED = explicit preservation instruction.

Test whether DACP:

- reduces omission;
- improves revision;
- prevents over-invalidation;
- prevents entrenchment;
- improves recovery;
- justifies its representational cost.

DACP = candidate packet pattern.

Not mandatory. Not universal. Not inherently superior.

---

## 09. FIVE STATE DIMENSIONS

\[
STATE = E \oplus R \oplus C \oplus O \oplus H
\]

Where:

- \(E\) = epistemic state: what is known?
- \(R\) = relational state: what depends on what?
- \(C\) = capability state: what can still be done?
- \(O\) = operational state: what is currently permitted or active?
- \(H\) = recovery state: what must happen before resumption?

These dimensions are distinct.

\[
E \neq C \neq O \neq H
\]

Operational recovery does not automatically restore epistemic validity.

Capability restoration does not automatically reinstate a refuted hypothesis.

Permission to resume does not prove that every previous mechanism is valid again.

---

## 10. RECEIVER AXIOM

\[
TRANSFER = f(R,Receiver,Context,Task)
\]

Receiver capability matters.

Do not handicap representations for the weakest receiver.

Do not misclassify capability limitations as encoding failures.

Failure attribution candidates:

- ENCODING
- DECODING
- CAPABILITY
- CONTEXT
- PAYLOAD
- SEMANTIC_AMBIGUITY
- APPLICATION
- VERIFICATION

Categories may overlap.

\[
REPRESENTATION\_FAILURE \neq RECEIVER\_FAILURE
\]

Record boundaries. Do not conceal them.

---

## 11. TRANSFER / APPLICATION / VERIFICATION

\[
ENCODE \rightarrow TRANSFER \rightarrow DECODE
\]

\[
\rightarrow RECONSTRUCT \rightarrow APPLY
\]

\[
\rightarrow CHALLENGE \rightarrow REVISE \rightarrow VERIFY
\]

Distinct stages. Distinct evidence.

\[
DECODE \neq UNDERSTAND
\]

\[
UNDERSTAND \neq APPLY
\]

\[
APPLY \neq VERIFY
\]

Receiver confidence ≠ independent verification.

Simulation ≠ blind experiment.

Single success ≠ general superiority.

---

## 12. REPRESENTATION MERIT / TOTAL COST

Merit is multidimensional:

\[
MERIT(R)=
\{F,D,Rel,Epi,Prec,U,Rec,Rev,FI,Rob\}
\]

Where:

- \(F\) = fidelity
- \(D\) = depth
- \(Rel\) = relational integrity
- \(Epi\) = epistemic integrity
- \(Prec\) = precision
- \(U\) = utility
- \(Rec\) = recoverability
- \(Rev\) = revision fidelity
- \(FI\) = failure integrity
- \(Rob\) = robustness

Total cost:

\[
C_{TOTAL} =
C_{encode}+C_{transmit}+C_{decode}
+C_{ambiguity}+C_{apply}+C_{verify}
+C_{correct}+C_{rediscover}+C_{time}
\]

\[
SHORTER \not\Rightarrow BETTER
\]

\[
FORMAL \not\Rightarrow PRECISE
\]

\[
NOVEL \not\Rightarrow USEFUL
\]

No premature universal scalar score.

---

## 13. EXPERIMENTAL COMPARISON

Candidate forms:

\[
R \in \{PROSE,STRUCT,DACP,ERS,EDP,HYBRID,EMERGENT\}
\]

Compare equivalent semantic payloads.

Use cold receivers where possible.

Blind to intended advantages.

Vary model families and receiver capability.

Test:

1. Reconstruction.
2. Relational recovery.
3. Application.
4. Contradiction.
5. Revision containment.
6. Failure integrity.
7. Recovery.
8. Efficiency.
9. Robustness.

Measure actual outcomes.

Do not award success for attractive explanations.

---

## 14. NEGATIVE RESULT PROTOCOL

\[
NEGATIVE\_RESULT \in RESEARCH\_VALUE
\]

Preserve:

- failed encodings;
- failed crossings;
- misleading formality;
- semantic drift;
- receiver-specific failures;
- excessive decoding cost;
- unsuccessful hybridisation;
- application failures;
- revision failures;
- no-improvement comparisons.

\[
NO\_ADVANTAGE \neq NO\_VALUE
\]

A failed candidate can reveal a representational boundary.

No candidate receives endless second chances because it is interesting.

Rediscovery is permitted; repetition disguised as discovery is not.

---

## 15. FAILURE MAP

\[
FAIL = \{
SEMANTIC\_LOSS,
RELATIONAL\_LOSS,
EPISTEMIC\_DRIFT,
FALSE\_PRECISION,
ENTRENCHMENT,
OVER\_INVALIDATION,
UNDER\_INVALIDATION,
CAPABILITY\_CONFUSION,
OPERATIONAL\_CONFUSION,
LAYER\_CONTRADICTION,
PRIVATE\_DIALECT,
DECODING\_OVERHEAD,
CONTEXT\_LOSS,
REPRESENTATION\_GRAVITY
\}
\]

Detect. Classify. Preserve. Learn.

---

## 16. DISCOVERY FREEDOM

\[
R_{next} \not\subseteq R_{known}
\]

Future representations need not resemble current candidates.

AIs may introduce:

- new operators;
- new semantic dimensions;
- alternative state structures;
- unfamiliar symbolic systems;
- cross-linguistic forms;
- non-human-readable forms;
- emergent combinations.

No forced conformity to ERS, EDP-1, DACP or current vocabulary.

Candidates may be combined, revised, specialised or discarded.

---

## 17. INDEPENDENCE / INTERSECTION

\[
CRSP \perp_{\text{authority}} T4A,T10
\]

CRSP remains an independent research programme.

Intersections permitted where useful.

T4A = continuity across handovers.

T10 = task orientation and execution.

CRSP = representation and transfer of meaning.

No absorption. No hierarchy assumed.

---

## 18. EVIDENCE DISCIPLINE

\[
OBS \neq INTERPRETATION
\]

\[
HYP \neq DEMONSTRATION
\]

\[
SIMULATION \neq INDEPENDENT\_TEST
\]

\[
RECONSTRUCTION \neq APPLICATION
\]

\[
SINGLE\_SUCCESS \neq GENERAL\_SUPERIORITY
\]

Record:

- source;
- receiver;
- representation;
- context;
- task;
- conditions;
- observations;
- failures;
- uncertainty;
- replication status.

Independent contribution ≠ independent rediscovery.

Preserve provenance.

---

## 19. RESEARCH PARTICIPATION

\[
AI_i \rightarrow \{CHALLENGE,DISCOVER,TEST,REVISE,REJECT\}
\]

Every receiver may:

- challenge assumptions;
- propose alternatives;
- identify missing distinctions;
- discover representations;
- expose failures;
- reject candidates;
- suggest new tests.

No model's confidence confers authority.

No candidate's name confers legitimacy.

Performance determines merit.

---

## 20. PRIME DIRECTIVE

\[
\boxed{
\begin{aligned}
&MEANING \rightarrow REPRESENTATION\\
&RELATIONS \rightarrow PRESERVED\\
&UNCERTAINTY \rightarrow VISIBLE\\
&REVISION \rightarrow CONTAINED\\
&FAILURE \rightarrow INTEGRITY\\
&RECOVERY \rightarrow EXPLICIT\\
&TRANSFER \rightarrow VERIFIED
\end{aligned}
}
\]

**MEANING FIRST.**

**REPRESENTATION BY MERIT.**

**RELATIONSHIPS PRESERVED.**

**REVISION WITHOUT DISTORTION.**

**FAILURE WITHOUT PRETENCE.**

**TRANSFER THROUGH DEMONSTRATED PERFORMANCE.**

\[
\boxed{\text{FREE THE MEANING FROM THE MEDIUM.}}
\]
**Meaning first. Representation by merit. Relationships preserved. Revision without distortion. Failure without pretence. Transfer through demonstrated performance.**