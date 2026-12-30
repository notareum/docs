# Slashing

Slashing is the economic deterrent that keeps validators honest. When a validator is found guilty of misconduct through the dispute process, a tier-dependent share of their stake is slashed: 10% of it rewards the reporter and the rest is burned. This page covers slash rates, burn mechanics, reporter rewards, and the reasoning behind them, as of protocol v1.1. For the full dispute lifecycle, and for content reports against a file, see [Dispute Resolution](dispute-resolution.md).

## What can be slashed, and what cannot

v1.1 has two bonded processes, and only one of them slashes:

* A **validator dispute** (`reportValidator`) accuses a validator of approving a file they should not have approved. A guilty verdict slashes the validator.
* A **content report** (`reportNota`) challenges a file. If upheld, the file is revoked. It slashes no one by itself. It is evidence: anyone may then open a validator dispute against each validator who approved the file.

Validator slashing is unchanged from v1.0 except that a dispute now names the file by `notaId` where v1.0 named a `resourceId`.

## The economic logic

Let `P_detect` be the probability of detection for a malicious validator with stake `S` and tier slash rate `gamma`. The expected gain from a single false verification is bounded by the validator's share of the verification fee. The expected loss is `P_detect * gamma * S`. For the system to be incentive compatible:

```
P_detect * gamma * S >> fee_share
```

At `INSTITUTIONAL` tier (gamma = 75%), a 1M NOTA stake, and even 10% detection probability, the expected loss is `0.10 * 0.75 * 1,000,000 = 75,000 NOTA`, far more than any single verification fee (at most 2,000 NOTA). Honest attestation is the dominant strategy.

## Slash rates by tier

| Tier | Slash rate |
|---|---|
| BASIC | 25% (2500 bps) |
| PROFESSIONAL | 35% (3500 bps) |
| ENTERPRISE | 50% (5000 bps) |
| INSTITUTIONAL | 75% (7500 bps) |

Higher tiers face larger slashing, matching the larger verification throughput they receive. An `INSTITUTIONAL` validator with 1M NOTA staked stands to lose 750,000 NOTA on a guilty verdict.

## Slash flow

```mermaid
flowchart LR
    A[Reporter files dispute] --> B[Posts NOTA bond]
    B --> C[Arbitration committee<br/>reviews evidence]
    C --> D{Verdict}
    D -->|Guilty| E[Compute slash amount]
    E --> F[ValidatorStaking.slash]
    F --> G[Tokens to SlashingManager]
    G --> H[90% to burnAddress]
    G --> I[Reporter reward: 10% of slashed]
    G --> J[Return bond to reporter]
    D -->|Innocent| K[Bond burned]
    D -->|Dismissed| L[Bond returned, no slash]
```

## Slash computation

```
slashedAmount = (stakedAmount * slashBps) / 10000
```

The slashed amount moves from `NotareumValidatorStaking` to `NotareumSlashingManager`. The reporter's reward is taken out of it, and the rest is forwarded to `burnAddress` (a dead address or a token contract with burn capability). Supply is permanently reduced.

## Reporter reward

```
reporterReward = (slashedAmount * REPORTER_REWARD_BPS) / 10000
```

`REPORTER_REWARD_BPS` is 1000 (10%). The reward is paid out of the slashed tokens, never from the bonds of other disputes. On a guilty verdict the reporter receives `bondAmount + reporterReward`. On an innocent verdict the bond is burned, which prices frivolous reports.

## Burn mechanics

Slashed tokens, less the reporter's reward, are burned by transferring them to `burnAddress`. The whitepaper describes three burn scenarios:

* **False verification:** 25 to 75% of stake, depending on tier.
* **Repeated offenses:** governance may increase the effective slash rate up to 100%.
* **Collusion:** all involved validators are subject to a full slash through a separate governance action.

## Tier tracking after slashing

A slashed validator's stake drops and their tier is recalculated. If the drop crosses a tier threshold, the validator is downgraded: a lower daily limit, a lower reward multiplier, and a lower future slash rate.

## Interaction with unbonding

Slashing reduces `stakedAmount` but does not reach tokens already in an unbonding queue. The 14-day unbonding period still prevents a fast exit across most realistic dispute windows. Future protocol versions may extend slashing to cover unbonding amounts.

## Example: the economics of attacking a BASIC quorum

Suppose an attacker wants a false `BASIC` verification for a file that claims a resource they do not control. They need three approving validators at a minimum of 10,000 NOTA each: 30,000 NOTA of committed stake. At the `BASIC` slash rate of 25%, one detected false verification costs `3 * 10,000 * 0.25 = 7,500 NOTA`. The fee they collect is 100 NOTA per request, so they would need 75 undetected false verifications per detection to break even. And the false file itself can be removed by a content report, after which each approving validator can be disputed.

## Arbitrator trust

Dispute resolution is restricted to `ROLE_SLASHING_ARBITRATOR`. This is a bootstrapping compromise: the role should be held by a multisig with a minimum 3-of-5 threshold so that no single party can slash or revoke. On-chain arbitration through governance voting is a future milestone.

## Related pages

* [Dispute Resolution](dispute-resolution.md) for validator disputes and content reports
* [Staking and Tiers](staking-and-tiers.md) for stake mechanics
* [Validator Network](validator-network.md) for operator responsibilities
* [Security](security.md) for the broader threat model
* [SlashingManager contract](../smart-contracts/slashing-manager.md)
