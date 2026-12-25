# TECHNICAL DESIGN DOCUMENT

## Engine decision
Godot 4.x is the leading candidate, not locked. Run a feasibility spike with actual intended assets and Android export before final selection. Compare import pipeline, rigging/retargeting, animation, navigation, lighting, mobile rendering, profiling and CI.

## Feasibility spike acceptance
Import representative character, environment, weapon and animations; validate skeleton and skinning; implement third-person camera and touch input; one navigable enemy with telegraphed attack; one combat exchange; one Sylvax state/ability; save/load; Android export and real-device install. Record engine version, logs, frame time, memory, load time and limitations. No test claims without evidence.

## Proposed modules
- Bootstrap/AppLifecycle: startup and scene transitions.
- GameState: authoritative session/progression.
- InputRouter: touch, controller and remapping.
- PlayerController: movement and traversal.
- CameraRig: follow/orbit/collision/lock-on/cinematic control.
- CharacterAnimation: state machines, blends and animation events.
- CombatManager: attacks, hit windows, hitboxes, damage and reactions.
- ResonanceSystem: meter, Sylvax skills and possession state.
- EnemyAI / EncounterManager: perception, navigation, combat states, waves and boss phases.
- WorldManager: regions, streaming, checkpoints and interactables.
- QuestManager / DialogueManager: objectives, flags and dialogue.
- Inventory / Equipment / Progression: item data and upgrades.
- SaveManager: schema versioning, validation, migration and backups.
- UIManager: HUD, menus, touch layout and accessibility.
- AudioManager / VFXManager / QualityManager.
- Diagnostics and AndroidPlatform/BuildPipeline.

## Data-driven content
Use stable IDs and versioned resources for weapons, abilities, enemies, quests, items, dialogue and regions. Validate references and fail clearly on missing dependencies.

## 3D scene standards
Define units, forward axis, skeleton naming, root-motion policy and collision conventions. Separate visual meshes from gameplay collision. Use LODs, culling, baked lighting where beneficial, controlled dynamic lights, bounded material/shader complexity and scene streaming. Profile before optimizing.

## Combat implementation
Attack data must define startup, active, recovery, range, arc, damage, stagger, resource cost and cancel windows. Collision logic must not depend on visual mesh complexity. Test target loss, interruption, enemy death during hit, scene transitions and save boundaries.

## AI
Use explicit state machines or behavior trees: idle, patrol, investigate, chase, reposition, telegraph, attack, recover, stagger, retreat, dead. Enemies must not be omniscient. Navigation respects level boundaries. Boss phases are authored and validated independently.

## Save schema
Include schemaVersion, profile ID, timestamp, playtime, progression, inventory, quest flags, settings and checkpoint. Validate data, back up before migration and test migrations idempotently. Never store secrets.

## Android performance
Measure CPU/GPU, frame pacing, memory, load times, thermal behavior and battery on actual devices. Use texture compression, mesh LOD, frustum/occlusion culling, light/VFX budgets, pooling and quality profiles based on measurements. Dynamic resolution only if it demonstrably helps.

## Security
No keystores, signing passwords, tokens, private Dropbox links or credentials in source control. Use protected CI secrets. Minimize analytics and document any personal data collection.

## Reproducible builds
Pin engine, SDK/NDK/JDK, export templates and plugins. Document exact build commands. CI must fail loudly on missing dependencies and retain logs/artifacts/checksums.