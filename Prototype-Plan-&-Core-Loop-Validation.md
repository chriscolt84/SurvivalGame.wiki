A plan for future experiments only — this document does not begin or authorize game implementation.

# Purpose
Determine whether the game's central experience is fun, understandable, and feasible before committing to broad production. Each prototype should answer a small number of questions with the least possible content and fidelity.

# Validation Target
The central proposition is that a player can identify a home-system need, plan a purposeful expedition, recover finite resources or knowledge, return with meaningful tradeoffs, and convert those findings into a persistent capability that reduces one problem while revealing the next.

# Candidate Core Loop
Assess needs and choose a concrete project.
Research requirements and prepare a loadout.
Travel to a known or suspected source.
Forage, scavenge, dismantle, and choose what can be carried.
Return, store, process, study, repair, or install.
Experience a lasting change in the bunker or homestead.
Reassess the new bottleneck and plan again.

# Key Hypotheses
P-01 — Planning an expedition around a specific home need feels motivating rather than administrative.
P-02 — Physical carrying and storage create satisfying tradeoffs without excessive friction.
P-03 — Combining knowledge, skill, tools, facilities, and materials is understandable and rewarding.
P-04 — Installing a major system produces a strong sense of earned, visible progress.
P-05 — Finite resources make locations and choices meaningful without causing paralysis or unrecoverable mistakes.
P-06 — Moving from stored supplies to renewable self-sufficiency creates a compelling long-term arc.
P-07 — The loop remains interesting with minimal or no combat.

# Prototype Principles
Use placeholders, grey boxes, simple text, cards, or spreadsheets when they answer the question.
Build only what a test requires; exclude polish, final art, broad content, and unrelated systems.
Measure player decisions and understanding, not visual impressiveness.
Record what was learned, what changed, and what remains uncertain after every test.
Advance only when the current risk is understood well enough to justify the next cost.

# Stage 0 — Paper and Systems Model
## Question
Can the economy and progression structure produce meaningful choices before any playable software exists?
## Minimum Test
Map a small bunker, three nearby locations, a short item list, and one installation project such as basic water purification.
Use cards or a simple model for storage, carrying, time, condition, and resource depletion.
Walk through several simulated days and different player priorities.
## Evidence of Success
Different plans are viable, tradeoffs are legible, and no single resource or action trivializes the loop.
The project chain can be explained without hidden rules or excessive exceptions.
## Explicit Exclusions
No engine, character controller, final interface, art, animation, combat, or large item database.

# Stage 1 — Greybox Expedition Loop
## Question
Is it satisfying to leave the bunker for a purposeful supply run and return with constrained, useful finds?
## Minimum Playable Scope
One bunker room, one route, one scavenging location, simple movement and interaction.
A short physical inventory with weight or volume limits.
A project objective, a few useful items, decoys, and mutually exclusive carrying choices.
Persistent containers and depletion for the tested location.
## Success Signals
The player can state their objective before leaving and explain their choices after returning.
At least one carry, route, or salvage decision creates genuine hesitation.
The round trip feels purposeful even without combat or final visuals.
## Failure Signals
The run feels like random looting, inventory work dominates, or the best choice is always obvious.

# Stage 2 — Knowledge-to-Installation Loop
## Question
Does multi-part progression make installing a system feel earned rather than bureaucratic?
## Minimum Playable Scope
One major project, preferably water or basic power.
One knowledge source, one relevant skill threshold, one tool or workbench requirement, and a small bill of materials.
Visible installation stages, diagnostics, completion feedback, and a persistent functional benefit.
## Success Signals
Players understand why each prerequisite matters and can form a plan when one is missing.
Completion materially changes daily life and creates a memorable sense of relief or capability.
## Failure Signals
Requirements feel arbitrary, the interface becomes a checklist maze, or completion is only a numerical bonus.

# Stage 3 — Persistence and Finite-World Test
## Question
Do persistent item placement and finite location resources deepen attachment and strategy over multiple sessions?
## Minimum Playable Scope
Several storage locations, two or three expedition sites, item condition, and saved depletion state.
A reason to revisit, preserve, or partially dismantle a location.
A recovery path for poor earlier decisions.
## Success Signals
Players remember where objects are, develop routes and habits, and treat locations as places rather than loot nodes.
Scarcity creates planning without creating an unnoticed soft lock.

# Stage 4 — Sustainability Arc Model
## Question
Does the transition from bunker stores to self-sufficient homesteading create a satisfying medium-term strategy?
## Minimum Test
Compressed seasonal simulation for food, water, energy, maintenance, and one crop or preservation chain.
Tradeoffs between immediate consumption, infrastructure, reserves, and renewable production.
A simple future community demand to test whether surplus has purpose.
## Success Signals
Players change strategy across time horizons and can identify why their homestead is or is not resilient.
Renewable systems reduce drudgery but introduce interesting planning or maintenance.

# Test Sequence and Gates
Approve the high concept and core pillars.
Resolve only the setting and rules required for Stage 0.
Run Stage 0 and revise the loop before selecting implementation technology.
Define acceptance criteria for Stage 1; then choose the fastest suitable prototype route.
After each stage, decide to continue, revise, split the question, park the feature, or stop.

# Playtest Protocol
Ask the tester to think aloud, but do not explain the intended strategy during the run.
Record objectives, decisions, confusion, abandoned plans, time spent, and emotional peaks.
Separate observed behavior from interpretation and requested features.
Test the same hypothesis with more than one scenario before drawing a broad conclusion.

# Core Metrics and Evidence
Comprehension: can the player explain the goal, requirements, and cause of success or failure?
Intentionality: how often are outings driven by a chosen project rather than undirected looting?
Decision quality: how many choices involve plausible alternatives and consequences?
Friction: where does sorting, carrying, travel, or prerequisite management become tedious?
Payoff: does a completed installation meaningfully change behavior and emotion?
Resilience: can the player recover from mistakes without making finite resources meaningless?

# Playtest Feedback Template
Test ID and prototype stage:
Question being tested:
Scenario and starting conditions:
What the player tried to do:
Observed decisions and confusion:
Most satisfying moment:
Most frustrating or tedious moment:
What the tester expected to happen:
Evidence for or against the hypothesis:
Recommended change for the next test:
Decision: continue, revise, split, park, or stop:

# Before Any Software Prototype
Approve a single core project to test.
Choose the minimum location and item set.
Define what success and failure mean for the hypothesis.
Agree what is explicitly excluded.
Record the decision in the Decision Log; only then plan implementation.
