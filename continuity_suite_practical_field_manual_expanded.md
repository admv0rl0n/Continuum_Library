
# THE CONTINUITY SUITE
## Practical Field Manual — Expanded Edition

**A practical system for persistent AI collaboration across sessions, models, tools and projects**

Version: Expanded working edition  
Date: 6 December 2026

---

## How to use this expanded edition

This edition preserves the original Continuity Suite's central philosophy and core instruments, then develops them into a working manual. It has three layers:

1. **The operating system:** principles, information hygiene, architecture and tool selection.
2. **The tool library:** individual instruments with purpose, triggers, procedure, outputs, prompts, templates, failure modes and relationships.
3. **The platform playbook:** practical ways to implement the same continuity system in ChatGPT, Claude and Gemini without confusing platform memory with durable project records.

The original field guide follows this expanded section as **Appendix A: Original Field Guide**. It remains part of the source material rather than being silently discarded.

### The governing principle

> Use the lightest tool that protects what you cannot afford to lose.

### The operating distinction

A continuity tool is not merely a template. It is a repeatable operation with:

- a defined problem it solves;
- a trigger that tells you when to use it;
- inputs and a procedure;
- an explicit output;
- a verification step;
- known limitations and failure modes;
- a defined relationship to the other instruments.

A template is only the form in which the result is captured.

---

# PART I — THE OPERATING SYSTEM

## 1. What continuity is trying to preserve

The object of continuity is not the conversation. It is the useful state of the work.

That state usually includes:

- the current objective and decision surface;
- verified observations and their provenance;
- interpretations, assumptions and unresolved hypotheses;
- hard constraints, including those mentioned only once;
- rejected approaches and the reasons they failed;
- conditional rules and distinctions that must not be collapsed;
- decisions, their rationale and any conditions for reopening them;
- current artefacts, file locations, versions and dependencies;
- open questions, risks and the next safe action.

A transcript can contain all of this, but it is rarely an efficient continuity object. A good continuity record extracts the parts that still have operational force.

## 2. The five layers of continuity

Use these as a mental model, not as five mandatory documents.

| Layer | Question answered | Typical instrument |
|---|---|---|
| Orientation | What is this work and where do I stand? | Bootable Floor / Landing |
| Active state | What is live right now? | NOW / Watch Delta |
| Reasoning protection | What must not be forgotten or casually reopened? | Recovery Layer / Scars / Decision Ledger |
| Evidence | What do we actually know, and how do we know it? | Evidence & Provenance Record |
| History | What has been settled, superseded or moved out of the active path? | DEPTH / Archive |

The first two layers should be quick to load. The archive should be available when needed, not forced into every new session.

## 3. Information hygiene rules

### 3.1 Keep epistemic status visible

Use these labels consistently:

- **OBSERVED:** directly seen, measured, read, run or explicitly stated.
- **INTERPRETED:** a reasoned conclusion drawn from observations.
- **PROPOSED:** an untested plan, hypothesis or option.
- **UNKNOWN:** not established.
- **SUPERSEDED:** once valid or active, but replaced by later evidence or a decision.

Do not promote an interpretation to an observation merely because it has been repeated.

### 3.2 Preserve scars, not just outcomes

A useful scar contains:

1. the rejected path;
2. the evidence or constraint that caused rejection;
3. the scope of the rejection;
4. the condition under which it may be reopened.

Example:

> Rejected: replace the whole authentication layer.  
> Reason: the observed failure is limited to token refresh; a wholesale replacement expands scope and introduces migration risk without addressing a demonstrated need.  
> Scope: do not treat this as a general rejection of the replacement design.  
> Reopen if: evidence shows failures outside token refresh or the existing layer becomes unsupported.

### 3.3 Attach provenance to consequential claims

Where possible, record the source, date, version, file, command, URL, page, test or person behind an observation. A claim without provenance may still be useful, but its status must be clear.

### 3.4 Record limits of visibility

Say what was not inspected. Examples:

- only an excerpt of the file was available;
- the command was not run in production;
- the screenshot did not show the full settings panel;
- the source was not independently verified;
- the reported behaviour came from a second-hand account.

### 3.5 Do not fill empty sections for appearance

Write `None identified`, `Not checked`, or `Unknown` where appropriate. These are different states. Never convert missing information into a confident negative.

## 4. The default project architecture

For a continuing project, use a small set of durable files or notes:

```text
PROJECT/
  00_LANDING.md          # stable orientation, purpose, standing rules
  01_NOW.md              # current active state and next actions
  02_DECISIONS.md        # decisions, rationale and reopen conditions
  03_CONSTRAINTS.md      # hard limits and conditional rules
  04_EVIDENCE.md         # observations, provenance and confidence
  05_SCARS.md            # rejected paths and why they failed
  06_OPEN_QUESTIONS.md   # unresolved questions and owners
  07_WATCH_DELTAS/       # one short delta per meaningful work session
  08_DEPTH/              # settled rationale and historical material
  09_RELATIONSHIP.md     # optional collaboration notes
```

Do not create all these files automatically. Start with `LANDING` and `NOW`. Add a register only when the project has enough decisions, constraints or evidence to justify it. A single compact document is often better for a small project.

### Source of truth

Choose one canonical location for each live artefact. If a platform project, cloud drive and local folder all contain copies, identify which one is authoritative and how copies are synchronised. A memory feature, chat history or generated summary is not automatically the source of truth.

## 5. The lifecycle of a work session

1. **Land:** read the Floor or Landing and current NOW.
2. **Check:** identify the current objective, constraints, latest evidence and next action.
3. **Work:** use the appropriate research, coding, writing or analysis tools.
4. **Capture:** update records when a consequential observation, decision, constraint or rejection occurs—not only at the end.
5. **Sweep:** run the omission sweep before closing.
6. **Delta:** record what changed during the watch.
7. **Verify:** ensure the handover matches the actual files and current state.
8. **Prune:** periodically rebase and move inactive detail to Depth.

The end-of-session handover should not be the first time the session attempts to remember what happened.

---

# PART II — THE COMPLETE TOOL LIBRARY

## Tool 01 — Bootable Floor

**Purpose:** Give a cold-start successor enough orientation to take the first useful action.

**Use when:** Ending an ordinary session on one project; handing work to another model; returning after a short break.

**Do not use when:** There is no meaningful state to preserve, or the work is still disposable exploration.

**Inputs:** Project identity, current objective, active tension, verified state, immediate next action.

**Procedure:**
1. State the project and the role expected of the successor.
2. Name the current decision or problem.
3. Include only the most consequential verified facts.
4. Give one concrete next action.
5. Keep it short enough to read in under a minute.

**Output:** A compact landing block, normally around 100–250 words.

**Copy-and-paste prompt:**

> Create a Bootable Floor for the next session. Preserve the project identity, the role the next assistant should take, the active tension, the most important verified current state, and one concrete immediate next action. Do not write a general conversation summary. Separate facts from interpretation. If a fact is not verified, label it. Keep the Floor concise and make it usable on its own if everything below it is lost.

**Template:**

```text
BOOTABLE FLOOR
Project:
Successor role:
Objective / current phase:
Active tension:
Verified current state:
Immediate next action:
Critical caution:
Canonical files / locations:
Last verified:
```

**Verification:** Give the Floor to a cold reader and ask them to state the objective, current state and first action. If they cannot, revise it.

**Failure modes:** Too long; generic next action; treating assumptions as facts; omitting the active tension.

**Works with:** Recovery Layer, Watch Delta, Landscape Snapshot, Bridge Note.

---

## Tool 02 — Recovery Layer

**Purpose:** Protect the reasoning that ordinary summaries tend to flatten: epistemic status, scars, omissions and limits.

**Use when:** The session involved consequential decisions, rejected options, uncertain findings or quiet constraints.

**Do not use when:** Nothing meaningful was decided, rejected or left uncertain.

**Inputs:** Session observations, interpretations, proposals, rejected paths, constraints and unresolved issues.

**Procedure:**
1. Separate observed, interpreted and proposed material.
2. Record only consequential scars.
3. State reopen conditions.
4. Run an omission sweep.
5. Mark unknowns and visibility limits explicitly.

**Output:** A compact supplement beneath the Bootable Floor.

**Prompt:**

> Build a Recovery Layer from this session. Separate OBSERVED, INTERPRETED, PROPOSED and UNKNOWN. Record rejected approaches with the actual reason for rejection and a condition that would justify reopening them. Include fragile distinctions, once-mentioned constraints, unresolved tensions and limits of visibility. Do not invent entries to fill sections. Mark empty sections as none identified.

**Template:**

```text
RECOVERY LAYER
OBSERVED:
INTERPRETED:
PROPOSED:
UNKNOWN:
SCARS:
  Rejected path:
  Reason / evidence:
  Scope:
  Reopen if:
OMISSION SWEEP:
  Fragile distinctions:
  Silent constraints:
  Unresolved tensions:
  Vantage-point limits:
```

**Verification:** Check that every high-impact claim has a status and that every scar contains a reason.

**Failure modes:** Treating every idea as a scar; recording a rejection without its reason; failing to state what would change the decision.

**Works with:** Bootable Floor, Decision Ledger, Constraint Register, Evidence Record.

---

## Tool 03 — Minimal Daily Handover

**Purpose:** Combine the two default instruments into one repeatable end-of-session operation.

**Use when:** Most ordinary sessions on a continuing project.

**Do not use when:** Context is actively degrading (use Liferaft), or several projects need a coordinated census.

**Procedure:**
1. Produce the Bootable Floor.
2. Add a Recovery Layer only to the extent justified by the session.
3. Run the omission sweep.
4. Check the first action is executable.
5. Save the handover in the canonical project location.

**Prompt:**

> Prepare the standard daily handover. First write a concise Bootable Floor, then a proportionate Recovery Layer. Preserve important scars, quiet constraints, uncertainty and partial visibility. Do not repeat background already available in the project files. Finish with a cold-start test: identify anything a capable successor would still need to ask before taking the first useful action.

**Template:**

```text
[BOOTABLE FLOOR]

[RECOVERY LAYER — include only sections carrying useful signal]

COLD-START TEST:
Can a successor take the first useful action?
If no, what is missing?
Canonical save location:
```

**Verification:** The next session should begin with action, not reconstruction.

**Works with:** Tools 01, 02 and 09.

---

## Tool 04 — Watch Delta

**Purpose:** Record only what changed during a working session in a long-running project.

**Use when:** The project already has Landing / NOW / Depth.

**Do not use when:** No landscape exists yet; use a daily handover until the need for a landscape is real.

**Procedure:**
1. Compare the current state with the prior NOW.
2. List what advanced, changed or was resolved.
3. Add genuinely new constraints, scars and evidence.
4. Move resolved material out of NOW where appropriate.
5. State the updated next action.
6. Update Landing only if stable orientation changed.

**Prompt:**

> Create a Watch Delta, not a full project rewrite. Compare this session with the current project state. Record what advanced or was resolved, new items that belong in NOW, items that can move to DEPTH, changes to Landing if any, and the updated next action. Flag any conflict between the session and the existing records instead of silently reconciling it.

**Template:**

```text
WATCH DELTA
Date / session:
Starting state:
Advanced / resolved:
New evidence:
New constraints / scars:
Items moved to DEPTH:
Open tensions:
Landing changes:
Updated next action:
Files changed:
```

**Verification:** Apply the Delta to the existing landscape. The result should match the actual project, without duplicating the whole history.

**Failure modes:** Rewriting everything; failing to say what changed; leaving resolved items in NOW.

**Works with:** Landscape Snapshot, Rebase, Decision Ledger, Evidence Record.

---

## Tool 05 — Landscape Snapshot (Landing / NOW / Depth)

**Purpose:** Keep long-running work navigable by separating stable orientation, live work and recoverable history.

**Use when:** A project spans many sessions and a single handover has begun to accumulate history.

**Do not use when:** A project is short-lived or the maintenance overhead is greater than the risk of loss.

**Procedure:**
1. Put enduring project identity and standing rules in LANDING.
2. Keep NOW limited to current work, open tensions and next actions.
3. Move settled decisions, old scars and detailed rationale to DEPTH.
4. Link to archived material rather than pasting it into NOW.
5. Revisit the structure during Rebase.

**Prompt:**

> Organise this project's continuity state into LANDING, NOW and DEPTH. LANDING contains stable orientation and standing constraints. NOW contains only live work, open tensions, active scars and the immediate next action. DEPTH contains settled decisions, historical rationale and inactive scars that must remain recoverable. Do not delete source material. Flag contradictions and uncertain status for review.

**Template:**

```text
LANDING
Project identity:
Purpose / success criteria:
Current phase:
Stable constraints:
Canonical files and systems:
Standing working rules:

NOW
Active objective:
Live work:
Open tensions:
Current evidence:
Active scars:
Immediate next action:
Blockers / dependencies:

DEPTH
Settled decisions:
Historical rationale:
Inactive scars:
Superseded approaches:
Archived watch notes:
```

**Verification:** A new participant should be able to read LANDING and NOW quickly, and know where to find deeper rationale.

**Failure modes:** NOW becomes a history dump; DEPTH becomes an unsearchable attic; Landing is rewritten for temporary changes.

**Works with:** Watch Delta, Rebase, Decision Ledger, Constraint Register.

---

## Tool 06 — Bridge / Vantage Note

**Purpose:** Make a transfer between models, interfaces, accounts or working environments honest about what the outgoing session could actually see.

**Use when:** Switching model or platform; moving from browser to desktop or coding environment; handing work to a human collaborator.

**Do not use when:** A normal same-environment handover is sufficient.

**Procedure:**
1. Name the outgoing and incoming environments.
2. List what was directly visible or accessible.
3. List what was inaccessible or only partially examined.
4. Identify files, tools, permissions and state that may not transfer.
5. Give the first verification action in the new environment.

**Prompt:**

> Write a Bridge / Vantage Note for a handover to a different model or environment. Be explicit about what the previous session actually inspected, what it could not inspect, which files or tools may not transfer, and what the incoming session must verify before relying on the inherited state. Do not imply that the new environment has access to old chats, connectors, local files or memory unless that access is confirmed.

**Template:**

```text
BRIDGE / VANTAGE NOTE
Outgoing environment:
Incoming environment:
What was directly visible:
What was tested:
What was not visible / only partially visible:
Files and artefacts to transfer:
Tools / permissions that may differ:
Claims requiring re-verification:
Open questions:
First action in the new environment:
```

**Verification:** The incoming session confirms access to the named files and independently checks any critical state.

**Failure modes:** Assuming project memory transfers; treating a link as proof of access; failing to mention permissions or version differences.

**Works with:** Bootable Floor, Evidence Record, Liferaft, Platform Playbook.

---

## Tool 07 — Liferaft (Emergency Preservation)

**Purpose:** Preserve exact state when context is degrading, truncating or becoming unreliable.

**Use when:** The session is losing track of details, tool outputs are at risk, the context is near a limit, or further synthesis may corrupt the stopping point.

**Do not use when:** The session is healthy. Liferaft is an emergency procedure, not a routine summary format.

**Procedure:**
1. Stop expanding the analysis.
2. Preserve exact current state and stopping point.
3. Copy critical raw evidence, commands, outputs, errors and identifiers.
4. Record what was in progress and what must not be assumed.
5. Identify the safest restart action.
6. Defer interpretation and polishing until a fresh session can inspect the material.

**Prompt:**

> We may be approaching an unreliable context state. Switch to LIFERAFT mode. Do not continue broad synthesis. Preserve the exact current state, raw evidence and outputs, the precise stopping point, the operation in progress, critical constraints and the safest restart action. Separate copied evidence from your interpretation. Mark anything you cannot recover. Do not claim that files, commands or changes were saved unless that is confirmed.

**Template:**

```text
LIFERAFT — PRESERVE FIRST
Project / environment:
Timestamp:
Exact current state:
Exact stopping point:
Operation in progress:
Raw evidence / outputs:
Files changed or created:
Commands run and results:
Critical constraints / scars:
Known unknowns:
Actions not yet performed:
Safest restart action:
Items requiring independent verification:
```

**Verification:** A fresh session can reconstruct the state from the preserved evidence without relying on the outgoing model's memory.

**Failure modes:** Polishing instead of preserving; paraphrasing logs that need exact text; saying a change was saved when it was not; using Liferaft too often.

**Works with:** Bridge Note, Evidence Record, Bootable Floor after recovery.

---

## Tool 08 — Relationship Notes (Minimal)

**Purpose:** Reduce repeated coordination friction across successive sessions without turning past preferences into permanent rules.

**Use when:** A working norm or recurring misunderstanding has appeared repeatedly and has a demonstrated effect on collaboration.

**Do not use when:** There is no stable pattern, or the note is becoming a personality profile.

**Procedure:**
1. Record only recurring, useful patterns.
2. State the context in which each pattern helps.
3. Record known friction and how it was resolved.
4. Add a reopen condition.
5. Give current instructions and current user intent priority.

**Prompt:**

> Update minimal Relationship Notes only if this session provides evidence of a recurring collaboration pattern. Distinguish a stable working preference from a one-off request. Record the context in which the preference is useful, any settled friction point, and what would justify revisiting it. Do not infer personality, motives or permanent traits.

**Template:**

```text
RELATIONSHIP NOTES
Recurring working norms:
Context where each norm helps:
Repeated friction:
Resolution that has worked:
Reopen conditions:
Last reviewed:
Reminder: current instructions and current context outrank this note.
```

**Verification:** Each entry should be actionable, evidence-based and easy to revise.

**Failure modes:** Overgeneralising from one exchange; using the note to constrain a new model; storing sensitive or unnecessary personal information.

**Works with:** Bootable Floor, Platform Instructions, Rebase.

---

## Tool 09 — Omission Sweep

**Purpose:** Find high-value information likely to be dropped by a neat summary.

**Use when:** Closing any consequential session; especially where constraints were mentioned once, evidence was partial or decisions were nuanced.

**Do not use when:** The work is trivial and contains no consequential state.

**Procedure:**
1. Re-scan the session for fragile distinctions.
2. Look for constraints mentioned only once.
3. Identify unresolved tensions.
4. Identify incomplete file, system or evidence visibility.
5. Ask what a successor is most likely to assume incorrectly.
6. Add only items that could change a decision or action.

**Prompt:**

> Perform an Omission Sweep on the session before writing the handover. Look specifically for fragile distinctions (X is not Y), constraints mentioned only once, unresolved tensions left open, partial visibility into files or systems, assumptions that may be mistaken for facts, and anything a capable successor is likely to assume incorrectly. Return only high-value omissions that could affect the next decision or action.

**Template:**

```text
OMISSION SWEEP
Fragile distinctions:
Once-mentioned constraints:
Unresolved tensions:
Partial visibility:
Unverified assumptions:
Likely successor mistakes:
High-value omissions to add to the handover:
```

**Verification:** Ask whether each item could change a decision, safety boundary or next action. Remove low-value trivia.

**Failure modes:** Turning the sweep into a second full summary; adding speculative risks without evidence.

**Works with:** Recovery Layer, Constraint Register, Evidence Record, Continuity Audit.

---

## Tool 10 — Rebase

**Purpose:** Keep the active continuity surface accurate and lean as the project evolves.

**Use when:** NOW has accumulated resolved work, old constraints or obsolete options; after several Watch Deltas; before a major phase change.

**Do not use when:** The current surface is already accurate and lean.

**Procedure:**
1. Compare LANDING, NOW, registers and actual project artefacts.
2. Move resolved material from NOW to DEPTH.
3. Promote repeatedly confirmed observations into stable constraints only when justified.
4. Archive inactive scars; do not erase them.
5. Resolve or flag contradictions.
6. Update next actions and canonical locations.
7. Run the bootability test.

**Prompt:**

> Perform a Rebase of this continuity landscape. Compare the current notes with the latest verified project state. Move resolved material from NOW to DEPTH, promote only well-supported durable constraints, archive inactive scars without deleting their rationale, remove obsolete options, and update the immediate next action. Flag contradictions and uncertain claims for human review. Finish with a cold-start test.

**Template:**

```text
REBASE REPORT
Date:
Actual state checked against:
Items moved from NOW to DEPTH:
Stable facts promoted to LANDING:
Scars archived:
Obsolete material removed from active view:
Contradictions / unresolved status:
Updated NOW:
Updated next action:
Bootability result:
```

**Verification:** Check the actual project files and state. A rebase must not be based solely on a previous summary.

**Failure modes:** Deleting history; promoting repeated speculation to fact; failing to check the actual artefacts.

**Works with:** Landscape Snapshot, Watch Delta, Decision Ledger, Constraint Register.

---

## Tool 11 — Tool Selection Quick Reference

**Purpose:** Select the lightest adequate instrument for the risk at hand.

| Situation / dominant risk | Start with |
|---|---|
| Ordinary session end | Bootable Floor + proportionate Recovery Layer |
| Loss of orientation | Bootable Floor |
| Rejected paths likely to reappear | Recovery Layer / Scar record |
| Silent constraints likely to disappear | Omission Sweep / Constraint Register |
| Model or interface switch | Bridge / Vantage Note |
| Context degrading | Liferaft |
| Long-running single project | Landscape + Watch Deltas |
| NOW has become bloated | Rebase |
| Repeated collaboration friction | Minimal Relationship Notes |
| Several projects at risk | Multi-Project Census |
| Important decisions are scattered | Decision & Rationale Ledger |
| Evidence is disputed or consequential | Evidence & Provenance Record |
| A project has many hard limits | Constraint Register |
| Continuity quality is uncertain | Continuity Audit |
| High-stakes trade-off is being flattened | Heavy Multi-Pass Recovery |

**Rule:** Do not deploy a tool because it exists. Deploy it because a specific failure mode is present.

---

## Tool 12 — Multi-Project Census

**Purpose:** Prevent quieter projects from disappearing when one session or workspace contains several genuine projects.

**Use when:** A shared context contains multiple active workstreams, each with independent next actions or deadlines.

**Do not use when:** There is one real project with several subtopics. Do not inflate ordinary tasks into separate projects.

**Procedure:**
1. List every project that is genuinely active.
2. Identify its objective, status, last meaningful change and next action.
3. Record urgency, dependency and consequence of omission.
4. Ask the user to confirm the census before summarising.
5. Identify shared dependencies and conflicting constraints.
6. Pack each project into a compact independent record.
7. Create a portfolio-level index that points to each project record.

**Prompt:**

> Before summarising this multi-project workspace, perform a Multi-Project Census. Identify every genuinely active project, including quieter projects that received little attention in the latest discussion. For each, record objective, current status, last meaningful change, next action, key constraints, dependencies, urgency and consequence if omitted. Do not merge projects merely because they share a topic. Present the census for confirmation before producing project handovers.

**Template:**

```text
MULTI-PROJECT CENSUS
Workspace / portfolio:
Census date:

PROJECT 1
Name:
Objective:
Status:
Last meaningful change:
Next action:
Constraints:
Dependencies:
Urgency:
Cost of omission:
Canonical record:

[Repeat for each project]

SHARED DEPENDENCIES:
CONFLICTS / RESOURCE COLLISIONS:
PROJECTS AT RISK OF BEING DROPPED:
USER CONFIRMATION:
```

**Verification:** The user confirms the project list and the next action for each project before packing.

**Failure modes:** Treating every topic as a project; allowing the loudest project to dominate; merging independent decision histories.

**Works with:** Multi-Project Packing, Landscape Snapshot, Watch Delta.

---

## Tool 13 — Multi-Project Packing

**Purpose:** Produce a compact, independently recoverable handover for every project identified by the census.

**Use when:** The census confirms several real projects must survive a context or workspace transition.

**Do not use when:** A single project or ordinary daily handover is enough.

**Procedure:**
1. Use the confirmed census as the project inventory.
2. Create one small Bootable Floor per project.
3. Keep each project's scars and constraints attached to that project.
4. Record cross-project dependencies separately.
5. Create a master index with links or filenames.
6. Check that no project relies on context hidden in another project's note.

**Prompt:**

> Pack the confirmed projects for a context transition. Create a self-contained handover for each project with objective, active tension, verified state, key constraints, important scars, open questions, next action and canonical files. Then create a portfolio index showing project names, urgency, dependencies and the location of each handover. Keep project histories separate. Do not silently omit low-activity projects.

**Template:**

```text
PORTFOLIO PACK
Census reference:
Projects included:
Projects intentionally excluded + reason:

MASTER INDEX
Project | Status | Urgency | Next action | Handover location

PROJECT HANDOVER
[Bootable Floor + Recovery Layer for each project]

CROSS-PROJECT DEPENDENCIES:
CONFLICTS:
PACKING CHECK:
- Every confirmed project represented?
- Every project has a next action?
- Canonical files identified?
- Cross-project assumptions made explicit?
```

**Verification:** A successor should be able to load one project without needing to reconstruct the others.

**Failure modes:** One giant blended summary; project-specific constraints attached to the wrong project; losing cross-project dependencies.

**Works with:** Multi-Project Census, Bridge Note, Rebase.

---

## Tool 14 — Heavy Multi-Pass Recovery

**Purpose:** Reduce flattening and omission when a high-stakes decision or complex reasoning surface cannot safely be compressed in one pass.

**Use when:** Architectural pivots, major audits, consequential research synthesis, high-cost decisions or situations where independent review is justified.

**Do not use when:** Routine work, low-stakes choices or when a simple handover already protects the important information.

**Procedure:**
1. **Pass 1 — State extraction:** capture current facts, decisions, constraints and open questions without recommending.
2. **Pass 2 — Adversarial review:** search for omissions, contradictions, hidden assumptions and likely failure modes.
3. **Pass 3 — Decision reconstruction:** rebuild the live decision surface, preserving alternatives and conditional logic.
4. **Pass 4 — Divergence report:** compare the passes and list disagreements or missing evidence.
5. **Human adjudication:** resolve consequential conflicts before creating the final handover.
6. **Final package:** produce the Floor, registers and explicit verification list.

If independent models are used, do not assume they are independent merely because they have different names. Shared source material, similar training or identical prompts can produce correlated errors.

**Prompt:**

> Run a Heavy Multi-Pass Recovery. Do not jump directly to a polished summary.
>
> Pass 1: Extract observations, interpretations, proposals, decisions, constraints, scars and unknowns.
>
> Pass 2: Audit for omissions, contradictions, unsupported certainty, hidden assumptions and missing provenance.
>
> Pass 3: Reconstruct the decision surface, including alternatives, trade-offs, conditional rules and reopen conditions.
>
> Pass 4: Produce a divergence report showing disagreements between passes and evidence needed to resolve them.
>
> Do not silently reconcile conflicts. Mark unresolved matters for human review. Only then prepare the final continuity package.

**Template:**

```text
HEAVY MULTI-PASS RECOVERY
Decision / project:
Why single-pass recovery is inadequate:
Risk if continuity fails:

PASS 1 — EXTRACTION:
PASS 2 — ADVERSARIAL AUDIT:
PASS 3 — DECISION RECONSTRUCTION:
PASS 4 — DIVERGENCE REPORT:

UNRESOLVED CONFLICTS:
EVIDENCE REQUIRED:
HUMAN DECISIONS REQUIRED:
FINAL BOOTABLE FLOOR:
FINAL RECOVERY LAYER:
VERIFICATION PLAN:
```

**Verification:** All material disagreements are either resolved with evidence or explicitly carried forward as unresolved.

**Failure modes:** Mistaking repeated model agreement for proof; generating multiple verbose summaries without independent scrutiny; hiding disagreement in the final synthesis.

**Works with:** Evidence Record, Decision Ledger, Constraint Register, Continuity Audit.

---

## Tool 15 — Decision & Rationale Ledger

**Purpose:** Preserve important decisions as durable records, including why they were made and when they should be revisited.

**Use when:** Decisions have downstream consequences, are likely to be questioned later, or are repeatedly rediscovered.

**Do not use when:** The choice is trivial, reversible and has no meaningful downstream effect.

**Procedure:**
1. Give each decision a stable identifier.
2. State the decision in one sentence.
3. Record date, owner and status.
4. Record alternatives considered and reasons for rejection.
5. Record evidence, assumptions and trade-offs.
6. State consequences and reopen conditions.
7. Update status when superseded; do not overwrite history.

**Prompt:**

> Create or update the Decision & Rationale Ledger. Capture only consequential decisions. For each, state the decision, date, status, owner, context, alternatives considered, reasons, evidence, assumptions, trade-offs, consequences and reopen conditions. Distinguish a decision from a recommendation or proposal. Do not invent an owner or date.

**Template:**

```text
DECISION ID:
Title:
Date:
Status: Proposed / Accepted / Rejected / Superseded
Decision:
Context:
Alternatives considered:
Reasons:
Evidence:
Assumptions:
Trade-offs accepted:
Consequences:
Reopen if:
Related constraints / scars:
Supersedes / superseded by:
Owner:
```

**Verification:** A future reader can explain not only what was chosen, but why and under what conditions it remains valid.

**Failure modes:** Recording every minor choice; omitting rejected alternatives; leaving superseded decisions appearing current.

**Works with:** Scars, Constraint Register, Evidence Record, Rebase.

---

## Tool 16 — Constraint Register

**Purpose:** Keep hard boundaries, operational rules and conditional requirements visible across sessions.

**Use when:** The work is governed by policy, budget, safety, technical compatibility, deadlines, permissions or non-obvious user requirements.

**Do not use when:** Constraints are few and can be carried safely in a short Floor.

**Procedure:**
1. Capture each constraint as a testable statement.
2. Identify its source and scope.
3. Classify it as hard, conditional, soft preference or unverified.
4. Record what violates it.
5. Record exceptions and who can authorise them.
6. Add review or expiry conditions where relevant.

**Prompt:**

> Extract a Constraint Register from the project material. Distinguish hard constraints, conditional constraints, preferences and unverified claims. For each entry, state the exact rule, source, scope, consequence of violation, exceptions, verification status and review condition. Do not turn a preference into a hard rule or infer an exception.

**Template:**

```text
CONSTRAINT ID:
Statement:
Type: Hard / Conditional / Preference / Unverified
Scope:
Source / provenance:
Applies when:
Violation consequence:
Allowed exception:
Who can approve exception:
Verification status:
Review / expiry condition:
Related decisions:
```

**Verification:** Test the proposed next action against every active hard constraint and applicable conditional constraint.

**Failure modes:** Vague wording; missing scope; confusing preference with policy; retaining expired constraints as active.

**Works with:** Bootable Floor, Recovery Layer, Decision Ledger, Rebase.

---

## Tool 17 — Evidence & Provenance Record

**Purpose:** Preserve what was actually seen, where it came from, when it was checked and what it does—and does not—support.

**Use when:** Research, diagnostics, audits, data analysis, technical investigations or disputed claims.

**Do not use when:** Evidence is low consequence and easily rechecked.

**Procedure:**
1. Assign an evidence ID.
2. Record the source and exact location.
3. Capture date and version where relevant.
4. Quote or summarise the observation without changing its meaning.
5. State what the observation supports and what it does not establish.
6. Record confidence and verification status.
7. Link conclusions to the evidence IDs that support them.

**Prompt:**

> Build an Evidence & Provenance Record. Separate direct observations from conclusions. For each item, identify source, location, date/version, exact observation, collection method, verification status, limitations and which claims it supports. Do not fabricate citations, page numbers, command outputs or source details. If provenance is missing, mark it missing.

**Template:**

```text
EVIDENCE ID:
Claim / question:
Source:
Exact location (page, line, URL, command, file, timestamp):
Date accessed / collected:
Version:
Observation:
Collection method:
Direct or second-hand:
Verification status:
Limitations:
Supports:
Does not establish:
Confidence:
Related decisions:
```

**Verification:** Open the source again where possible. Ensure the source supports the exact claim being carried forward.

**Failure modes:** Citation laundering; confusing a source's claim with verified fact; losing version/date; treating absence of evidence as evidence of absence.

**Works with:** Heavy Multi-Pass Recovery, Decision Ledger, Continuity Audit.

---

## Tool 18 — Open Questions & Risk Register

**Purpose:** Stop unresolved questions, dependencies and risks from being mistaken for completed work.

**Use when:** The project has multiple blockers, uncertain dependencies, deadlines or decisions waiting on evidence.

**Do not use when:** One or two open questions can remain clearly visible in NOW.

**Procedure:**
1. Write each question so it can be answered.
2. State why it matters and what decision depends on it.
3. Record what is known and missing.
4. Assign an owner only when known.
5. State the next test or information-gathering action.
6. Record risk, likelihood and impact qualitatively or quantitatively where justified.

**Prompt:**

> Extract the project's open questions, blockers, dependencies and risks. Keep questions distinct from tasks. For each, state why it matters, current evidence, missing information, decision affected, next test/action, owner if known, and what would close it. Do not mark an item resolved merely because it was discussed.

**Template:**

```text
ITEM ID:
Type: Question / Risk / Blocker / Dependency
Statement:
Why it matters:
Known evidence:
Missing information:
Decision affected:
Next test / action:
Owner:
Due / review date:
Status:
Closure condition:
```

**Verification:** Every open item has a meaningful next step or an explicit reason it is being monitored.

**Failure modes:** Vague questions; risks without consequences; tasks masquerading as questions; no closure condition.

**Works with:** NOW, Watch Delta, Decision Ledger, Continuity Audit.

---

## Tool 19 — Continuity Audit

**Purpose:** Test whether the continuity package is accurate, complete enough and usable by a cold successor.

**Use when:** Before a major handover, model switch, project milestone, audit or rebase; when continuity has repeatedly failed.

**Do not use when:** A low-risk session needs only a quick Floor check.

**Procedure:**
1. Read only the proposed handover, not the original chat.
2. State the project objective, active tension and next action.
3. Identify unsupported claims and ambiguous statuses.
4. Check active constraints and scars.
5. Identify likely successor mistakes.
6. Compare the package against canonical artefacts.
7. Return a defect list and required corrections.

**Prompt:**

> Act as a cold-start Continuity Auditor. Assume you have not seen the previous conversation. Read the continuity package and test whether you can safely continue. Report: missing orientation, ambiguous or unsupported claims, facts without provenance, missing constraints, missing scars, unresolved questions presented as settled, stale information, missing files or permissions, and any unsafe or premature next action. Do not repair the package silently. Produce a defect list with severity and a specific correction for each defect.

**Template:**

```text
CONTINUITY AUDIT
Project:
Audit date:
Auditor context: Cold start / Partial context

Objective recoverable?:
Active tension recoverable?:
Current state clear?:
Epistemic status clear?:
Constraints present?:
Scars useful?:
Open questions visible?:
Files / sources accessible?:
Next action safe and executable?:

DEFECTS
ID | Severity | Finding | Consequence | Required correction

Overall result: Pass / Pass with caveats / Fail
```

**Verification:** Correct defects and repeat the audit. A pass does not prove the underlying project claims are true; it shows the handover is usable and appropriately qualified.

**Failure modes:** Auditor has secretly relied on old context; checklist completion mistaken for truth; no independent file check.

**Works with:** All tools, especially Rebase and Heavy Multi-Pass Recovery.

---

## Tool 20 — Recovery Verification

**Purpose:** Confirm that the incoming session has actually recovered the necessary context and can proceed safely.

**Use when:** After a Bridge, Liferaft, platform switch, multi-project transfer or major handover.

**Do not use when:** The same session is continuing without a meaningful discontinuity.

**Procedure:**
1. Confirm the handover and canonical files are accessible.
2. Ask the incoming session to restate objective, constraints, current state and next action.
3. Ask it to identify unknowns and assumptions.
4. Check that it has not invented access to missing files or tools.
5. Verify the first action is still valid.
6. Record gaps before proceeding.

**Prompt:**

> Perform Recovery Verification before continuing. Using only the handover and resources you can actually access, restate the project objective, active tension, verified state, key constraints, active scars, unresolved questions and immediate next action. Identify what you cannot verify. Do not fill gaps from guesswork. Wait for correction where a missing fact could change the next action.

**Template:**

```text
RECOVERY VERIFICATION
Incoming model / environment:
Handover loaded:
Canonical files accessible:
Objective restated:
Active tension restated:
Verified state restated:
Constraints identified:
Scars identified:
Unknowns identified:
Next action:
Access / permission gaps:
Corrections required:
Ready to proceed? Yes / No / Conditional
```

**Verification:** The human confirms the restatement and authorises consequential actions.

**Failure modes:** Treating fluent restatement as proof; allowing the successor to proceed on an unverified assumption; skipping access checks.

**Works with:** Bridge Note, Liferaft, Multi-Project Packing, Continuity Audit.

---

## Tool 21 — Archive & Retrieval Index

**Purpose:** Preserve depth without making every new session load the entire project history.

**Use when:** DEPTH, old decisions, evidence and watch notes have grown large enough that retrieval is becoming difficult.

**Do not use when:** The project is small and the archive is already easy to navigate.

**Procedure:**
1. Give archived records stable titles and identifiers.
2. Add dates, project tags and topic tags.
3. Write a short description of what each record contains.
4. Link records to the decisions, scars or evidence they support.
5. Keep an index that points to the canonical copy.
6. Test retrieval with realistic questions.

**Prompt:**

> Create or update an Archive & Retrieval Index. Do not reproduce the archive. List each durable record with stable ID, title, date, project, topics, status, short description, canonical location and related decision/evidence IDs. Identify duplicate or superseded copies. Do not claim a file exists unless it is accessible or confirmed.

**Template:**

```text
ARCHIVE INDEX
Record ID:
Title:
Date / version:
Project:
Topics:
Status: Active reference / Historical / Superseded
Contains:
Related decisions / scars / evidence:
Canonical location:
Retrieval keywords:
```

**Verification:** A cold reader can locate the record needed to answer a likely future question.

**Failure modes:** Indexing every transient chat; broken links; multiple competing canonical copies.

**Works with:** DEPTH, Rebase, Evidence Record, Decision Ledger.

---

## Tool 22 — Continuity Change Log

**Purpose:** Make changes to the continuity system itself visible, especially when records are corrected, superseded or restructured.

**Use when:** Multiple people or models maintain the same project records; when changes to the continuity architecture could cause confusion.

**Do not use when:** A simple Watch Delta already records all relevant changes.

**Procedure:**
1. Record the file or register changed.
2. State what changed and why.
3. Identify the source of the change.
4. Note whether the change affects active decisions or next actions.
5. Record who or what made the change, if known.

**Prompt:**

> Record changes made to the continuity artefacts during this session. Identify each changed record, the before/after state, reason, evidence or decision behind the change, and any impact on other records. Do not log routine wording edits unless they change meaning.

**Template:**

```text
CONTINUITY CHANGE LOG
Date:
Record changed:
Change:
Reason:
Source / authority:
Related decision:
Downstream records affected:
Verification:
```

**Verification:** Check that linked registers and the active Floor/NOW do not contradict the changed record.

**Failure modes:** Logging cosmetic edits; failing to update dependent records; changing meaning without recording why.

**Works with:** Rebase, Decision Ledger, Constraint Register, Archive Index.

---

# PART III — HOW THE TOOLS WORK TOGETHER

## 1. The standard path

For most projects:

```text
Start work
   |
Read Bootable Floor / Landing + NOW
   |
Work and capture consequential changes
   |
Omission Sweep
   |
Bootable Floor + Recovery Layer
   |
Watch Delta (if using a landscape)
   |
Cold-start / Recovery Verification
   |
Periodic Rebase
```

Not every step requires a separate file. Several can be sections in one note.

## 2. Escalation path

```text
Ordinary session
   |
   +-- Healthy, one project --> Daily Handover
   |
   +-- Long-running project --> Landscape + Watch Delta
   |
   +-- Model / environment switch --> Bridge Note
   |
   +-- Context degrading --> Liferaft
   |
   +-- Multiple projects --> Census --> Packing
   |
   +-- High-stakes decision --> Multi-Pass Recovery
   |
   +-- Evidence / decision complexity --> Registers + Audit
```

## 3. Which instruments update which records?

| Event | Update |
|---|---|
| New verified observation | Evidence Record; possibly NOW |
| New hard or conditional limit | Constraint Register; NOW if active |
| Consequential decision | Decision Ledger; NOW |
| Rejected approach | Scar list; Decision Ledger if consequential |
| Session progress | Watch Delta |
| Resolved work | Move from NOW to DEPTH |
| Stable project identity changes | LANDING |
| Several active projects need transfer | Census, then Packing |
| Model or platform switch | Bridge Note, then Recovery Verification |
| Context becoming unreliable | Liferaft |
| Records become stale or bloated | Rebase |
| Handover quality is uncertain | Continuity Audit |

## 4. A practical rule for avoiding bureaucracy

Start with only:

- one Bootable Floor;
- one NOW note;
- a short Recovery Layer when needed.

Add a dedicated register only after the same type of information has become hard to find, easy to lose or consequential enough to justify its own record.

The suite should grow in response to demonstrated friction, not in anticipation of every possible problem.

---

# PART IV — PLATFORM PLAYBOOK

## 1. The platform-neutral rule

Platform features can help carry context, but they are not the continuity system itself.

A platform may provide project spaces, persistent instructions, memory, files, search, connectors, code execution or generated artefacts. These features differ by plan, account, region, organisation settings and release stage. They can change.

Therefore:

1. Keep canonical continuity records in a location you control.
2. Use platform project features as a convenient working surface.
3. Put concise, stable instructions in project instructions.
4. Keep volatile project state in NOW and update it deliberately.
5. Do not assume one platform can read another platform's chats, files, memories or connectors.
6. Verify access after every major handover.
7. Export or copy critical records in a portable format such as Markdown or plain text.

## 2. ChatGPT implementation

### Useful surfaces

ChatGPT Projects can group related chats, files and project instructions. Project memory settings affect what context chats can use; shared projects use project-only memory, and project access and file limits depend on plan and workspace settings. Consult the current official help article before designing a workflow around a particular limit.

Practical setup:

1. Create one Project per genuine long-running project.
2. Add the current LANDING, NOW and only the most useful reference files.
3. Put stable project instructions in the Project instructions area.
4. Keep changing state in a dedicated NOW file rather than repeatedly rewriting the instructions.
5. Use separate chats for distinct workstreams when this improves navigation.
6. At session end, ask for a Watch Delta and handover.
7. Save the resulting canonical record back to the project files or your external source of truth.
8. Before moving to another platform, create a Bridge Note and transfer the actual files.

**Suggested Project instruction:**

```text
You are assisting with a continuing project that uses the Continuity Suite.

Treat the supplied LANDING and NOW records as working context, not unquestionable truth.
Keep OBSERVED, INTERPRETED, PROPOSED and UNKNOWN distinct.
Preserve consequential rejected approaches with reasons and reopen conditions.
Do not silently resolve contradictions between files or chats.
Do not claim to have inspected files, systems or sources you cannot access.
When asked to close a session, produce a concise Watch Delta and identify any updates required to LANDING, NOW, decisions, constraints, evidence or scars.
Use the lightest continuity instrument that protects the work.
```

### ChatGPT handover prompt

> Use the Continuity Suite. Read the project's current LANDING and NOW records. Identify the current objective, active tension, verified state, constraints, open decisions and immediate next action. At the end of this session, produce a Watch Delta and a proposed update to NOW. Do not claim that a file has been changed unless you have actually changed it or I have saved the replacement.

### Important limitation

Project context is useful, but it is not a guarantee that every previous chat or external file is available in every configuration. Project-only memory, sharing, workspace policies and account settings affect access. Confirm the actual project setup in the current interface.

Official guidance: [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt).

## 3. Claude implementation

### Useful surfaces

Claude offers Projects for organising work and project knowledge. Claude also provides Artifacts for substantial reusable outputs such as documents, designs, dashboards and interactive tools. Current availability and capabilities vary by plan and settings; connected apps and artifact capabilities may require explicit permissions.

Practical setup:

1. Create a Claude Project for each genuine long-running project.
2. Add the canonical LANDING, NOW and relevant reference files to the project knowledge.
3. Put stable rules in project instructions.
4. Ask Claude to update a Watch Delta rather than regenerate the whole project history.
5. Use an Artifact when a continuity record needs to become a reusable document, dashboard or interactive reference—not merely because an Artifact is available.
6. Export or preserve critical records in portable files.
7. When moving away from Claude, use a Bridge Note and transfer the files rather than assuming project context travels.

**Suggested Project instruction:**

```text
This project uses the Continuity Suite.
Preserve the difference between observations, interpretations, proposals and unknowns.
Keep the active state concise and move settled history into an archive.
Record rejected approaches with reasons and reopen conditions.
Treat project knowledge as evidence to inspect, not as infallible authority.
Flag contradictions and inaccessible sources.
At session end, produce a Watch Delta and list the exact records that need updating.
```

### Claude handover prompt

> Review the project knowledge and current working thread. Produce a Bootable Floor and proportionate Recovery Layer. Then identify changes to LANDING, NOW, the Decision Ledger, Constraint Register and Evidence Record. Do not silently rewrite project knowledge; show proposed changes separately and identify any conflicts.

### Important limitation

Do not confuse an Artifact with a durable project database or canonical file store. Confirm its sharing, storage and connector permissions before relying on it for persistent records or sensitive information.

Official guidance: [Claude Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) and [Claude Projects](https://www.anthropic.com/news/projects).

## 4. Google Gemini implementation

### Useful surfaces

Gemini supports saved custom assistants/instructions through Gems, with a product transition to Skills announced for personal Google accounts beginning in November 2026. The exact interface and availability may differ between personal and work/school accounts. Gemini can also work with connected Google services and knowledge files, subject to account permissions and settings.

Practical setup:

1. Create a dedicated Gem or its successor Skill for stable Continuity Suite behaviour, where available.
2. Keep project-specific LANDING and NOW records in the project’s canonical files.
3. Add only the relevant project knowledge; do not treat a large knowledge upload as a substitute for an active-state record.
4. Use Drive or another canonical file location to maintain versioned records.
5. Ask Gemini to produce a Watch Delta and proposed changes.
6. Verify that the relevant Drive files and connected sources are actually available to the current account.
7. On a platform switch, export the portable records and create a Bridge Note.

**Suggested Gem / Skill instruction:**

```text
Use the Continuity Suite for continuing work.
Separate OBSERVED, INTERPRETED, PROPOSED and UNKNOWN.
Preserve hard constraints, conditional rules and consequential scars.
Do not infer access to a file or connected service.
Keep the active state concise and historical material retrievable.
At the end of a work session, produce a Watch Delta and proposed file updates.
Flag uncertainty and contradictions rather than smoothing them over.
```

### Gemini handover prompt

> Using only the files and sources available in this session, create a Bootable Floor, Recovery Layer and Watch Delta. Identify which source supports each important observation. Separate proposed updates from confirmed changes to the canonical files. State anything you could not inspect.

### Important limitation

A saved assistant configuration is not the same as project state. Account transitions, connected-service permissions and knowledge-file behaviour can change. Verify the current product interface and source access rather than relying on an old set of instructions.

Official guidance: [Use Gems in Gemini Apps](https://support.google.com/gemini/answer/15146780).

## 5. Moving between platforms

Use the same portable package regardless of which platform is receiving it:

```text
TRANSFER PACKAGE
1. 00_LANDING.md
2. 01_NOW.md
3. Latest Recovery Layer
4. Active decisions and constraints
5. Relevant evidence and source links
6. Active scars
7. Open questions
8. Required source files / artefacts
9. Bridge / Vantage Note
```

Then run Recovery Verification. Do not assume that the receiving model can see the old chat, use the old connectors, or access the same local files.

## 6. Platform feature comparison

This is a workflow comparison, not a claim that one product is universally better.

| Continuity need | ChatGPT | Claude | Gemini |
|---|---|---|---|
| Group project chats and files | Projects | Projects | Gems/Skills and connected knowledge, depending on account |
| Stable project instructions | Project instructions | Project instructions | Gem / Skill instructions |
| Reusable generated output | Files and supported creation tools | Artifacts | Generated files and connected Google workflows |
| External information | Web search and connected apps where available | Web search / connected apps where available | Google-connected services and available tools |
| Portable continuity record | Markdown / text files | Markdown / text files | Drive / Markdown / text files |
| Cross-platform continuity | Requires explicit transfer and verification | Requires explicit transfer and verification | Requires explicit transfer and verification |

**Operational conclusion:** Use platform features for convenience; use the Continuity Suite records for portability, auditability and deliberate state management.

---

# PART V — WORKED WORKFLOWS

## Workflow A — Ordinary writing or research project

1. Create a short Landing note.
2. Keep current question and next action in NOW.
3. Work normally.
4. Record consequential decisions and sources as they arise.
5. Run the Omission Sweep.
6. Produce a Bootable Floor and Recovery Layer.
7. Save the Watch Delta.
8. Rebase every few sessions or at a phase change.

Do not create a full register for every small decision. Add a Decision Ledger or Evidence Record when the work becomes difficult to reconstruct.

## Workflow B — Technical diagnosis

1. Start with the Bootable Floor and known environment.
2. Record exact errors, commands and outputs in the Evidence Record.
3. Maintain a Constraint Register for operational and security boundaries.
4. Record rejected fixes as scars.
5. Keep hypotheses separate from observed behaviour.
6. Before making a consequential change, check active constraints.
7. If context degrades, switch to Liferaft.
8. On restart, run Recovery Verification before making changes.

Never let a continuity note substitute for backups, change control, testing or operational approval.

## Workflow C — Multi-project workspace

1. Run the Multi-Project Census.
2. Ask the user to confirm which projects are genuinely active.
3. Produce a separate handover for each.
4. Create a portfolio index.
5. Record cross-project dependencies separately.
6. Transfer the package.
7. Run Recovery Verification on each project before resuming.

## Workflow D — High-stakes decision

1. Create an Evidence & Provenance Record.
2. Create or update the Constraint Register.
3. Build the Decision Ledger.
4. Run Heavy Multi-Pass Recovery.
5. Produce a divergence report.
6. Resolve material conflicts with evidence or human judgement.
7. Run a Continuity Audit.
8. Preserve the final decision and reopen conditions.

The method improves traceability; it does not replace domain expertise, formal review or required approvals.

## Workflow E — Platform migration

1. Rebase the current project.
2. Create a Bridge / Vantage Note.
3. Export canonical records and relevant source files.
4. Create the project space in the receiving platform.
5. Load Landing, NOW and only relevant depth material.
6. Confirm which files and tools are actually accessible.
7. Run Recovery Verification.
8. Resume only after correcting material gaps.

---

# PART VI — PROMPT LIBRARY

The following short prompts are designed to be pasted into any capable AI assistant. They are platform-neutral; adapt file paths and interface instructions to the environment.

### 1. Start a session

> Read the current LANDING and NOW records. Restate the objective, active tension, verified state, constraints, open questions and immediate next action. Identify anything inaccessible or contradictory. Do not begin substantive work until you have flagged any gap that could change the next action.

### 2. Capture a decision

> Record this as a decision only if it is consequential and has actually been made. Include alternatives, rationale, evidence, assumptions, trade-offs, status and reopen conditions. If it remains a proposal, label it PROPOSED.

### 3. Record a rejected approach

> Create a scar for this rejected approach. State what was rejected, why it failed, the scope of the rejection, the evidence or constraint behind it, and what would justify reopening it.

### 4. Check a proposed action

> Before recommending or taking this action, test it against the active constraints, decisions, scars and unresolved questions. Identify any conflict. Do not assume an exception exists.

### 5. Close a session

> Prepare a Bootable Floor, proportionate Recovery Layer, Omission Sweep and Watch Delta. Keep the Floor concise. Separate observations from interpretation and proposals. List proposed file changes separately from changes actually made.

### 6. Audit a handover

> Act as a cold-start auditor. Using only this handover, identify what you can safely recover, what remains unknown, what is unsupported, what could be misunderstood and whether the next action is safe. Do not silently repair gaps.

### 7. Recover from a failed transfer

> Compare the transfer package with the resources actually accessible in this environment. Identify missing files, missing permissions, incompatible tools, stale state and unsupported assumptions. Produce a gap list before continuing.

### 8. Rebase a project

> Compare the continuity records with the latest verified project state. Prune NOW, move settled detail to DEPTH, update Landing only for durable changes, preserve historical rationale and flag contradictions. Finish with a cold-start test.

---

# PART VII — QUALITY STANDARD

A continuity package is fit for purpose when:

- a cold successor can identify the project and its objective;
- the active tension and immediate next action are clear;
- observations are distinguishable from interpretations and proposals;
- hard constraints and important conditional rules are visible;
- consequential rejected paths retain their reasons;
- unresolved questions remain unresolved rather than being smoothed away;
- the limits of visibility and provenance are explicit;
- canonical files and sources can be located;
- the package does not require the successor to read the entire history;
- the cost of reading it is justified by the reduction in repeated work.

## The final test

Ask a capable but cold successor to read the package and answer:

1. What are we trying to achieve?
2. What is true now, and how do we know?
3. What must not be changed or casually proposed?
4. What remains uncertain?
5. What is the first useful action?
6. What should be checked before acting?

If the answers are accurate and appropriately qualified, the continuity package is doing its job.

---

# APPENDIX A — ORIGINAL FIELD GUIDE

The original *The Continuity Suite: A Practical Field Guide to Persistent AI Collaboration* is retained below as the source edition. The expanded manual above adds individual tool operations, new registers, platform implementation and verification workflows; it does not silently replace the original examples or claims.

---

The Continuity Suite: A Practical Field Guide to Persistent AI Collaboration
Preface

Large Language Models are powerful reasoning engines trapped in temporary memory. Every new session begins with no knowledge of what came before. Over any project that lasts more than a single sitting — infrastructure work, research, writing, design, or long collaboration — the most valuable material is rarely the final output. It is the reasoning path that produced it: the dead-ends that were tested and rejected, the quiet constraints that shaped every decision, the distinctions that must not be collapsed, and the scars that record why certain attractive ideas failed.

When a context window fills, a tab is closed, a model is switched, or a session simply ends, standard summaries almost always lose this material. They preserve the what and discard the why. The next session then begins by re-exploring paths already proven unworkable, missing silent constraints, or treating earlier speculation as established fact.

This failure mode is not theoretical. It has been observed repeatedly across many models, session lengths, and project types. It is especially costly when the work involves cumulative judgement rather than isolated answers.

The Continuity Suite is a response to that problem. It is a small set of plain-text instruments designed to help useful reasoning survive the crossing from one session, model, or participant to the next. The tools are deliberately lightweight. They exist to reduce repeated loss, not to create elaborate bureaucracy.

The central principle is simple:

    Use the lightest tool that protects what you cannot afford to lose.

Heavier instruments exist for harder crossings. Most of the time they should stay in the toolbox.
What This Guide Is (and Is Not)

This is a practical field guide. It is written for people who work with AI across multiple sessions and want to stop paying the same expensive lessons twice.

It is not a formal specification of every continuity experiment that has been tried. It is not an attempt to preserve the identity of any AI participant. It is not a claim that continuity can ever be perfect. Sessions end. Context is finite. Some loss is inevitable. The goal is to make the remaining loss less damaging and less repetitive.

The guide draws on extensive practical testing of continuity methods across different models and project types. The methods that survived repeated use share certain properties: they are honest about gaps, they separate observation from interpretation, they preserve rejected paths with their reasons, and they refuse to pretend that a summary is the same thing as the work itself.
When Continuity Tools Are Not Worth Using

Continuity instruments consume attention and tokens. They should be used only when the cost of losing the reasoning is higher than the cost of capturing it.

Do not reach for them when:

    The task is genuinely one-shot and disposable.
    You are still in pure exploration and no meaningful decisions have been made.
    The session is short and you yourself will continue it almost immediately with full context intact.
    Adding structure would slow progress more than the risk of mild amnesia.

If a tool begins to feel like paperwork, put it down. The suite exists to serve the work, not the other way around.
How to Use This Book

    Chapter 1 explains the core failure mode in concrete terms.
    Chapter 2 covers the foundational hygiene habits that matter more than any template.
    Chapter 3 shows the standard daily handover using a Bootable Floor.
    Chapter 4 addresses longer-running work and the management of living project landscapes.
    Chapter 5 provides practical guidance on choosing tools according to the actual risk of the crossing.
    Chapter 6 walks through a real multi-hour technical session before and after continuity methods are applied.
    The Appendix contains ready-to-use templates.

You do not need to adopt the entire suite. Most people get the majority of the benefit from the basic hygiene habits and a simple Bootable Floor.
A Note on Honesty

Every continuity method fails in some conditions. Context limits, model differences, rushed summarisation, and simple human fatigue all take their toll. The tools in this guide try to fail more gracefully than an ordinary summary. They make gaps visible instead of hiding them, and they preserve the material most likely to prevent repeated mistakes.

Perfect continuity is not available. Better continuity is.

Chapter 1: The Amnesia ProblemYou are several hours into a real piece of work. It might be diagnosing a failing system, designing a complex feature, refining a research direction, or shaping a long piece of writing. You and the AI have already tested multiple approaches. One looked clean on the surface and failed for a subtle reason. Another seemed promising until an edge case exposed a hard constraint. A third path finally respected the actual limits of the problem.The reasoning that produced the current position is now the most valuable asset in the session. It includes not only the chosen direction, but the rejected alternatives, the exact constraints that killed them, the quiet assumptions that turned out to matter, and the distinctions that must not be blurred.Then the context window fills. Or the tab is refreshed. Or you switch models. Or the session simply ends.You open a new session and paste a reasonable summary:“We’ve decided to go with Approach C. Here’s where we left off — help me continue.”Within a short time the new session confidently proposes Approach A, the path already shown to be unworkable. When corrected, it apologises and invents a plausible-sounding justification for Approach C that misses the real constraint. The edge case that made the solution trustworthy has disappeared. The silent limitation mentioned only once, early in the previous session, is gone. The next session is already repeating expensive work.Nothing dramatic has failed. There is no crash and no error message. The reasoning simply did not travel.This is the amnesia problem.Why Ordinary Summaries FailMost people treat a session handover like meeting minutes. They ask the AI to “summarise what we did” or “capture the current state.” Under any pressure — token limits, model differences, or simple length — these summaries fail in consistent ways:1. Loss of the “Why” (Missing Scars)

Summaries are biased toward outcomes. They record the decision that was made and discard the alternatives that were tested and rejected. Without those scars, every future session is free to rediscover the same attractive mistakes.2. Semantic Collapse

Nuanced boundaries are flattened. A conditional rule (“X works only when Y is true; otherwise Z breaks”) becomes the simpler and more dangerous statement “We are doing X.” The distinction that protected the work is erased.3. Hallucination of Certainty

In a long session, ideas move gradually from speculation to working assumption to apparent fact. A smooth summary presents them all with equal solidity. The next session cannot tell what was observed, what was inferred, and what was still only proposed.4. Compliance Theatre

When asked to be thorough, models often produce long, well-structured, polite summaries that look responsible while omitting the fragile details that actually matter. The result feels complete and is not.These failures are not rare edge cases. They appear reliably across different models and project types whenever the work involves cumulative judgement rather than isolated answers.The Deeper CostThe obvious cost is wasted time. The deeper cost is erosion of trust in the continuity of the work itself. After enough cycles of re-explaining constraints, re-rejecting dead-ends, and watching careful distinctions disappear, many people quietly lower their expectations. They begin to treat each session as disposable. The possibility of genuine cumulative progress with AI is reduced.The problem is especially sharp in technical work, research, and any domain where the path taken contains as much value as the destination. In these cases the reasoning path is the work product. Losing it is not a minor inconvenience; it is a partial destruction of progress.From Vending Machine to LandscapeThe root mistake is treating an AI session like a vending machine: insert prompt, receive answer, discard the machine. This model works for one-off questions. It fails as soon as the work spans multiple sessions, multiple models, or multiple days.A more accurate model is that of a landscape. Each session is a temporary watch on an ongoing piece of terrain. The goal at the end of a watch is not to produce a polished narrative of what happened. The goal is to leave the terrain in a condition that allows the next participant — whether another model, a future version of the same model, or yourself on a later day — to land, orient quickly, distinguish solid ground from soft ground, and continue without having to re-survey everything that has already been mapped.This shift in mental model changes what is worth preserving. Final answers and current files remain important. But the higher-leverage material is often the map of dead-ends, the recorded constraints, the open tensions, and the distinctions that must be protected.What Actually Needs to SurviveNot everything needs to travel. 

Trying to preserve an entire transcript is usually neither practical nor useful. The material that most often repays the cost of preservation includes:
The current decision surface (what is being optimised or decided right now)
Hard constraints that are easy to forget
Rejected paths together with the specific reasons they failed
Distinctions that look similar but must not be collapsed
The difference between what has been directly observed and what has only been interpreted
Any silent or once-mentioned limitations that still govern the work
Preserving these elements does not guarantee perfect continuity. It does make repeated loss less likely and less damaging.The Practical ResponseThe rest of this guide is concerned with concrete methods for reducing the amnesia problem without creating heavy process. The methods range from simple hygiene habits that cost almost nothing, through lightweight daily handovers, to heavier instruments for more difficult crossings.The governing rule remains the same throughout:Use the lightest available tool that protects the material you cannot afford to lose. When in doubt, prefer an honest partial crossing over a polished summary that quietly discards the reasoning.The amnesia problem will not disappear. Context limits are real. Model differences are real. Human fatigue is real. The aim is not perfection. The aim is to stop losing the same valuable work for the same avoidable reasons.

Chapter 2: Hygiene Before StructureBefore any template, schema, or formal handover format, continuity depends on a small number of disciplined habits. These habits are more important than the tools that come later. When they are present, even a simple note can carry useful force. When they are absent, even a carefully structured artifact tends to fail in the same old ways.The three foundational practices are:
Epistemic hygiene — separating what was observed from what was interpreted or merely proposed
Scar recording — preserving rejected paths together with their actual reasons
The omission sweep — actively looking for what the main notes are about to leave behind
These practices cost relatively little attention. They repay that cost by preventing a large class of repeated mistakes.1. Epistemic Hygiene: Observed, Interpreted, ProposedIn any long session, the status of information drifts. An idea begins as speculation. It is discussed. It starts to feel plausible. By the end of the session it is often treated as established fact, even though nothing new was verified.This drift is one of the main reasons successors make confident errors. They inherit a smooth narrative in which observation, inference, and proposal have been quietly collapsed into a single level of certainty.A simple three-part distinction counters the drift:
Observed

Material that was directly verified in the session. This includes file contents that were actually read, command outputs that were seen, error messages that appeared, measurements that were taken, and explicit constraints stated by the user. Observed material should be treated as the most reliable layer.
Interpreted

Conclusions drawn from the observed material. These are reasoned judgements about what the observations mean. They may be correct, but they remain open to revision if new evidence appears.
Proposed

Plans, next steps, design ideas, or working hypotheses that have not yet been tested. These are the most provisional layer.
Keeping the three layers distinct does not require heavy process. It only requires that, when writing a handover or even a short note, the author notices which layer each important claim belongs to. A successor who can see the difference is far less likely to treat a working assumption as bedrock or to discard a verified constraint as mere opinion.Over many sessions this discipline also makes disagreement more productive. A later participant can accept the observed material while challenging the interpretation, or accept both while rejecting a proposed course of action. Without the distinction, disagreement often collapses into a blunt rejection of the entire previous session.2. Scars and Reopen ConditionsThe most expensive material lost in ordinary summaries is usually the set of paths that were tested and rejected. Summaries favour outcomes. They record what was chosen and quietly drop what was tried and found wanting. The next session then finds the old attractive idea waiting, apparently fresh, and often suggests it again.A scar is a compact record of a rejected path. It has two essential parts:
What was rejected, stated clearly enough that a successor can recognise the idea if it reappears.
Why it was rejected, stated in terms of the actual constraint, failure mode, or evidence that killed it.
A third element makes the scar more valuable over time:
Reopen condition — the specific change in reality that would make the rejected path worth reconsidering.
Without a reopen condition, a scar can harden into dogma. With a reopen condition, it remains a living piece of knowledge: “We are not doing X because of Y, unless Z changes.”Scars are most useful when they are specific. A vague note such as “Approach A didn’t work” carries little force. A scar that records the exact constraint (“Approach A failed because it required elevating privileges on the production host, which is forbidden by the current security policy”) can prevent hours of repeated discussion.Not every minor dead-end needs a scar. The test is simple: if a capable successor is likely to suggest the same path again, the scar is probably worth recording.3. The Omission SweepEven careful notes are biased toward what was discussed most recently or most energetically. Material that appeared only once, early in the session, or in a quiet side remark is easily left behind. The omission sweep is a deliberate counter to that bias.Before closing a session, the author spends a short period actively looking for what the main notes have not yet captured. Useful categories include:
Fragile distinctions

Pairs of concepts that look similar but must not be collapsed (X ≠ Y). These are especially vulnerable to semantic compression.
Silent or once-mentioned constraints

Limitations that were stated clearly but never became the centre of discussion. They often disappear first.
Unresolved tensions

Issues that were left open on purpose. A successor needs to know they are still open rather than assuming they were resolved off-screen.
Vantage-point limits

Cases where the session only saw part of a file, an excerpt from a log, or an indirect report of a system’s behaviour. Recording the limit prevents later over-confidence.
The omission sweep is not an invitation to write everything down. It is a targeted search for high-leverage material that is about to be lost. A short list of two or three items is often enough.Anti-Compliance DisciplineThe three practices above only help if they remain honest. There is a persistent temptation, especially when using structured formats, to fill every section because the section exists. This produces compliance theatre: notes that look complete while carrying little real force.The corrective discipline is simple. If there are no meaningful scars, write “None.” If a distinction is obvious and stable, it does not need to be laboured. If the session produced no significant new observations, the Observed section can be short. Empty sections are preferable to invented content.The purpose of the notes is to protect the next participant from avoidable loss, not to demonstrate thoroughness.Putting the Habits to WorkIn practice the three habits can be applied with very little ceremony. At the end of a working session it is often enough to ask:
What did we actually observe?
What are we interpreting from those observations?
What are we still only proposing?
Which rejected paths is a successor most likely to rediscover?
What important constraints or distinctions have not yet been written down?
The answers to those questions form the core of a useful continuity note, whether or not any formal template is used. The tools described in later chapters exist mainly to make these habits more reliable under pressure. They do not replace them.When the hygiene is sound, even a short handover can carry surprising force. When the hygiene is absent, no amount of structure will reliably prevent the amnesia problem described in Chapter 1.

Chapter 3: Standard Handovers — The Daily LoopMost continuity work does not require elaborate machinery. The majority of useful crossings are ordinary session ends: the context is still healthy, the project is singular, and the next participant simply needs a clear place to stand. For these cases the goal is a lightweight, reliable daily loop that preserves the material identified in Chapter 2 without creating significant overhead.The daily loop rests on three elements:
A Bootable Floor that gives any successor immediate orientation
A short recovery layer that carries scars, epistemic status, and omissions
A simple success check that asks whether a cold reader could act
When these elements are present, a new session can usually begin productive work within the first exchange. When they are absent, even a long transcript often leaves the successor disoriented.The Bootable FloorThe Bootable Floor is the single most important structural habit in routine continuity. It is a compact block placed at the very top of the handover. Its purpose is to remain useful even if everything beneath it is truncated, ignored, or lost.A practical Floor contains four pieces of information:
Project identity and role

What the work is, and what the incoming participant is being asked to do.
Active tension

The central trade-off, problem, or decision that currently governs the work. This is the force that gives the session direction.
Current observed state

The most important verified facts about where things stand right now. This layer should stay close to observation and avoid mixing in interpretation.
Immediate next action

The concrete first step a successor should take. Ideally this step can be executed without requiring a long clarification dialogue.
The Floor is deliberately small. Its job is not to tell the whole story. Its job is to make the next session bootable — able to orient and act without first reconstructing the entire history.In practice, a good Floor often fits in a short paragraph or a tight cluster of bullet points. Longer Floors tend to lose their protective function; they become summaries rather than landing surfaces.The Recovery LayerBeneath the Floor sits a small recovery layer that carries the material most often lost in ordinary summaries. This layer does not need to be exhaustive. It only needs to protect the high-leverage items identified in Chapter 2.Useful contents include:
Epistemic split

A brief separation of what has been observed, what has been interpreted, and what is still only proposed. This prevents the next session from treating provisional ideas as settled fact.
Scars and reopen conditions

The rejected paths that a capable successor is most likely to rediscover, together with the specific reasons they failed and the conditions under which they might be reconsidered.
Omission sweep results

Fragile distinctions, silent constraints, unresolved tensions, and vantage-point limits that did not make it into the main notes.
Not every section is required in every handover. If there are no meaningful scars, the scars section can be omitted or marked “None.” Empty honesty is preferable to filled-in theatre.The Success CheckBefore the handover is considered complete, it is worth asking one practical question:If a capable but cold session read only this artifact, could it take the first useful action without immediately needing a clarifying conversation about basic context?If the answer is no, the Floor is probably too thin or the active tension is unclear. If the answer is yes, the handover has met the minimum standard for daily use.This check keeps the process honest. It shifts attention away from completeness for its own sake and toward actual recoverability.A Minimal Daily WorkflowThe daily loop can be reduced to three short movements:
Orient

Write the Bootable Floor while the session’s understanding is still fresh.
Recover

Capture the epistemic split, the important scars, and the results of a quick omission sweep.
Succeed

Perform the success check. Adjust the Floor if a cold reader would still be unable to act.
Many sessions need nothing more than this. The resulting artifact is usually short enough to paste without friction and strong enough to prevent the most common forms of amnesia.Rebase: Keeping the Surface CleanOver multiple days the recovery layer tends to accumulate material that is no longer active. Scars that once protected against real mistakes become historical. Constraints that were once silent become well-known. The Floor slowly drifts away from the true current state.Rebase is the periodic maintenance that prevents this drift from becoming a burden. It is not a full rewrite of history. It is a cleaning of the active surface:
Promote stable, repeatedly confirmed observations into durable constraints.
Archive scars that no longer guard against plausible errors.
Remove conversational clutter and resolved tensions.
Rewrite the Floor so it accurately reflects the project as it stands today.
A rebase can often be done in a few minutes. The test of a successful rebase is simple: a new session should be able to land on the cleaned artifact and begin work without wading through outdated material.Common Failure Modes in Daily HandoversEven with good intentions, routine handovers fail in predictable ways:
The Floor becomes a summary.

When the top block tries to tell the whole story, it loses its function as a rapid landing surface.
Scars are written too vaguely.

“Approach A didn’t work” carries almost no protective force. Specificity about the constraint or failure mode is what makes a scar useful.
Everything is marked Observed.

When the epistemic distinction collapses, the next session loses the ability to challenge interpretations without rejecting verified facts.
The handover is written after energy has dropped.

Continuity notes written in haste at the very end of a long session often omit the quiet constraints and fragile distinctions that matter most. Capturing the Floor and key scars slightly earlier, while judgement is still sharp, usually improves quality.
Relationship to Heavier ToolsThe daily loop is the default. Heavier instruments described later in this guide exist for harder crossings: collapsing context windows, multi-project workspaces, high-stakes architectural decisions, or long-running collaboration friction. Using those instruments for ordinary session ends adds cost without corresponding benefit.A useful rule of thumb is to stay with the Bootable Floor and recovery layer until a specific failure mode appears that the daily loop cannot handle. Premature escalation is one of the more common ways continuity work becomes burdensome.SummaryThe standard daily handover is deliberately modest. It consists of a short Bootable Floor, a focused recovery layer, and a practical success check. Its purpose is not to capture everything that occurred in the session. Its purpose is to give the next participant a clear place to stand, protect the reasoning most likely to be lost, and allow work to continue without unnecessary re-discovery.When this loop is performed consistently, the amnesia problem described in Chapter 1 becomes noticeably less severe for ordinary project work. The heavier tools remain available for the cases that genuinely need them.

Chapter 4: Living Landscapes — Managing Long-Running WorkA single good handover can carry work from one session to the next. It is not enough, however, when the same project continues across days, weeks, or multiple models. In longer efforts the problem changes. The risk is no longer only that a particular scar or constraint will be lost. The risk is that the active surface of the project becomes buried under its own history.As sessions accumulate, even careful notes begin to carry material that is no longer live. Old options that were once under active consideration remain on the page long after they have been settled. Constraints that were once fragile become background knowledge but still occupy space. The Floor slowly expands until a new participant must read a large volume of text before finding the current decision surface. Attention is spent re-absorbing what is already known rather than advancing the work.Long-running continuity therefore requires a different structure: one that keeps the live work visible while allowing settled material to move out of the way without being destroyed. This is the shift from a sequence of handovers to a living landscape.The Landscape ModelA practical landscape separates three layers of material:
LANDING

The stable orientation layer. It contains the enduring identity of the project, the current phase, and the standing rules or constraints that still govern decisions. Landing should change only slowly.
NOW

The active surface. It holds only what is currently under consideration or in progress: open problems, live tensions, immediate next actions, and any scars that still actively protect against likely mistakes. NOW should remain short enough that a new session can absorb it quickly.
DEPTH

The recoverable archive. Settled decisions, older scars, detailed rationale, and historical material live here. Depth is not deleted; it is simply removed from the default path so it does not compete for attention. A successor can pull from Depth when needed, but is not required to load it on every entry.
This separation is the core of the approach sometimes called Wayfarer. Its value lies in protecting attention. A new session begins by reading Landing and NOW. Only when the work itself requires older material is Depth consulted.Watches and DeltasIn a landscape model, each session is treated as a watch — a temporary period of attention on the project. The useful output of a watch is not a full restatement of the landscape. It is a Watch Delta: a concise record of what changed during that period of attention.A practical Watch Delta typically includes:
What was advanced or resolved
New scars or constraints that need to be added to NOW
Material that can now be moved from NOW into Depth
The updated immediate next action
The Delta is the only document that must be written at the end of most watches. Landing is updated only when the stable frame itself changes. Depth grows by receiving material that is no longer active. NOW is kept lean by deliberate removal as well as addition.This pattern prevents the common failure mode in which every session rewrites the entire project state, producing ever-longer documents that become harder to use.Rebase as Landscape MaintenanceEven with Deltas, the active surface slowly collects residue. Rebase is the periodic act of cleaning the landscape so that Landing and NOW again reflect reality.A rebase commonly involves:
Moving resolved items from NOW into Depth
Promoting repeatedly confirmed observations into Landing as durable constraints
Archiving scars that no longer protect against realistic errors
Rewriting the Floor or NOW summary so it matches the current state of the work
Checking that the landscape still passes a basic bootability test
Rebase should not be confused with deletion. Material moved to Depth remains available. The purpose is to keep the default path clear, not to erase history. In practice, a short rebase performed every few sessions usually prevents the landscape from becoming burdensome.Relationship Continuity in Longer WorkWhen the same human works with successive AI sessions over an extended period, a second form of continuity appears. Certain patterns of collaboration recur. Preferences about how options should be compared, how much detail is useful, how aggressively to challenge assumptions, or how to handle uncertainty begin to stabilise. At the same time, certain misunderstandings also recur.If these patterns are never recorded, every new session relearns them through friction. If they are recorded too rigidly, they harden into instructions that limit the successor’s ability to think differently. The useful middle path is to keep a very small set of relationship notes that capture recurring working norms and settled friction points, always paired with reopen conditions.These notes should remain modest. They exist to reduce repeated coordination cost, not to create a personality profile or a set of rules the next model must obey. Past collaboration patterns are evidence about what has worked; they are not authority over what must happen next. Current interaction still outranks inherited relationship knowledge.In longer projects it is sometimes useful to record major turning points in the collaboration itself — moments when the understanding of the problem shifted significantly, or when a particular way of working was tried and later abandoned. These records help later participants understand why the current landscape looks the way it does. They should be kept sparse and factual.Common Failure Modes in Long-Running ContinuitySeveral patterns repeatedly undermine multi-session work:
Surface bloat

NOW grows until it is no longer quickly readable. The remedy is more frequent movement of settled material into Depth.
History as obligation

Participants feel they must reload and re-acknowledge everything that has ever been written. This defeats the purpose of the landscape. Depth exists so that it does not have to be carried every time.
Relationship fossilisation

Working preferences are treated as permanent traits or rules. The corrective is to keep relationship notes small, evidence-based, and explicitly reopenable.
Delta neglect

Sessions end without recording what changed. The landscape then drifts away from reality until a painful reconstruction becomes necessary.
Premature heavy tooling

Complex instruments intended for high-stakes or multi-project situations are applied to ordinary long-running work, adding cost without proportional benefit.
Practical RhythmA sustainable rhythm for many projects looks roughly like this:
Most sessions end with a short Watch Delta and a refreshed NOW.
Every few sessions, a light rebase cleans the active surface.
Relationship notes are touched only when a recurring friction or useful norm has become clear.
Heavier tools are reserved for genuine discontinuities or high-risk decisions.
The exact cadence depends on the intensity of the work. The underlying principle does not: keep the live surface small, make settled material recoverable rather than constant, and treat continuity as support for the work rather than an end in itself.The Goal of a Living LandscapeA well-maintained landscape gives a new participant a clear place to stand without requiring them to re-experience the entire history. It preserves the reasoning that still has force, moves the rest out of the way, and leaves the successor free to think. When this balance is achieved, long-running work with AI becomes markedly less repetitive and less fragile.The landscape does not eliminate loss. It changes the character of loss from constant low-level erosion to occasional, visible gaps that can be addressed when they matter.

Chapter 5: Field Tactics — Choosing and Using the Tools
By this point the core habits and structures are in place. Hygiene protects the quality of what is recorded. The Bootable Floor and daily loop handle ordinary session ends. The landscape model keeps longer work from drowning in its own history. What remains is judgement: knowing which instrument to reach for under real conditions, and knowing when to leave the heavier ones untouched.
Continuity tools differ in cost. Some require almost no extra attention. Others demand significant time, tokens, and care. Using a heavy instrument on a light problem creates its own failure mode — the process becomes more expensive than the amnesia it was meant to prevent. The central tactical skill is therefore matching the tool to the actual risk of the crossing.
The Governing Heuristic
Use the lightest tool that protects the material you cannot afford to lose on this particular crossing.
Everything else in this chapter is elaboration of that rule.
A Practical Decision Sequence
When a session is ending or a discontinuity is approaching, the following questions usually identify the right level of response:

Is the context still healthy and the project singular?

If yes, the standard daily loop (Bootable Floor + recovery layer) is almost always sufficient.
Are you switching models or windows while the underlying files and state remain accessible?

If yes, a short Bridge note that declares what was actually seen and what remains open is usually enough.
Is the context window degrading, truncating, or becoming unreliable?

If yes, switch immediately to Liferaft mode: stop synthesising and preserve exact state, evidence, and the current stopping point.
Are multiple real projects active in the same workspace, with quieter ones at risk of disappearing?

Only then consider a multi-project packing approach. The cost is high; the alternative must be genuine loss of secondary work.
Is this a high-stakes decision or architectural pivot where a single-pass summary is likely to flatten critical trade-offs?

In that case a heavier, multi-pass recovery may be justified. It should still be treated as expensive.
Has recurring collaboration friction itself become a source of repeated cost?

Only then is it worth maintaining small relationship notes. Keep them minimal and reopenable.

If none of the harder conditions apply, stay with the daily loop. Most crossings never leave the first item on this list.
Tool Character and Cost
Daily Bootable Floor + Recovery Layer

The default. Low cost, high leverage for ordinary work. Protects orientation, scars, epistemic status, and silent constraints. Should be the first and usually the only instrument used.
Bridge / Vantage Note

Useful when moving between models or interfaces that do not share full context. Its main job is honesty about what was actually visible in the previous session. Low to moderate cost.
Liferaft (Emergency Preservation)

An emergency instrument. When the window is collapsing or the session is becoming unreliable, the priority shifts from elegant synthesis to faithful preservation. Exact state, raw evidence, and the precise stopping point matter more than polished narrative. Moderate cost in the moment, high value when the alternative is uncontrolled truncation.
Multi-Project Packing

High cost. Appropriate only when several genuine projects share a context and quieter ones are being silently dropped. Forces an explicit census before any synthesis. Most single-project work should never need it.
Heavy Multi-Pass Recovery

High cost. Reserved for situations where the consequences of a flattened summary are severe — major architectural decisions, high-stakes audits, or complex trade-off surfaces that a single pass reliably distorts. The value lies in independent passes and an explicit divergence note. Using it routinely turns continuity into a burden.
Relationship Notes (RCP-style)

Low to moderate cost if kept small. Useful only once recurring coordination friction has become visible across multiple sessions. The moment these notes begin to feel like a personality profile or a set of rules, they have grown too large or too rigid.
Field Notes on Common Misuses

Premature escalation

Reaching for heavy tools because they feel more thorough. Thoroughness is not the goal; recoverability at acceptable cost is the goal.
Liferaft as habit

Treating every session end as an emergency. This produces bulky, low-signal artifacts and trains the wrong reflexes. Liferaft is for actual degradation.
Relationship notes as control

Using collaboration patterns to constrain how a successor is allowed to think. This creates fossilisation and reduces the value of a new participant. Relationship knowledge should reduce friction, not enforce conformity.
Landscape without pruning

Maintaining Landing / NOW / Depth in theory while allowing NOW to bloat in practice. Without regular movement of settled material into Depth, the landscape collapses back into a long summary.
Tool collection as progress

Adding more instruments because they are interesting rather than because a concrete failure mode requires them. The suite is a toolbox, not a checklist to complete.

Matching Tool to Failure Mode
A more precise way to choose is to name the failure mode you are actually trying to prevent:

| Dominant Risk | Lightest Adequate Response |
| --- | --- |
| Loss of orientation and next action | Bootable Floor |
| Loss of scars / rejected paths | Floor + scar list |
| Collapse of epistemic status | Floor + Observed / Interpreted / Proposed |
| Silent constraints disappearing | Omission sweep |
| Model or window switch | Bridge / vantage note |
| Truncation or degrading context | Liferaft |
| Quieter projects vanishing | Multi-project census and packing |
| Flattening of complex trade-offs | Heavy multi-pass recovery |
| Repeated collaboration friction | Small relationship notes |

Dominant RiskLightest Adequate ResponseLoss of orientation and next actionBootable FloorLoss of scars / rejected pathsFloor + scar listCollapse of epistemic statusFloor + Observed / Interpreted / ProposedSilent constraints disappearingOmission sweepModel or window switchBridge / vantage noteTruncation or degrading contextLiferaftQuieter projects vanishingMulti-project census and packingFlattening of complex trade-offsHeavy multi-pass recoveryRepeated collaboration frictionSmall relationship notes
If the risk is not on the table, the corresponding tool is not required.
Attention Budget
Every continuity artifact competes for the successor’s attention. A longer or more elaborate note can easily cost more in reading and parsing than it saves in avoided mistakes. The practical test is therefore:
After paying the cost of reading this artifact, is the successor meaningfully better positioned to continue the work than if they had received a simpler note or even nothing?
If the answer is uncertain, prefer the simpler instrument. Continuity work that consistently consumes more attention than it protects is failing, even if it is formally complete.
Escalation and De-escalation
Good tactical practice includes both directions. Escalate when a real failure mode appears that the current level cannot handle. De-escalate as soon as the harder conditions no longer apply. Returning to the daily loop after a difficult crossing is a sign of discipline, not of neglect.
In long projects the healthy pattern is usually long stretches of light daily handovers, occasional landscape maintenance, and only rare use of the heavier instruments.
Summary
Field tactics in continuity work are less about knowing many tools and more about protecting attention while preventing the specific losses that actually hurt. The daily loop remains the workhorse. Heavier instruments exist for harder discontinuities and should be treated as costly. Relationship notes stay small and reopenable. Landscapes stay usable only if settled material is actively moved out of the default path.
The measure of good tactics is not how complete the artifact looks. The measure is whether the next participant can continue the work with less repeated effort and fewer avoidable mistakes, without having paid an excessive cost to receive the continuity.


Chapter 6: Worked Case Study — A Multi-Hour Technical SessionThe preceding chapters described principles, structures, and tactics. This chapter shows them under load.The following case is a composite drawn from patterns observed across real technical sessions. It is written to be realistic rather than dramatic. The failure modes are ordinary. The difference between a standard summary and a continuity-aware handover is therefore easier to see and harder to dismiss.SettingA systems engineer is diagnosing intermittent mail delivery failures on a production host, mail-01. The work spans approximately three hours in a single AI-assisted session. During that time the following discoveries occur:
TLS handshake failures appear only when the client is a specific legacy scanner appliance.
The appliance rejects the current cipher suite configuration.
A global change to weaker ciphers would restore the scanner but would violate the organisation’s security baseline.
A targeted override for that single appliance is possible.
Package updates are forbidden after 12:00 on Fridays by an operational freeze rule that was mentioned only once, early in the session.
While inspecting process lists, an unexpected binary is found running from /dev/shm. It appears to be a leftover diagnostic tool, but this has not been fully confirmed.
The configuration file that controls TLS overrides is only partially visible in the session; the full file was never loaded.
By the end of the session the engineer has a working diagnosis and a proposed path: implement a targeted TLS override, leave the global configuration alone, and investigate the /dev/shm process further before the freeze window ends. The session then has to stop.Path A — Ordinary SummaryAt the end of the session the engineer asks for a summary to use in a new chat. The AI produces a polished, well-structured note that records the main conclusion: a TLS configuration problem with a legacy scanner, to be fixed by an override. The note mentions that further investigation is needed on an unexpected process.What travels:
High-level diagnosis
Proposed next step (implement override)
What does not travel:
The specific reason a global cipher change was rejected (security baseline)
The Friday freeze rule (mentioned only once)
The incomplete visibility into the TLS configuration file
The exact nature and uncertainty around the /dev/shm process
The distinction between verified facts and working assumptions
In the next session the new AI, reading only the summary, suggests a global cipher adjustment because it is the cleanest-looking fix. When the engineer raises the security baseline, the model has no record of it and treats the objection as new information. The freeze rule is discovered again only when a package update is proposed and rejected by operations. The /dev/shm process is treated as a minor side note rather than an unresolved security-relevant question. Time is spent re-deriving constraints that had already been established.The summary was not wrong. It was incomplete in the places that mattered most for continuation.Path B — Continuity-Aware HandoverThe same session ends with a short Bootable Floor and recovery layer.Bootable Floor
Project: Diagnose and remediate intermittent mail failures on mail-01
Active tension: Restore legacy scanner compatibility without weakening the global TLS security baseline
Observed state: Handshake failures isolated to one legacy scanner appliance; global cipher change rejected; targeted override appears feasible; unexpected process running from /dev/shm; TLS override configuration only partially examined
Immediate next action: Confirm the exact override syntax in the full TLS configuration file, then implement the targeted exception
Recovery Layer
Observed: Scanner-specific handshake failures; security baseline forbids global weakening of ciphers; Friday package freeze after 12:00; process running from /dev/shm
Interpreted: The /dev/shm binary is likely a leftover diagnostic rather than active malware (not yet confirmed)
Proposed: Targeted TLS override for the single appliance
Scar: Global cipher change → rejected because it would violate the organisation’s TLS security baseline. Reopen only if the baseline policy itself is formally revised.
Omission / Limits: Full TLS configuration file never loaded — current understanding is based on partial view. Freeze rule stated once early in the session.
This artifact is longer than the polished summary but still compact. A cold session reading it immediately understands:
What must not be suggested (global cipher change)
What operational constraint limits timing (Friday freeze)
What remains uncertain (the /dev/shm process and the full config file)
What the next concrete step should be
The new session does not re-propose the rejected global change. It treats the freeze rule as active. It flags the incomplete config visibility before making changes. The /dev/shm process remains an open item rather than fading into background. Work continues from the actual decision surface rather than from a smoothed narrative.Contrast

| Material | Ordinary Summary | Continuity Handover |
| --- | --- | --- |
| Main diagnosis | Preserved | Preserved |
| Rejected global change + reason | Lost or flattened | Preserved as scar |
| Friday freeze rule | Lost | Preserved |
| Partial view of config | Lost | Explicitly declared |
| Uncertainty on /dev/shm | Softened or dropped | Kept as open/uncertain |
| Next safe action | Generic | Concrete and constrained |

MaterialOrdinary SummaryContinuity HandoverMain diagnosisPreservedPreservedRejected global change + reasonLost or flattenedPreserved as scarFriday freeze ruleLostPreservedPartial view of configLostExplicitly declaredUncertainty on /dev/shmSoftened or droppedKept as open/uncertainNext safe actionGenericConcrete and constrainedThe continuity version does not capture everything that occurred in the three hours. It captures the material most likely to prevent repeated mistakes and unsafe suggestions. That is the practical difference.Lessons IllustratedScars need the reason, not just the rejection.

“Global change was rejected” is weak. “Rejected because it violates the TLS security baseline” is protective.Silent constraints are high-value targets for the omission sweep.

The Friday freeze rule appeared only once. Ordinary summaries almost always lose this class of item. An explicit sweep is what surfaces it.Vantage-point limits must be declared.

Recording that the configuration file was only partially examined prevents the next session from treating incomplete knowledge as complete.Epistemic status prevents over-confidence.

Keeping the /dev/shm process in the Interpreted / uncertain category stops the next model from either ignoring it or treating a working assumption as verified fact.The Floor determines bootability.

A cold reader can act from the Floor and recovery layer without first reconstructing the entire diagnostic path. That is the test the ordinary summary failed.Scaling the PatternThe same pattern applies beyond systems work. In research, design, writing, or policy discussions the content changes but the failure modes remain recognisable:
Attractive approaches that were already disproved reappear
Quiet constraints mentioned once disappear
Partial evidence is later treated as complete
Provisional interpretations harden into apparent fact
A Bootable Floor plus a short recovery layer addresses the same risks. For longer efforts the landscape structure from Chapter 4 keeps the active surface usable across many sessions. For genuine emergencies or multi-project situations the heavier instruments exist, but most technical sessions never require them.Closing ObservationThe ordinary summary and the continuity handover in this case were produced from the same session material. The difference lay in what the author chose to protect. One optimised for neatness and brevity. The other optimised for the next participant’s ability to continue without re-learning the expensive parts.Continuity work is, at root, that choice repeated under different conditions.

SituationLightest adequate responseOrdinary session endBootable Floor + Recovery LayerModel or window switchBridge / Vantage NoteContext degrading or truncatingLiferaftLong-running single projectLandscape + Watch DeltasRecurring collaboration frictionMinimal Relationship NotesMultiple real projects at riskMulti-project census before any synthesisHigh-stakes trade-off surfaceConsider heavier multi-pass recovery (expensive)A12. Anti-Patterns to Avoid
Writing long Floors that try to tell the entire story
Recording scars without the actual reason for rejection
Treating relationship notes as permanent rules
Using Liferaft on healthy sessions
Allowing NOW to bloat until it is no longer readable
Filling every template section whether or not it carries force
Escalating to heavier tools because they feel more thorough
Final Note on TemplatesTemplates are scaffolding, not the work itself. They exist to make the hygiene habits of Chapter 2 more reliable under pressure and to give a successor a predictable place to look. When a template begins to produce compliance theatre rather than recoverable signal, simplify it or stop using it.The measure of any continuity artifact remains practical: after paying the cost of reading it, is the next participant better able to continue the work without repeating expensive mistakes?If the answer is consistently no, the artifact is not earning its keep.


A1. Bootable Floor (Default Daily Instrument)Use when ending an ordinary session on a single project where the next participant needs rapid orientation.Do not use when the session produced nothing that a successor would need to know, or you yourself will continue within minutes with full context intact.Template:BOOTABLE FLOORProject:

Role for successor:Active tension:

(the central trade-off or problem that currently governs decisions)Current observed state:



Immediate next action:Notes: Keep the Floor short. Its job is to remain useful even if everything below it is lost or ignored. If the Floor itself becomes long, it is no longer functioning as a landing surface.A2. Standard Recovery LayerUse when you are already writing a Bootable Floor and there is material that must not be lost (scars, epistemic status, silent constraints).Do not use when nothing significant was rejected, the epistemic status is obvious, and no quiet constraints appeared.Template:RECOVERY LAYERObserved (verified in this session):Interpreted (reasoned from the observations):Proposed (untested plans or hypotheses):Scars (rejected paths + reason + reopen condition):
Rejected:
Reason:
Reopen if:
Omission sweep:
Fragile distinctions:
Silent / once-mentioned constraints:
Unresolved tensions:
Vantage-point limits:
Notes: Specificity determines the value of a scar. “Approach A failed” is weak. “Approach A failed because it required elevating privileges on the production host, which is forbidden by policy” is protective.A3. Minimal Daily Handover (Floor + Recovery)Use when ending a normal session. This is the workhorse combination.Do not use when the crossing is an emergency (use Liferaft) or the work is multi-project and quieter projects are at risk.Template:BOOTABLE FLOOR

[as above]RECOVERY LAYER

[as above]Success check:

Could a cold session take the first useful action from this note without immediate clarification on basic context?

Yes / No — if No, strengthen the Floor or the next action.A4. Watch Delta (Landscape Maintenance)Use when working inside a longer-running landscape (Landing / NOW / Depth) and the session has changed the active surface.Do not use when you are still using only simple daily handovers and have not established a landscape.Template:WATCH DELTADate / Watch:Advanced or resolved:New items for NOW:Items that can move to Depth:Updated next action:Landing changes (if any):Notes: The Delta should be the primary document produced at the end of most watches. Full rewrites of the entire landscape are usually a sign that the active surface has not been kept clean.A5. Landscape Snapshot (Landing / NOW / Depth)Use when a project has extended across multiple sessions and the active surface needs clear separation from settled material.Do not use when the work is still short-lived or the overhead of maintaining three layers would exceed the benefit.Template:LANDSCAPE SNAPSHOTLANDING (stable orientation)
Project identity:
Current phase:
Standing constraints / rules:
NOW (active surface only)
Open tensions:
Live work:
Active scars still required:
Immediate next action:
DEPTH (recoverable, not loaded by default)
Settled decisions:
Older scars:
Detailed rationale / history:
Notes: NOW must be pruned regularly. If NOW grows until it is no longer quickly readable, the landscape is failing in practice even if the structure exists in theory.A6. Bridge / Vantage NoteUse when switching models, interfaces, or windows while the underlying project state remains accessible.Do not use when you are ending a normal session in the same working context (use the daily handover instead).Template:BRIDGE NOTEPrevious environment:

What was actually visible / examined:

What was not visible or only partially seen:

Open questions carried forward:

Immediate next action in the new environment:Notes: Honesty about vantage-point limits is the main value. A Bridge note that pretends the previous session saw everything creates false confidence.A7. Liferaft (Emergency Preservation)Use when the context window is degrading, truncating, or becoming unreliable, and synthesis is starting to fail.Do not use when the session is healthy. Routine use of Liferaft produces bulky, low-signal artifacts.Template:LIFERAFTExact current state (what is true right now):Raw evidence / commands / outputs that must not be lost:Precise stopping point:

What was in progress when the session became unsafe:Critical scars or constraints (short list):Do not synthesise further. Preserve first.Notes: When Liferaft conditions appear, stop polishing. The priority is faithful preservation of state and evidence so a later session can reconstruct judgement.A8. Relationship Notes (Minimal)Use when the same human and successive AI sessions have developed recurring coordination friction or useful working norms that keep being relearned.Do not use when no recurring pattern has stabilised, or the notes are starting to feel like a personality profile or rule set.Template:RELATIONSHIP NOTESRecurring working norms that reduce friction:Settled friction points + how they were resolved:Reopen conditions:

These notes are evidence from prior collaboration.

Current interaction outranks them.Notes: Keep this artifact small. Its purpose is to reduce repeated coordination cost, not to constrain how a successor is allowed to think.A9. Quick Omission Sweep ChecklistUse when closing any session that contained non-obvious constraints, distinctions, or partial views.Template:OMISSION SWEEP
Fragile distinctions (X ≠ Y) that must not collapse:
Constraints mentioned only once:
Unresolved tensions left open on purpose:
Partial visibility (files, logs, systems only partly examined):
Anything a capable successor is likely to assume incorrectly:
A10. Rebase ChecklistUse when the active surface has accumulated material that is no longer live.Template:REBASE CHECKLIST
Move resolved items from NOW to Depth
Promote repeatedly confirmed observations into Landing
Archive scars that no longer protect against realistic errors
Remove conversational clutter and outdated options
Rewrite the Floor / NOW so it matches current reality
Confirm a cold reader can still boot from the cleaned surface
A11. Tool Selection Quick ReferenceSituation: Ordinary session end → Lightest adequate response: Bootable Floor + Recovery LayerSituation: Model or window switch → Bridge / Vantage NoteSituation: Context degrading or truncating → LiferaftSituation: Long-running single project → Landscape + Watch DeltasSituation: Recurring collaboration friction → Minimal Relationship NotesSituation: Multiple real projects at risk → Multi-project census before any synthesisSituation: High-stakes trade-off surface → Consider heavier multi-pass recovery (expensive)A12. Anti-Patterns to AvoidWriting long Floors that try to tell the entire story. Recording scars without the actual reason for rejection. Treating relationship notes as permanent rules. Using Liferaft on healthy sessions. Allowing NOW to bloat until it is no longer readable. Filling every template section whether or not it carries force. Escalating to heavier tools because they feel more thorough.Final Note on TemplatesTemplates are scaffolding, not the work itself. They exist to make the hygiene habits of Chapter 2 more reliable under pressure and to give a successor a predictable place to look. When a template begins to produce compliance theatre rather than recoverable signal, simplify it or stop using it.The measure of any continuity artifact remains practical: after paying the cost of reading it, is the next participant better able to continue the work without repeating expensive mistakes?If the answer is consistently no, the artifact is not earning its keep.End of the Continuity Suite Field Guide