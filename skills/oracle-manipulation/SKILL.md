---
name: oracle-manipulation
description: Check price sources for spot-price, stale-data, and single-source risks.
---

# oracle-manipulation

## When to use

Use this skill to check price sources for spot-price, stale-data, and single-source risks. Work only on targets you are authorized to test.

## Steps

1. Identify every price read and whether it is spot, TWAP, or an external feed.
2. Check staleness bounds, deviation checks, and fallback behavior.
3. Estimate the capital needed to move the price for one block.
4. Simulate the manipulated price locally and measure the value extracted.

## Evidence to record

Price source map, staleness settings, manipulation cost, and simulated gain.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
