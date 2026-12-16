# smart-contract-security-skills

Smart contract security skills: reentrancy, access control, oracles, upgrades, and accounting invariants. Authorized testing only.

## Skills

- [reentrancy-check](skills/reentrancy-check/SKILL.md): Find state updates that happen after external calls and prove whether reentry changes outcomes.
- [access-control-audit](skills/access-control-audit/SKILL.md): Verify every privileged function checks the right role, owner, or signature.
- [oracle-manipulation](skills/oracle-manipulation/SKILL.md): Check price sources for spot-price, stale-data, and single-source risks.
- [flash-loan-surface](skills/flash-loan-surface/SKILL.md): Find logic that assumes balances or prices stay fixed inside one transaction.
- [upgradeability-audit](skills/upgradeability-audit/SKILL.md): Review proxy, initializer, and storage-layout risks in upgradeable contracts.
- [signature-replay](skills/signature-replay/SKILL.md): Check signed messages bind chain, contract, nonce, deadline, and exact intent.
- [accounting-invariants](skills/accounting-invariants/SKILL.md): State the accounting rules a protocol must never break and test them.
- [mev-exposure](skills/mev-exposure/SKILL.md): Find user transactions whose outcome depends on ordering or public mempool visibility.
- [bridge-message-validation](skills/bridge-message-validation/SKILL.md): Review cross-chain message checks: source, sender, replay, and finality.
- [token-standards-quirks](skills/token-standards-quirks/SKILL.md): Account for non-standard token behavior: fees, rebasing, callbacks, and missing returns.

## License

MIT. See [LICENSE](LICENSE).
