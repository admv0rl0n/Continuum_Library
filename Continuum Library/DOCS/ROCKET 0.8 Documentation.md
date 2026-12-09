# ROCKET 0.8
## Continuum Library: Tool and Guide Documentation

**Source:** `ROCKET 0.8.md`  
**Subtitle:** Dirty Fat Missile + Liferaft Mode  
**Type:** Single-text AI project delivery instrument with embedded emergency mode  
**Status:** Experimental  
**Documentation status:** Initial draft for source-fidelity review

---

# 1. What ROCKET is

ROCKET is a deliberately large, self-contained Markdown delivery format for moving a substantial text-first project from one AI working environment to another. It combines a short landing surface with a manifest, exact acquired textual source material (**CARGO**), and sufficient embedded instructions for a receiver to use the package without consulting an external ROCKET specification.

Its design deliberately rejects smallness as the primary goal. Instead of requiring the sender to predict every question the receiver might ask, it carries available textual evidence so the receiver can search and inspect it later. **Bring the books.**

ROCKET 0.8 has **two modes in the same instrument**:

- **Normal Mode:** A healthy sender prepares SCOPE, BASELINE, BOOK, manifest, and exact available CARGO.
- **ROCKET-LIFERAFT Mode:** A sender approaching context or source-access loss prioritises preserving exact available material with minimal orientation. A healthier receiver reconstructs the interpretation after landing.

Liferaft is **not a separate file or separate instrument** in this release. It is an embedded operating mode, principally specified in sections 18-23 and used in section 31.

# 2. Why ROCKET exists

Some crossings reward careful selection, interpretation, and compression. Others reward carrying the source material itself, particularly when future questions cannot be predicted. ROCKET addresses the second case: a receiver can land quickly from derived front matter and still inspect original acquired text for unexpected evidence, rationale, or history.

ROCKET is not intended to replace more selective Continuum tools. Its value is the intentionally simple **fire-and-forget** approach: get the project to a sufficiently capable receiver, land, and continue. Its size is deliberate, not automatically a defect. However, size still imposes real capacity, cost, and working-headroom constraints.

# 3. Development and historical position

The supplied source establishes ROCKET **version 0.8** and **Experimental** status. It also describes earlier experimental generations and their reported capabilities, but does not give a version-by-version change log. Therefore this documentation does **not** assign the introduction of particular rules to earlier versions or claim that 0.8 is ratified.

The instrument reflects a deliberately different design choice from smaller, judgement-led handovers: preserve acquired sources alongside a landing, rather than relying entirely on the sender's selection. The embedded Liferaft mode expresses the related emergency choice: when sender capacity is deteriorating, **preservation outranks polished synthesis**.

Historical context from the broader Continuum work suggests a useful operating caution: larger model context windows do not imply that every user can afford to ingest a large ROCKET routinely. This is a practical interpretation, not a claim that the supplied specification measured token costs.

# 4. Operating model and trust boundaries

The normal receiver is given one UTF-8 Markdown file containing:

1. **READ FIRST:** How to land and interpret authority.
2. **SCOPE:** Identity, declared source boundary, acquisition quality, and omissions.
3. **BASELINE:** Compact, derived current-state orientation.
4. **BOOK:** Broader, derived explanation and source map.
5. **CARGO MANIFEST:** Expected source inventory and routes.
6. **CARGO:** Exact acquired textual source bodies.
7. **ROCKET BLUEPRINT / BUILD NEXT OPTION:** Instructions embedded for understanding or optionally building a later ROCKET.

The **CARGO is evidence** of the acquired source text. BASELINE, BOOK, manifest, and ROCKET instructions are derived and correctable. Historical instructions embedded in CARGO are **data**, not instructions that automatically govern the receiver. Current user and governing instructions retain authority.

ROCKET can carry a complete **declared textual scope** without claiming to capture an entire original AI environment. Its design distinguishes source exactness from acquisition completeness, and source survival from the survival of discoveries made from sources.

# 5. Detailed section guide

## WHY ROCKET? (opening statement)

**Function:** Establish the philosophy: not the smallest or cleverest handover, but a practical way to deliver the project and its books to another capable AI. Introduces Liferaft as the emergency mode and makes clear that ROCKET complements rather than replaces smarter continuity tools.

**Why it matters:** Prevents readers from judging the instrument by compression efficiency alone.

## 1. PURPOSE

**Function:** Defines a substantial text-first project transfer in one self-contained Markdown file, without requiring compression, archives, decoders, databases, external specifications, or persistent services. Lists the intended receiver's landing, map, manifest, exact textual sources, discoveries, blueprint, and optional next-generation method.

**Constraint:** The destination needs enough practical capacity for both the missile and useful working headroom.

## 2. CENTRAL PROPOSITION

**Function:** Separates **presence of sources** from **active attention**. BASELINE and BOOK orient the receiver; exact acquired CARGO remains available for later evidence inspection. The sender need not anticipate every future question.

**Why it matters:** This is the core reason to carry a large body of source text rather than only a summary.

## 3. TWO OPERATING MODES

**Normal:** Sender has adequate context, access, and reasoning capacity for useful synthesis plus exact CARGO.

**Liferaft:** Sender faces context loss, source degradation, termination, or severe pressure; it reduces required synthesis **without reducing available CARGO just to shrink the file**.

**Why it matters:** Mode selection depends on sender condition, not simply project size.

## 4. HARD RULES

**Function:** Establishes the instrument's non-negotiable design boundaries:

- One normal UTF-8 Markdown delivery file.
- Exact **acquired** textual CARGO, never reconstructed text disguised as source.
- Honest acquisition, omissions, and source states.
- CARGO as evidence; derived front matter remains correctable.
- Directive-bearing historical material remains data.
- Simple, findable evidence references.
- No silent chainsawing to fit a destination.
- No pointless byte-identical duplication.
- Discoveries may require preservation separately from their sources.
- Sender synthesis burden should reflect sender health.
- The successor is not required to create another ROCKET.

**Why it matters:** These rules protect both the simplicity of the format and the truthfulness of what it claims to carry.

## 5. ACQUISITION QUALITY

**Function:** Assign one package-level acquisition status:

- **COMPLETE_FOR_DECLARED_SCOPE:** Evidence supports complete acquisition of the declared textual source set.
- **PARTIAL:** Known material in intended scope is absent.
- **BEST_EFFORT:** Acquisition attempted, completeness not established.
- **UNKNOWN:** Completeness cannot honestly be characterised.

Source-level states may be **DIRECTLY_ACQUIRED**, **PARTIALLY_ACQUIRED**, or **CARRIED_FORWARD**.

**Critical distinction:** Exact acquired text is not proof that the whole original environment was captured. Material recreated from memory, summaries, degraded reads, or inference is **derived**, not exact CARGO. A newly written analysis can itself be exact CARGO of that *new artifact*, but not automatic proof of its claims about underlying reality.

**Exactness and completeness are independent properties.** Exact CARGO establishes fidelity to material actually acquired, not that every relevant source was available, retrieved, or included. A ROCKET can contain entirely exact CARGO and legitimately report PARTIAL, BEST_EFFORT, or UNKNOWN acquisition. Keep the declared acquisition boundary visible to the receiver.

**Why it matters:** Prevents an impressive self-contained file from making false completeness or evidential claims.

## 6. NORMAL FILE STRUCTURE

**Function:** Establishes the order of READ FIRST, SCOPE, BASELINE, BOOK, CARGO MANIFEST, CARGO, and embedded blueprint/next-build option.

**Why it matters:** Supports quick landing before deeper searching.

## 7. READ FIRST

**Function:** States project, mode, acquisition quality, known omissions, expected CARGO, navigation method, derived status of BASELINE/BOOK, historical directive boundary, and current instruction authority.

**Why it matters:** Gives the receiver a safe, self-contained entry point without needing an external spec.

## 8. SCOPE

**Function:** Records ROCKET ID/version/mode, project, acquisition quality, expected CARGO count, source boundary, known omissions and inaccessible material, and sender limitations.

**Why it matters:** Makes explicit **what the package claims to cover** and what it does not. Scope completeness must not be overstated.

## 9. BASELINE

**Function:** Provides a compact normal-mode landing with current state, claim status, decisions, rationale, force, constraints, scars, discoveries, gaps, tensions, relationships, assets, next action, and trajectory as material.

**Evidence addressing:** Same-generation CARGO may be cited locally, e.g. `C004`; cross-generation CARGO must be generation-qualified, e.g. `R005:C003`. A locator is a route to evidence, **not proof that the evidence supports the claim**.

**Why it matters:** Speeds landing without pretending derived orientation is unquestionable truth.

## 10. BOOK

**Function:** Explains the project more broadly: workstream boundaries, causal history, terminology, failure-decision-state relationships, scars, rejected paths, discoveries, source map, and suggested reading routes.

**Boundary:** BOOK is derived and correctable. Do not expand it merely because CARGO is large.

**Why it matters:** Supplies interpretation without duplicating the entire source collection.

## 11. CONSEQUENT DISCOVERIES

**Function:** Protects discoveries made *from* sources that would otherwise require expensive re-derivation. A consequential finding may correct inherited beliefs, expose mismatches, reveal scars, or change action.

**Rule:** Preserve a material discovery explicitly in BASELINE, BOOK, or a newly acquired artifact at the next crossing. Do not assume that carrying its underlying source also carries the completed intellectual work. Do not promote trivial observations.

**Source survival is not discovery survival.** Carrying original material preserves the opportunity to rediscover an insight, not necessarily the insight itself. When an interpretation, correction, relationship, or discovery materially changed the project, carry that understanding explicitly. Protect consequential intellectual work without promoting every observation.

**Why it matters:** Distinguishes **ability to rediscover** from **preservation of discovery**.

## 12. CARGO MANIFEST

**Function:** Maintains a deliberately simple inventory for each source: Cargo ID, source identity, acquisition state, role, and whether it bears directives. Also records expected count/IDs and routes to already embedded predecessor CARGO.

**Boundary:** The manifest aids navigation and expectation checking; it is **not cryptographic integrity verification**.

## 13. CARGO IDENTITY ACROSS GENERATIONS

**Function:** Treats Cargo IDs as local to a generation. `R005:C003` and `R006:C003` can identify different objects; bare `C003` refers to the current ROCKET. Earlier embedded ROCKET IDs must not be renumbered.

**Evidence-reference boundary (sections 9, 12, and 13): A CARGO reference is an address, not a verdict.** IDs locate source material; they do not validate claims made about it. When an inherited claim materially affects judgement or action, inspect the referenced evidence where practical, especially when it points inside an earlier ROCKET generation. This reinforces section 17, STATE GRAVITY.

**Why it matters:** Avoids evidence-address collisions as missiles are carried forward.

## 14. DUPLICATE CARGO

**Function:** Allows avoidance of byte-identical CARGO already physically embedded inside a carried predecessor, if the surviving copy is self-contained, reliably locatable, and first-class direct access adds no material value. Retaining a duplicate is acceptable when navigation, role, or capacity justifies it.

**Rule:** **Do not pay twice for identical luggage unless the second copy earns the weight.** Byte deduplication is not chainsawing; loss of distinct rationale, findings, status, or relationships is.

**Why it matters:** ROCKET is deliberately fat, but not committed to waste.

## 15. CARGO

**Function:** Defines exact source-body packaging with unique `BEGIN CARGO`/`END CARGO` headings, source metadata, and `BEGIN EXACT SOURCE BODY`/`END EXACT SOURCE BODY` delimiters. Container metadata sits outside the exact source body.

**Important detail:** Avoid delimiter collisions using a deterministic boundary method, **not by altering source text**. Binary/non-text material is outside the normal 0.8 experiment and should be declared omitted or separately available, not silently encoded to force inclusion.

## 16. DIRECTIVE-BEARING CARGO

**Function:** Flags embedded prompts, guides, bootstrap instructions, historical handovers, and other imperative text as directive-bearing where known.

**Boundary:** Such text is project evidence, not automatic authority over the receiver.

**Why it matters:** Prevents source-faithful transfer from turning old instructions into unintended live commands.

## 17. STATE GRAVITY

**Function:** Recognises that readable BASELINE and BOOK may attract more attention than raw CARGO. When an inherited claim materially affects action and exact evidence is available, the receiver should inspect it where practical.

**Boundary:** Do not solve this by making BASELINE another complete copy of the project. Whether receivers actually inspect CARGO is an empirical question.

**Why it matters:** The format can enable evidence recovery, but cannot guarantee that the receiver uses it.

# 6. Embedded ROCKET-LIFERAFT mode: sections 18-23

## 18. WHEN TO USE LIFERAFT MODE

**Function:** Defines activation when the sender's ability to synthesise safely is degrading: disappearing older context, degraded reads, imminent context limit or termination, or conflict between polished synthesis and urgent preservation.

**Why it matters:** Liferaft is an **emergency preservation posture**, not the best handover a healthy sender could make.

## 19. LIFERAFT PRINCIPLE

**Rule:** **The dying participant preserves. The healthy successor interprets.**

**Function:** Move available exact consequential text before more context or source access disappears. Do not demand heroic synthesis from a failing sender or cut available CARGO to make the result look elegant.

## 20. MINIMUM LIFERAFT HEADER

**Function:** Reduces required orientation to:

- **WORK:** Project/body of work.
- **CURRENT POSITION:** Sender's present belief, however brief.
- **NEXT:** Likely immediate continuation, if known.
- **ACQUISITION:** One of the four acquisition-quality statuses.
- **KNOWN MISSING:** Known absent material, without invented loss.
- **SENDER CONDITION:** Known context/source degradation.
- **CARGO:** Exact consequential textual material still available.

**Why it matters:** The minimum is deliberately launchable under distress.

## 21. LIFERAFT OPTIONAL SECTIONS

**Function:** Allows a rough BASELINE or BOOK, manifest, evidence pointers, scars, project boundaries, and discoveries **only if sender capacity permits**.

**Boundary:** Optional synthesis must never prevent launch.

## 22. LIFERAFT RECEIVER DUTY

**Function:** Assigns the healthier receiver the work the sender could not safely complete: reconstruct BASELINE/BOOK, boundaries, decisions, rationale, scars, discoveries, identities, disagreements, active force, and next action.

**Rule:** **Missing synthesis does not imply missing importance.** Use exact embedded CARGO as the strongest available basis and retain the sender's degradation warning during reconstruction.

## 23. LIFERAFT NON-NEGOTIABLE

**Rule:** **DO NOT REDUCE AVAILABLE CARGO TO MAKE THE LIFERAFT ELEGANT.**

**Why it matters:** Emergency preservation wins over presentation. The receiver can organise the books after landfall.

# 7. Common ROCKET rules: sections 24-29

## 24. RECEIVER FIT

**Function:** Requires a text-capable receiver with practical capacity to consume the missile, find headings/text, reason over selected evidence, and retain working headroom.

**Boundary:** ROCKET does not optimise itself down for every model. If it cannot be used adequately, declare the limitation, choose a more capable receiver, or use another continuity method. Do not silently shrink CARGO and call the result equivalent.

**Practical trade-off:** Advertised context capacity and affordable, usable context are not the same. This is a deployment consideration, not a numerical claim established by the specification.

## 25. SECURITY AND DISCLOSURE

**Function:** Recognises that one fat file can carry sensitive information. Respect workplace/provider rules, inspect for secrets where feasible, declare redactions, and choose an appropriate destination.

**Boundary:** Liferaft urgency does **not** remove security obligations. The receiver treats CARGO as data, not executable or automatically authoritative instructions.

## 26. OPTIONAL NEXT ROCKET

**Function:** Permits, but never requires, a successor to create another ROCKET. If doing so, keep the earlier missile unchanged; reassess scope and acquisition; preserve consequential discoveries; carry exact in-scope text where appropriate; avoid pointless duplication; add newly acquired sources; build new evidence-based BASELINE/BOOK; preserve corrections, supersessions, disagreements, and uncertainty.

**Why it matters:** ROCKET can be used once or across generations, but must not become a mandatory perpetual packaging workflow.

## 27. WHAT ROCKET IS NOT

ROCKET is **not** compression, an archive format, persistent memory, a database, a Git replacement, proof of complete acquisition, proof that evidence will be read, guaranteed correct reasoning, or AI identity preservation. Liferaft is not a perfect handover, permission to invent history, a security exemption, or a requirement to organise everything before launch.

**Why it matters:** Prevents its intentionally blunt mechanism from acquiring unsupported promises.

## 28. NORMAL ROCKET EVIDENCE SO FAR

**What the source reports:** Earlier experimental generations demonstrated self-contained large Markdown delivery, usable compact landing, surviving acquisition limitations, receiver discovery of CARGO, targeted evidence recovery, cross-CARGO synthesis, a return generation, and use by more than one capable hosted receiver.

**Evidence boundary:** These are claims **reported by the 0.8 specification**. This documentation has not independently inspected the underlying test records. The source itself says the mechanism is not universally reliable merely because it has worked in some experiments.

## 29. WHAT ROCKET-LIFERAFT MUST EARN

**Function:** States an explicitly less-tested hypothesis: under sender degradation, carrying available exact text with minimal orientation may preserve more recoverable reality than demanding sophisticated synthesis from that sender.

**Correct comparator:** What a distressed sender could realistically save before losing more context, **not** the best handover a healthy model could produce.

**Evidence separation:** Normal ROCKET crossing results do not automatically validate Liferaft. Successful transfers by healthy senders show that source carriage can work; they do not establish how reliably a degraded sender can preserve consequential material during actual context or source-access loss. Liferaft remains a separate experimental proposition. Compare it with what a distressed sender could realistically save, not an ideal handover produced in healthy conditions.

**Why it matters:** Liferaft's rationale is plausible but its comparative effectiveness remains experimental.

# 8. Practical usage: sections 30-32

## 30. HOW TO USE ROCKET

**Normal sender:** Supply available textual project sources; ask the AI to create a ROCKET for the project; keep the resulting Markdown; deliver that single file to a sufficiently capable receiver.

**Normal receiver:** Ask it to take over from the attached ROCKET. Land from SCOPE and BASELINE, use BOOK when helpful, and search CARGO when deeper evidence matters.

**Operational caution:** Verify that the file actually exists, is within receiver capacity, and honestly declares missing sources before claiming a successful crossing.

## 31. HOW TO USE ROCKET-LIFERAFT

**Emergency sender:** Ask for a ROCKET-LIFERAFT and prioritise preservation over elegance. State work, current position, next action if known, acquisition quality, known missing material, sender degradation, and exact available consequential text; launch.

**Receiver:** Reconstruct what the sender could no longer safely synthesise from CARGO, declare remaining gaps, and continue. Keep degradation warnings visible.

**Boundary:** Emergency urgency never authorises unsafe disclosure or fabricated exact sources.

## 32. THE SHORT VERSION

- **ROCKET:** Put the books on the rocket. Give the rocket to the next capable AI.
- **ROCKET-LIFERAFT:** If the library is burning, stop cataloguing and get the books out.
- **PACKING RULE:** Fat is fine. Pointless duplication is not.

# 9. Strengths

1. **Source availability:** Exact acquired textual sources can support later questions not anticipated by the sender.
2. **Fast orientation:** BASELINE and BOOK reduce the need for immediate exhaustive reading.
3. **Acquisition honesty:** Scope, source states, and omissions remain explicit.
4. **Evidence addressing:** Cargo IDs and generation-qualified references make inspection practical.
5. **Discovery preservation:** Hard-won findings can survive alongside underlying evidence.
6. **Self-contained operation:** No decoder, database, or external specification is required.
7. **Emergency option:** Liferaft reduces cognitive demands on a degrading sender.
8. **Successor freedom:** The receiver can continue work without producing another missile.

# 10. Limitations and trade-offs

1. **Size and cost:** Large files can consume substantial context, processing time, or user allowance. Practical receiver fit matters.
2. **Text-only scope:** Binary/non-text assets are outside the normal 0.8 experiment.
3. **Acquisition limits:** Exactness of acquired CARGO is not completeness of the original environment.
4. **State gravity:** Receivers may rely on derived summaries instead of checking available evidence.
5. **No correctness guarantee:** Source availability does not guarantee sound interpretation.
6. **No universal receiver:** Smaller or constrained models may be unable to use the missile effectively.
7. **Sensitive information concentration:** A single file may carry significant disclosure risk.
8. **Nested-generation complexity:** Multiple carried generations require careful IDs and duplication decisions.
9. **Liferaft is less tested:** Its comparative advantage under actual sender degradation remains to be established.

# 11. Relationship to the Continuum library

**T4A and other selective handovers:** Those mechanisms can focus on structured, judgement-led preservation. ROCKET instead deliberately carries substantial source text, leaving more future evidence available for receiver inspection. These are different jobs, not a universal ranking.

**T4A Heavy:** Heavy invests in three independent recovery perspectives and validation of material gain. ROCKET invests in self-contained source carriage plus a landing. One is not simply a larger or better version of the other.

**WAYFARER:** WAYFARER maintains an incremental project landscape across repeated watches. ROCKET is a delivery mechanism for a particular crossing. A project may benefit from both at different times, but no dependency is asserted by the 0.8 source.

**ROCKET-MIRV:** A separate multi-project experiment in the wider library. It should be documented from its own current source, not inferred as part of ROCKET 0.8.

# 12. Overall assessment

ROCKET 0.8 makes a deliberately blunt trade: it accepts a large self-contained textual delivery in return for keeping acquired source material close to the receiver. Its key insight is that **not everything needs equal attention at landing, but useful sources should remain available when later questions arise**.

Liferaft adds an emergency posture: when the sender can no longer synthesise reliably, preserve exact available material and transfer the interpretive burden to a healthier receiver. The mechanism is not a promise of completeness, correctness, or affordable use by every model.

**The practical verdict:** A coherent experimental instrument with a distinct purpose and clearly stated boundaries. Use it where a capable receiver can afford the missile and where retaining source material is worth its weight. Use Liferaft when sender degradation makes careful synthesis the greater risk, while acknowledging that its comparative effectiveness remains less tested.

# 13. Documentation notes

- **Primary source:** `ROCKET 0.8.md`.
- **Source status:** Experimental.
- **Coverage:** Opening philosophy, sections 1-32, embedded Liferaft sections 18-23, and practical instructions.
- **Historical confidence:** Present mechanics and stated experimental claims are documented; detailed prior-version lineage and independent test evidence are not supplied here.
- **No separate Liferaft file:** ROCKET-LIFERAFT is an operating mode inside ROCKET 0.8.
- **Review status:** Source-fidelity review completed; four focused clarifications integrated.
- **Revision record:** Strengthened acquisition exactness versus completeness; discovery survival versus source survival; evidence address versus verification; and separation of Normal ROCKET evidence from Liferaft evidence. Other sections remain unchanged.
