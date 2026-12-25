# SILVERBORN: THE BLOOD OATH
## BLIZZARD GAME STUDIO · Production Documentation

**Status:** Documentation baseline committed · 25 December 2026  
**Target:** Android-first · complete 3D dark-fantasy action-RPG  
**Motto:** Less talk, more play. · PLUS ULTRA

> This repository contains the production specifications and Claude prompts. It is not a game build and does not claim that assets have been imported, an engine finalized, or an APK compiled.

## Start here
1. [Master specification](MASTER_SPECIFICATION.md)
2. [Game Design Document](GDD/GDD_MASTER.md)
3. [Story and canon ledger](GDD/STORY_AND_LORE.md)
4. [Technical Design Document](TDD/TDD_MASTER.md)
5. [3D art bible and asset pipeline](ART/3D_ART_AND_ASSET_PIPELINE.md)
6. [Dropbox asset audit protocol](ASSETS/DROPBOX_ASSET_AUDIT.md)
7. [Cumulative V1–V4 roadmap](PRODUCTION/ROADMAP_V1_V4.md)
8. [PLUS ULTRA protocol](PRODUCTION/PLUS_ULTRA.md)
9. [Android APK release pipeline](ANDROID/APK_RELEASE_PIPELINE.md)
10. [QA and acceptance](QA/QA_ACCEPTANCE.md)
11. [Claude master production prompt](PROMPTS/CLAUDE_MASTER_PROMPT.md)
12. [Claude build and delivery prompt](PROMPTS/CLAUDE_BUILD_DELIVERY.md)

## Confirmed story baseline
Two brothers initially have black hair. Their family is trapped and massacred by Dracula's forces. The protagonist confronts Dracula, loses, and is spared. His brother joins Dracula. The protagonist is connected to Sylvax, a supernatural entity that can communicate with him and enter resonance / controlled possession. All unspecified canon remains marked TO CONFIRM.

## Important production rules
- Full 3D gameplay and world. No voxel/cube art or placeholder characters in release candidates.
- Audit Dropbox assets and licenses before integration or redistribution.
- Godot 4.x is a candidate pending a real feasibility spike.
- V1–V4 are cumulative updates to one Android app, with stable package identity and signing.
- Never commit signing keys, passwords, tokens or private account data.
- Never fabricate builds, tests, asset integration or APK links.

## Status vocabulary
IDEA · DOCUMENTED · APPROVED/LOCKED · IMPLEMENTED · BUILD SUCCEEDED · TESTED · VALIDATED · DELIVERED. Each status requires evidence.
