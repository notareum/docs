# Fee Model

Protocol fees fund validator rewards, create deflationary pressure on NOTA supply through burning, and capitalize the treasury for ecosystem development. This page covers the four fee types, how they are collected, burn mechanics, treasury allocation, and validator distribution, as of protocol v1.1. All fees are denominated in NOTA.

## Fee types

Four fee types are defined in `NotareumFeeManager`. The first three are unchanged from v1.0. `MINT` is new in v1.1.

| Fee type | Enum | Description | Amount |
|---|---|---|---|
| `VERIFICATION` | 0 | Paid to request social verification of a file | 100 / 500 / 2,000 NOTA by level |
| `ALIAS_REGISTRATION` | 1 | Paid when a mint registers a new alias | `aliasFee`, governance-configurable |
| `DISPUTE_BOND` | 2 | Posted by reporters; returned or burned by verdict | 1K / 5K / 25K NOTA by level; 1K for a content report |
| `MINT` | 3 | Paid by the submitter of a `mint` transaction | `mintFee`, initially 0 NOTA |

> **Specified, not yet implemented.** The reference `NotareumFeeManager` defines only the first three fee types. The registry collects `mintFee` and `aliasFee` and transfers them straight to its `feeCollector`, without recording them under a fee type.

## Mint fee

Creating a `.nota` file requires a transaction, so creation always costs gas on the registry chain. The protocol may additionally charge `mintFee` NOTA per mint.

| Parameter | Value |
|---|---|
| Initial `mintFee` | 0 NOTA |
| Maximum | 10 NOTA (`MAX_MINT_FEE`) |
| Payer | The account that submits the mint, which may be a [relayer](minting-and-conformance-gate.md#relayed-minting) |
| Collected by | `NotareumNotaRegistry`, in the mint transaction, in one transfer with any `aliasFee` |
| Destination | The registry's `feeCollector`, which should be `NotareumFeeManager`, accounted as `FeeType.MINT` |

The initial value is zero because creating a file is the action the protocol most needs to be free of friction, and a wallet that wants to sponsor mints should not have to acquire NOTA to do so. Gas is the floor that prices registry spam. Governance may raise `mintFee` if spam appears, up to the cap. `MAX_MINT_FEE` is a contract constant, not a governance parameter, so no parameter vote can raise the cost of creation beyond it. Only an [upgrade](governance.md#upgrading-contracts) of the registry can change it.

The mint fee is an initial value. It has not been put to a governance vote.

## Alias fee

When a mint registers a new alias, `aliasFee` is charged in the same transaction and to the same payer. A successor that carries the alias its predecessor already holds pays nothing for it. There is no separate alias registration call in v1.1. See [aliases](resource-registry.md#aliases).

The submitter must hold the total and have approved it to the registry before the mint. With the TypeScript SDK, `ntm.registry.quoteMintFees(draft)` returns `mintFee`, `aliasFee`, and their `total`.

## Verification fees

| Level | Fee |
|---|---|
| BASIC | 100 NOTA |
| ENHANCED | 500 NOTA |
| INSTITUTIONAL | 2,000 NOTA |

These are constants in `NotareumVerificationEngine`. Any account may pay for a request; it need not be the issuer.

* **Approved.** The full fee is distributed equally among the approving validators.
* **Rejected.** 50% of the fee (`REJECTION_REFUND_BPS = 5000`) is refunded to the requester. The remaining 50% is forwarded to the fee manager.
* **Expired.** The requester is refunded in proportion to the attestations that were not delivered, and the remainder is forwarded to the fee manager. See [expiry](verification-engine.md#expiry).

> **Specified, not yet implemented.** Request expiry and its refund are in the specification. The reference `NotareumVerificationEngine` does not implement expiry yet.

## Bonds

| Type | Bond |
|---|---|
| Validator dispute, BASIC | 1,000 NOTA |
| Validator dispute, ENHANCED | 5,000 NOTA |
| Validator dispute, INSTITUTIONAL | 25,000 NOTA |
| Content report | 1,000 NOTA |

A bond is returned when the challenge succeeds or is dismissed and burned when it fails. See [Dispute Resolution](dispute-resolution.md).

## Fee distribution flow

```mermaid
flowchart TD
    A[Requester pays verification fee] --> B[VerificationEngine]
    B --> C{Resolution}
    C -->|Verified| D[Full fee to approving validators]
    C -->|Rejected| E[50% refund to requester]
    E --> F[50% to FeeManager]
    G[Mint fees and alias fees<br/>collected by the registry] --> F
    F --> H[distributeFees]
    H --> I[Burn: 10% default]
    H --> J[Treasury: 20% default]
    H --> K[Validators: 70% default]
    I --> L[Permanent supply reduction]
    J --> M[Ecosystem grants and operations]
    K --> N[Per-validator reward balance]
```

## Burn and treasury rates

Governance can adjust burn and treasury allocation within bounds:

| Parameter | Default | Min | Max |
|---|---|---|---|
| Burn rate | 10% (1000 bps) | 0% | 50% (5000 bps) |
| Treasury rate | 20% (2000 bps) | 0% | 50% (5000 bps) |

`burnRate + treasuryRate` never exceeds 10,000 bps. The contract enforces this on both setters. The remainder flows to validators.

`setBurnRate(uint256 rate)` and `setTreasuryRate(uint256 rate)` are restricted to `ROLE_PROTOCOL_ADMIN`.

The treasury share goes to the address configured in the fee manager of each deployment. The Notareum treasury account is listed under [EVM treasury](../reference/contract-addresses.md#evm-treasury); the testnet deployments do not pay into it.

## Distribution formula

Given `total = pendingFees`:

```
burnAmount      = (total * burnRate) / 10000
treasuryAmount  = (total * treasuryRate) / 10000
validatorAmount = total - burnAmount - treasuryAmount
```

With defaults: 10% burned, 20% to treasury, 70% to validators.

Validator rewards are split equally among the validators passed to `distributeFees(address[] validators)`. In production this should be the set of active validators at distribution time, weighted by recent verification count. An empty list is refused, and whatever an equal split cannot divide stays pending for the next distribution.

Each validator accumulates a reward balance, claimable with `claimReward()`.

## Goal-oriented burn dynamics

The whitepaper specifies an adaptive burn framework. Supply evolves as:

```
S_{t+1} = S_t + M_t - B_t * p_burn - L_t + U_t
```

Where:

* `M_t`: tokens minted (goal-oriented, KPI-based)
* `B_t`: burnable tokens (fees plus slashing)
* `p_burn`: burn rate
* `L_t`: governance-locked (veNOTA) tokens
* `U_t`: governance-unlocked tokens

When `M_t = 0` (after all allocations are distributed) and `L_t >= U_t`, the protocol becomes net deflationary. The burn rate is the primary governance lever for supply management.

## Recommended burn schedule

The whitepaper suggests a maturity-based schedule.

| Year | Recommended burn rate |
|---|---|
| Year 1 | 10% |
| Year 2 | 25% |
| Year 3+ | 50% |

Governance should follow this schedule but may deviate based on network conditions.

## Fee example: a treasury address

A merchant mints a file for their treasury address with the alias `acme-treasury.nota`, then requests `ENHANCED` social verification.

* Mint: `mintFee` (0 NOTA initially) plus `aliasFee` for the new alias, paid by whoever submits the mint. The file is now `REGISTERED`.
* Verification request: 500 NOTA.
  * If approved: 500 NOTA split equally among the approving validators, and the file is `VERIFIED`.
  * If rejected: 250 NOTA refunded to the requester, 250 NOTA to the fee manager, and the file stays `REGISTERED`.

At the default split, the 250 NOTA on the rejected path becomes 25 NOTA burned, 50 NOTA to the treasury, and 175 NOTA distributed across the validator set on the next `distributeFees` call.

## Governance control

| Parameter | Controlled by |
|---|---|
| `burnRate`, `treasuryRate` | `ROLE_PROTOCOL_ADMIN` |
| `aliasFee` | `ROLE_PROTOCOL_ADMIN` |
| `mintFee` | `ROLE_PROTOCOL_ADMIN`, capped by the constant `MAX_MINT_FEE` |
| Verification fees per level | Constants in the contract today; listed as a governable parameter in the specification |
| Fee collector, treasury, and burn addresses | `ROLE_PROTOCOL_ADMIN` |

See [Governance](governance.md) for the role structure and the progressive decentralization plan.

## Security considerations

**Fee manipulation.** Governance-controlled parameters (burn rate, treasury rate, alias fee, mint fee) could be abused. `ROLE_PROTOCOL_ADMIN` should be held by a timelock with a delay of at least 48 hours.

**Mint fee as a barrier.** A non-zero `mintFee` taxes the creation of every file and is felt most by the users the protocol is trying to reach. The hard cap exists for that reason.

**Validator reward distribution.** `distributeFees` accepts a caller-supplied validator list, so the caller must honestly supply the correct set. The specification restricts `collectFee` and `distributeFees` to `ROLE_OPERATOR` for that reason. Future versions should track the active validator set on-chain.

The reference `NotareumFeeManager` enforces that restriction, and the Verification Engine pays its share in through `collectFee`.

> **Specified, not yet implemented.** The registry forwards mint and alias fees to its fee collector by plain transfer. If the collector is the fee manager, those amounts do not enter `pendingFees` and cannot be distributed. See the [FeeManager contract](../smart-contracts/fee-manager.md) page.

**Reentrancy.** Fee collection and distribution involve token transfers. All transfers use `SafeERC20`.

## Related pages

* [Minting and the Conformance Gate](minting-and-conformance-gate.md) for when mint and alias fees are charged
* [Verification Engine](verification-engine.md) for verification fee settlement
* [Tokenomics](../token/tokenomics.md) for the full token economic model
* [Slashing](slashing.md) for burn through slashing
* [FeeManager contract](../smart-contracts/fee-manager.md)
