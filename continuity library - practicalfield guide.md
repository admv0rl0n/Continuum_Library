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