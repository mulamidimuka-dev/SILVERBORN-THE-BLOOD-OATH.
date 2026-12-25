# ANDROID APK & CUMULATIVE UPDATE PIPELINE

## Identity
Use one stable Android applicationId/package name and one stable signing certificate for V1–V4. Increase versionCode every release. Proposed versionName/versionCode: V1 1.0.0/100; V2 1.1.0/110; V3 1.2.0/120; V4 1.3.0/130. Confirm before first production release.

## Signing security
Never commit keystore, signing key, passwords or tokens. Use protected GitHub Actions secrets and owner-held secure backup. Verify certificate fingerprint on every release. Losing the key may prevent seamless updates.

## Save compatibility
Each save has schemaVersion. Implement explicit migrations, backup before migration, validate data, and test empty/populated/corrupted saves and interrupted migrations. Never reset progression on normal update.

## CI pipeline
Checkout exact commit; install pinned engine and Android dependencies; import/validate assets; run static checks and tests; export APK; verify package ID/version/signature; install and smoke-test where runner/device permits; calculate SHA-256; upload artifact with commit/run references; publish release notes and known issues.

## Evidence
Record commit SHA, workflow URL, engine and dependency versions, build duration, APK size, package identity, signing fingerprint, checksum, test results and device. Distinguish CI export from real-device testing.

## Delivery
Provide a verified GitHub Actions artifact or Release asset link. Do not invent URLs. Source ZIP is not an installable APK.

## Upgrade matrix
Fresh V1 install; V1→V2 with populated save; V2→V3; V3→V4; fresh V4; interrupted migration recovery. Verify package ID and signing certificate remain compatible.

## Secrets
Owner retains secure backup. Never paste signing secrets into chat or public docs.