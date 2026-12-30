# FeeManager

`NotareumFeeManager` takes the protocol fees it is given and splits them three ways: a share is burned, a share goes to the treasury, and the rest is credited to validators, who claim it. It keeps a running total per fee type for accounting.

The fee manager does not set prices. Each fee is set where it is charged:

| Fee | Set by | Read with |
|---|---|---|
| Mint fee | `mintFee` on the registry | `NotaRegistry.mintFee()` |
| Alias fee | `aliasFee` on the registry | `NotaRegistry.aliasFee()` |
| Social verification fee | Constants on the verification engine | `FEE_BASIC`, `FEE_ENHANCED`, `FEE_INSTITUTIONAL` |
| Dispute bond | Constants on the slashing manager | `BOND_BASIC`, `BOND_ENHANCED`, `BOND_INSTITUTIONAL` |

This page describes the contract as specified in protocol v1.1. The protocol-level explanation is in [Fee Model](../protocol/fee-model.md).

## Fee types

```solidity
enum FeeType { VERIFICATION, ALIAS_REGISTRATION, DISPUTE_BOND, MINT }
```

| Fee type | Value | Description | Amount |
|---|---|---|---|
| `VERIFICATION` | 0 | Paid to request social verification of a file | 100, 500, or 2,000 NOTA by level |
| `ALIAS_REGISTRATION` | 1 | Paid when a mint binds a new alias | `aliasFee`, governance-configurable |
| `DISPUTE_BOND` | 2 | Posted by reporters; returned or burned by verdict | 1,000, 5,000, or 25,000 NOTA by level; 1,000 for a content report |
| `MINT` | 3 | Paid by the submitter of a `mint` transaction | `mintFee`, initially 0, at most 10 NOTA |

`MINT` is new in v1.1.

> **Specified, not yet implemented.** The contract's `FeeType` enum has only `VERIFICATION`, `ALIAS_REGISTRATION`, and `DISPUTE_BOND`. There is no `MINT` member yet.

## How fees arrive

```mermaid
flowchart TD
    M[Mint: mintFee and aliasFee] --> R[NotaRegistry]
    R -->|to feeCollector| F[FeeManager]
    Q[Social verification fee] --> E[VerificationEngine]
    E -->|approved, whole fee| A[Approving validators]
    E -->|not verified, half refunded| Rq[Requester]
    E -->|not verified, other half| F
    F --> D[distributeFees]
    D --> B[Burn: 10% by default]
    D --> T[Treasury: 20% by default]
    D --> V[Validators: the remainder]
```

- **Mint and alias fees.** The registry collects them from the submitter of the mint and sends them to its `feeCollector`. The specification intends that to be the fee manager, but read the note under [`collectFee`](#collectfee) before pointing it there.
- **Verification fees.** An approved request's fee goes straight from the engine to the approving validators and never reaches the fee manager. When a request is not verified, half is refunded and the engine pays the other half into the fee manager through `collectFee`.
- **Dispute bonds.** The slashing manager holds a bond while a dispute is open and returns or burns it itself. Bonds do not pass through the fee manager.

### `collectFee`

```solidity
function collectFee(address payer, uint256 amount, FeeType feeType) external restricted whenNotPaused;
```

Pulls `amount` NOTA from `payer`, who must have approved the fee manager, adds it to `pendingFees`, adds it to the running total for `feeType`, and emits `FeeCollected`. Reverts with `ZeroAmount` for an amount of zero.

The function spends the payer's allowance, so it is restricted to `ROLE_OPERATOR` and is not open to arbitrary callers. The verification engine holds that role and is the contract that calls it.

> **Specified, not yet implemented.** The registry does not call `collectFee`. It sends mint and alias fees to its `feeCollector` with a plain token transfer, and NOTA that reaches the fee manager that way is not added to `pendingFees` or to the per-type totals. `distributeFees` does not split it, and nothing else can move it out. For that reason the deployment script makes the deployer, not the fee manager, the registry's fee collector.

## Distribution

```solidity
function distributeFees(address[] calldata validators) external restricted whenNotPaused;
function claimReward() external whenNotPaused;
function pendingReward(address validator) external view returns (uint256 reward);
```

`distributeFees` splits everything in `pendingFees`:

```
burnAmount      = (total * burnRate) / 10000
treasuryAmount  = (total * treasuryRate) / 10000
perValidator    = (total - burnAmount - treasuryAmount) / validators.length
```

- `burnAmount` is transferred to `burnAddress`.
- `treasuryAmount` is transferred to `treasury`.
- `perValidator` is credited to the reward balance of each address in `validators`.
- Whatever the equal split cannot divide stays in `pendingFees` and is part of the next distribution.

With the defaults, 10% is burned, 20% goes to the treasury, and 70% goes to validators. It emits `FeesDistributed(burned, toTreasury, toValidators)`, where `toValidators` is the amount actually credited.

It reverts with `NoValidators` for an empty list, with `NothingToDistribute` when `pendingFees` is zero, and with `ZeroAddress` if the list contains the zero address, which could never claim.

The list of validators is supplied by the caller. The contract does not track the validator set, so the caller chooses who is rewarded. That is why the function is restricted to `ROLE_OPERATOR`, and why the operator is trusted to pass the right set. The specification notes this as a limitation and expects a later version to track validators on-chain.

A validator withdraws their balance with `claimReward`, which reverts with `NothingToClaim` when the balance is zero and emits `ValidatorRewardClaimed`. `pendingReward` reads a balance.

## Rates

| Parameter | Default | Maximum |
|---|---|---|
| `burnRate` | 1000 bps (10%) | `MAX_BURN_RATE`, 5000 bps (50%) |
| `treasuryRate` | 2000 bps (20%) | `MAX_TREASURY_RATE`, 5000 bps (50%) |

```solidity
function setBurnRate(uint256 rate) external restricted;
function setTreasuryRate(uint256 rate) external restricted;
function setTreasury(address newTreasury) external restricted;
function setBurnAddress(address newBurnAddress) external restricted;
```

`burnRate + treasuryRate` can never exceed 10,000 bps. Both setters enforce it: a rate above its maximum reverts with `RateExceedsMax`, and a combination above 10,000 reverts with `CombinedRateExceedsBps`. Whatever is left after the burn and the treasury goes to validators.

The whitepaper suggests raising the burn rate as the network matures: 10% in year 1, 25% in year 2, and 50% from year 3. Governance may follow or depart from that schedule.

## Public state

| Name | Meaning |
|---|---|
| `nota` | The NOTA token. Set at initialization; no function changes it. |
| `burnAddress` | Where the burned share is sent. |
| `treasury` | Where the treasury share is sent. |
| `burnRate`, `treasuryRate` | Current rates in basis points. |
| `pendingFees` | Fees collected and not yet distributed. |
| `feesCollectedByType(FeeType)` | Running total collected per fee type. |

`initialize` runs once, when the proxy is created. It takes the token, the burn address, the treasury, and the access manager, and reverts with `ZeroAddress` if any of the first three is zero.

## Access control

| Function | Role |
|---|---|
| `collectFee`, `distributeFees` | `ROLE_OPERATOR` |
| `setBurnRate`, `setTreasuryRate`, `setTreasury`, `setBurnAddress` | `ROLE_PROTOCOL_ADMIN` |
| `pause`, `unpause` | `ROLE_PAUSER` |
| `upgradeToAndCall` | `ROLE_UPGRADER`, with an execution delay of at least 7 days |
| `claimReward` | Any account |

`collectFee` and `distributeFees` both carry the `restricted` modifier, so a caller without `ROLE_OPERATOR` is refused with `AccessManagedUnauthorized`. An operator account has to call `distributeFees`; nothing in the protocol calls it automatically.

While the contract is paused, `collectFee`, `distributeFees`, and `claimReward` revert. The setters do not. Because the verification engine pays in through `collectFee`, a request that is being rejected cannot resolve while the fee manager is paused. It resolves once the fee manager is unpaused. Approvals are not affected.

## Events

```solidity
event FeeCollected(address indexed payer, uint256 amount, FeeType feeType);
event FeesDistributed(uint256 burned, uint256 toTreasury, uint256 toValidators);
event ValidatorRewardClaimed(address indexed validator, uint256 amount);
event BurnRateUpdated(uint256 newRate);
event TreasuryRateUpdated(uint256 newRate);
event TreasuryUpdated(address newTreasury);
event BurnAddressUpdated(address newBurnAddress);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

## Errors

| Error | Raised when |
|---|---|
| `ZeroAddress()` | A zero address was passed to `initialize`, `setTreasury`, or `setBurnAddress`, or appears in the list given to `distributeFees`. |
| `ZeroAmount()` | `collectFee` with an amount of zero. |
| `RateExceedsMax(uint256 rate, uint256 max)` | A burn or treasury rate above 5000 bps. |
| `CombinedRateExceedsBps(uint256 combined)` | The two rates together would exceed 10,000 bps. |
| `NoValidators()` | `distributeFees` with an empty list. |
| `NothingToDistribute()` | `distributeFees` with no pending fees. |
| `NothingToClaim()` | `claimReward` with a zero balance. |

## SDK usage

The TypeScript SDK wraps the contract as `ntm.fee`. Prices are read from the contracts that charge them.

```typescript
import { Notareum, FeeType, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

// How the fee manager splits what it collects.
const config = await ntm.fee.getFeeConfig();
console.log(config.burnRate, config.treasuryRate, config.pendingFees);

// Running total for one fee type.
const collected = await ntm.fee.getFeesCollected(FeeType.VERIFICATION);

// A validator's share of distributed fees.
const me = await signer.getAddress();
if ((await ntm.fee.getPendingReward(me)) > 0n) {
  await ntm.fee.claimReward();
}

// Prices live where they are charged.
const mintFee = await ntm.registry.mintFee();
const aliasFee = await ntm.registry.aliasFee();
const basicFee = await ntm.verification.getVerificationFee(VerificationLevel.BASIC);
```

## Related pages

- [NotaRegistry](nota-registry.md)
- [VerificationEngine](verification-engine.md)
- [SlashingManager](slashing-manager.md)
- [AccessManager](access-manager.md)
- [Fee Model](../protocol/fee-model.md)
