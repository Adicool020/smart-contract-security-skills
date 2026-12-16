---
name: reentrancy-check
description: Find state updates that happen after external calls and prove whether reentry changes outcomes.
---

# reentrancy-check

## When to use

Use this skill to find state updates that happen after external calls and prove whether reentry changes outcomes. Work only on targets you are authorized to test.

## Steps

1. Map every external call and the state read or written around it.
2. Check checks-effects-interactions ordering and reentrancy guards on each entry point.
3. Include cross-function and read-only reentry paths, not only the same function.
4. Build a local proof with an attacker contract and a control case that fails without reentry.

## Evidence to record

Call graph, state before/after, proof transaction trace, and the control result.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
