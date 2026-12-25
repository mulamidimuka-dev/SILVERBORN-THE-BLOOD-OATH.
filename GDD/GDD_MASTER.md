# GAME DESIGN DOCUMENT
## SILVERBORN: THE BLOOD OATH

### Design pillars
- Brotherhood and betrayal drive the emotional story.
- Sylvax resonance provides power with clear limits and consequences.
- Combat is responsive, readable and skill-based.
- Gothic exploration rewards curiosity with narrative and useful discoveries.
- Progression changes tactical options rather than only inflating numbers.

### High concept
A third-person 3D dark-fantasy action-RPG about a survivor bound to Sylvax after Dracula's forces destroy his family. The protagonist must navigate a world shaped by fear, blood oaths and supernatural power while confronting the brother who chose Dracula's side.

### Core player loop
1. Enter a connected 3D region or hub.
2. Receive a main objective, side objective or discovery lead.
3. Explore, inspect lore, navigate hazards and meet characters.
4. Fight, evade, use resonance and solve environmental challenges.
5. Complete objectives and receive XP, resources, equipment or story information.
6. Upgrade at safe points, manage inventory and save.
7. Unlock a route, encounter, character beat or new region.

### Controls: Android proposal
Left virtual stick for movement; right-side drag for camera; context interaction; light/heavy attack; dodge; optional guard/parry; skill buttons; resonance control; target lock. Provide adjustable sensitivity, button size/opacity/position and left-handed layout. Support controller if feasible. Never obscure boss telegraphs or the player silhouette.

### Combat
Use animation-driven states and explicit hitbox/hurtbox definitions. Support light combos, committed heavy attacks, directional dodge, optional guard/parry after testing, Sylvax skills and authored boss phases. Define startup/active/recovery windows, range, arc, damage, stagger, resource cost and cancel windows. Ensure enemy telegraphs are readable through silhouette, animation, sound and VFX. Avoid unresponsive animation locks.

### Sylvax resonance
Sylvax communicates with the protagonist and can enter a resonance / controlled-possession state. Its origin, goals and limits remain TO CONFIRM. Proposed system: resonance meter, discrete skills, costs and cooldowns; a temporary possession state changes selected moves, animation, audio, VFX and combat properties. Benefits must have balancing constraints. Player agency and possession boundaries must be clear.

### Enemies and bosses
Archetypes: basic melee pursuer, ranged pressure unit, shielded defender, fast flanker, heavy elite, supernatural enemy and unique bosses. AI uses perception, navigation, telegraph, attack, recovery, stagger and death states. Bosses require authored patterns, phases, fairness tests and distinctive silhouettes.

### World and exploration
Proposed structure is semi-open connected regions, not one giant empty map. Each region needs a visual identity, landmarks, combat spaces, optional discoveries, quest beats, safe points and performance budgets. Region names and map are TO CONFIRM. Traversal mechanics must be reliable on touch controls.

### Quests, dialogue and cinematics
Support main story, brother-related quests, Sylvax investigations, region stories and optional challenges. Quest records require stable IDs, prerequisites, objective state, rewards and save persistence. Use in-engine 3D cinematics where practical, with subtitles, animation events, camera rails and skip rules. Avoid fake choices without consequences.

### Progression
Potential tracks: character level, attributes, weapon upgrades, armor/accessories, Sylvax abilities and passive talents. Exact stats, slots, currencies, drops and costs are TO CONFIRM. Explain each upgrade's effect and avoid excessive grinding.

### UI and accessibility
Screens: title, continue/new game, settings, pause, inventory, equipment, skills, quest log, map, dialogue and results. HUD may be a 2D overlay for touch usability while the world remains fully 3D; diegetic 3D UI can be used where it improves immersion without harming legibility. Include subtitle size, reduced camera shake, remapping and target assist where feasible.

### Save design
Autosave at safe points, mission transitions and major progression events. Use versioned save data, validation, backup and migration. Updates must not reset progression.

### Content lock questions
Confirm protagonist/brother names, age/appearance references, family members, why the family was attacked, why the brother joined Dracula, why Dracula spared the protagonist, Sylvax origin/limits, world name, regions, factions, ending, story length, languages and content rating before final narrative production.