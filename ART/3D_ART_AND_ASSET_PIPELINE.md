# 3D ART BIBLE & ASSET PIPELINE

## Full 3D requirement
Gameplay and world presentation are 3D: playable characters, enemies, creatures, weapons, props, architecture, environments, animation, VFX, camera and interactive objects. No voxel/cube art, flat sprite gameplay or primitive placeholders in release candidates. Greybox geometry is allowed only for internal blockout and must be replaced.

## Art direction
Gothic dark fantasy, believable anatomy, expressive faces, strong silhouettes, polished animation and readable combat. Palette proposal: charcoal, black, silver, aged steel, muted stone, leather and restrained blood-red accents. Supernatural light is selective; avoid neon everywhere.

## Character quality
Each hero, brother, major NPC, enemy and boss needs production mesh, deformation-ready topology, UVs, PBR materials, documented rig, facial expression support where needed, mobile-aware hair, LODs and appropriate idle/locomotion/attack/defense/hit/stagger/death/interaction/cinematic animations.

## Materials and environments
Use PBR base color, normal, roughness and metallic maps as appropriate. Keep material slots and transparent layers controlled. Environments need scale references, modular architecture, collision, navigation, landmarks, gameplay paths, streaming boundaries and per-region budgets.

## Animation and VFX
Define skeleton convention and root-motion policy. Combat animations need clear startup/active/recovery. Locomotion must not slide or pop. VFX communicate state, impact, danger, resonance and boss phases without obscuring action. Audio must be original or licensed.

## Asset pipeline
1. Recursively enumerate accessible Dropbox folders.
2. Record path, name, format, size, modified date and checksum.
3. Inspect archives before extraction; extract staging copies only.
4. Detect duplicates by hash.
5. Verify source, license and attribution.
6. Map assets to game roles and dependencies.
7. Convert copies only; preserve originals.
8. Import into engine and validate scale, materials, rig, animation and collision.
9. Integrate into actual scenes.
10. Profile and record evidence.

## Asset statuses
DISCOVERED = file found. INSPECTED = format/content checked. LICENSE-CHECKED = rights understood. IMPORTED = engine import succeeds. INTEGRATED = used in actual scene. VALIDATED = visual, functional and performance checks pass. Never treat these as synonyms.

## Acceptance
No missing textures, broken rigs, pink materials, floating props, broken collisions, severe clipping or unlicensed content in release candidates. Report gaps with evidence and replacement plan.