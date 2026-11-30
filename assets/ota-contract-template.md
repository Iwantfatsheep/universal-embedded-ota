# OTA Contract Template

> Copy this template into your project docs (for example `docs/ota-contract.md`) and fill in concrete values. Keep this contract versioned with firmware/app releases.

## 1. Contract Metadata

| Field | Value |
|---|---|
| Contract version | v1 |
| Owner team | |
| Last updated | |
| Supported device families | |
| Supported boot strategy | Single image / A-B / Staging |
| Rollback support | Enabled / Disabled / Conditional |

## 2. Manifest Schema

### 2.1 Top-level fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `schema_version` | string | Yes | Manifest contract version |
| `release_id` | string | Yes | Globally unique release identifier |
| `channel` | string | Yes | stable/beta/canary/custom |
| `published_at` | string | Yes | ISO8601 UTC |
| `expires_at` | string | No | Optional manifest validity deadline |
| `targets` | array | Yes | Device-targeted artifacts |

### 2.2 Target object

| Field | Type | Required | Notes |
|---|---|---|---|
| `board` | string | Yes | Board/model identifier |
| `hw_rev_min` | string | No | Minimum hardware revision |
| `hw_rev_max` | string | No | Maximum hardware revision |
| `bootloader_min` | string | No | Minimum bootloader version |
| `fw_version` | string | Yes | Semantic firmware version |
| `build_id` | string | Yes | Build unique ID |
| `size_bytes` | number | Yes | Artifact size |
| `digest` | string | Yes | SHA-256 hex |
| `signature` | string | Yes | Signature blob or detached signature URL |
| `signing_key_id` | string | Yes | Active verification key ID |
| `url_primary` | string | Yes | Primary download URL |
| `url_fallback` | string | No | Secondary URL |
| `forced` | boolean | No | Whether update is mandatory |
| `rollout_percent` | number | No | 0-100 phased rollout |
| `min_battery_percent` | number | No | Device-side eligibility gate |
| `network_policy` | string | No | wifi-only / any / metered-allowed |

## 3. Example Manifest

```json
{
  "schema_version": "v1",
  "release_id": "2026-12-01-mainline-001",
  "channel": "stable",
  "published_at": "2026-12-01T10:00:00Z",
  "targets": [
    {
      "board": "my-board-a1",
      "fw_version": "1.8.0",
      "build_id": "a1-1.8.0-9f2d",
      "size_bytes": 1823744,
      "digest": "<sha256-hex>",
      "signature": "<base64-signature>",
      "signing_key_id": "prod-key-2026-q4",
      "url_primary": "https://cdn.example.com/fw/my-board-a1-1.8.0.bin",
      "url_fallback": "https://backup.example.com/fw/my-board-a1-1.8.0.bin",
      "forced": false,
      "rollout_percent": 20,
      "min_battery_percent": 30,
      "network_policy": "wifi-only"
    }
  ]
}
```

## 4. Device State Machine

`idle -> checking -> eligible -> downloading -> verifying -> staging -> pending-reboot -> rebooting -> pending-verify -> valid`

Failure branches:

- `checking -> failed_check`
- `downloading -> failed_download`
- `verifying -> failed_verify`
- `staging -> failed_write`
- `pending-verify -> rollback`

## 5. First-Boot Validation Policy

Define explicit success criteria:

- [ ] Application main loop reached.
- [ ] Critical peripherals initialized.
- [ ] Minimum service health probe passed.
- [ ] Watchdog not triggered during grace period.

Rollback trigger conditions:

- [ ] Boot crash/restart count exceeds threshold.
- [ ] Health probe fails within grace period.
- [ ] Required migration fails.

## 6. Endpoint and Override Precedence

Define deterministic endpoint resolution order:

1. Factory default URL.
2. Provisioned local override.
3. Remote-discovered fallback URL.
4. Last-known-good persisted URL.

For each source, define TTL, signature/allowlist validation, and persistence policy.

## 7. Error Taxonomy

| Code | Category | Retryable | User-facing message key |
|---|---|---|---|
| `E_CHECK_TIMEOUT` | Version check timeout | Yes | `ota.check.timeout` |
| `E_MANIFEST_INVALID` | Manifest parse/validation failed | No | `ota.manifest.invalid` |
| `E_TARGET_MISMATCH` | Board/channel/hw mismatch | No | `ota.target.mismatch` |
| `E_DOWNLOAD_FAIL` | Download failed | Yes | `ota.download.fail` |
| `E_VERIFY_FAIL` | Digest/signature verification failed | No | `ota.verify.fail` |
| `E_WRITE_FAIL` | Flash write/stage failed | Maybe | `ota.write.fail` |
| `E_ACTIVATE_FAIL` | Set boot target failed | No | `ota.activate.fail` |
| `E_BOOT_VERIFY_FAIL` | First boot validation failed | Maybe | `ota.boot.verify.fail` |

## 8. Observability Requirements

Log/metrics minimum:

- Manifest version, release ID, target decision reason.
- Download progress and throughput.
- Verification pass/fail with non-secret reason codes.
- Boot target switch result.
- First-boot validation outcome and rollback reason.

Never log secrets (tokens, private keys, challenge material).

## 9. Test Matrix

- [ ] Normal update success path.
- [ ] Wrong board target rejected.
- [ ] Corrupted image detected before activation.
- [ ] Network interruption and resume/retry behavior.
- [ ] Power loss during download/write.
- [ ] First-boot failure triggers rollback.
- [ ] Forced update policy behavior.
- [ ] Endpoint fallback path behavior.
- [ ] Migration compatibility across N-1 -> N.
