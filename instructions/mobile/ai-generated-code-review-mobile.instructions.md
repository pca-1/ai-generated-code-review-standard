---
description: 'Mobile review rules for AI-generated code on Android, iOS, Flutter and React Native: lifecycle, ANR, permissions, storage, bridging, updates and release hygiene. Pair with the core instructions.'
applyTo: '**/*.kt,**/*.java,**/*.swift,**/*.m,**/*.mm,**/*.dart'
---

# AI-Generated Code Review - Mobile

Applies together with the core instructions. React Native sources are TypeScript; apply these rules manually to bridge and native-module code.

## Lifecycle and memory

- Callbacks, timers, streams, observers and in-flight requests cancelled when the page or view model is destroyed.
- No static or long-lived reference to an Activity, Fragment, View, Context or view controller.
- Lists recycle views or items; no per-frame allocation in scroll paths.
- Images decoded at target size with a memory cap; no full-resolution bitmap retained.
- Native handles released; no leaked cursor, file descriptor or sensor listener.

## Permissions and privacy

- Permissions requested on demand at the moment of use, handled for both refusal and permanent denial, with a fallback path.
- Privacy consent and declaration precede any collection of identifiers or device data.
- No over-collection of device identifiers, installed-app lists or location precision.
- Consent state persisted and re-checked, not assumed per session.

## Main thread and responsiveness

- No database access, file IO, image decoding, JSON of large payloads or heavy computation on the main thread.
- Startup work deferred off the critical path; no synchronous network or disk on launch.
- Long operations report progress and remain cancellable.

## Local storage and data

- Sensitive values encrypted with platform keystore or keychain; no plaintext tokens, no world-readable files.
- Database schema changes ship a migration; no destructive upgrade without a backup path.
- Storage paths resolved through platform APIs, not hard-coded strings.
- Offline sync defines conflict resolution; no last-write-wins silently overwriting user data.

## Bridging and native modules

- Every bridge call validates nullability and parameter types; failures surface instead of crashing.
- Callbacks and event emitters unbound on teardown.
- Native module threading documented; no main-thread assertion violations.
- Serialized payloads bounded in size.

## Platform API and versioning

- APIs above the minimum SDK guarded by availability checks.
- Versions compared numerically, never as strings.
- No reflection-dependent code without a keep rule in the obfuscation configuration.

## Network and transport

- Certificate validation never disabled, including in debug variants shipped to testers.
- Pinning applied where the threat model requires it, with a rotation plan.
- Weak-network behavior defined: timeout, bounded retry with backoff, offline state surfaced to the user.

## Update and release

- OTA or hot-update patches verified by signature and reversible.
- Release builds strip debug logging and test endpoints.
- No PII in logs, analytics or crash reports; analytics events stable and de-duplicated.
- Obfuscation configuration preserves reflection, bridges and third-party SDK entry points.
- ABI slices and SDK versions consistent; no duplicate native library versions.

## UI

- Density-independent units only; layout verified on small, large and notched screens.
- Dark mode, font scaling and RTL do not clip or overlap.
- Keyboard does not cover inputs; scroll restores the focused field.

## Checks specific to AI output

- Generated permission flows match the project's existing consent component instead of inventing one.
- Generated navigation matches the existing router and back-stack rules.
- Generated SDK usage matches the versions declared in the build files; no hallucinated API.
