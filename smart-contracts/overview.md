# Smart Contracts Overview

The Notareum contracts are the on-chain half of the protocol. They mint `.nota` files, keep one registry record per file, run social verification, hold validator stakes, and carry the NOTA token and its governance lock. This page shows how the contracts fit together. Each contract has a page of its own.

The contracts implement protocol v1.1. The source is in [github.com/notareum/contracts](https://github.com/notareum/contracts) under the MIT license: Solidity 0.8.27, OpenZeppelin Contracts 5.x, built with Hardhat.

> **Status: pre-release.** No audit report has been published, and the contracts are deployed on testnets only. Everything here can change.

## The contracts

| Solidity name | Page | Responsibility |
|---|---|---|
| `NotareumNotaRegistry` | [NotaRegistry](nota-registry.md) | Mints files and keeps one record per file, keyed by `notaId`. Tracks succession, the canonical file of each resource, aliases, expiry, and the denylist. |
| `NotareumConformanceGate` | [ConformanceGate](conformance-gate.md) | Stateless validator called by every mint. Admits content only if it is well formed, inert, signed by its issuer, and admissible under the registry's state. |
| `NotareumVerificationEngine` | [VerificationEngine](verification-engine.md) | Social verification: requests, validator attestations, quorum, and fee settlement. |
| `NotareumValidatorStaking` | [ValidatorStaking](validator-staking.md) | Validator stakes, four tiers, daily limits, and the 14-day unbonding period. |
| `NotareumSlashingManager` | [SlashingManager](slashing-manager.md) | Bonded disputes against validators, and slashing on a guilty verdict. |
| `NotareumFeeManager` | [FeeManager](fee-manager.md) | Splits collected fees between a burn, the treasury, and validator rewards. |
| `NotareumNOTAToken` | [NOTA Token](nota-token.md) | NOTA, the ERC-20 utility and governance token. |
| `NotareumVeNOTA` | [veNOTA](venota.md) | Vote escrow. Each lock is an ERC-721 position with decaying voting power. |
| `NotareumAccessManager` | [AccessManager](access-manager.md) | OpenZeppelin `AccessManager` with the protocol's named roles and function permissions. |

`NotareumNotaTypes.sol` is not a deployed contract. It holds the structs, enums, and interfaces the registry, the gate, and the engine share, and the `NotaHash` library that derives `notaId` and `resourceId`, so the registry and the gate cannot disagree on either value.

```mermaid
flowchart TB
    AM[AccessManager]
    subgraph Core
        NR[NotaRegistry]
        CG[ConformanceGate]
        VE[VerificationEngine]
    end
    subgraph Economics
        VS[ValidatorStaking]
        SM[SlashingManager]
        FM[FeeManager]
    end
    subgraph Token
        NT[NOTA]
        VN[veNOTA]
    end
    NR -->|check on every mint| CG
    CG -->|reads types, limits, state rules| NR
    VE -->|setStatus, setVerified| NR
    VE -->|isValidator, recordVerification| VS
    SM -->|slash| VS
    NR -->|mint and alias fees| FM
    VE -->|share of a rejected fee| FM
    VS -->|holds staked NOTA| NT
    VN -->|holds locked NOTA| NT
    AM -.->|authorizes restricted functions| NR
    AM -.-> VE
    AM -.-> VS
    AM -.-> SM
    AM -.-> FM
    AM -.-> NT
    AM -.-> VN
```

## How a file is minted

A `.nota` file exists only once its content has been minted. There is no separate registration step: the mint transaction is the registry record.

```mermaid
sequenceDiagram
    autonumber
    participant I as Issuer
    participant R as NotaRegistry
    participant G as ConformanceGate
    participant V as VerificationEngine
    participant S as Staked validators

    I->>G: check(), a free preflight
    I->>I: sign the content (EIP-712)
    I->>R: mint(nota, metadata, signature)
    R->>G: check(nota, metadata, signature)
    G-->>R: notaId, resourceId, controlProof
    R-->>I: NotaMinted event, status REGISTERED
    opt Social verification
        I->>V: requestVerification(notaId, level)
        S->>V: submitAttestation(notaId, approved)
        V->>R: setVerified(notaId, level) once quorum approves
    end
```

Two identifiers come out of a mint:

- **`notaId`** identifies one minted file. It is the EIP-712 digest of the content under the registry's domain: name `Notareum`, version `1.1`, the chain ID, and the registry's address.
- **`resourceId`** identifies the resource a file describes: `keccak256(abi.encodePacked(uint8 resourceType, uint256 chainId, bytes identifier))`. Several files can describe one resource. At most one of them is canonical.

The `NotaMinted` event carries everything in the file, so any `.nota` file can be rebuilt byte for byte from the chain.

## Registered is not verified

A file's status is one of `REGISTERED`, `PENDING`, `VERIFIED`, `DISPUTED`, `REVOKED`, or `SUPERSEDED`.

Every minted file is `REGISTERED`. That is registry verification: a contract checked the content against the gate's rules, and anyone can confirm the record with one read call. It says the file is well formed and signed. It does not say the content is true.

`VERIFIED` is the outcome of social verification, the optional second stage in which a quorum of staked validators attests to the file. Contracts and applications that read the registry must check the status themselves and must not treat a registered file as a verified one.

## Upgrades

Seven of the nine contracts are upgradeable: the registry, the verification engine, the NOTA token, veNOTA, validator staking, the fee manager, and the slashing manager. Each runs behind an ERC-1967 proxy and follows the UUPS pattern. The proxy's address is the contract's address. An upgrade replaces the code behind it and keeps the address, the balances, and all stored state, so every `notaId` stays valid.

The other two are replaced instead:

- **ConformanceGate** holds no state. `setConformanceGate` points the registry at a new gate, and each record keeps the ruleset that admitted it.
- **AccessManager** authorizes the upgrades of everything else. Its `updateAuthority` moves a contract to a new manager.

`upgradeToAndCall` answers to `ROLE_UPGRADER`, a role that does nothing else. **An upgrade can change any rule of a contract, including its constants**, so the specification requires every grant of the role to carry an execution delay of at least 7 days. An upgrade is scheduled, is public for the whole delay, can be cancelled during it, and is executed afterwards. Upgrades stay possible while a contract is paused.

The contracts do not enforce that minimum: the delay is part of each grant. To see who can upgrade a deployment and how much notice you would get, read the role from its access manager. See [AccessManager](access-manager.md#upgrading-contracts).

> On the testnets nobody holds `ROLE_UPGRADER` yet. It is meant for governance, and will be granted once the governance layer is complete. Until then the deployer, as admin, could still grant it. See [Contract Addresses](../reference/contract-addresses.md).

## Deployment

`scripts/deploy-all.ts` deploys in this order. For an upgradeable contract, each step deploys the implementation and then a proxy that is initialized in the same transaction:

1. `NotareumAccessManager`, with the deployer as initial admin
2. `NotareumNOTAToken`, which mints the initial supply to the address it is given, here the deployer
3. `NotareumVeNOTA`
4. `NotareumValidatorStaking`
5. `NotareumNotaRegistry`
6. `NotareumConformanceGate`, bound to the registry, then `setConformanceGate` on the registry
7. `NotareumFeeManager`
8. `NotareumSlashingManager`
9. `NotareumVerificationEngine`
10. `configureAllPermissions` on the access manager, which maps every restricted function to its role

The gate is deployed after the registry because it is bound to the registry's address. Minting reverts with `ConformanceGateNotSet` until step 6 has run.

The script leaves two things undone:

- **It grants no roles.** Until the VerificationEngine holds `ROLE_OPERATOR` it cannot change a file's status, so `requestVerification` reverts. The SlashingManager needs `ROLE_SLASHING_ARBITRATOR` before a guilty verdict can slash a stake. See [AccessManager](access-manager.md).
- **The deployer is the registry's fee collector and the fee manager's treasury.** Both must be changed before a deployment is used for anything real.

On the four testnet deployments both roles have been granted, and the deployer is still the fee collector and the treasury. See [Contract Addresses](../reference/contract-addresses.md).

## Access control and pausing

Every privileged function carries OpenZeppelin's `restricted` modifier and answers to the one `NotareumAccessManager`. The gate has no privileged functions and no storage, so it is not access managed. Roles and the function-to-role mapping are on the [AccessManager](access-manager.md) page.

Every contract except the gate and the access manager can be paused by `ROLE_PAUSER`. Pausing stops the user-facing functions: `mint`, `revoke`, `requestVerification`, `submitAttestation`, `reportValidator`, `stake`, `requestUnstake`, `createLock`, and token transfers. Configuration functions, including `setConformanceGate` and the denylist, stay callable while paused, because the incident procedure depends on them. Reads always work. While the registry is paused no `.nota` file can be created.

## Events

Indexers follow these events. Each contract page gives the full signatures.

| Contract | Events |
|---|---|
| NotaRegistry | `NotaMinted`, `StatusChanged`, `NotaRevoked`, `CanonicalChanged`, `AliasRegistered`, `MintFeesCollected`, `ConformanceGateUpdated`, `ResourceDenylistUpdated`, `IssuerDenylistUpdated`, `ResourceTypeAdded`, `ResourceTypeRemoved`, and one per fee or limit setter |
| VerificationEngine | `VerificationRequested`, `AttestationSubmitted`, `VerificationResolved`, `FeeManagerUpdated` |
| ValidatorStaking | `Staked`, `UnstakeRequested`, `UnstakeCompleted`, `RewardsClaimed`, `ValidatorSlashed`, `RewardsAccrued`, `VerificationRecorded` |
| SlashingManager | `DisputeReported`, `DisputeResolved`, `DisputeDismissed`, `BurnAddressUpdated` |
| FeeManager | `FeeCollected`, `FeesDistributed`, `ValidatorRewardClaimed`, `BurnRateUpdated`, `TreasuryRateUpdated`, `TreasuryUpdated`, `BurnAddressUpdated` |
| NOTA | ERC-20 `Transfer` and `Approval`, the ERC20Votes delegation events, `Minted`, `Burned` |
| veNOTA | ERC-721 `Transfer` and `Approval`, `LockCreated`, `LockAmountIncreased`, `LockExtended`, `Withdrawn` |
| AccessManager | The OpenZeppelin `AccessManager` events, and `PermissionsConfigured` |

Every pausable contract also emits `ContractPaused` and `ContractUnpaused`.

## Parameters in the code

These are constants or initializer defaults in the repository. The [protocol specification](https://github.com/notareum/protocol) is the authority on what they should be.

**Social verification** (`NotareumVerificationEngine`)

| Level | Quorum | Approval threshold | Fee |
|---|---|---|---|
| `BASIC` | 3 validators | 67% | 100 NOTA |
| `ENHANCED` | 7 validators | 75% | 500 NOTA |
| `INSTITUTIONAL` | 15 validators | 75% | 2,000 NOTA |

**Validator tiers** (`NotareumValidatorStaking`)

| Tier | Minimum stake | Daily limit | Slash rate | Reward multiplier |
|---|---|---|---|---|
| `BASIC` | 10,000 NOTA | 100 | 25% | 1.0x |
| `PROFESSIONAL` | 50,000 NOTA | 500 | 35% | 1.5x |
| `ENTERPRISE` | 250,000 NOTA | 2,500 | 50% | 2.5x |
| `INSTITUTIONAL` | 1,000,000 NOTA | Unlimited | 75% | 4.0x |

**Everything else**

| Parameter | Value |
|---|---|
| NOTA initial supply | 1,000,000,000 |
| Unbonding period | 14 days |
| veNOTA lock | 91 days to 1,461 days, up to 10x voting power |
| Gate ruleset | 1 |
| Mint window and clock skew | 24 hours and 15 minutes |
| `mintFee` | 0 at deployment, hard cap 10 NOTA |
| Alias fee | Set when the registry is initialized; `deploy-all.ts` passes 100 NOTA |
| Rejected verification request | 50% of the fee refunded |
| Dispute bond | 1,000, 5,000, or 25,000 NOTA by level |
| Reporter reward | 10% of the slashed amount |
| Burn and treasury rates | 10% and 20% by default, capped at 50% each |

## Where the code trails the specification

These pages follow the specification and mark each difference where it occurs. v1.1 states rules that the contracts do not implement yet:

- **Request expiry.** A social verification request has no `deadline`, and there is no `expireRequest` or `setRequestTimeout`. A request that never reaches quorum leaves its file `PENDING`.
- **Signature size.** The gate does not cap a signature at 4,096 bytes.
- **Gate replacement role.** `setConformanceGate` answers to `ROLE_PROTOCOL_ADMIN`. The dedicated `ROLE_GATE_ADMIN` with its 7-day execution delay does not exist.
- **Content reports.** `NotareumSlashingManager` handles disputes against validators only. `reportNota` and its resolution functions are not implemented, so nothing moves a file to `DISPUTED` yet.
- **Mint fee accounting.** `NotareumFeeManager.FeeType` has no `MINT` member, and the registry sends mint and alias fees to its fee collector by plain transfer. If the collector is the fee manager, those fees are not added to the balance it distributes.
- **Dispute subject.** `reportValidator` names its `bytes32` argument `resourceId` where the specification says `notaId`.

## Local development

Requires Node.js 18 or newer.

```bash
git clone https://github.com/notareum/contracts.git
cd contracts
npm install
```

```bash
npm run compile
npm test
```

To deploy to a local node, start one and run the deployment script against it:

```bash
npx hardhat node
```

```bash
npx hardhat run scripts/deploy-all.ts --network localhost
```

`scripts/upgrade.ts` upgrades one contract. It first checks the new version's storage layout against the deployed one and stops if they are incompatible. The [repository's README](https://github.com/notareum/contracts#upgrades) has the rules for changing an upgradeable contract.

The deployment script prints every address when it finishes. `hardhat.config.ts` also defines `sepolia`, `polygonAmoy`, `bscTestnet`, and `baseSepolia`. The addresses already deployed there are in [Contract Addresses](../reference/contract-addresses.md).

## Using the contracts from an application

Application code does not need the contracts repository. The TypeScript SDK ships the ABI of all nine contracts as typed constants and wraps the mint flow, registry reads, social verification, staking, and governance.

```typescript
import { NotareumNotaRegistryABI, NotareumConformanceGateABI } from "@notareum/sdk";
```

See [TypeScript SDK: Getting Started](../sdks/typescript/getting-started.md).

## Audit status

No audit report is published. The specification requires three independent audits, formal verification of the verification engine, the staking contract, and the gate's text-safety and signature rules, and a bug bounty on testnet before any mainnet deployment. See [Security](../protocol/security.md).

## Related pages

- [NotaRegistry](nota-registry.md)
- [ConformanceGate](conformance-gate.md)
- [VerificationEngine](verification-engine.md)
- [AccessManager](access-manager.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [Contract Addresses](../reference/contract-addresses.md)
