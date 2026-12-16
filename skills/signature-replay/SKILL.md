---
name: signature-replay
description: Check signed messages bind chain, contract, nonce, deadline, and exact intent.
---

# signature-replay

## When to use

Use this skill to check signed messages bind chain, contract, nonce, deadline, and exact intent. Work only on targets you are authorized to test.

## Steps

1. Reconstruct the signed payload field by field from the verifier code.
2. Look for missing chain id, contract address, nonce, or expiry.
3. Test replay across chains, contracts, and after nonce use in a local setup.
4. Check malleability handling and whether v values are validated.

## Evidence to record

Payload layout, replay attempts with results, and nonce consumption proof.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
