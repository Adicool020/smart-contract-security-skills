---
name: flash-loan-surface
description: Find logic that assumes balances or prices stay fixed inside one transaction.
---

# flash-loan-surface

## When to use

Use this skill to find logic that assumes balances or prices stay fixed inside one transaction. Work only on targets you are authorized to test.

## Steps

1. List invariants that read token balances, reserves, or share prices.
2. Ask what changes if an attacker borrows a large amount for one transaction.
3. Check governance, reward, and liquidation paths for same-block assumptions.
4. Prototype the sequence locally with borrowed funds and a no-loan control.

## Evidence to record

Invariant list, borrowed amount, step sequence, and net gain after fees.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
