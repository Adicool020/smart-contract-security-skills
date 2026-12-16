---
name: access-control-audit
description: Verify every privileged function checks the right role, owner, or signature.
---

# access-control-audit

## When to use

Use this skill to verify every privileged function checks the right role, owner, or signature. Work only on targets you are authorized to test.

## Steps

1. List privileged functions and the guard each one actually enforces.
2. Test role granting, revoking, and renouncing for leftover permissions.
3. Check initializer and proxy admin paths separately from business logic.
4. Call each function from an unprivileged account and record the revert or success.

## Evidence to record

Function-to-guard table, caller addresses used, and exact revert reasons.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
