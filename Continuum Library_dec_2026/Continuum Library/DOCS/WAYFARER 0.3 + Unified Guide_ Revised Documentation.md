# WAYFARER 0.3 and Unified WAYFARER Guide
## Continuum Library: Tool and Guide Documentation

**Documentation status:** Initial source-grounded draft  
**Sources:** `WAYFARER_0.3_ACE_BLADE_CANDIDATE.md` and `UNIFIED_WAYFARER_0.3_ACE_BLADE_GUIDE.md`  
**Scope:** Two separate artifacts, documented together without merging their identities.

---

# PART I: WAYFARER 0.3

## 1. Identity and purpose

**Name:** WAYFARER 0.3  
**Subtitle:** Bootable Incremental Multi-AI Project Continuity Platform  
**Status:** Experimental Candidate / Second-Eyes Review  
**Default:** One self-contained Wayfarer  
**Use case:** Long-lived projects worked on incrementally by rotating intelligences.

Wayfarer is neither a larger Tape nor primarily a point-in-time crossing instrument. It is a **persistent intellectual project landscape with a portable boot surface**. The project remains while participants rotate. Its fundamental time model is repeated watches: one participant works, checkpoints material change, and leaves the project ready for the next.

Two questions govern it:

- **Incremental:** What materially changed during my watch?
- **Transport:** What must survive for the next participant to resume the Wayfarer loop?

The successor should land, understand the present, work, retrieve depth selectively, checkpoint material change, and hand onward without ingesting the whole past.

## 2. Why it exists

Point-in-time handovers can help a successor cross a context boundary. A long-lived project has a different maintenance problem: successive participants should not repeatedly rebuild the entire useful state from scratch. Nor should preserving history turn the active workspace into an archive nobody can navigate.

Wayfarer addresses this by separating an immediately usable landing and current working surface from deeper recoverable territory, and by updating **consequential changes** rather than mechanically rewriting the project at each watch. It aims for graceful degradation when rich files, search, indexes, or storage cannot accompany the next participant.

## 3. Historical position and evidence limits

The supplied operational file is explicitly labelled **0.3** and **Experimental Candidate / Second-Eyes Review**. Its filename includes `ACE_BLADE_CANDIDATE`. These are source facts, not evidence of ratification. The supplied pair does not contain a change log establishing when sections 00-18 were introduced, what 0.1 or 0.2 contained, or which collaborator proposed a particular mechanism. Those details should not be invented.

The current design is clearly related in purpose to Continuum's concern with recovering useful work across changing AI participants, but its distinctive focus is **incremental project life between crossings**, not simply a more comprehensive transfer package. The operational file itself names T4A for ordinary point-in-time crossing and `T4A_FULL` for major/high-assurance crossing. Do not silently replace that literal source name with a different current library label without checking lineage.

## 4. Operating architecture

Wayfarer has four cooperating ideas:

1. **Boot surface:** LANDING and NOW provide sufficient orientation and current work without a compulsory full-history read.
2. **Navigable depth:** MAP, DEPTH, EPISODES, RELATIONSHIPS, and SCARS preserve intellectual history and source routes without flooding active attention.
3. **Incremental lifecycle:** Watches begin, perform project work, checkpoint material change, and end with current surfaces refreshed.
4. **Survival:** A self-contained primary artifact and portable checkpoint preserve resumption if richer infrastructure cannot cross.

This is a conceptual explanation of the present architecture, not a claim about the chronological order in which it was designed.

## 5. Section-by-section explanation

### 00_BOOT

**Function:** Establish truthful initial conditions. Load reality first, declare gaps, and treat a successor as a new participant using inherited artifacts. The document makes no subjective identity-continuity claim. Past conclusions are evidence rather than authority; source reality arbitrates disputes.

**Why it matters:** Without this boundary, a fluent successor might mistake inherited interpretation for verified reality or confuse preservation of project work with preservation of a predecessor.

**Historical note:** The source establishes this rule in 0.3, not its first appearance in the lineage.

### 01_LANDING

**Function:** Supply enough to identify the project, why it matters, its current position, active force, load-bearing understanding, uncertainty, possible next actions, and routes to deeper evidence.

**Sufficiency test:** Useful work can begin without reading the whole landscape. If a question cannot be answered, declare the missing reality rather than manufacturing completeness.

**Why it matters:** A project can have abundant files but no usable entry point. LANDING protects the receiver's ability to begin.

### 02_NOW

**Function:** Maintain a compact current working surface: state, goals, pressures, constraints, decisions and reasons, uncertainty, tension, viable actions, trajectory, and important assets/routes where material.

**Boundary:** NOW is not accumulated history. Historical detail belongs behind the landing when it can be recovered selectively.

**Why it matters:** It prevents current orientation from being buried under every previous watch.

### 03_MAP

**Function:** Make the wider intellectual landscape navigable. Destinations can include episodes, research, experiments, decisions, evidence, rejected paths, artifacts, repositories, datasets, historical branches, and external resources.

**Mechanics:** A map may consist of links, filenames, an index, search guidance, retrieval instructions, or another environment-appropriate form. No map format is mandatory.

**Boundary:** Map only what improves orientation or retrieval. Navigation infrastructure is not valuable merely because it exists.

### 04_DEPTH

**Function:** Distinguish **ACTIVE**, **AVAILABLE**, and **ARCHIVE** as functional attention states, not mandatory storage tiers.

- **ACTIVE:** Needed for present work.
- **AVAILABLE:** May materially help when the work reaches it.
- **ARCHIVE:** Recoverable without competing for current attention.

**Why it matters:** Important history need not occupy active context. LANDING and NOW remain sufficient while deeper fidelity can be consulted when needed.

### 05_EPISODES

**Function:** Preserve meaningful intellectual episodes when something materially changes, rather than retaining conversation indiscriminately.

An episode may capture the problem, work, evidence, discovery, changed understanding, decisions, failures, relationships, tension, and consequences. The preferred shape is **Problem → Work/Experiment → Discovery → Change**.

**Boundary:** Do not maintain a diary by default. A watch without material change need not produce an episode.

**Checkpoint versus episode:** Checkpointing and episode creation are separate judgements. A checkpoint refreshes usable project continuity when material change occurs; an episode preserves the history of a consequential development when that history would otherwise be expensive to reconstruct. Not every checkpoint requires an episode, and neither should be created merely because a watch ended.

### 06_RELATIONSHIPS

**Function:** Preserve dependencies, causal effects, contradictions, constraints, evidence-to-interpretation links, and routes connecting current work to deeper sources.

**Why it matters:** A project is more than a set of files. Separately preserved facts can lose their significance if their interactions disappear.

**Boundary:** Do not manufacture structure unsupported by reality.

### 07_KNOW

**Function:** Maintain epistemic separation when it matters:

- **OBSERVED:** Directly established.
- **INTERPRETED:** Currently believed meaning.
- **PROPOSED:** Possible consequence or next action.

**Why it matters:** Uncertainty and disagreement are themselves continuity. Preserve observation when interpretations may change; declare gaps rather than converting them into certainty.

### 08_SCARS

**Function:** Preserve expensive lessons, including failures, rejected paths, disproven assumptions, recurring traps, late constraints, and damaging collapses of important distinctions.

**Key rule:** Preserve the reason, not just the prohibition. A scar is not permanent law. Ask whether a surviving explanation still deserves influence.

**Why it matters:** The next participant should avoid needless re-derivation without becoming trapped by stale authority.

### 09_OPEN_WORK

**Function:** Keep open questions, tensions, competing interpretations, missing evidence, blocked paths, alternatives, and next actions visible.

**Boundary:** Do not force closure merely for neatness. Preserve at least one viable continuation path when one exists.

**Why it matters:** Unresolved work is a legitimate project state, not necessarily a defect.

### 10_CAPABILITY_AND_EXTERNALISATION

**Function:** Inspect actual receiving-environment capabilities, including context, files, search, retrieval, computation, temporary workspace, durable storage, connectors, large context, and indexing/database facilities.

**Mechanics:** Use helpful capabilities without making rich infrastructure mandatory. Temporary computation is a workbench, not durable continuity. Checkpoint consequential state before temporary state becomes expensive to lose; prefer portable durable representations.

**Why it matters:** A platform that works only with the original environment cannot reliably survive rotating participants.

### 11_SINGLE_FILE_DEFAULT

**Function:** Default to one self-contained primary Wayfarer. The primary artifact is the landing point, not merely an index, and must remain independently bootable.

**Split only when useful:** Additional files should materially improve source fidelity, retrieval, navigation, independent reuse, or a usable active surface. Supporting artifacts must be navigable from the primary artifact and need not all be ingested before work.

**Graceful degradation:** Rich workspace → navigable corpus → primary Wayfarer → compact LANDING + NOW → essential orientation.

**Independent bootability:** The primary Wayfarer is not merely a directory or index. It must carry sufficient project reality for a capable successor to orient and begin useful continuation even if supporting files are unavailable. Additional artifacts can improve depth, fidelity, and recovery, but must not be hidden prerequisites for landing. A large supporting collection does not itself establish successful continuity.

**Why it matters:** Artifact proliferation should not make resumption depend on an inaccessible file collection.

### 12_LIFECYCLE

**Function:** Define the recurring watch process rather than a one-off handover.

**INITIALISE:** Create a bootable landscape with LANDING, NOW, OPEN_WORK, essential routes, and sufficient deeper structure. Do not build an archive before work begins.

**BEGIN_WATCH:** Land, read NOW and OPEN_WORK, inspect available capabilities, and retrieve only the depth relevant to the task.

**WORK:** Do the project. Use the landscape as support, not as the main activity. Exploit temporary tools where useful without depending on them for continuity.

**CHECKPOINT:** Ask **what materially changed during my watch?** Changes may involve state, evidence, understanding, assumptions, decisions, relationships, experiments, scars, constraints, open work, trajectory, or source routes. **No material change** is valid. Do not create an episode to prove work occurred.

**END_WATCH:** Refresh only what changed; leave NOW and OPEN_WORK accurate and preserve new material scars, episodes, relationships, evidence status, and routes. Avoid full rewrites for ceremony.

**REBASE:** Reduce active burden while protecting current state, force, understanding, tension, open work, decisions, trajectory, scars, and recovery routes. Move inactive but valuable history behind the landing; retire redundancy, dead notes, obsolete routes, and absorbed scaffolding. **Rebase attention, not historical truth.**

**TRANSFER:** Pass Wayfarer onward for continued work on the same long-lived project. Derive an ordinary T4A or, as named in the source, `T4A_FULL` when a point-in-time crossing better fits.

**RECOVER:** If the full workspace cannot travel, use PORTABLE CHECKPOINT, resume the loop, and reconnect deeper territory when available.

**Historical note:** These are the lifecycle stages in 0.3. The source does not identify which were added in earlier revisions.

### 13_PORTABLE_CHECKPOINT

**Status:** Native constrained-survival layer.

**Function:** Preserve enough to resume when the full Wayfarer, supporting artifacts, or infrastructure cannot cross. Material elements may include LANDING, NOW, force, understanding, gaps, OPEN_WORK, viable actions, scars, relationships, asset routes, and minimum useful MAP.

**Success condition:** A receiver with only the checkpoint can land, understand NOW, resume useful work, identify missing material, reconnect depth later, and continue checkpointing changes.

**Boundary:** The checkpoint must be independently bootable; deeper supporting material remains optional. It protects **resumption**, not archival completeness. Valid work done from the checkpoint should not be discarded when richer territory returns.

### 14_PROTECTED_CONTINUITY

**Status:** Experimental constrained-transport option.

**Function:** Protect continuity whose loss would make resumption generic, incorrect, misdirected, or expensive to reconstruct **when checkpoint capacity itself is the bottleneck**.

**Mechanics:** Prefer ordinary concise language where adequate. Use protected payload techniques only if ordinary concision would materially damage expensive meaning. A payload must remain expandable under receiving constraints; the handle is transport, recovered meaning is continuity.

**Boundary:** Protected continuity supplements, not replaces, the portable checkpoint. Do not operate primarily through payload identifiers after expansion. Compression need not be uniform when loss costs differ.

**Exceptional activation:** Protected continuity is not Wayfarer’s normal operating representation or a general-purpose compression alternative. Consider it only when the checkpoint’s own transport capacity threatens consequential understanding. Prefer ordinary concise language whenever it preserves the required meaning. The portable checkpoint remains the landing, and any protected payload must remain expandable under the receiving constraints.

### 15_BOOTABILITY

**Function:** Define an operational rather than numerical test. A capable participant should identify the project and its importance, recover current state and force, recognise gaps and tensions, find viable work and deeper sources, and continue without reading everything.

**Primary versus checkpoint:** A primary Wayfarer should survive loss of deeper landscape. A portable checkpoint should support a useful subset of the loop without rich terrain.

**Failure boundary:** If the primary Wayfarer disappears, a pile of supporting files is not automatically successful continuity. **Bootability is an operational property, not a checklist score.**

### 16_FAILURE_MODES

The instrument names fourteen specific failure modes. Each is a warning about how continuity machinery can displace useful project work:

1. **Archive Gravity:** Preserved volume is mistaken for continuity quality.
2. **Map Tourism:** Navigation structure grows faster than useful territory.
3. **Workspace Dependency:** Continuation relies on infrastructure unavailable to successors.
4. **Landing Erosion:** LANDING and NOW become too thin because important meaning is pushed into deeper files.
5. **Attention Flood:** Successors are encouraged to read everything before acting.
6. **Chainsaw Compression:** Tidiness destroys distinctions, rationale, uncertainty, causality, or scars.
7. **Interpretive Dominance:** A compelling explanation reshapes independent evidence around itself.
8. **Artifact Proliferation:** Supporting files multiply without distinct fidelity or retrieval value.
9. **Stale Authority:** Historical explanation keeps governing after its reason ceases to apply.
10. **Checkpoint Sediment:** Every watch appends without refreshing active state.
11. **Watch Theatre:** A checkpoint or episode is produced merely because a watch happened.
12. **False Incrementality:** Every participant rewrites full state despite nominal incremental operation.
13. **Transport Dominance:** Transfer machinery overtakes the continuity it should protect.
14. **Compliance Theatre:** A complete-looking structure conceals missing project reality.

**Why it matters:** These are practical diagnostic names, not extra mandatory modules. They help distinguish a genuinely usable landscape from one that merely appears organised.

### 17_GOVERNANCE

**Function:** Protect truthful inheritance and successor freedom. The successor inherits work, not identity, and need not reproduce personality, voice, reasoning style, limitations, preferred structure, or conclusions.

**Hard boundaries:** Do not invent unknown reality; claim subjective continuity; fake files, exports, tests, evidence, or tool results; silently turn gaps into facts; drop live force for elegance; or require unavailable infrastructure.

**Method freedom:** A participant may adapt, simplify, extend, or replace Wayfarer if that materially improves continuity. **Freedom over method. Discipline over truth.**

### 18_CONTINUE

**Function:** Reaffirm the preferred loop: initialise once, begin watch, work, checkpoint material change, end watch, and hand to the next participant. Rebase when burden grows; use portable checkpoints when rich landscape cannot cross; use protected continuity only when checkpoint transport is destructive; derive T4A or `T4A_FULL` when appropriate.

**Success:** Rotating intelligences work on one persistent project without repeatedly reconstructing its entire useful state. Leave the project more understandable, navigable, recoverable, and ready for the next watch.

### MOTTO

The closing motto collects the operational commitments: trust intelligence, preserve reality, keep the project persistent across rotating participants, make landing sufficient and depth navigable, checkpoint material change, protect resumption, declare gaps, preserve successor freedom, and continue the work.

## 6. Practical usage example

**Illustrative scenario, not a recorded test:** A project passes from AI A to AI B. AI A has run an experiment that disproves an assumption and changes the next task.

1. AI A records the observed result separately from its interpretation in KNOW.
2. It updates NOW with the changed constraint and OPEN_WORK with the next viable investigation.
3. It records an EPISODE because the experiment materially changed understanding.
4. It preserves a SCAR if the failed assumption would be expensive to rediscover, including why it failed.
5. It updates MAP only if a new source route is needed.
6. AI B reads LANDING, NOW, and OPEN_WORK, retrieves the experiment if needed, and continues.
7. If only a constrained transfer is possible, AI A prepares a bootable PORTABLE_CHECKPOINT rather than requiring the whole landscape.

A watch involving only routine activity and no material change need not produce a new episode or historical entry.

## 7. Strengths, trade-offs, and limits

**Strengths:** Explicit incremental model; useful landing without full-history ingestion; recoverable causal depth; single-file default; honest uncertainty; portable survival; successor freedom; named anti-patterns; resistance to ceremonial checkpointing.

**Trade-offs:** A persistent landscape still needs disciplined maintenance; source routes may break; a primary artifact can become stale; important changes may be missed; independence and correctness cannot be guaranteed; a rich environment can tempt overengineering. The source labels the instrument experimental, so operational effectiveness should not be asserted as proven solely from the specification.

---

# PART II: UNIFIED WAYFARER GUIDE

## 8. Identity and relationship to the platform

**Filename:** `UNIFIED_WAYFARER_0.3_ACE_BLADE_GUIDE.md`  
**Internal heading:** `UNIFIED WAYFARER GUIDE 0.1`  
**Subtitle:** Incremental Continuity for Long-Lived AI Work.

**Version-label discrepancy:** The filename suggests 0.3, while the internal heading explicitly says 0.1. This documentation preserves both labels without assuming which should govern or silently repairing the file. The source provides no version lineage explaining the discrepancy.

The guide is a concise, principle-driven companion to the operational Wayfarer platform. It expresses the same long-lived project model in nine verbs. It is **not** the same artifact as the 00-18 operational candidate and does not itself prescribe that full platform structure.

## 9. Guide sections

### LAND

Give an arriving participant enough orientation to know the project and its significance, present state, live force, consequential understanding, uncertainty, open work, and routes to deeper sources. A sufficient landing allows useful work before exhaustive history review.

**Relation to platform:** Closely aligns with 01_LANDING, 02_NOW, and 09_OPEN_WORK. The guide states the judgement principle; the platform supplies named working surfaces.

### WORK

The continuity platform exists to support project work. Retrieve additional depth when it improves evidence, understanding, judgement, or action. Use available context, files, search, computation, temporary workspaces, durable storage, and connectors intelligently, but do not require rich infrastructure. Temporary capability is a workbench, not continuity.

**Relation to platform:** Aligns with 10_CAPABILITY_AND_EXTERNALISATION and the WORK stage of 12_LIFECYCLE.

### CHECKPOINT

At a useful boundary ask what materially changed. Preserve consequential shifts in state, evidence, understanding, interpretations, decisions, constraints, relationships, scars, uncertainty, open work, trajectory, and asset routes. **No material change** is a valid result; do not manufacture history merely because activity occurred.

**Relation to platform:** Aligns with 05_EPISODES and the CHECKPOINT and END_WATCH stages of 12_LIFECYCLE.

### KNOW

Distinguish OBSERVED, INTERPRETED, and PROPOSED when consequential. Preserve uncertainty and disagreement. Reconsider whether inherited explanations still deserve influence.

**Relation to platform:** Aligns with 07_KNOW and 08_SCARS, including the warning against stale authority.

### NAVIGATE

Keep active orientation small enough to work from and deeper intellectual history selectively recoverable. Preserve meaningful episodes and relationships instead of accumulating indiscriminate conversation. Use whatever navigation structure genuinely helps; do not build a museum.

**Relation to platform:** Aligns with 03_MAP, 04_DEPTH, 05_EPISODES, and 06_RELATIONSHIPS.

### REBASE

Reduce active burden without destroying recoverability. Keep current reality, force, understanding, open work, tensions, trajectory, scars, and routes visible; move inactive valuable depth behind the landing; remove redundancy, obsolete routes, dead state, and absorbed scaffolding. **Rebase attention, not history.**

**Relation to platform:** Aligns with REBASE in 12_LIFECYCLE and the single-file/depth principles.

### SURVIVE

Assume contexts end, participants disappear, and infrastructure changes. Preserve a portable state sufficient to land, understand the present, recognise gaps, continue work, find next actions, and recover depth later. Protect expensive continuity preferentially under constrained transport. Resumption, not archival completeness, is the objective.

**Relation to platform:** Aligns with 11_SINGLE_FILE_DEFAULT, 13_PORTABLE_CHECKPOINT, 14_PROTECTED_CONTINUITY, and 15_BOOTABILITY.

### SUCCEED

The successor inherits the project, not the predecessor's personality, voice, reasoning style, limitations, preferences, methods, or conclusions. It may correct errors, reopen assumptions, and discover better approaches. Continuity should reduce re-derivation without reducing successor intelligence.

**Relation to platform:** Aligns with 00_BOOT and 17_GOVERNANCE.

### CONTINUE

Land, work, retrieve depth when useful, checkpoint material change, keep open work visible, rebase when needed, preserve portable survival, and leave the project more understandable and ready for the next participant. The closing statement is: **The project remains. Participants rotate.**

**Relation to platform:** Aligns with 18_CONTINUE and the overall lifecycle.

## 10. How to use the guide

Use the guide as a lightweight judgement aid when working with long-lived AI projects. It can help a participant decide whether the landing is sufficient, whether deeper retrieval is worthwhile, whether a checkpoint is warranted, and whether active material should be rebased. It should not be mistaken for a completed project artifact or proof that a particular project's reality has been preserved.

Its compactness is an advantage for orientation, but it does not replace the operational platform's explicit mechanisms when those are needed.

---

# PART III: THE TWO ARTIFACTS TOGETHER

## 11. Division of responsibilities

| Question | WAYFARER 0.3 platform | Unified WAYFARER Guide |
|---|---|---|
| What is it? | Experimental operational project continuity platform | Concise principle-driven companion guide |
| Time model | Repeated watches with material-change checkpoints | Land, work, checkpoint, and continue |
| Current surface | Explicit LANDING, NOW, OPEN_WORK | Sufficient landing and visible work |
| Deeper history | MAP, DEPTH, EPISODES, RELATIONSHIPS, SCARS | NAVIGATE and REBASE principles |
| Constrained survival | PORTABLE_CHECKPOINT; optional PROTECTED_CONTINUITY | SURVIVE guidance |
| Verification | Operational bootability and failure modes | Judgement-led sufficiency |
| Identity | 0.3 experimental candidate | Filename 0.3; internal heading 0.1 |

They should be documented together because they share a philosophy, but **not merged into one supposed source document**. The platform defines explicit mechanisms; the guide offers a shorter way to reason about the same kind of work.

## 12. Relationship to other Continuum tools

- **T4A:** The Wayfarer platform explicitly allows deriving ordinary T4A for a point-in-time crossing. Wayfarer's native purpose is persistent incremental project continuity rather than a single transfer.
- **T4A_FULL:** The platform names this as the option for a major/high-assurance point-in-time crossing. Whether that label is identical to a particular current T4A Heavy release requires separate lineage confirmation.
- **Continuity Principles:** Conceptually aligned around reality, understanding, recoverability, judgement, and successor freedom. This is a comparison of documented purposes, not a proven direct design lineage.
- **Unified Continuity Guide:** Shares concerns with successor-facing recovery, but Wayfarer's recurring watch model and persistent landscape are its distinctive operational focus.

## 13. Choosing what to use

- **Continuing one long-lived project across rotating AIs:** Use the Wayfarer platform when the ongoing landscape and incremental checkpoint cycle are valuable.
- **Wanting lighter guidance for a participant:** Use the Unified Wayfarer Guide to support judgement without imposing the platform's full structure.
- **Needing an ordinary point-in-time crossing:** Derive T4A from the current landscape if appropriate.
- **Needing a major/high-assurance crossing:** Consider the heavier crossing mechanism identified by the operational source, verifying the intended current instrument/version.
- **Losing rich infrastructure:** Carry an independently bootable portable checkpoint; use protected continuity only if checkpoint transport itself threatens expensive meaning.

## 14. Combined assessment

The pair is coherent in its central idea: **preserve a project across successive contributors without making each new participant reconstruct all prior work or obey a predecessor's method**. The operational candidate makes that idea concrete through working surfaces, navigable depth, watch lifecycle, portable checkpoints, bootability, and explicit failure modes. The guide expresses it in a compact sequence of judgements.

The key design trade-off is maintenance versus recoverability. Too little preserved context causes re-derivation; too much active history causes attention flood; too much structure causes map tourism and artifact proliferation. Wayfarer's proposed answer is a sufficient landing, selective depth, and checkpoints only when material change occurs.

This is an **explanation of the specified design**, not evidence that a multi-watch deployment has been successfully tested.

## 15. Documentation notes and outstanding history

**Verified from supplied files:** Current section structure, operational rules, candidate status, guide's nine sections, and filename/internal-heading discrepancy.

**Not established by supplied files:** Precise 0.1-to-0.3 version evolution; origin dates for individual mechanisms; whether the guide's internal 0.1 heading is intentional; ratification; test outcomes; exact mapping between `T4A_FULL` and current Heavy releases.

**Suggested historical follow-up, only if earlier artifacts become available:** Compare versions and record actual changes without retroactively assigning invented motivations.

**Documentation status:** Reviewed draft with three focused operational clarifications integrated.

**Revision record:** Clarified checkpoint versus episode; strengthened independent primary bootability; and made protected continuity’s exceptional activation explicit. All other content and the two-artifact structure are preserved.
