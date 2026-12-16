---
name: token-standards-quirks
description: Account for non-standard token behavior: fees, rebasing, callbacks, and missing returns.
---

# token-standards-quirks

## When to use

Use this skill to account for non-standard token behavior: fees, rebasing, callbacks, and missing returns. Work only on targets you are authorized to test.

## Steps

1. List which tokens the protocol accepts and which behaviors they have.
2. Check transfer return-value handling and balance-delta accounting.
3. Review callback tokens for reentry into protocol functions.
4. Test with fee-on-transfer and rebasing mocks before trusting amounts.

## Evidence to record

Token behavior matrix, accounting method, and mock test results.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
