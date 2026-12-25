# MASTER SPECIFICATION
## SILVERBORN: THE BLOOD OATH · V1.0

**Studio:** BLIZZARD GAME STUDIO · **Date:** 2026-12-25 · **Status:** DOCUMENTED / PRE-PRODUCTION  
**Target:** Android first · **Genre proposal:** third-person 3D dark-fantasy action-RPG

## Product vision
Create a complete, polished, fully 3D dark-fantasy action-RPG about two brothers divided by a catastrophic attack and opposing relationships with Dracula. The protagonist's survival and supernatural bond with Sylvax form the emotional and mechanical core. The game combines responsive real-time combat, exploration, progression, boss encounters, cinematic storytelling and a distinctive gothic world.

## Non-negotiable requirements
1. Full 3D gameplay and world: characters, enemies, creatures, environments, props, weapons, animation, effects and camera.
2. No voxel/cube aesthetic, primitive final models, placeholder mannequins or flat 2D gameplay.
3. Audit available Dropbox assets recursively; verify licenses; preserve originals; import and validate relevant assets in actual engine scenes.
4. Sylvax resonance / controlled possession is a signature gameplay system with rules, costs, feedback and narrative consequences.
5. Preserve the brothers' conflict, the family tragedy, the protagonist's defeat by Dracula and Dracula sparing him.
6. V1–V4 are cumulative updates to one Android application.
7. Same applicationId/package and signing certificate across releases; increasing versionCode; explicit save migrations.
8. Honest evidence only: commit IDs, build logs, test reports, device notes, APK checksums and known issues.
9. Report missing canon, inaccessible assets and licensing gaps. Never invent facts and label them confirmed.
10. PLUS ULTRA is a measured improvement process with regression protection.

## Canon currently known
- Two brothers initially have black hair.
- Their family is trapped and massacred by Dracula's forces.
- The protagonist confronts Dracula, loses, and is spared.
- The brother joins Dracula.
- The protagonist is connected to Sylvax, a supernatural entity able to communicate and enter resonance / controlled possession.
All other names, motives, chronology, factions, map, detailed lore and ending are TO CONFIRM.

## Proposed player experience
Third-person exploration through connected semi-open regions; main and side quests; real-time melee combat; dodge, guard and optional parry; Sylvax skills; enemy archetypes and multi-phase bosses; inventory, equipment, progression, dialogue, cinematics and persistent saves. Exact content quantities and campaign duration require feasibility and scope approval.

## Art direction
Believable anatomy, expressive faces, production-quality rigs and animation, PBR materials, strong silhouettes, readable combat. Palette proposal: charcoal, black, silver, aged steel, muted stone, leather and restrained blood-red accents. Avoid indiscriminate neon. Full 3D game world; a 2D HUD overlay is acceptable for touch clarity unless diegetic 3D UI is explicitly required.

## Engine and architecture
Godot 4.x is the leading candidate, not finalized. First test real character/environment/weapon assets, rigging, animation, camera, mobile input, enemy AI, combat, resonance, save/load and Android export. Compare alternatives if feasibility fails. Architecture modules: Bootstrap, GameState, InputRouter, PlayerController, CameraRig, CharacterAnimation, CombatManager, ResonanceSystem, EnemyAI, EncounterManager, WorldManager, QuestManager, DialogueManager, Inventory, Equipment, Progression, SaveManager, UIManager, AudioManager, VFXManager, QualityManager, Diagnostics and Android BuildPipeline.

## Android performance
Measure frame pacing, CPU/GPU, memory, load times, thermal behavior and battery on representative devices. Use LOD, culling, texture compression, controlled lighting/VFX budgets, streaming and quality profiles based on evidence. The Tecno Spark 40 / Android 15 / 4 GB RAM is a candidate test target only, not a tested device in this document.

## Releases
- V1: complete approved launch arc, core systems, content, save, settings, audio, Android APK.
- V2: expand regions, missions, enemies, bosses, gear, abilities and narrative.
- V3: deepen combat, AI, resonance, animation, visuals, UX and optimization.
- V4: final cumulative expansion, stabilization, compatibility and full QA.
Proposed versionNames 1.0.0 / 1.1.0 / 1.2.0 / 1.3.0 and versionCodes 100 / 110 / 120 / 130; confirm before release. Never change app identity or signing certificate between updates.

## Signing and secrets
Never commit keystore, passwords, tokens, private Dropbox links or credentials. Use protected GitHub Actions secrets and owner-held backup. Losing the release signing key can prevent in-place updates.

## Release evidence
A release requires committed source, reproducible build instructions, successful CI build, APK existence, package/version/signature checks, checksum, functional tests, real-device test notes, save migration tests and known-issues disclosure. A design document or mockup is not a finished game.

## Status vocabulary
IDEA · DOCUMENTED · APPROVED/LOCKED · IMPLEMENTED · BUILD SUCCEEDED · TESTED · VALIDATED · DELIVERED. Statuses require evidence and are not interchangeable.
