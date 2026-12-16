---
name: bridge-message-validation
description: Review cross-chain message checks: source, sender, replay, and finality.
---

# bridge-message-validation

## When to use

Use this skill to review cross-chain message checks: source, sender, replay, and finality. Work only on targets you are authorized to test.

## Steps

1. Trace a message from source event to destination execution.
2. Verify chain id, source contract, and sender are all authenticated.
3. Check nonce or message-id replay protection on the destination.
4. Review finality assumptions and what happens on a source reorg.

## Evidence to record

Message flow diagram, validation checks found, and replay test results.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
