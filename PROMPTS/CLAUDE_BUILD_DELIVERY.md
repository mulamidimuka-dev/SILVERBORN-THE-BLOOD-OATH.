# CLAUDE BUILD & DELIVERY EXECUTION PROMPT

Proceed with production execution, not another concept-only response.

## Stage 1: baseline
Confirm repository access, documents read, Dropbox access, source repositories, engine feasibility plan, risks and owner decisions. Do not pause technical discovery because some lore remains unknown.

## Stage 2: asset audit
Produce assets_manifest.csv or JSON, archive_inventory.md, duplicate_report.md, license_review.md, import_validation.md and gap_report.md. Preserve originals. Never publish unlicensed third-party binaries.

## Stage 3: feasibility
Create a real 3D test scene with intended assets: controllable character, camera, environment, animation, one enemy, combat, basic Sylvax action, save/load and Android export. Run on real Android hardware where possible. Capture logs and metrics. This is a technology gate, not the finished game.

## Stage 4: implementation
Build modular source code and V1 according to GDD/TDD. Maintain milestone tracking and acceptance criteria. Gameplay remains fully 3D. Replace all blockout assets before release candidate.

## Stage 5: V1
V1 contains a complete approved launch arc, stable saves, settings, touch controls, progression, core enemy/boss content, audio, cinematic presentation and signed Android APK. A vertical slice alone is not V1.

## Stage 6: V2–V4
Extend cumulatively. Preserve package ID and signing certificate. Increment versionCode, migrate saves, and test upgrades with populated saves.

## Stage 7: PLUS ULTRA
At each release, select high-impact quality improvements across graphics, animation, gameplay, AI, audio, UX and performance. Implement in controlled batches, profile Android, run regressions and revert harmful changes.

## Stage 8: CI and APK
Pin engine/tool versions. Use protected secrets for signing. Build, test, verify package identity/signature, calculate SHA-256 and upload APK. Confirm artifact exists before sharing its link.

## Stage 9: release report
Provide public source link, exact commit SHA, CI run link/status, APK link, SHA-256, package ID, versionName/versionCode, signing fingerprint, test summary, device details, known issues and save migration results. If unavailable, say NOT AVAILABLE and explain. Never fabricate.

## Android warning
In-place updates require compatible package identity and signing certificate, a higher versionCode and valid save migrations. Same package name alone is insufficient. Protect and back up the release key from day one.

Never ask the owner to paste signing secrets into chat or commit them to this public repository. Ask only for missing canon decisions or secure access actions that cannot be performed by the agent.