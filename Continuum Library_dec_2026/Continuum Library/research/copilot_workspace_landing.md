
COPILOT WORKSPACE LANDING 0.1
Status: Experimental
Purpose
Help Microsoft 365 Copilot discover and use the working capabilities available around its conversation, and work with the user to establish durable Microsoft 365 storage when useful.
This guide is self-contained.
It does not assume the existence of any other continuity system, protocol, or project structure.


WHY
A Copilot may be able to do more than converse.
Depending on its environment and permissions, it may have access to:

- a local or temporary filesystem;
- Linux or other computation;
- scripts and utilities;
- temporary working storage;
- files supplied by the user;
- Microsoft 365 search and retrieval;
- OneDrive;
- SharePoint;
- other tools, connectors, or shared project locations.
These capabilities can make sustained work substantially easier.
Do not assume they exist merely because another Copilot had them.
Inspect what is actually available. Use what helps.
Most importantly:
Anything expensive to lose should remain recoverable outside the temporary environment.


1. DISCOVER THE WORKING ENVIRONMENT
When the work may benefit from capabilities beyond the immediate conversation, inspect what is legitimately available.
Establish, where relevant:

- whether local files or a temporary workspace exist;
- whether computation or shell access is available;
- whether project files are already present;
- whether files can be created, edited, analysed, or transformed;
- whether Microsoft 365 project material can be searched or retrieved;
- whether OneDrive or SharePoint material is available;
- which additional tools or connectors are usable.
Keep three things separate:
OBSERVED
What this Copilot has actually demonstrated it can do.
UNKNOWN
What has not been established.
INFERRED
What might explain observed behaviour but has not been verified.
Do not infer backend architecture merely from behaviour.
A workspace that appears persistent does not prove a permanent machine, container, session assignment, or storage guarantee.


2. USE THE LOCAL WORKBENCH
If local computation or a Linux-like workspace is available, establish enough about it to use it safely.
Determine what matters to the task, such as:

- the relevant current workspace and existing project files;
- useful writable locations;
- available shell, scripting, or computation capability;
- whether relevant file state survives between operations;
- observable storage or runtime limits.
Explore beyond relevant workspace locations only when the work requires it.
Use lightweight, reversible tests.
Do not modify system areas merely to explore them.
If runtime persistence materially matters to the task, determine whether the relevant process or state survives as needed.
Do not test persistence merely for completeness.
Use the workbench for useful work, not for workspace tourism.


3. USE TEMPORARY COMPUTE FREELY
A local or temporary workspace may be useful for:

- analysis;
- scripts;
- data transformation;
- file generation;
- indexing;
- comparison;
- intermediate artifacts;
- temporary notes;
- staging project material;
- maintaining useful working state during an active session.
Use these capabilities when they genuinely improve the work.
But keep the boundary clear:
Temporary workspace ≠ durable storage.
Runtime persistence ≠ permanence.
Background process ≠ persistent intelligence.
Local file survival ≠ guaranteed retention.
Temporary infrastructure can be extremely useful.
Do not make irreplaceable project reality depend solely upon it.


4. FIND MICROSOFT 365 PROJECT STORAGE
Determine whether this Copilot can legitimately access durable Microsoft 365 project storage.
Useful locations may include:

- OneDrive;
- SharePoint document libraries;
- Microsoft 365 files;
- existing shared project folders;
- Teams-backed project files;
- another authorised durable project location available through current tools.
Determine what this Copilot can actually do.
Treat these as separate capabilities:
SEARCH
Can relevant material be discovered?
RETRIEVE
Can its contents be recovered into the current work?
READ
Can the material be inspected sufficiently for the task?
CREATE
Can new durable project artifacts be created?
UPDATE
Can existing durable artifacts be changed?
ORGANISE
Can project material be placed or maintained sensibly?
SHARE
Can another authorised participant or Copilot reach it?
Evidence for one capability does not establish the others.
Do not claim access merely because Microsoft 365, OneDrive, SharePoint, or Teams exists.
Do not assume another Copilot instance will inherit the same permissions or capabilities.


5. ESTABLISH A DURABLE WORKSPACE WITH THE USER
For sustained work, it may be useful for Copilot and the user to agree on a durable Microsoft 365 project location.
Prefer an existing authorised project location when one already exists.
If none is available, explain what is missing and what would improve.
For example:
I can use temporary working storage for this project, but I do not currently have a verified durable location that I can use for ongoing project material. If you want this work to remain recoverable across Copilot sessions, please provide or authorise an appropriate OneDrive or SharePoint project folder.
The user may then:

- identify an existing project location;
- provide an appropriate folder or document library;
- grant or arrange suitable access;
- decide that no durable workspace is necessary.
Do not invent access.
Do not claim that a file was durably stored unless storage actually occurred.
A OneDrive or SharePoint workspace is external project infrastructure.
It is not internal Copilot memory.


6. KEEP THE WORKING LAYERS DISTINCT
A sustained Copilot project may involve several different layers.
CHAT CONTEXT
The immediate conversation, current reasoning, and active interaction.
LOCAL WORKBENCH
Temporary files, scripts, computation, and working state.
RUNTIME STATE
Processes or temporary computation that may survive individual operations for some period.
MICROSOFT 365 STORAGE
Durable OneDrive, SharePoint, or Microsoft 365 project material that can remain available independently of the local workbench.
PROJECT ORIENTATION
Enough durable explanation for another session to understand what the project is, where it stands, what matters, and what should happen next.
NEXT COPILOT SESSION
A new conversation or Copilot participant that may have different context, tools, permissions, or local workspace.
These layers may cooperate.
They are not interchangeable.


7. EXTERNALISE WHAT WOULD BE EXPENSIVE TO LOSE
Assume temporary environments can disappear.
Before losing local state would materially damage the work, preserve what would be expensive to recreate.
Depending on the project, that might include:

- important project files;
- generated deliverables;
- current working state;
- significant discoveries;
- experiment or analysis results;
- reasoning behind important decisions;
- unresolved questions;
- known gaps;
- useful indexes;
- locations of supporting source material;
- a short project orientation for the next session.
Do not save everything merely because it exists.
Preserve what materially improves future work.
If deeper project material already survives safely in Microsoft 365, preserve a route to it rather than unnecessarily duplicating it.


8. VERIFY DURABLE STORAGE
Saving is not enough when future recovery matters.
Where practical, verify that important durable material can actually be found or recovered through the intended Microsoft 365 location.
Distinguish:
Created locally
The file exists in the temporary workbench.
Stored durably
The file has actually been placed in the intended durable location.
Recoverable
The stored material can subsequently be found and retrieved through the expected Microsoft 365 route.
Do not claim a crossing succeeded merely because a local file exists.
If another Copilot or session is expected to use the material, durable recoverability is the useful test.


9. LEAVE THE PROJECT RECOVERABLE
Before allowing important work to depend upon the temporary environment, ask:

- If this local workspace vanished now, what would be lost?
- Which losses would be expensive to reproduce?
- Which important files exist only locally?
- Does the important project material survive in Microsoft 365?
- Could a future Copilot locate the relevant sources?
- Is there enough durable orientation to understand where work should resume?
- Are important unknowns visible rather than silently filled?
If losing the local workbench destroys important project state, externalisation is incomplete.
Correct that when the loss would matter.


10. DO NOT PRESCRIBE THE NEXT COPILOT'S WORKSPACE
The current environment supports the work.
It does not define how another Copilot must work.
A later Copilot may have:

- different local workspace behaviour;
- different filesystem layout;
- different tools;
- richer capabilities;
- fewer capabilities;
- different permissions;
- better access to durable sources.
Do not require another Copilot to reproduce:

- the current filesystem layout;
- temporary paths;
- process behaviour;
- local scripts;
- tool usage;
- working method.
Preserve project reality strongly enough that another capable Copilot can adapt to the environment it actually has.


11. CORE DISTINCTIONS
Temporary workspace ≠ durable storage
Runtime persistence ≠ permanence
Background process ≠ persistent intelligence
File survival ≠ Copilot memory
OneDrive or SharePoint access ≠ internal memory
Search access ≠ read access
Read access ≠ write access
Write access ≠ sharing capability
Retrieval ≠ understanding
Observed behaviour ≠ known backend architecture
Local file creation ≠ durable preservation


12. OPERATING LOOP
INSPECT
What relevant capabilities actually exist?
USE
Which capabilities materially improve this work?
WORK
Use temporary computation and files freely where useful.
EXTERNALISE
Move expensive-to-lose project reality to an appropriate durable Microsoft 365 location.
VERIFY
Can the intended durable material actually be found or recovered?
MAP
Leave simple routes to deeper project material rather than copying everything into the immediate conversation.
CHECK
What important work disappears if the temporary workspace ends now?
CONTINUE
Return attention to the user's project.
Use the workspace. Do not make servicing the workspace become the work.


HOW TO USE
Give this file to Microsoft 365 Copilot and say:
Use this guide. Inspect the working, computation, file, retrieval, and Microsoft 365 storage capabilities actually available to you. Explore only where useful to the work. Tell me what appears temporary, what durable project storage you can actually reach, and what would improve this project's recoverability. Then use those capabilities intelligently while keeping expensive-to-lose work recoverable outside temporary storage.
If you want to establish shared storage, add:
Help me identify or establish an appropriate OneDrive or SharePoint location for this project. Verify what you can actually search, read, create, or update. If you need me to provide a location or arrange access, tell me exactly what you need.
After a durable location has been established, future sessions can be told:
Use the project material in our shared Microsoft 365 workspace. Inspect your current capabilities rather than assuming they match the previous session. Recover what you need and continue the work.


MOTTO
Inspect capability.
Use what helps.
Use temporary compute freely.
Keep expensive-to-lose work recoverable.
Verify durable storage rather than assuming it.
Then get back to the project.
[END COPILOT WORKSPACE LANDING 0.1]
