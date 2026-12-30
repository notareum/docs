# Staking and Tiers

Validator staking creates the economic security of the Notareum protocol. Validators lock NOTA in the `NotareumValidatorStaking` contract, earning the right to submit attestations and collect rewards, while accepting slashing exposure proportional to their tier. This page documents the four tiers, the stake minimums, unbonding mechanics, daily limits, reward multipliers, and slash rates.

## The four tiers

Tier is automatically assigned from total staked NOTA. The contract uses the following logic:

```
if stake >= 1,000,000 NOTA: INSTITUTIONAL
else if stake >= 250,000 NOTA: ENTERPRISE
else if stake >= 50,000 NOTA: PROFESSIONAL
else if stake >= 10,000 NOTA: BASIC
else: NONE (not a validator)
```

Constants on-chain: `BASIC_MIN = 10_000 * 10^18`, `PROFESSIONAL_MIN = 50_000 * 10^18`, `ENTERPRISE_MIN = 250_000 * 10^18`, `INSTITUTIONAL_MIN = 1_000_000 * 10^18`.

## Tier parameters at a glance

```mermaid
graph LR
    A[10K NOTA<br/>BASIC] -->|daily: 100| A1[Slash 25%]
    B[50K NOTA<br/>PROFESSIONAL] -->|daily: 500| B1[Slash 35%]
    C[250K NOTA<br/>ENTERPRISE] -->|daily: 2,500| C1[Slash 50%]
    D[1M NOTA<br/>INSTITUTIONAL] -->|daily: unlimited| D1[Slash 75%]
    A -.->|1.0x rewards| A2[Base]
    B -.->|1.5x rewards| B2[Multiplied]
    C -.->|2.5x rewards| C2[Multiplied]
    D -.->|4.0x rewards| D2[Multiplied]
```

| Tier | Min Stake | Daily Limit | Slash Rate | Reward Multiplier |
|---|---|---|---|---|
| BASIC | 10,000 NOTA | 100 | 25% (2500 bps) | 1.0x (1000) |
| PROFESSIONAL | 50,000 NOTA | 500 | 35% (3500 bps) | 1.5x (1500) |
| ENTERPRISE | 250,000 NOTA | 2,500 | 50% (5000 bps) | 2.5x (2500) |
| INSTITUTIONAL | 1,000,000 NOTA | Unlimited | 75% (7500 bps) | 4.0x (4000) |

Reward multipliers are scaled by 1000 in the contract. `INSTITUTIONAL_DAILY_LIMIT` is `type(uint256).max`.

## Staking

```solidity
function stake(uint256 amount) external;
```

Rules:

* `amount` MUST be greater than 0.
* `newTotal = existingStake + amount` MUST be at least `BASIC_MIN`.
* NOTA tokens are transferred from caller to the staking contract.
* Tier is recalculated from `newTotal`.

Incremental staking from existing validators adds to `stakedAmount` and may upgrade the tier.

**TypeScript:**

```typescript
import { Contract } from "ethers";
import { NotareumNOTATokenABI } from "@notareum/sdk";

const amount = 50_000n * 10n ** 18n;

// The staking contract pulls the tokens, so approve it first.
const nota = new Contract(contracts.notaToken, NotareumNOTATokenABI, signer);
await (await nota.approve(ntm.staking.address, amount)).wait();

await ntm.staking.stake(amount);

const info = await ntm.staking.getValidatorInfo(address);
console.log("tier:", info.tier, "staked:", info.stakedAmount);
```

## Unbonding

Unstaking takes 14 days. `UNBONDING_PERIOD = 14 days = 1,209,600 seconds`.

### Step 1: Request unstake

```solidity
function requestUnstake(uint256 amount) external;
```

* `amount` must not exceed the current `stakedAmount`.
* `stakedAmount` is immediately reduced and tier is recalculated.
* An `UnbondingRequest` is created with `releaseTime = now + 14 days`.

### Step 2: Complete unstake

```solidity
function completeUnstake() external;
```

* All matured (`claimed == false && now >= releaseTime`) requests are processed.
* Total matured amounts are transferred to the caller.
* Reverts with `NothingToClaim` if no matured requests exist.

Multiple unbonding requests accumulate and mature independently.

## Daily verification limits

Daily counters reset at UTC midnight: `today = block.timestamp / 86400`. On each `recordVerification(validator)` call:

* If `lastResetDay < today`, `dailyVerifications = 0` and `lastResetDay = today`.
* If `dailyVerifications >= dailyLimit(tier)`, revert with `DailyLimitExceeded`.
* Otherwise `dailyVerifications++` and `verificationCount++`.

Daily limits prevent a single validator from dominating throughput and bound compromise-key impact.

## Rewards

The staking contract tracks `rewardsAccrued` per validator. Claim via:

```solidity
function claimRewards() external;
```

This transfers `rewardsAccrued` NOTA to the caller and resets the balance to 0. Fee distribution from the Verification Engine splits each fee equally among the approving validators on resolution. Future versions may apply tier reward multipliers or weight by recent attestation volume.

## Slashing

```solidity
function slash(address validator, uint256 amount) external restricted;
```

Restricted to `ROLE_SLASHING_ARBITRATOR` (the `SlashingManager`). Effects:

* `stakedAmount` is reduced by `amount` (capped at current stake).
* Tier is recalculated.
* Slashed tokens are transferred to the caller, which pays the reporter's 10% reward out of them and burns the rest.

Slash amounts are computed by the SlashingManager using the tier slash rate. See [Slashing](slashing.md).

## ValidatorInfo struct

```solidity
struct ValidatorInfo {
    uint256 stakedAmount;
    Tier tier;
    uint256 accuracyNumerator;
    uint256 accuracyDenominator;
    uint256 verificationCount;
    uint256 rewardsAccrued;
    uint256 dailyVerifications;
    uint256 lastResetDay;
}
```

## UnbondingRequest struct

```solidity
struct UnbondingRequest {
    uint256 amount;
    uint256 releaseTime;
    bool claimed;
}
```

## Security considerations

**Unbonding window vs slashing.** The 14-day window prevents fast exit after misbehavior. The SlashingManager can slash from `stakedAmount` during the unbonding window. Tokens already in the unbonding queue are not slashable; future versions may extend slashing to cover them.

**Tier downgrade.** When stake drops below a tier threshold (from slashing or unstaking), tier downgrades immediately. Daily limits and reward multipliers shift accordingly. This discourages gradual withdrawal strategies.

**Minimum stake security.** An `INSTITUTIONAL` verification requires 15 validators. The minimum combined stake for that quorum at the base tier is 150,000 NOTA. An attacker controlling all 15 slots for a single fraudulent verification risks losing 25% per discovered violation, or 37,500 NOTA.

## Related pages

* [Validator Network](validator-network.md) for the operator role
* [Slashing](slashing.md) for penalty mechanics
* [Dispute Resolution](dispute-resolution.md) for the challenge process
* [Verification Engine](verification-engine.md) for the attestation flow
* [Becoming a Validator guide](../guides/becoming-a-validator.md)
