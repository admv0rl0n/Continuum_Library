# POSTMAN 0.1
## Continuum Library: Tool and Guide Documentation

**Source:** `Postman_0.1.md`  
**Name:** POSTMAN (working codename)  
**Status:** Experimental  
**Classification:** Cross-environment continuity checking procedure  
**Output:** OUTGOING VIEW and an incoming comparison/check, using existing continuity artifacts where available  
**Documentation status:** Initial source-grounded draft

---

# 1. What is POSTMAN?

POSTMAN helps ongoing work cross between AI participants, sessions, models, and working environments that may not share the same context, memory, source access, files, retrieval, permissions, or tools. Its job is not to rewrite a project's history or replace a good handover. It establishes a **small, inspectable crossing surface**: what the outgoing participant actually knew or could access, what must be carried, and what the incoming participant can independently establish before continuing.

The central distinction is **the outgoing view is not the incoming view**. Even when both participants have the same source names, they may have different versions, access levels, evidence, or capabilities. POSTMAN makes those differences visible when they matter to the next action.

Its compact motto is **Send. Check. Carry on.**

# 2. Why does POSTMAN exist?

A handover may accurately describe a project yet still fail at the crossing because its receiver cannot inspect a source the sender opened, cannot resolve a temporary reference, has a different file version, or inherited a summary without the underlying evidence. Conversely, the receiver may find newer or stronger evidence than the sender had.

POSTMAN protects against assuming identical environments. It records **access and evidence status**, not just source names. It then asks the receiver to check consequential sources, compare views, correct material differences where justified, and proceed without demanding exhaustive verification of everything.

This is a **crossing procedure**, not a replacement for T4A, Unified, or another project continuity artifact. When good continuity already exists, reference it rather than reproduce it.

# 3. Historical position and evidence limits

The supplied instrument identifies itself as **POSTMAN 0.1**, a working codename, with **Experimental** status. It contains no earlier-version history or record of why particular labels were introduced. The section explanations below describe the current design and the problems each part addresses, **not a verified chronological origin story**.

The tool belongs functionally alongside Continuum's transport and recovery instruments, but its distinctive responsibility is **verifying the crossing between unequal views**, rather than deciding the whole content of a handover.

# 4. Operating philosophy

1. **Reality before assumption:** Report what was directly inspected, what is inherited indirectly, and what remains unknown.
2. **View-specific evidence:** An outgoing `OPENED` status does not make a source `OPENED` for the receiver.
3. **Proportionate checking:** Inspect sources that can materially change the intended next action; do not demand a full-project audit.
4. **Existing continuity remains useful:** Do not regenerate a project history already carried by an appropriate artifact.
5. **Difference is not automatically error:** Distinct views may differ legitimately; agreement is not verification.
6. **Rebase only on material evidence:** Preserve valid inherited state and correct what current evidence actually changes.
7. **Current user authority:** The outgoing participant's proposed next action is inherited evidence, not an instruction that overrides the present request.
8. **No invented technical explanations:** Record observed view differences without claiming to know why a platform or model produced them.

# 5. Detailed section guide

## WHAT THIS TOOL IS

**Purpose:** Introduces POSTMAN as a transfer and checking aid for ongoing work. The outgoing AI describes its work, sources, actual access, and fragile material; the incoming AI establishes its own view, checks consequential differences, and continues from the strongest supported state.

**Why it matters:** Prevents a successful-looking handover from masking a failed source crossing. POSTMAN does not require shared memory, tools, or files.

## PURPOSE

**Purpose:** Defines a narrow crossing surface rather than a new handover format.

**Mechanics:** The outgoing view must be explicitly carried if it would not survive automatically. Missing or incomplete outgoing material must be declared. Report only differences that the available evidence can actually establish.

**Important boundary:** If a current handover already contains project state, cite it and record only what POSTMAN additionally needs for a safe crossing.

## OUTGOING VIEW

**Purpose:** Establish the provenance and limitations of the sender's account.

**Fields:** Written by (intelligence/model and environment, if known), as-of date/time, and view basis: active context, directly inspected sources, retrieved material, inherited summaries, or a combination.

**Why it matters:** The receiver needs to distinguish a recent direct view from a reconstruction based on memory or inherited summaries.

## WORK

**Purpose:** State what work is crossing, its current state, active force and basis, and next useful action.

**Mechanics:** Warn if newer activity may exist outside the sender's view. If several substantial projects are visible, name the primary project and selection basis, and briefly identify the others without merging them.

**Boundary:** Reference existing continuity material under IMPORTANT SOURCES instead of duplicating its contents.

## IMPORTANT SOURCES

**Purpose:** Record only sources materially needed to cross and continue, with enough identity and access detail to prevent false confidence.

**Possible fields:** Human-readable name, purpose, durable location/retrieval route, distinguishing identity (version, full path, repository reference, modified date, stable URL), status (current, superseded, historical, unknown), and access label.

**Access labels and their meanings:**

| Label | What it establishes | What it does not establish |
|---|---|---|
| `OPENED` | The outgoing participant directly inspected the material needed for the stated purpose | Complete source acquisition, authority, identity certainty, or verified claims |
| `EXCERPT` | Only part of the needed source text was directly visible, including verbatim previews/snippets | Full-source inspection |
| `EXISTS` | Existence was established, without inspecting source contents | Knowledge of the contents |
| `INDIRECT` | Knowledge comes through memory, earlier conversation, another AI, or a summary | Fresh direct inspection |
| `INACCESSIBLE` | A known access barrier prevents inspection in this view | That the source is globally unavailable |
| `NOT CHECKED` | Access has not been established | That access is blocked |
| `UNSAVED` | Consequential material exists only in the outgoing environment, with no known durable copy | That it will survive transfer |

**Important qualifications:** An earlier direct inspection that has been condensed or is no longer directly available must be declared; use `INDIRECT (own earlier read)` if the current claim relies only on memory of it. A paraphrase is `INDIRECT`, not `EXCERPT`. A title, path, or search hit without source content is `EXISTS`, not `EXCERPT`.

**Durability:** Temporary paths, session-local handles, transient attachment IDs, and tool-result references are not durable routes unless the incoming environment can resolve them.

**Access classification is not evidence verification.** `OPENED` means the outgoing participant directly inspected material needed for a stated purpose. It does not prove complete acquisition, correct source identity, authority, or the truth of claims based on the source. Each participant classifies access from its own view: the sender's `OPENED` cannot be inherited as the receiver's `OPENED`.

**UNSAVED requires preservation where possible.** If consequential material exists only in the outgoing environment, first attempt to save it durably where the successor can access it. If that is unavailable, explicitly carry the necessary material in or alongside the OUTGOING VIEW. Merely marking it `UNSAVED` does not make it survive. Declare any remaining loss or uncertainty.

**Why it matters:** The list is a sender-view inventory, not necessarily complete. The receiver may discover additional consequential sources.

## VIEW LIMITS

**Purpose:** Declare limitations affecting what the sender could know or preserve.

**Examples:** Condensed context; earlier source reads no longer directly available; missing files/history; temporary workspace; uncertain tools or versions; permission boundaries; searches that failed, were truncated, or were never run; and other material not known to survive.

**Why it matters:** A failed or omitted search is not evidence that something does not exist. Do not invent what may have been lost.

## CROSSING RISKS

**Purpose:** Identify consequential misunderstandings likely if the receiver assumes its view matches the sender's.

**Examples:** Treating a temporary file reference as durable, accepting an outdated version as current, or interpreting a remembered summary as fresh source inspection.

**Boundary:** Name material risks, not every conceivable problem.

## INCOMING VIEW

**Purpose:** Establish that the receiver is a new participant using inherited material, not a continuation of the sender's source access or memory.

**Rule:** The outgoing source list is evidence from another view, not a complete inventory or proof of receiver access.

**Why it matters:** A source opened by the sender must be labelled anew based on what the receiver can actually inspect.

## CHECK THE CROSSING

**Purpose:** Verify the subset of sources that could change the next action or materially change trust in inherited state.

**Mechanics:** Apply the same access labels independently. Reopen consequential sources when practical. Less consequential items can remain `NOT CHECKED` as a group. Where evidence is missing, identify the specific gap and the smallest useful means to supply or verify it.

**Verification is action-dependent, not inventory-dependent.** Prioritise sources and claims that could materially change whether or how the intended next action proceeds. Unrelated sources may remain `NOT CHECKED` without invalidating the crossing. Safe work can continue despite unrelated gaps; defer only an action materially dependent on missing evidence until sufficiently resolved.

**Why it matters:** POSTMAN seeks a sufficient, honest basis for the intended action, not a ceremonial full-source audit.

## VIEW DIFFERENCES

**Purpose:** Record only material differences between the sender and receiver.

**Examples:** Source available to only one side; newer or stronger evidence; conflicting identity/version; inherited claim unsupported by current evidence; substantial project visible in only one view; context loss; or relevant capability/environment differences.

**Boundaries:** Difference does not automatically mean error. Agreement does not automatically mean verification. A difference's technical cause may remain unknown.

## REBASE IF NEEDED

**Purpose:** Correct inherited working state when current evidence materially changes it.

**Mechanics:** Keep valid material, correct invalid claims, mark superseded state without erasing its history, preserve material disagreement and uncertainty, and establish a current working baseline.

**Boundary:** Do not rebase for style, wording, or interpretation differences alone.

## CONTINUE

**Purpose:** Confirm the receiver can act responsibly.

**Questions:** What work is continuing? What has force and why? Which sources are actually inspectable? What is indirect? What materially differs? What needs verification before the next action? What is that next useful action?

**Decision rule:** Apply the check to the **intended next action**, not the entire project. Continue with work that does not depend on unresolved material gaps, including verification work itself. Defer an action only when a gap could materially change whether or how it should be taken.

**Authority:** The current user's request governs; the outgoing proposed next action is inherited evidence, not a command.

## BOUNDARY

**Purpose:** Prevent overclaiming about why the two views differ.

**Possible factors:** Context, memory, supplied material, retrieval, permissions, tools, model capability, working environment, session state, or other causes.

**An observed difference is not a diagnosis.** POSTMAN may establish that one participant inspected a source while another cannot, or that available evidence differs, without establishing why. Record the difference and its practical consequences. Do not attribute it to context loss, model capability, permissions, retrieval behaviour, or platform mechanics without supporting evidence.

**Rule:** Record the observed practical difference; do not invent the technical cause.

## HOW TO USE POSTMAN

**Leaving:** Give the outgoing AI POSTMAN and ask it to prepare an `OUTGOING VIEW` for the work. Retain that view and any consequential material it identifies as needing carriage.

**Arriving:** Give the receiving AI POSTMAN, the `OUTGOING VIEW`, and carried materials. Ask it to check the crossing, then continue wherever safe.

**Why it matters:** The procedure is intentionally lightweight. Its aim is not to turn each crossing into an elaborate migration project.

# 6. Practical worked example

*Illustrative scenario, not a recorded test.*

An outgoing AI has a current project handover, an exact specification in a temporary workspace, and a remembered discussion about a recent design decision.

1. It references the handover rather than rewriting it.
2. It marks the specification `OPENED` if it directly inspected the relevant text, but declares that the temporary path may not survive. If no durable copy exists, it also flags the material's `UNSAVED` risk and carries the needed text.
3. It marks the remembered discussion `INDIRECT` rather than claiming a fresh read.
4. The receiver receives the handover and outgoing view, but cannot resolve the temporary path. It records its own source status, not the sender's.
5. If the specification could change the intended next action, the receiver requests the smallest needed durable copy or verification route and defers that dependent action. It can still perform unrelated safe work.
6. If current evidence corrects the inherited decision status, the receiver rebases that material claim without rewriting unrelated project history.

This example demonstrates intended mechanics. It is not evidence of tested reliability.

# 7. Strengths

- Explicitly separates outgoing and incoming evidence views.
- Defines nuanced access labels rather than a binary available/unavailable distinction.
- Preserves important unsaved material and warns about non-durable references.
- Avoids duplicating existing handovers.
- Supports proportionate checking tied to the next action.
- Allows safe work to continue despite unrelated unresolved gaps.
- Distinguishes observed differences from speculative causes.
- Makes corrections without erasing superseded history.

# 8. Limitations and trade-offs

- **Requires actual carriage:** An outgoing view that does not survive cannot be compared reliably.
- **Access remains environment-specific:** The receiver may be unable to inspect sources that the sender saw.
- **Source labels are not proof:** Direct inspection alone does not establish authority, completeness, or correct interpretation.
- **No universal completeness:** The outgoing source list can miss consequential material.
- **Unknown causes:** POSTMAN may show that views differ without explaining why.
- **Judgement required:** Materiality and safe continuation depend on the intended next action.
- **Experimental status:** The supplied 0.1 file defines a procedure but supplies no measured reliability results.

# 9. Relationship to the Continuum library

**T4A and Unified Continuity:** These can provide the substantive project handover. POSTMAN helps check whether the receiving environment actually has the important sources and evidence assumed by that handover.

**T4A Heavy:** Heavy seeks additional assurance through multiple recovery passes. POSTMAN instead checks the practical crossing between distinct evidence environments; neither is a substitute for the other.

**WAYFARER:** A persistent project landscape may carry current state and source routes. POSTMAN can identify which of those routes actually survive a particular participant change.

**ROCKET and MIRV:** These carry substantial exact textual sources in a self-contained package. POSTMAN can still be useful to check acquisition and receiver access, but it is not an embedded requirement of either instrument.

**RAP, RCP, MRCP:** These concern collaboration history and lessons. POSTMAN concerns the narrower operational problem of moving and checking work between different views.

**Copilot Bridge:** A relationship should be documented from the Bridge's own source, rather than assumed from the name alone.

# 10. Overall assessment

POSTMAN 0.1 addresses a specific crossing failure: **mistaking what one participant knew or could access for what the next participant actually received**. Its value lies in honest source-status reporting, material-difference checking, and proportionate continuation. It deliberately avoids becoming another large project handover format.

Its key discipline is to check enough to act safely, without pretending that every source must be recovered before any useful work can resume.

**Send. Check. Carry on.**

# 11. Documentation notes

**Primary source:** `Postman_0.1.md`.

**Source status:** Experimental; working codename.

**Coverage:** All named sections, source access labels, crossing and rebase mechanics, usage, strengths, limits, and library relationships.

**Historical confidence:** The current procedure is directly described; no earlier lineage or independent test results are established by the supplied file.

**Documentation status:** Reviewed draft with four focused amendments integrated.

**Revision record:** Clarified access versus verification; preservation action for `UNSAVED` material; action-dependent checking; and the boundary between observed view differences and their unknown causes. All other content and the existing structure are preserved.
