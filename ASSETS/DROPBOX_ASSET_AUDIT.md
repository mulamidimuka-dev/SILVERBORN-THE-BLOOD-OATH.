# DROPBOX ASSET AUDIT

## Prior audit context
A prior BGS Dropbox Asset Audit dated 2026-12-21 reported roughly 401 elements in formats including GLB, GLTF, FBX, ZIP, PNG, WebP and MP3, across humanoids, creatures, rigs/animations, weapons, gothic environments, materials, VFX, UI and audio. That audit also said archives were not all extracted, licenses were not all verified, and no Silverborn-specific integration was certified.

Reference: https://app.notion.com/p/43d99b5d9c7481b6a776f3e4beda1f3d  
This is historical context, not proof of current Dropbox contents or access.

## Access
Verify Dropbox connector access before claiming assets are available. Recursively enumerate accessible folders. If access is unavailable, state the exact limitation and next required action.

## Manifest fields
Asset ID, original path, filename, type/format, size, modified date, SHA-256, archive/internal path, preview description, source/license/attribution, intended role, dependencies, scale, rig/skeleton/animation/material notes, import status, engine version, scene use, optimization and validation evidence.

## Archive safety
List contents first; extract to staging copies; never overwrite originals. Guard against path traversal and decompression bombs. Preserve directory structure and map extracted files to source archive. Hash and deduplicate by content.

## Licensing
Downloadability does not grant redistribution rights. Record creator, source, license text, attribution and restrictions. Quarantine unclear or incompatible assets. Do not publish third-party binaries in this public repository unless redistribution is explicitly permitted.

## Required reports
assets_manifest.csv or JSON; archive inventory; duplicate report; license exceptions; missing dependency report; engine import log; actual scene evidence; performance notes; unused asset list with reasons.

## Critical rule
Never claim all Dropbox assets are integrated without a complete manifest and scene-level evidence. A filename or thumbnail is not integration proof.