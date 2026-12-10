# Validator Network

Validators are the economic backbone of the Notareum trust layer. They stake NOTA, attest to minted `.nota` files, earn fees and rewards, and face slashing if they misbehave. This page covers what validators do, how the network is structured, and the operational responsibilities that come with the role, as of protocol v1.1 (draft). For the detailed staking mechanics and tier parameters, see [Staking and Tiers](staking-and-tiers.md).

## What a validator does

Validators perform **social verification**. Every `.nota` file is already registered when it is minted, and the [Conformance Gate](minting-and-conformance-gate.md) has already checked that its content is well-formed, inert, and signed. Validators answer the questions a contract cannot: is the content true, does the issuer control the resource, and is the resource safe to direct a person to?

A validator runs software that watches the Verification Engine for pending requests, rebuilds each file from its `NotaMinted` event, evaluates it against off-chain evidence, and submits an on-chain attestation. Validators also monitor disputes and may take part in governance through veNOTA. The role is operational: validators are active participants whose job is to protect users from false or harmful files.

## Validator tiers

Four tiers are automatically assigned based on staked NOTA.

```mermaid
graph TD
    A[Stake NOTA] --> B{Amount}
    B -->|>= 1M NOTA| C[INSTITUTIONAL<br/>4.0x rewards<br/>75% slash<br/>unlimited/day]
    B -->|>= 250K NOTA| D[ENTERPRISE<br/>2.5x rewards<br/>50% slash<br/>2,500/day]
    B -->|>= 50K NOTA| E[PROFESSIONAL<br/>1.5x rewards<br/>35% slash<br/>500/day]
    B -->|>= 10K NOTA| F[BASIC<br/>1.0x rewards<br/>25% slash<br/>100/day]
    B -->|< 10K NOTA| G[Not a validator]
```

Each tier balances throughput, rewards, and risk. Higher tiers process more verifications per day and earn larger rewards per attestation, but they also face proportionally larger slashing if caught misbehaving. The design incentivizes professional operators to stake deeply while lowering the barrier for smaller validators to participate.

## Attestation flow

```mermaid
sequenceDiagram
    participant E as VerificationEngine
    participant V as Validator
    participant S as Staking
    participant FM as FeeManager

    E-->>V: VerificationRequested event
    V->>V: reconstruct file, review off-chain evidence
    V->>E: submitAttestation(notaId, approved)
    E->>S: recordVerification(validator)
    S->>S: check daily limit
    S->>S: increment dailyVerifications
    alt Quorum resolved (verified)
        E->>V: distribute fee share
    else Quorum resolved (rejected)
        E->>FM: forward 50% fee share
    end
```

Each active validator watches for `VerificationRequested` events, reviews the file named by the event's `notaId`, and submits an attestation before the request's deadline. Attestations are independent votes: validators do not coordinate on-chain, and a duplicate vote on a request reverts.

## Operational responsibilities

**Evidence review.** A validator approves a file only if every required check holds: the reconstructed container parses under the strict reader rules, the identifier is valid for its chain, the resource exists, the issuer's control of a `CLAIMED` resource is established by evidence, the names do not impersonate another entity, and the resource is not known to be malicious. The full list is under [What validators check](verification-engine.md#what-validators-check). For a contract this may mean checking the deployer or owner; for a non-EVM address, checking the native `controlProof` in the file's metadata; for an NFT, checking the token's current owner.

**Uptime.** Daily verification limits bound the maximum throughput, but validators who miss too many attestations become economically unproductive. Operators should target high uptime.

**Key security.** Validator private keys control staked NOTA. Operators should use hardware security modules or multi-sig equivalents and follow industry best practices.

**Dispute readiness.** A validator may be reported for approving a file that fails a required check. Operators should retain the evidence for every file they approve, so that they can defend the attestation during arbitration.

## Daily verification limits

Daily limits reset at UTC midnight and apply per validator. They prevent a single validator from dominating throughput and bound the blast radius of a compromised key.

| Tier | Daily Limit |
|---|---|
| BASIC | 100 |
| PROFESSIONAL | 500 |
| ENTERPRISE | 2,500 |
| INSTITUTIONAL | Unlimited |

Hitting the daily limit causes further `submitAttestation` calls to revert with `DailyLimitExceeded` until the next UTC day.

## Rewards

Validator rewards come from two sources. First, direct fee distribution from the Verification Engine: when a verification resolves `VERIFIED`, the fee is split equally among approving validators. Second, periodic fee distribution from the Fee Manager, which aggregates the retained share of rejected-verification fees, mint and alias fees, and other protocol revenue.

Validators claim accumulated rewards via:

```solidity
function claimRewards() external;
```

The staking contract tracks `rewardsAccrued` per validator. Distribution from the Fee Manager is equal-weighted today. Future versions may weight by tier multiplier or by recent attestation volume.

## Slashing exposure

Misbehavior is punished via slashing. Slash rates scale with tier.

| Tier | Slash Rate |
|---|---|
| BASIC | 25% |
| PROFESSIONAL | 35% |
| ENTERPRISE | 50% |
| INSTITUTIONAL | 75% |

Slashed tokens are burned, removing them permanently from supply. Reporters who successfully dispute a validator receive their bond back plus 10% of the slashed amount. A validator is not slashed merely because a file they approved is later revoked by a content report; that takes a separate validator dispute, for which the upheld report is evidence. See [Slashing](slashing.md) and [Dispute Resolution](dispute-resolution.md) for details.

## Joining the network

1. Acquire at least 10,000 NOTA.
2. Call `stake(amount)` on `NotareumValidatorStaking`.
3. Your tier is automatically assigned.
4. Run validator software and start watching for events.
5. Submit attestations and earn rewards.

See [Becoming a Validator](../guides/becoming-a-validator.md) for a step-by-step tutorial.

## Leaving the network

Validators exit through a 14-day unbonding period.

1. Call `requestUnstake(amount)` to initiate.
2. Stake is immediately reduced and tier may downgrade.
3. Wait 14 days.
4. Call `completeUnstake()` to receive tokens.

The unbonding period prevents validators from staking, behaving maliciously, and withdrawing before disputes resolve.

## Related pages

* [Verification Engine](verification-engine.md) for what validators check and how requests resolve
* [Staking and Tiers](staking-and-tiers.md) for detailed mechanics
* [Slashing](slashing.md) for misbehavior penalties
* [Dispute Resolution](dispute-resolution.md) for challenge procedures
* [Fee Model](fee-model.md) for revenue distribution
* [Becoming a Validator guide](../guides/becoming-a-validator.md)
