---
name: upgradeability-audit
description: Review proxy, initializer, and storage-layout risks in upgradeable contracts.
---

# upgradeability-audit

## When to use

Use this skill to review proxy, initializer, and storage-layout risks in upgradeable contracts. Work only on targets you are authorized to test.

## Steps

1. Identify proxy type, admin, and who can authorize an upgrade.
2. Check initializers run once and implementation contracts are locked.
3. Compare storage layouts between versions for collisions.
4. Verify upgrade timelocks and multisig requirements match the documentation.

## Evidence to record

Proxy/admin map, initializer status, layout diff, and upgrade authority proof.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
