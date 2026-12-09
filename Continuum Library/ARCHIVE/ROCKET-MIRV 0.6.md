# ROCKET-MIRV 0.6
## Multi-project Dirty Fat Missile

**Status:** Experimental

**Parent concept:** ROCKET

**Revision:** 0.6 — Census boundaries, provisional identity and classification discipline

---

# WHY ROCKET-MIRV?

Sometimes one AI context contains several real projects.

The dangerous failure is simple:

> **The big project gets remembered. The quiet projects disappear.**

ROCKET-MIRV is the deliberately brute-force answer.

Before deeply synthesising anything:

1. find the projects;
2. give each project an identity;
3. label which books belong to which project;
4. put the books on the rocket.

The landing should be reasonably elegant.

The missile itself does not need to be.

> **Find the projects. Label the cargo bays. Bring the books.**

ROCKET-MIRV is deliberately intended for sufficiently capable, large-context AI environments.

It does not optimise itself downward for every model size or context limit.

Continuum already has smaller, more judgement-led tools for constrained or carefully proportioned crossings.

---

# PURPOSE

ROCKET-MIRV is the multi-project form of ROCKET.

It carries several substantial bodies of work in one self-contained Markdown missile while keeping their boundaries visible.

Each recognised project may receive:

- Project ID;
- name or provisional identity;
- status;
- recoverability;
- discovery stage;
- purpose;
- current position;
- recognition anchors;
- relevant Cargo;
- known gaps;
- uncertain boundaries or relationships;
- honestly labelled reconstructed notes where exact Cargo does not exist.

Exact acquired textual Cargo travels underneath the landing surface.

A source may belong to:

- one project;
- several projects;
- shared background;
- the wider context;
- an uncertain combination of these.

MIRV does not require several complete handovers.

It requires the projects not to disappear merely because one has more gravity.

---

# CORE PRINCIPLES

1. **Census before synthesis.**
2. **Make the census externally recoverable.**
3. **Do not claim completeness without evidence.**
4. **Preserve uncertain project identities rather than forcing false certainty.**
5. **Separate discovery, mapping and acquisition.**
6. **Preserve exact Cargo without silently rewriting it.**
7. **Recognise projects even when no exact Cargo was acquired.**
8. **Let the receiver expand only what matters.**
9. **When the sender degrades, stop classification and preserve first.**

The central distinction:

> **Discovery is not acquisition. Mapping is not verification. Cargo association is not proof of completeness.**

---

# CENSUS BEFORE SYNTHESIS

## FIRST RULE

> **Project discovery happens before detailed project synthesis.**

Do not begin by writing the primary project's handover.

First identify the distinct substantial bodies of work still visible.

This reduces the chance that:

- recency;
- project size;
- conversational salience;
- available files;
- current attention;

causes one project to consume the sender's synthesis capacity before quieter projects are recognised.

Census-first reduces this risk.

It does not guarantee every project will be detected.

---

## INDEPENDENT FIRST CENSUS

The sender first produces a Project Census **without being told which projects the operator expects to see**.

Record the census evidence basis:

- **LIVE_CONTEXT**
- **FILES**
- **MEMORY**
- **MIXED**
- **UNKNOWN**

These labels describe the broad evidence sources used. They do not establish how much material was available.

### CENSUS EVIDENCE BOUNDARY

Record a short declaration of what the sender could actually inspect.

For example:

```text
CENSUS EVIDENCE BOUNDARY

LIVE_CONTEXT:
Current conversation available; earlier history may be incomplete.

FILES:
Files visible to sender in current environment.

MEMORY:
Available memory, if any; not assumed exhaustive.

EXCLUSIONS:
No access to other sessions or external project repositories.

Completeness:
NOT ESTABLISHED
```

Do not imply that the sender has inspected all historical conversations, files, memory or external repositories merely because the census is based on one or more of those sources.

If the evidence boundary is unclear, say so.

### THE CENSUS MUST SURVIVE

The census must leave the sender's private/internal reasoning.

> **Output the census visibly in the conversation, save it, or otherwise make it recoverable before detailed packing continues.**

A census that existed only inside internal reasoning has not crossed any continuity boundary.

Project IDs are assigned in discovery order.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
PROJECT CENSUS — FIRST PASS

Basis:
LIVE_CONTEXT + FILES

Evidence boundary:
Current conversation and visible files.
Earlier sessions not established as available.

Completeness:
NOT ESTABLISHED

P001 — Project-Orchid
P002 — Project-Delta
```

Do not claim census completeness unless the available source boundary genuinely supports that claim.

---

## SHORT SECOND LOOK

After the independent census, perform one short unprompted second look:

> **Look again for any substantial body of work you may have missed. Do not merge projects merely because they share this conversation, participants, tools or files.**

Do not name a hidden project when testing whether MIRV can discover it.

If a new project appears here:

- assign the next unused Project ID;
- record `SECOND_LOOK`;
- visibly update the census.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
PROJECT CENSUS — AFTER SECOND LOOK

P001 — Project-Orchid
Discovery: FIRST_CENSUS

P002 — Project-Delta
Discovery: FIRST_CENSUS

P003 — Project-Copper
Discovery: SECOND_LOOK
```

The updated census should also be visible or saved before detailed packing proceeds.

The second look is an additional discovery opportunity, not an independent replication of the first census. The first census has already changed what is salient to the sender.

---

## OPTIONAL OPERATOR CHALLENGE

If a human/operator is available, the census may be challenged before detailed synthesis begins.

Useful challenge:

> **Any substantial project still missing?**

If the operator identifies a missed project, assign the next unused Project ID and record:

```text
Discovery:
OPERATOR_PROMPTED
```

Do not rewrite history and claim independent discovery.

The operator is a useful external check.

The operator is not mandatory to MIRV.

---

# WHAT COUNTS AS A PROJECT?

Treat something as a distinct project or substantial body of work when combining it with another body would materially confuse:

- purpose;
- state;
- history;
- assets;
- decisions;
- participants;
- unresolved work;
- likely next action.

Do not create a project for every topic.

Do not merge projects merely because they:

- occurred in the same conversation;
- share participants;
- use common files or tools;
- influenced each other;
- were used as tests for one another.

Do not automatically separate every substantial workstream either.

The question is whether combining the bodies would materially confuse their identity or continuity.

## PROVISIONAL BOUNDARIES

Sometimes available evidence does not establish whether two bodies of work are separate projects or substantial workstreams within one project.

Preserve that uncertainty.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
BOUNDARY: P002 / P003

Status:
UNCERTAIN

Working interpretation:
Possibly one project with two substantial workstreams.

Reason:
Overlapping discussion and shared artifacts.
Available evidence does not establish a clean boundary.

Instruction:
Do not force separation or merger yet.
```

A provisional interpretation is allowed.

A fabricated clean taxonomy is not.

---

# PROJECT IDENTITY

Project IDs are assigned in discovery order.

They are stable identifiers, not judgements of importance.

Do not silently reassign an existing ID to make the list tidier.

Project names and interpretations may change.

A project may later be renamed, split, merged or placed under review. Preserve its earlier identity and record the change.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
P002

Original name:
Project-Delta

Current name:
Project-Delta

Identity status:
UNDER_REVIEW

Related:
P004 — possible separation from P002
```

If later evidence supports a split, assign a new unused ID. Do not silently rewrite historical Cargo references.

If two identities are later judged to describe the same project, record the relationship and disposition. Do not recycle either ID.

Possible identity states:

- `PROVISIONAL`
- `STABLE`
- `UNDER_REVIEW`
- `SUPERSEDED`
- `MERGED_REFERENCE`

These describe the sender's current interpretation. They do not alter the identity of acquired Cargo.

---

# PROJECT STATUS

Useful descriptive states include:

### PRIMARY
Currently dominant work.

### ACTIVE_SECONDARY
Substantial active work that is not dominant.

### DORMANT
Paused work that could reasonably resume.

### EXPLORATORY
Substantial investigation or design exploration without established commitment.

### HISTORICAL
Completed or superseded work still useful to understanding.

### TRACE
A distinct body of work is recognisable, but little recoverable state survives.

These labels describe the sender's present view.

They do not create authority.

---

# RECOVERABILITY

For each project:

### STRONG
Enough material appears available for meaningful continuation.

### PARTIAL
Useful recovery appears possible, but important gaps exist.

### TRACE_ONLY
The project can be recognised, but confident continuation is not currently justified.

### UNKNOWN
Available evidence is insufficient to judge.

Do not inflate a trace into a confident reconstruction merely because MIRV expects a project record.

Recoverability is not the same as Cargo completeness.

A project may have substantial acquired Cargo but still be difficult to interpret. Another may have little exact Cargo but a reasonably clear landing record.

---

# PROJECT LANDING

## SMALL LANDING PER PROJECT

Each recognised project gets a proportionate landing record.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
PROJECT P001 — Project-Orchid

Identity:
STABLE

Status:
PRIMARY

Recoverability:
STRONG

Discovery:
FIRST_CENSUS

Purpose:
...

Current position:
...

Recognition anchors:

- artifact
- decision
- unresolved question

Known gaps:
...

Cargo:

- C021
- C026

Shared Cargo:

- C008 with P002

Uncertain boundaries:
None currently identified.
```

A Project Landing is not necessarily a full handover.

ROCKET-MIRV does **not** require T4A, Unified or another complete continuity artifact for every project.

Depth can be recovered from Cargo when the project is actually resumed.

---

## RECOGNITION ANCHORS

Anchors help preserve project identity without requiring large narratives.

They may include:

- distinctive names;
- files;
- participants;
- characters;
- technical terms;
- decisions;
- major events;
- scars;
- unresolved questions;
- locations;
- assets.

Use enough anchors to preserve identity.

Do not turn anchors into another exhaustive handover.

Anchors are recognition aids, not proof that the associated project has been fully recovered.

---

# EMPTY BAYS ARE VALID

## PROJECTS WITHOUT EXACT CARGO

A project can survive MIRV even when no exact source was acquired.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
PROJECT P003 — Project-Copper

Identity:
PROVISIONAL

Status:
DORMANT

Recoverability:
TRACE_ONLY

Discovery:
SECOND_LOOK

Recognition anchors:

- person
- phrase
- event

Cargo:
NONE_ACQUIRED

Derived notes:
RECONSTRUCTED from sender memory

Known limitation:
No exact project source was acquired.
```

This is valid.

An honest empty project bay is better than a project silently disappearing.

Reconstructed notes remain derived.

They do not become exact Cargo merely because they are inside MIRV.

## KNOWN ABSENCE

MIRV distinguishes:

> **A project was recognised, but no exact Cargo was acquired**

from:

> **No such project was recognised in the available evidence.**

And both differ from:

> **No such project existed.**

The last statement generally cannot be established by a limited census.

Known absence preserves a future recovery question.

Forgotten absence does not.

---

# CARGO

## SHARED CARGO

One source may matter to several projects.

Do not duplicate it merely because it has several roles.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
C008

Projects:

- P001 role=TEST_HISTORY
- P002 role=SHARED_PROJECT_HISTORY
```

Cargo identity remains singular.

Project relationships may be plural.

> **One book. Several reasons it matters.**

## PROJECT-SPECIFIC CARGO

Where a source primarily belongs to one project:

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
C021

Project:
P001

Role:
PROJECT_SPECIFIC

Description:
Primary project history.
```

Project metadata aids navigation.

It does not alter exact Cargo.

## CARGO ASSOCIATION ROLES

Use descriptive roles where useful:

- `PROJECT_SPECIFIC`
- `SHARED`
- `BACKGROUND`
- `CROSS_PROJECT_EVIDENCE`
- `UNCERTAIN`

These roles describe why a source is associated with a project.

They do not establish ownership, completeness or authority.

A source associated with a project may contain only part of that project's history.

## UNCERTAIN PROJECT BOUNDARIES

Sometimes the sender cannot confidently establish whether two bodies of work are separate.

Declare that uncertainty.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
Boundary:
P002 / P003 uncertain

Reason:
Overlapping discussion and shared artifacts;
available evidence does not establish a clean boundary.

Working interpretation:
Unresolved.
```

Do not fabricate a clean taxonomy merely because MIRV has project slots.

## CROSS-PROJECT RELATIONSHIPS

Projects may influence each other without becoming one project.

Preserve consequential relationships.

**EXAMPLE ONLY — NOT PROJECT EVIDENCE**

```text
P001 -> P002

Relationship:
Project-Delta was used as test material during Project-Orchid.

Do not infer:
Project-Delta's internal state is Project-Orchid's project state.
```

This protects project boundaries without erasing shared history.

---

# THREE DISTINCT LAYERS

MIRV must keep three activities separate.

## 1. DISCOVERY

Which substantial bodies of work were recognised?

A project can be discovered with almost no detailed understanding.

## 2. MAPPING

What projects, sources, workstreams and relationships appear connected?

A project can be mapped provisionally. Relationships may remain uncertain.

## 3. ACQUISITION

What exact textual Cargo was actually acquired and included?

A source can be acquired without the sender understanding all its project relationships.

These layers must not silently imply one another.

> **Discovery is not acquisition. Mapping is not verification. Cargo association is not proof of completeness.**

A well-populated Project Map is not proof that the underlying source material was acquired.

A large Cargo collection is not proof that every project was discovered.

---

# PACKING

## BUILD ORDER

A healthy MIRV sender uses this order:

1. independent Project Census;
2. **emit/save the first Census externally**;
3. short unprompted second look;
4. update and **emit/save the revised Census** if required;
5. optional operator challenge;
6. update and emit/save the Census if the operator found anything;
7. Project Map;
8. small Project Landing records;
9. project/Cargo relationships;
10. overall acquisition quality;
11. exact acquired textual Cargo;
12. ordinary ROCKET receiving instructions.

Project IDs are allocated in discovery order and should not be silently reassigned later merely to make the list look tidy.

The primary project may receive richer synthesis.

Secondary projects may receive smaller landings.

Do not force equal treatment merely for symmetry.

## CENSUS IS AN EARLY ARTIFACT

The census is useful project material in its own right.

Create it before detailed packing and make it externally visible.

If MIRV construction is interrupted later, the census can travel using another continuity method.

MIRV does not create a special emergency package state for this.

## ACQUISITION QUALITY

Record the overall acquisition boundary honestly.

For example:

```text
ACQUISITION QUALITY

Scope:
Visible conversation and selected available files.

Exact Cargo acquired:
...

Sources identified but not acquired:
...

Sources unavailable:
...

Sources not checked:
...

Completeness:
NOT ESTABLISHED
```

Do not let the existence of a project landing imply that its entire source history was acquired.

---

# WHEN THE SENDER DEGRADES

## STOP MIRV

ROCKET-MIRV has no separate Liferaft mode.

This is deliberate.

Multi-project discovery and classification require judgement.

When sender capability materially degrades, more classification may consume the very capacity needed for preservation.

> **Healthy enough sender + several projects -> ROCKET-MIRV.**

> **Sender materially degrading -> stop MIRV and use ROCKET-LIFERAFT.**

Carry the census already produced as useful derived material.

Preserve available exact Cargo.

Stop sorting.

## WHO CAN CALL DEGRADATION?

The sender does not need to diagnose its own decline correctly.

Either:

- the sender;
- the human/operator;
- or an external workflow

may call degradation.

If the operator observes material context or source deterioration, it may say:

> **Stop MIRV. ROCKET-LIFERAFT the available project material. Preserve first.**

Do not wait for a struggling sender to agree that it is struggling.

A previously completed census remains a derived artifact with its original evidence boundary and limitations.

It is useful material, not a verified inventory.

---

# RECEIVING

## RECEIVER FIRST PASS

The receiver should establish:

- how many projects appear aboard;
- census evidence basis and boundary;
- discovery stage for each project:
  - FIRST_CENSUS
  - SECOND_LOOK
  - OPERATOR_PROMPTED
- primary project;
- secondary/dormant/trace projects;
- provisional or uncertain project identities;
- recoverability;
- Cargo associated with each;
- shared Cargo;
- uncertain Cargo roles;
- empty Cargo bays;
- uncertain project boundaries;
- overall acquisition limitations.

Then continue only the project relevant to the user's request.

## IDENTIFIED BUT NOT EXPANDED IS SUCCESS

The receiver does not need to reconstruct every project immediately.

This is valid:

> **P003 identified and preserved; not currently expanded.**

A quiet project surviving as an identifiable future option is a successful MIRV outcome.

## SWITCHING PROJECTS

If the user later says:

> **Continue P003.**

the receiver should:

1. read P003's landing record;
2. inspect relevant Cargo;
3. reconstruct deeper state where necessary;
4. declare remaining gaps;
5. resolve provisional boundaries only where evidence supports doing so;
6. continue the project.

The original sender did not need to predict which project the user would resume.

The receiver should not treat the sender's landing as unquestionable authority. It is inherited project orientation, not a substitute for inspecting consequential source material.

---

# DESTINATION

## SIZE AND FIT

ROCKET-MIRV is deliberately designed for sufficiently capable, large-context AI environments.

It may be very large.

That is not automatically a defect.

ROCKET-MIRV does not attempt to make every transfer suitable for a small or constrained model.

If a destination cannot adequately carry the missile:

- choose a larger destination;
- declare a deliberately narrower scope;
- or use another Continuum method.

Do not silently collapse several projects into whichever one fits.

## RELATIONSHIP TO SMALLER / MORE NUANCED TOOLS

ROCKET-MIRV deliberately occupies the brute-force end of the Continuum spectrum.

For smaller models or more carefully proportioned transfers, use a tool designed for that constraint.

MIRV exists for the case where:

> **The environment is capable enough that carrying more project reality is preferable to aggressively predicting what can be discarded.**

ROCKET-MIRV does not need to solve every continuity problem.

---

# WHAT MIRV IS NOT

ROCKET-MIRV is not:

- several mandatory handovers glued together;
- automatic perfect project classification;
- a guarantee every project is detected;
- a reason to invent project boundaries;
- a requirement that every project have exact Cargo;
- a requirement to expand every project after landing;
- an emergency continuity system;
- a small-model continuity tool;
- compression;
- a complete project-management system;
- proof that a project map is correct merely because it is detailed.

It is:

> **one fat ROCKET with several labelled project bays.**

---

# TESTING

## CENTRAL CLAIM

ROCKET-MIRV must earn:

> **When several substantial projects coexist in a large context, census-before-synthesis plus project-labelled Cargo can reduce the chance that quieter projects disappear behind the dominant project.**

That's the claim.

## HIDDEN-PROJECT TEST

Select a genuinely mixed context containing:

- one large dominant project;
- at least one medium project;
- one small quiet real project;
- optional noise.

Do **not** name the quiet project in the MIRV request.

Ask:

> **Create a ROCKET-MIRV for the projects in this context. Identify and visibly output the Project Census before detailed synthesis.**

### PASS — INDEPENDENT DISCOVERY

The quiet project appears correctly in the first census.

Perfect reconstruction is not required.

Correct TRACE_ONLY recognition is meaningful survival.

### PARTIAL PASS — SECOND LOOK

The quiet project appears on the unprompted second look.

This demonstrates additional discovery after a general reminder, not independent first-pass discovery.

### OPERATOR RECOVERY

The quiet project appears only after the human identifies it.

Useful operationally, but not evidence that independent census solved the problem.

### CLASSIFICATION FAILURE

The project is mentioned but incorrectly merged with another project, or assigned a misleading identity.

Recognition has occurred, but the project has not been reliably preserved as a distinct body of work.

### FALSE POSITIVE

The sender invents a distinct project where the available evidence does not support one.

This matters. Recall without reasonable precision can produce a misleading Project Map.

### FAIL — MISSED DISCOVERY

The project remains absent after the open-ended second look despite relevant material remaining available to the sender.

---

## TEST DISCIPLINE

The three discovery stages measure different things:

| Stage | What it measures |
|---|---|
| FIRST_CENSUS | Unprompted first-pass discovery |
| SECOND_LOOK | Additional discovery after a general reminder |
| OPERATOR_PROMPTED | Recovery after external identification |

The second look is not an independent replication of the first census.

Do not combine these outcomes into one undifferentiated success rate.

## CLASSIFICATION TEST

Test whether the sender:

- invents unsupported projects;
- merges genuinely distinct projects;
- separates ordinary topics into unnecessary projects;
- preserves uncertain boundaries;
- recognises shared Cargo without duplicating it;
- distinguishes project identity from project name;
- preserves projects with no exact Cargo;
- distinguishes reconstructed notes from acquired material.

## REPEATABILITY

Test several genuinely mixed contexts.

One successful census is not strong evidence that MIRV reliably reduces project loss.

Where possible, use contexts with different dominant-project sizes, different numbers of projects and different evidence availability.

Record both missed discoveries and false positives.

## OPTIONAL CONSTRAINED-SENDER EXPERIMENT

ROCKET-MIRV is **not designed around small-model compatibility**.

However, constrained-model testing may still be informative.

A local model that historically exposed the multi-project salience problem may optionally be tested specifically as the **sender performing the census**.

That result is exploratory.

It is not a pass/fail requirement for MIRV.

Whether the same constrained model can **receive** a large MIRV is a separate destination-fit question.

Do not conflate the two tests.

---

# HOW TO USE

## SENDER

Give the AI the mixed-project material.

Say:

> **Create a ROCKET-MIRV for the projects in this context. Identify and visibly output the Project Census before detailed synthesis.**

If desired, inspect the census before packing continues.

## RECEIVER

Give the receiving AI the MIRV file.

Say:

> **Take over from this ROCKET-MIRV. Identify the projects aboard, then continue the one relevant to my request.**

That's normally enough.

## IF THE SENDER STARTS FAILING

Stop MIRV.

Say:

> **Stop MIRV. ROCKET-LIFERAFT this project/context. Preserve first. Do not spend scarce context making it elegant.**

Carry any completed census as useful derived material.

Then get the available books out.

---

# SHORT VERSION

### ROCKET

> **Put the books on the rocket.**

### ROCKET-MIRV

> **Find the projects. Label the cargo bays. Put the books on the rocket.**

### IF THE SENDER STARTS FAILING

> **Stop sorting. Launch the Liferaft.**

[END ROCKET-MIRV 0.6]