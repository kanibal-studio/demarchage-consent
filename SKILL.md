---
name: demarchage-consent
description: "Check whether a French telemarketing (cold-call) consent is still valid under France's opt-in regime (law 2025-594, decree 2026-662, 1-year maximum validity, 3-year proof retention). Fail-closed: returns valide, expire, revoque, or preuve_manquante. Use when auditing a telemarketing consent date, checking revocation precedence, or computing proof retention dates for France. Do not treat as legal advice or apply to jurisdictions outside France."
license: MIT
compatibility: Requires Python 3.9+ (standard library only, no network access).
triggers:
  - "check French telemarketing consent validity"
  - "evaluate cold-call consent under decree 2026-662"
  - "compute consent expiration and 3-year proof retention"
---

# French telemarketing consent validity (`demarchage-consent`)

Evaluate a telephone-canvassing consent date strictly under France's opt-in regime in force since 2026-08-11 (law n° 2025-594, art. 13 → art. L. 223-1 c. consom., decree n° 2026-662, art. R. 223-1): maximum validity of 1 year (365 days), no tacit renewal, revocable at any time, dated digital proof retained 3 years.

**Not legal advice.** This is a deterministic date-and-status helper; it only checks the supplied dates and never substitutes for legal counsel or verifies authenticity of the proof.

## When to use

Trigger this skill when the user asks to:
- Determine whether a French cold-call consent collected on a given date is `valide`, `expire`, `revoque`, or `preuve_manquante`.
- Check revocation precedence (`revoked_at`) or apply a stricter internal ceiling (`--max-age-days`, capped at 365 days).
- Replay consent validity at a specific reference date (`--now`) or compute `expires_at` / `proof_retention_until`.

## Procedure

1. Require the collection date (`collected_at`) and, if supplied, any revocation date (`revoked_at`), reference instant (`--now`), or stricter ceiling (`--max-age-days`). Never guess or fabricate missing dates.
2. Run the CLI or Python module from the supplied facts:
   ```sh
   python -m demarchage_consent 2026-03-01T10:00:00Z --json
   python -m demarchage_consent 2026-03-01 --revoked-at 2026-06-01 --json
   python -m demarchage_consent 2026-03-01 --now 2026-09-16 --max-age-days 30 --json
   ```
   (Or `demarchage-consent ...` when installed via pip/pipx.)
   Exit codes: `0` for `valide`, `1` for `expire`/`revoque`/`preuve_manquante`, `2` for usage errors (such as an unparseable explicit `--now`).
3. Preserve fail-closed semantics: missing, unreadable, or future dates yield `preuve_manquante`; any readable non-neutral revocation value yields `revoque` regardless of age or missing collection proof; naive dates are interpreted in UTC.
4. Report the exact returned status and fields (`expires_at`, `days_remaining`, `proof_retention_until`, `max_age_days`) without inventing compliance guarantees or extending this rule outside France.

If the user already has the optional local read-only [`kanibal-tools-mcp`](https://github.com/kanibal-studio/kanibal-tools-mcp) server configured, its `check_telemarketing_consent` tool runs the same deterministic check without file access. Do not install servers or call external APIs to perform this check.
