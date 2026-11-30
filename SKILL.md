---
name: universal-embedded-ota
description: "Design, implement, review, or troubleshoot over-the-air firmware updates across embedded platforms. Use for OTA version checks, download/write flows, partition/slot switching, boot validation and rollback, release manifest contracts, activation gates, and end-to-end update validation."
argument-hint: "[platform/SDK] [task: design | implement | review | debug]"
---

# Universal Embedded OTA

> Chinese translation: [skill-CN.md](./skill-CN.md) (keep in sync with this file)
> OTA contract template: [assets/ota-contract-template.md](./assets/ota-contract-template.md)

## Purpose and Scope

Use this skill for OTA architecture and implementation across MCU/SoC devices, RTOSes, bootloaders, and network transports. It covers version checks, metadata contracts, secure download/write, slot or partition switching, first-boot validation, rollback safety, and operational observability.

This skill is platform-agnostic. It does not assume ESP-IDF, Zephyr, MCUboot, Linux A/B, or any single cloud backend. Confirm all behavior against the exact SDK, bootloader, storage layout, and release system in your project.

## Start From the Existing Update Path

1. Identify firmware format, bootloader strategy, and storage topology: single image, dual-slot/A-B, staging partition, external flash, or delta patch flow.
2. Trace the full update lifecycle in code and runtime:
   `trigger -> version check -> manifest parse -> eligibility check -> download -> integrity/authenticity verification -> write/stage -> activate next boot target -> reboot -> first-boot health check -> mark valid or rollback`.
3. Locate ownership boundaries: update manager, transport client, flash writer, boot control, app health monitor, and user-facing UX.
4. Capture what is guaranteed today versus configuration-dependent behavior (for example rollback enabled only on specific builds).
5. Prefer extending the existing update manager over introducing a second parallel updater.

## OTA Contract and Manifest Design

Define a versioned OTA contract before code changes. At minimum include:

- Manifest schema version and compatibility policy.
- Target selectors: board/model/SKU, hardware revision, region/channel, minimum bootloader version.
- Firmware metadata: semantic version, build ID, image size, digest, signing key ID, release notes.
- Delivery metadata: URL(s), fallback URL, expiration, CDN/cache directives, retry policy.
- Policy flags: forced update, phased rollout percentage, maintenance window, minimum battery level, required network type.
- Optional side-config bundles (for example messaging endpoints, feature flags, time sync hints). Keep them independent from firmware image validity checks.

Never rely on version string comparison alone for security decisions. Version ordering and anti-rollback policy should be explicit and enforced by trusted boot/metadata rules.

## Security and Trust Model

Treat OTA as a supply-chain security boundary.

- Require authenticity verification using signatures (or equivalent trusted mechanism) tied to a managed key lifecycle.
- Verify integrity (digest/hash) before activation; fail closed on mismatch.
- Use transport security appropriate to your threat model; do not assume TLS alone replaces artifact signing.
- Define anti-rollback policy: monotonic version counters, secure boot fuses, or bootloader-enforced rollback limits.
- Keep secrets out of logs: tokens, activation challenges, private keys, signed payload internals.
- Validate all untrusted fields (length/range/type) from server responses and manifests.
- Separate "activation/auth enrollment" from "firmware validity". If your backend requires activation challenge-response, bound retries/timeouts and audit failure modes.

Do not claim secure OTA because cryptographic code exists in the tree. Verify actual build-time and runtime enablement, key provisioning state, and bootloader policy.

## Download, Write, and Activate Flow

1. Resolve update endpoint from configuration with strict precedence rules (factory defaults, provisioned override, remote fallback, and persistence policy).
2. Perform version check and eligibility check first. Reject incompatible board/channel/hardware targets early.
3. Download in bounded chunks with resumable behavior where supported. Track progress, throughput, and byte counts.
4. Verify image header/metadata before long writes when possible; abort early on mismatched target or unsupported format.
5. Write to inactive slot/staging partition only. Do not overwrite currently running image unless architecture explicitly supports safe in-place updates.
6. Finalize writer and set next boot target atomically.
7. Reboot under controlled conditions.
8. On first boot, run health checks and mark image valid only after success criteria are met; otherwise trigger rollback.

Keep network operations and flash writes outside latency-sensitive callbacks. Use dedicated task/worker pipelines and explicit cancellation paths.

## Rollback, Health, and Recovery

Define clear success criteria for first-boot validation, for example:

- Boot reached application main loop.
- Critical peripherals initialized.
- Connectivity established or deferred by policy.
- Watchdog not triggered during grace period.

If validation fails:

- Record reason code and boot count.
- Revert to previous known-good slot if supported.
- Prevent infinite reboot loops using capped retries and safe mode.

If validation succeeds:

- Mark current image valid and clear pending rollback state.
- Persist update result telemetry and current version state.

## Symptom Quick-Reference

| Symptom | Likely Causes | Where to Check |
|---|---|---|
| Device says "no update" but release exists | Wrong channel/board filter, stale endpoint, clock skew, cached manifest | Target selector logic, endpoint precedence, response headers, device time source |
| Download starts then stalls | Weak network, socket timeout, TLS renegotiation, chunk pipeline blocked | Transport logs, timeout config, worker queue depth, retry/backoff metrics |
| Image downloads but activation fails | Digest/signature mismatch, wrong slot target, incompatible image header | Verification logs, partition/slot map, image metadata parser |
| Reboots into old firmware after update | Next boot target not set, boot flag write failed, watchdog reset before confirm | Boot control API return codes, bootloader logs, reset reason history |
| Boot loop after update | First-boot check too strict/buggy, missing rollback gate, peripheral init regression | Health-check criteria, rollback state machine, early boot logs |
| Rollback never triggers | Rollback disabled in build, valid mark called too early, no failure detection window | Build config flags, "mark valid" call site, grace-period timer |
| Forced update blocks users indefinitely | Activation gate deadlock, unreachable backend, no timeout fallback | Activation retry policy, timeout handling, offline policy |
| Different behavior across hardware variants | Manifest target mismatch, partition layout difference, flash size assumptions | SKU/hw revision matching, linker/partition config, artifact matrix |
| OTA succeeds but settings corrupted | Config migration race, incompatible schema, non-atomic persistence | Migration order, transaction boundaries, rollback of config bundle |

## Platform Notes (Non-exhaustive)

- ESP-IDF: check partition table, `esp_ota_*` flow, pending-verify semantics, and explicit "mark valid" timing. Also verify Secure Boot v1/v2 and Flash Encryption interaction: signed OTA images must chain to bootloader verification, and flash encryption must not brick the inactive slot during write.
- MCUboot/Zephyr: verify swap mode, trailer metadata, image OK flag, and revert behavior. For delta updates, check `IMG_ENABLE_DIRECT_XIP` compatibility and whether the target supports partial image staging.
- Linux A/B: verify bootloader environment switching, rootfs health check, and boot-success signaling. For delta updates (e.g., via RAUC or OSTree), confirm the delta application path and fallback to full image.
- Cellular/LPWAN: account for high-latency transport, resumable downloads, metered data policy, and power constraints.

These are prompts, not assumptions that any named feature is enabled.

## Implementation and Review Procedure

1. Document current behavior, target behavior, compatibility constraints, and security claims.
2. Define/update manifest contract (or adopt [assets/ota-contract-template.md](./assets/ota-contract-template.md)).
3. Implement minimal, ownership-aligned changes: transport, writer, boot control, and health monitor remain separated.
4. Add tests for version policy, manifest parsing bounds, verification failures, rollback transitions, and power-loss mid-update.
5. Validate on real hardware for timing, reboot reasons, flash endurance implications, and unstable network behavior.
6. Review logs/telemetry for secret exposure and diagnosability.
7. Document operational runbook: rollout, pause/resume, canary, emergency rollback, and incident response.

## Completion Checklist

- [ ] OTA trigger and state machine are explicit, bounded by timeout/cancel/retry rules.
- [ ] Manifest contract is versioned and enforces target compatibility.
- [ ] Integrity and authenticity checks are enforced before activation.
- [ ] Write target is safe (inactive slot/staging) and activation is atomic.
- [ ] First-boot validation and rollback behavior are tested and evidenced.
- [ ] Endpoint fallback/override precedence is deterministic and documented.
- [ ] Logs and metrics are sufficient for diagnosis without leaking secrets.
- [ ] Hardware-in-loop update scenarios pass, including interrupted download and failed first boot.
