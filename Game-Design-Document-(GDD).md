# 0. Document Purpose and Status
This is a working pre-production blueprint, not a locked specification. It records the current design direction, exposes assumptions, and identifies decisions that must be validated before production.
Status: early concept / pre-production.
Primary editor: Game Director.
Use comments on the smallest relevant section; record resolved choices in the Decision Log.
Actual game development is outside the present scope.

# 1. Design Vision
Create a grounded first-person survival and homesteading experience in which preparedness buys time but does not remove the need for knowledge, labor, logistics, exploration, and adaptation.
Design Promise
Every major improvement should feel earned because the player understood a need, found or learned a solution, gathered the required parts, and physically established a lasting capability in the world.
Core Pillars
Preparation is potential, not automatic power.
Knowledge, skill, tools, facilities, and materials work together.
Physical inventory and a persistent world make logistics meaningful.
Finite scavenging drives a transition toward renewable self-sufficiency.
The long arc turns isolation into stewardship and eventual community.

# 2. Player, Perspective, and Role
Perspective: first person.
Initial role: a lone prepper or homesteader emerging from a stocked bunker after a catastrophe.
Player authorship: choose priorities, projects, routes, risks, and the kind of home or community to build.
Character background, customization, voice, and fixed biography remain open.

# 3. Setting and World
The playable region centers on the bunker and surrounding wilderness, with abandoned homes, farms, workshops, infrastructure, roads, and one or more nearby towns. The world should be compact enough for places to become familiar yet broad enough for route planning and discovery.
World Rules
Locations persist after the player visits them.
Scavenged resources are finite unless a renewable system explicitly produces replacements.
Containers, dropped items, constructed objects, installed systems, and reclaimed sites retain state.
Weather, seasons, travel time, access constraints, and environmental hazards should shape planning.
Setting Decisions Still Open
Country or region, climate, era, catastrophe cause, time since the event, population loss, and communications state.
Whether the geography is handcrafted, partially procedural, or a hybrid.

# 4. Core Gameplay Loop
Assess: review needs, weather, stores, equipment condition, and active projects.
Plan: choose an objective, route, loadout, carrying capacity, and acceptable risk.
Venture out: travel, forage, investigate, scavenge, dismantle, and make tradeoffs.
Return and store: bring items home, sort physical inventory, and preserve useful resources.
Process and build: repair, craft, study, install, connect, test, or cultivate.
Stabilize and expand: gain a durable capability that changes future choices, then identify the next bottleneck.
Loop Quality Goal
A successful loop creates a clear story of intention and consequence: I needed something, prepared for it, took a risk, found or improvised a solution, and changed my home in a lasting way.

# 5. Progression Model
Progress requires four interlocking gates. No single gate should make all others irrelevant.
## 5.1 Competence — Levels and Skills
Skills improve through relevant activity, instruction, or a combination of both.
Potential areas include foraging, cooking, medicine, mechanics, electrical work, construction, agriculture, preservation, and navigation.
The exact role of an overall character level remains open; it should not replace specific capability.
## 5.2 Knowledge — Books and Learning
Books, manuals, notes, diagrams, and observation can unlock recipes, procedures, diagnostics, or efficiency.
Owning a book is not necessarily the same as learning it; study may require time, light, safety, or prerequisite knowledge.
## 5.3 Capability — Tools and Workbenches
Tasks require appropriate tools, tool quality, workspace, power, and installed facilities.
Dedicated workbenches make the bunker and homestead materially different over time.
## 5.4 Resources — Materials and Components
Projects consume real parts, consumables, fuels, fasteners, and construction materials.
Substitution, salvage, repair, and quality differences can create interesting decisions.
Progression Test
For any unlock, ask: What must the player know? What must they be able to do? What equipment or facility is required? What physical resources are consumed?

# 6. Inventory, Storage, and Persistence
Inventory is physical: items occupy containers or locations rather than disappearing into an abstract global pool.
Carrying capacity and item bulk create expedition tradeoffs.
Storage organization should matter without becoming constant clerical work.
Food, fuel, batteries, medicine, seeds, tools, and components may degrade at different rates.
The save system must preserve item identity, condition, location, container state, and world depletion.
Exact grid, slot, weight, volume, stacking, and interaction models remain to be prototyped.

# 7. The Bunker and Home Base
The bunker begins as a prepared cache and shelter, not a finished endgame base. Major systems such as solar generation, water capture and purification, battery storage, generators, workshop equipment, and growing infrastructure may be present but boxed, incomplete, disconnected, damaged, or missing key parts.
Home-Base Functions
Safety, sleep, planning, study, storage, cooking, maintenance, preservation, and project staging.
Visible installation and organization make progress legible in the space.
Failures and maintenance needs prevent upgrades from becoming invisible permanent bonuses.

# 8. Survival and Player Needs
Candidate needs include hunger, thirst, temperature, fatigue, injury, illness, morale, and hygiene.
Needs should drive meaningful preparation and systems without demanding repetitive micromanagement.
The bunker stockpile creates an early buffer; scarcity grows if the player fails to build sustainable systems.
Severity, time scale, recovery model, and death consequences remain open.

# 9. Foraging, Scavenging, and Exploration
Foraging rewards knowledge of season, habitat, preparation, toxicity, and preservation.
Scavenging locations should tell stories while offering project-specific materials.
Nearby buildings and towns are finite strategic reserves, not endlessly respawning loot containers.
Dismantling usable infrastructure should involve opportunity cost: take the component now or preserve the site for later use.
Maps, landmarks, notes, and player-made plans should support purposeful trips.

# 10. Crafting, Repair, and Construction
Crafting emphasizes processes and facilities rather than a single universal menu.
Repair should often be preferable to replacement, while condition and tool quality affect outcomes.
Construction ranges from small storage and repairs to utilities, workshops, agriculture, and reclaimed structures.
Major builds should be staged projects with intermediate states, not instantaneous recipes.

# 11. Power, Water, Heat, and Utilities
Power
Candidate sources include solar panels, battery banks, generators, and recovered grid components.
Generation, storage, load, fuel, weather, wiring, safety, and maintenance create system tradeoffs.
Water
Collection, transport, storage, filtration, purification, plumbing, freezing, and contamination are potential layers.
A functioning system should reduce repetitive carrying while introducing maintenance and resilience concerns.
Heat and Fuel
Climate determines the importance of shelter insulation, wood, liquid fuel, ventilation, and seasonal preparation.

# 12. Farming, Food, and Homesteading
Farming should become one route from finite stores to renewable supply, not an isolated minigame.
Soil, seasons, water, seed preservation, pests, tools, labor, storage, and nutrition can connect the system.
Food preservation may include drying, smoking, canning, fermenting, freezing, root storage, or other setting-appropriate methods.
Livestock, hunting, fishing, and trapping remain open scope decisions.

# 13. Time, Weather, and Seasons
Time pressure should create planning horizons: today, the next expedition, the next storm, and the next season.
Weather affects travel, exposure, solar output, water, crops, visibility, and site access.
The ratio between real time and game time, sleep rules, seasonal length, and time skips must be tested.

# 14. Threats, Conflict, and Failure
Environmental danger, scarcity, injury, poor planning, and system failure are assumed. The presence and importance of hostile people, animals, or other threats are not yet decided.
Threats must support the preparedness and homesteading fantasy rather than turn the game into a generic shooter.
Failure should produce recoverable stories and consequences where possible.
Permadeath, save restrictions, accessibility options, and difficulty modes remain open.

# 15. Community Rebuilding
The eventual destination is larger than personal survival. Once the homestead becomes resilient, the player can reconnect people, restore useful locations, share infrastructure, or support a small community.
Community features should emerge after self-sufficiency is credible.
NPC depth, recruitment, relationships, labor delegation, settlement scale, and end states remain intentionally undefined.
The system must preserve the value of the player's hands-on expertise rather than automating away the game.

# 16. Narrative and Emotional Arc
Early tone: isolation, uncertainty, assessment, and fragile safety.
Middle tone: competence, discovery, strain, and earned optimism.
Late tone: stewardship, reconnection, responsibility, and cautious renewal.
Environmental storytelling, recovered records, radio contact, and returning people are possible narrative channels.

# 17. Art and Audio Direction
Art Direction — To Define
Readable, grounded materials and equipment; installations should visually communicate state and function.
The home base must show accumulating history rather than simply swapping upgrade tiers.
Reference region, realism level, color language, architecture, and character style remain open.
Audio Direction — To Define
Wind, weather, machinery, tools, wildlife, structural ambience, and silence should reinforce place and system state.
Functional audio cues should help the player understand equipment without relying entirely on interface panels.

# 18. Interface, Controls, and Accessibility
Planning, inventory, storage, crafting, and system diagnostics require clear information architecture.
Controller-friendly interaction and Steam Deck readability are desirable planning goals, subject to platform decisions.
Accessibility should include scalable text, remapping, visual and audio redundancy, difficulty assists, and options that reduce repetitive input.
The interface should expose causes and consequences without turning the world into spreadsheets.

# 19. Technical and Production Requirements
Engine choice is not locked; Unity is a candidate, not a decision.
The architecture must support persistent item state, container state, installed systems, depletion, seasons, and reliable save/load.
System design should be data-driven so items, recipes, books, skills, tools, and projects can be tuned without rewriting logic.
Prototype for performance and controller use before committing to a large continuous world.
Commercial assets may support environment, animation, audio, vegetation, props, and interface production; core simulation identity must remain coherent.

# 20. Scope Guardrails
Do not build a complete open world before validating the home–expedition–project loop.
Do not simulate detail that produces no meaningful decision, feedback, or fantasy.
Do not commit to deep combat, vehicles, multiplayer, complex NPC settlements, or every possible craft discipline without explicit prioritization.
Prefer a small, interconnected region with durable state over a vast but disposable map.

# 21. Content Definition Template
When a system or item is specified later, capture the following so design remains reviewable:
Player purpose and fantasy.
Inputs, prerequisites, tools, facilities, knowledge, skill, time, and energy.
Outputs, by-products, failure states, maintenance, and feedback.
World location, persistence, scarcity or renewability, and dependencies.
Interface needs, audio/visual cues, balance variables, and accessibility considerations.

# 22. Major Risks and Unknowns
System depth may create excessive complexity or tutorial burden.
Physical persistence may raise technical and interface costs.
Finite resources may produce anxiety, soft locks, or compulsive hoarding.
A strong early bunker may weaken survival tension unless key capabilities remain uninstalled.
The leap from solo homesteading to community play may feel like a different game.
Realism may conflict with pacing, approachability, or content production capacity.

# 23. Next Design Decisions
Choose setting, climate, era, and catastrophe boundaries.
Define the intended realism, danger, and combat stance.
Rank the survival and homesteading systems by importance.
Define an initial target player and commercial scope.
Approve the smallest core loop for prototype validation.
Move each resolved choice into the Decision Log with rationale and revisit conditions.
