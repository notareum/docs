# ValidatorStaking

`NotareumValidatorStaking` holds the NOTA that validators stake to take part in social verification. It assigns one of four tiers from the staked amount, enforces a daily limit on attestations, applies a 14-day unbonding period to withdrawals, and lets the slashing manager take stake from a validator found guilty in a dispute.

Staking is carried over unchanged from v1.0 in protocol v1.1. The protocol-level explanation is in [Staking and Tiers](../protocol/staking-and-tiers.md).

## Tiers

A tier is assigned automatically from the total staked amount. A validator cannot choose or override it.

| Tier | Enum value | Minimum stake | Daily limit | Slash rate | Reward multiplier |
|---|---|---|---|---|---|
| `NONE` | 0 | Below 10,000 NOTA | Not a validator | | |
| `BASIC` | 1 | 10,000 NOTA | 100 | 25% | 1.0x |
| `PROFESSIONAL` | 2 | 50,000 NOTA | 500 | 35% | 1.5x |
| `ENTERPRISE` | 3 | 250,000 NOTA | 2,500 | 50% | 2.5x |
| `INSTITUTIONAL` | 4 | 1,000,000 NOTA | Unlimited | 75% | 4.0x |

An account is an active validator while its stake is at least `BASIC_MIN`. The tier is recomputed on every stake, unstake request, and slash, with no fee or delay.

```solidity
uint256 public constant UNBONDING_PERIOD = 14 days;

uint256 public constant BASIC_MIN         = 10_000 * 10 ** 18;
uint256 public constant PROFESSIONAL_MIN  = 50_000 * 10 ** 18;
uint256 public constant ENTERPRISE_MIN    = 250_000 * 10 ** 18;
uint256 public constant INSTITUTIONAL_MIN = 1_000_000 * 10 ** 18;

uint256 public constant BASIC_SLASH_BPS         = 2500;
uint256 public constant PROFESSIONAL_SLASH_BPS  = 3500;
uint256 public constant ENTERPRISE_SLASH_BPS    = 5000;
uint256 public constant INSTITUTIONAL_SLASH_BPS = 7500;

uint256 public constant BASIC_REWARD_MUL         = 1000;
uint256 public constant PROFESSIONAL_REWARD_MUL  = 1500;
uint256 public constant ENTERPRISE_REWARD_MUL    = 2500;
uint256 public constant INSTITUTIONAL_REWARD_MUL = 4000;

uint256 public constant BASIC_DAILY_LIMIT         = 100;
uint256 public constant PROFESSIONAL_DAILY_LIMIT  = 500;
uint256 public constant ENTERPRISE_DAILY_LIMIT    = 2500;
uint256 public constant INSTITUTIONAL_DAILY_LIMIT = type(uint256).max;
```

Reward multipliers are scaled by 1000. They are defined for future stake-weighted reward distribution and are not applied yet: the verification engine divides a fee equally among approving validators.

## Where the tokens are

```mermaid
flowchart LR
    W["Validator's wallet"] -->|stake| S["Staked, counts toward the tier"]
    S -->|requestUnstake| U["Unbonding for 14 days"]
    U -->|completeUnstake| W
    S -->|slash| M["SlashingManager"]
```

Only staked tokens count toward the tier and can be slashed. A validator can have stake and unbonding requests at the same time.

## Data structures

```solidity
enum Tier { NONE, BASIC, PROFESSIONAL, ENTERPRISE, INSTITUTIONAL }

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

struct UnbondingRequest {
    uint256 amount;
    uint256 releaseTime;
    bool claimed;
}
```

`stakedAmount` excludes amounts that are unbonding. The two accuracy fields are reserved and are not written by the current code.

## Validator functions

### `stake`

```solidity
function stake(uint256 amount) external whenNotPaused;
```

Transfers `amount` NOTA from the caller, who must have approved the staking contract, and adds it to the caller's stake. The new total must be at least `BASIC_MIN`, otherwise the call reverts with `BelowMinimumStake`. An existing validator can add to their stake, which may raise the tier. Emits `Staked(validator, amount, tier)`.

### `requestUnstake`

```solidity
function requestUnstake(uint256 amount) external whenNotPaused;
```

Reduces the caller's stake by `amount` at once, recomputes the tier, and creates an `UnbondingRequest` that matures after `UNBONDING_PERIOD`. If the remaining stake falls below `BASIC_MIN`, the account stops being an active validator immediately. Reverts with `NotAValidator` if the caller has no stake and with `InsufficientStake` if `amount` exceeds it. Emits `UnstakeRequested(validator, amount, releaseTime)`.

### `completeUnstake`

```solidity
function completeUnstake() external whenNotPaused;
```

Transfers every matured, unclaimed unbonding request to the caller in one call. Each request matures on its own `releaseTime`. Reverts with `NothingToClaim` if none has matured. Emits `UnstakeCompleted(validator, amount)`.

### `claimRewards`

```solidity
function claimRewards() external whenNotPaused;
```

Transfers the caller's `rewardsAccrued` and resets it to zero. Reverts with `NothingToClaim` if there is nothing accrued. Emits `RewardsClaimed(validator, amount)`.

In the current contracts no contract calls `accrueRewards`, so this balance stays at zero. Validators are paid in two other places: the verification engine transfers an approved request's fee directly to the approving validators, and the fee manager holds each validator's share of distributed fees until it is claimed with `claimReward` there. See [VerificationEngine](verification-engine.md) and [FeeManager](fee-manager.md).

## Functions for other contracts

```solidity
function slash(address validator, uint256 amount) external restricted;
function accrueRewards(address validator, uint256 amount) external restricted;
function recordVerification(address validator) external restricted;
```

| Function | Role | Caller | Effect |
|---|---|---|---|
| `slash` | `ROLE_SLASHING_ARBITRATOR` | SlashingManager | Reduces the stake by `amount`, capped at the current stake, recomputes the tier, and transfers the slashed tokens to the caller. Emits `ValidatorSlashed`. |
| `accrueRewards` | `ROLE_OPERATOR` | Reserved | Adds `amount` to the validator's `rewardsAccrued`. Emits `RewardsAccrued`. |
| `recordVerification` | `ROLE_OPERATOR` | VerificationEngine | Counts one attestation against the validator's daily limit. Emits `VerificationRecorded`. |

These three are not blocked by a pause.

## Daily limit

Each attestation calls `recordVerification`. The day is `block.timestamp / 86400`, a UTC calendar day:

- If the validator's `lastResetDay` is before today, `dailyVerifications` is reset to zero.
- If `dailyVerifications` has reached the tier's limit, the call reverts with `DailyLimitExceeded`, and so does the attestation.
- Otherwise `dailyVerifications` and `verificationCount` are incremented.

`INSTITUTIONAL` validators have no limit.

## Slashing and unbonding

`slash` reduces `stakedAmount`. Tokens already in an unbonding request are not slashable. This is a known limitation: the 14-day unbonding period is there so that a validator cannot misbehave and withdraw before a dispute is resolved, and it protects only the stake that has not been requested back.

A slash that takes a validator below a tier minimum downgrades the tier at once. Below `BASIC_MIN` the account is no longer an active validator.

## Views

```solidity
function getValidatorInfo(address validator) external view returns (ValidatorInfo memory);
function isValidator(address validator) external view returns (bool);
function slashRateForTier(Tier tier) external pure returns (uint256 slashBps);
function getUnbondingRequests(address validator) external view returns (UnbondingRequest[] memory);
```

`isValidator` is true when the stake is at least `BASIC_MIN`. The verification engine uses it to admit attestations, and the slashing manager uses it to accept a dispute. `slashRateForTier` returns the `BASIC` rate for `NONE`.

## Events

```solidity
event Staked(address indexed validator, uint256 amount, Tier tier);
event UnstakeRequested(address indexed validator, uint256 amount, uint256 releaseTime);
event UnstakeCompleted(address indexed validator, uint256 amount);
event RewardsClaimed(address indexed validator, uint256 amount);
event ValidatorSlashed(address indexed validator, uint256 slashedAmount);
event RewardsAccrued(address indexed validator, uint256 amount);
event VerificationRecorded(address indexed validator, uint256 totalCount);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

## Errors

| Error | Raised when |
|---|---|
| `ZeroAmount()` | `stake` or `requestUnstake` with an amount of zero. |
| `ZeroAddress()` | `initialize` was given a zero token address. |
| `BelowMinimumStake(uint256 provided, uint256 minimum)` | `stake` would leave the total below `BASIC_MIN`. |
| `NotAValidator(address validator)` | The account has no stake. |
| `InsufficientStake(uint256 requested, uint256 available)` | `requestUnstake` for more than is staked. |
| `NothingToClaim()` | `completeUnstake` with no matured request, or `claimRewards` with nothing accrued. |
| `DailyLimitExceeded(address validator, uint256 limit)` | The validator has reached the tier's daily limit. |

The contract also declares `NothingToUnstake()`, `UnbondingNotComplete(uint256 releaseTime, uint256 current)`, and `AlreadyRegistered(address validator)`. The current code does not raise them.

## Access control

| Function | Role |
|---|---|
| `slash` | `ROLE_SLASHING_ARBITRATOR` |
| `accrueRewards`, `recordVerification` | `ROLE_OPERATOR` |
| `pause`, `unpause` | `ROLE_PAUSER` |
| `upgradeToAndCall` | `ROLE_UPGRADER`, with an execution delay of at least 7 days |

`stake`, `requestUnstake`, `completeUnstake`, and `claimRewards` are open to any account and are blocked while the contract is paused.

## SDK usage

The TypeScript SDK wraps the contract as `ntm.staking`. Amounts are in NOTA wei, as `bigint`. Write methods return the transaction hash.

```typescript
import { Contract } from "ethers";
import { Notareum, StakingTier } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });
const me = await signer.getAddress();
const amount = 50_000n * 10n ** 18n;

// The staking contract pulls the tokens, so approve it first.
const token = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 value) returns (bool)"],
  signer,
);
await (await token.approve(contracts.validatorStaking, amount)).wait();

await ntm.staking.stake(amount);

const info = await ntm.staking.getValidatorInfo(me);
console.log(info.tier === StakingTier.PROFESSIONAL, info.stakedAmount);

// Attestations left today. null means no limit.
const remaining = await ntm.staking.getDailyVerificationsRemaining(me);

// Start unbonding, then withdraw after 14 days.
await ntm.staking.requestUnstake(20_000n * 10n ** 18n);
const requests = await ntm.staking.getUnbondingRequests(me);
await ntm.staking.completeUnstake();
```

## Related pages

- [VerificationEngine](verification-engine.md)
- [SlashingManager](slashing-manager.md)
- [FeeManager](fee-manager.md)
- [NOTA Token](nota-token.md)
- [Staking and Tiers](../protocol/staking-and-tiers.md)
- [TypeScript SDK: Staking](../sdks/typescript/staking.md)
