---
name: mev-exposure
description: Find user transactions whose outcome depends on ordering or public mempool visibility.
---

# mev-exposure

## When to use

Use this skill to find user transactions whose outcome depends on ordering or public mempool visibility. Work only on targets you are authorized to test.

## Steps

1. List actions sensitive to price, deadline, or ordering.
2. Check slippage bounds, deadlines, and minimum-output parameters.
3. Estimate extractable value from sandwich or backrun positions.
4. Verify protections work with realistic gas and block timing.

## Evidence to record

Sensitive action list, bound parameters, and extractable value estimate.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
