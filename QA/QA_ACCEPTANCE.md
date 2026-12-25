# QA & ACCEPTANCE

## Status definitions
IDEA = proposed. DOCUMENTED = written. APPROVED/LOCKED = owner approved. IMPLEMENTED = code/content exists. BUILD SUCCEEDED = real build completed. TESTED = test executed with evidence. VALIDATED = acceptance passed and accepted. DELIVERED = artifact and access link supplied. These statuses are not interchangeable.

## Functional test list
Startup/title/continue/new game; touch input/camera/movement/interactions; combat buffering/hit detection/dodge/guard/lock-on; resonance meter/skills/possession; enemy perception/navigation/telegraphs; boss phases; quest/dialogue persistence; inventory/equipment/progression; save/load/autosave/corruption recovery/migration; settings/accessibility/audio; scene transitions/checkpoints.

## Visual/content checks
No placeholder or cube-style final art; correct anatomy, rigs and deformation; complete materials/textures; collision/navigation integrity; readable lighting/VFX; cinematic continuity and subtitles; audio mix; asset license compliance.

## Performance checks
Measure frame-time percentiles, FPS stability, spikes, peak/steady memory, initial/transition load, thermal behavior, battery trend, crashes/ANRs and quality-tier behavior on actual hardware. Establish budgets from profiling rather than inventing target numbers.

## Device matrix
Test one representative low/mid-range Android device and one stronger device if available. Record model, OS, RAM, GPU, resolution, profile, duration and results. Tecno Spark 40 / Android 15 / 4 GB RAM is a possible test target only; this document does not claim it has been tested.

## Release blockers
Startup/progression crash; save loss/corruption during update; package/signature mismatch; critical combat softlock; missing required story; unlicensed redistributable asset; broken input or unreadable UI; severe instability on declared minimum device.

## Evidence record
Test ID, commit/build, date, device, steps, expected/actual result, pass/fail, logs/video/screenshot and tester. A statement without evidence is not a completed test.

## Sign-off
Release only after critical tests pass, known issues are disclosed, APK identity/signature verified, upgrade migration tested and checksum published.