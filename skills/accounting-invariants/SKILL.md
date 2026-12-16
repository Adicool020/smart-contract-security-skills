---
name: accounting-invariants
description: State the accounting rules a protocol must never break and test them.
---

# accounting-invariants

## When to use

Use this skill to state the accounting rules a protocol must never break and test them. Work only on targets you are authorized to test.

## Steps

1. Write invariants in plain words: deposits, shares, fees, reserves, debt.
2. Turn each invariant into a property test or a targeted scenario.
3. Include rounding direction and dust amounts in every calculation path.
4. Run sequences of deposits, withdrawals, and liquidations, not single calls.

## Evidence to record

Invariant list, test sequences, and any counterexample with exact amounts.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
