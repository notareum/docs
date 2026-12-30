# AccessManager

`NotareumAccessManager` decides who may call the privileged functions of every other protocol contract. It is OpenZeppelin's `AccessManager` (Contracts 5.x) with two additions: named constants for the protocol's roles, and convenience functions that map each restricted function to its role.

This page describes the contract as specified in protocol v1.1. Roles and governance are explained in [Governance](../protocol/governance.md).

## How it works

Every protocol contract with privileged functions extends OpenZeppelin's `AccessManaged` and marks those functions `restricted`. When one is called, the contract asks the access manager whether the caller may call that function. The manager holds two tables:

- which accounts are members of which role, and with what execution delay;
- which role each `(contract, function selector)` pair requires.

No contract keeps role state of its own, and none has an owner that bypasses the manager. One place answers the question of who can do what.

The Conformance Gate is the exception: it has no privileged functions and is not access managed.

## Roles

```solidity
uint64 public constant ROLE_ADMIN               = 0;
uint64 public constant ROLE_PROTOCOL_ADMIN      = 1;
uint64 public constant ROLE_FEE_MANAGER         = 2;
uint64 public constant ROLE_SLASHING_ARBITRATOR = 3;
uint64 public constant ROLE_TREASURY            = 4;
uint64 public constant ROLE_PAUSER              = 5;
uint64 public constant ROLE_OPERATOR            = 6;
uint64 public constant ROLE_UPGRADER            = 8;
```

| ID | Role | Purpose |
|---|---|---|
| 0 | `ROLE_ADMIN` | Root admin. Grants and revokes roles and can reassign any function to another role. This is OpenZeppelin's `ADMIN_ROLE`. |
| 1 | `ROLE_PROTOCOL_ADMIN` | Protocol configuration: fees and limits, resource types, denylist removals, burn and treasury rates and addresses. |
| 2 | `ROLE_FEE_MANAGER` | Reserved for fee operations. No function is assigned to it. |
| 3 | `ROLE_SLASHING_ARBITRATOR` | Resolves and dismisses disputes and content reports, slashes stake, and adds denylist entries. |
| 4 | `ROLE_TREASURY` | Reserved for treasury operations. No function is assigned to it. |
| 5 | `ROLE_PAUSER` | Pauses and unpauses any contract. |
| 6 | `ROLE_OPERATOR` | Calls between protocol contracts: changing a file's status, recording attestations, accruing rewards, collecting and distributing fees, and minting and burning NOTA. |
| 7 | `ROLE_GATE_ADMIN` | Replaces the Conformance Gate, and nothing else. Granted only with an execution delay of at least 7 days. |
| 8 | `ROLE_UPGRADER` | Upgrades the protocol contracts, and nothing else. Granted only with an execution delay of at least 7 days. |

> **Specified, not yet implemented.** `ROLE_GATE_ADMIN` is not defined in the contract. Roles 0 through 6 and role 8 are. See [Replacing the Conformance Gate](#replacing-the-conformance-gate).

`ROLE_OPERATOR` is broad. It is meant for contracts, not people: the verification engine needs it to update the registry, but the same role also permits minting NOTA. An account granted `ROLE_OPERATOR` can call every function listed against that role below.

## Function permissions

| Contract | Functions | Role |
|---|---|---|
| Every upgradeable contract | `upgradeToAndCall` | `ROLE_UPGRADER`, with a 7-day execution delay |
| NOTA Token | `mint(address,uint256)`, `burn(address,uint256)` | `ROLE_OPERATOR` |
| NOTA Token | `pause`, `unpause` | `ROLE_PAUSER` |
| veNOTA | `pause`, `unpause` | `ROLE_PAUSER` |
| ValidatorStaking | `slash` | `ROLE_SLASHING_ARBITRATOR` |
| ValidatorStaking | `accrueRewards`, `recordVerification` | `ROLE_OPERATOR` |
| ValidatorStaking | `pause`, `unpause` | `ROLE_PAUSER` |
| NotaRegistry | `setStatus`, `setVerified` | `ROLE_OPERATOR` |
| NotaRegistry | `setConformanceGate` | `ROLE_GATE_ADMIN`, with a 7-day execution delay |
| NotaRegistry | `setMintFee`, `setAliasFee`, `setFeeCollector`, `setMaxMetadataBytes` | `ROLE_PROTOCOL_ADMIN` |
| NotaRegistry | `addResourceType`, `removeResourceType` | `ROLE_PROTOCOL_ADMIN` |
| NotaRegistry | `setDenied`, `setIssuerDenied` (add and remove) | `ROLE_PROTOCOL_ADMIN` |
| NotaRegistry | `denyResource`, `denyIssuer` (add only) | `ROLE_SLASHING_ARBITRATOR` |
| NotaRegistry | `pause`, `unpause` | `ROLE_PAUSER` |
| VerificationEngine | `setFeeManager`, `setRequestTimeout` | `ROLE_PROTOCOL_ADMIN` |
| VerificationEngine | `pause`, `unpause` | `ROLE_PAUSER` |
| SlashingManager | `resolveDispute`, `dismissDispute` | `ROLE_SLASHING_ARBITRATOR` |
| SlashingManager | `resolveReport`, `dismissReport` | `ROLE_SLASHING_ARBITRATOR` |
| SlashingManager | `setBurnAddress` | `ROLE_PROTOCOL_ADMIN` |
| SlashingManager | `pause`, `unpause` | `ROLE_PAUSER` |
| FeeManager | `collectFee`, `distributeFees` | `ROLE_OPERATOR` |
| FeeManager | `setBurnRate`, `setTreasuryRate`, `setTreasury`, `setBurnAddress` | `ROLE_PROTOCOL_ADMIN` |
| FeeManager | `pause`, `unpause` | `ROLE_PAUSER` |

The denylist has two pairs of functions because the access manager assigns one role per function: the arbitrator can add an entry as the outcome of an upheld content report, and only the protocol admin can remove one.

> **Specified, not yet implemented.** The table is the specified mapping. The current code differs in two ways. `setConformanceGate` is assigned to `ROLE_PROTOCOL_ADMIN`. And `setRequestTimeout`, `resolveReport`, and `dismissReport` do not exist yet, so they have no mapping.

## Configuring permissions

```solidity
function configureAllPermissions(
    address notaToken,
    address veNota,
    address validatorStaking,
    address notaRegistry,
    address verificationEngine,
    address slashingManager,
    address feeManager
) external onlyAuthorized;
```

`configureAllPermissions` writes the whole mapping in one transaction and emits `PermissionsConfigured`. The deployment script calls it as its last step. There is also one function per contract, for configuring a single target, such as one that was deployed again:

```solidity
function configureNOTATokenPermissions(address target) external onlyAuthorized;
function configureVeNOTAPermissions(address target) external onlyAuthorized;
function configureValidatorStakingPermissions(address target) external onlyAuthorized;
function configureNotaRegistryPermissions(address target) external onlyAuthorized;
function configureVerificationEnginePermissions(address target) external onlyAuthorized;
function configureSlashingManagerPermissions(address target) external onlyAuthorized;
function configureFeeManagerPermissions(address target) external onlyAuthorized;
```

All of them require `ROLE_ADMIN`. Until a function has been mapped, OpenZeppelin's default applies and it answers to `ROLE_ADMIN`. That is why the deployment script can install the first Conformance Gate as the deployer before it configures permissions.

## Granting roles

Mapping functions to roles gives no one a role. The deployment script grants none: the deployer stays admin and nothing else holds a role. Two grants are needed before the protocol works at all.

| Grant | Why |
|---|---|
| `ROLE_OPERATOR` to the VerificationEngine | So it can call `setStatus` and `setVerified` on the registry and `recordVerification` on the staking contract. Without it `requestVerification` reverts. |
| `ROLE_SLASHING_ARBITRATOR` to the SlashingManager | So a guilty verdict can call `slash` on the staking contract. |

On a local node, from the Hardhat console:

```js
// npx hardhat console --network localhost
const am = await ethers.getContractAt("NotareumAccessManager", "<access manager address>");
await am.grantRole(6, "<verification engine address>", 0); // ROLE_OPERATOR
await am.grantRole(3, "<slashing manager address>", 0);    // ROLE_SLASHING_ARBITRATOR
```

The third argument of `grantRole` is the execution delay for that member, in seconds. Contracts that call each other inside one transaction need a delay of zero.

The people who resolve disputes also need `ROLE_SLASHING_ARBITRATOR`, someone needs `ROLE_PAUSER`, and configuration needs `ROLE_PROTOCOL_ADMIN`. The specification says the arbitrator and pauser roles should be held by multisigs with at least a 3-of-5 threshold. Once content reports are implemented, the slashing manager will also need `ROLE_OPERATOR` to move a file to and from `DISPUTED`.

## Delays

An `AccessManager` role grant can carry an execution delay. A member with a delay cannot call a restricted function directly. They schedule the call, it is public for the length of the delay, and they execute it afterwards. Anyone watching the chain sees a change coming before it takes effect.

The specification asks for delays in three places:

- Changes made by `ROLE_PROTOCOL_ADMIN` should sit behind a timelock of at least 48 hours.
- Gate replacement must wait at least 7 days.
- Contract upgrades must wait at least 7 days, and never less than gate replacement.

Pausing is deliberately immediate. `ROLE_PAUSER` acts at once.

The contract and the deployment script configure no delays. Setting them is part of preparing a real deployment.

### Replacing the Conformance Gate

Replacing the gate changes what content can exist as a `.nota` file, so `setConformanceGate` must take effect only after a delay of at least 7 days (`GATE_REPLACEMENT_DELAY`).

A delay belongs to a role grant, not to a function. Putting a week's delay on `ROLE_PROTOCOL_ADMIN` would hold every fee and parameter change for a week. The function therefore gets a role of its own:

- `setConformanceGate` is the only function assigned to `ROLE_GATE_ADMIN`.
- Every grant of `ROLE_GATE_ADMIN` carries an execution delay of at least 7 days.
- The role's grant delay is also at least 7 days, so a newly added member cannot act sooner than an existing one.
- The new gate's source is published and verified before the replacement is scheduled.

`ROLE_ADMIN` can reassign any function to another role, so this guarantee is only as strong as the delay on `ROLE_ADMIN`. Before mainnet, `ROLE_ADMIN` must itself be held behind an execution delay of at least 7 days. If a gate defect is being exploited, the registry is paused while the corrected gate waits out its delay.

> **Specified, not yet implemented.** There is no `ROLE_GATE_ADMIN` in the contract, `setConformanceGate` answers to `ROLE_PROTOCOL_ADMIN`, and no delay is configured.

### Upgrading contracts

Seven of the nine contracts are [upgradeable](overview.md#upgrades). An upgrade of the registry could install a different gate or drop the rules the registry enforces itself, so the delay on gate replacement means nothing unless upgrades wait at least as long. The specification therefore requires:

- `upgradeToAndCall` is the only function assigned to `ROLE_UPGRADER`.
- Every grant of `ROLE_UPGRADER` carries an execution delay of at least 7 days (`UPGRADE_DELAY`), and so does the role's grant delay.
- The new implementation's source is published and verified before the upgrade is scheduled.
- An upgrade of the registry preserves every file record and its `notaId`.

```js
await am.grantRole(8, "<multisig address>", 7 * 24 * 60 * 60); // ROLE_UPGRADER, 7-day delay
```

`ROLE_ADMIN` can grant the role without a delay, so here too the guarantee is only as strong as the delay on `ROLE_ADMIN`.

The delay gives notice, and not always an exit. A stake takes 14 days to unbond and a veNOTA lock can run for four years, so a participant who objects to an upgrade cannot always withdraw before a 7-day delay ends.

The contract defines `ROLE_UPGRADER` and maps `upgradeToAndCall` to it. It does not enforce a minimum delay, and the deployment script grants the role to no one.

The access manager itself is not upgradeable. To replace it, an admin moves each contract to a new manager with `updateAuthority`.

## Progressive decentralization

Who holds the roles is meant to change over time:

1. **Year 1.** A Foundation multisig holds `ROLE_ADMIN` and `ROLE_PROTOCOL_ADMIN`. veNOTA voting is used for signaling.
2. **Year 2.** `ROLE_PROTOCOL_ADMIN` actions require a passing veNOTA vote and multisig execution.
3. **Year 3 and later.** Community-elected councils hold the administrative roles, and a governor contract holds `ROLE_PROTOCOL_ADMIN`.

The contracts repository contains no governor contract yet.

## Reading role state

These are OpenZeppelin `AccessManager` functions:

```solidity
function hasRole(uint64 roleId, address account)
    external view returns (bool isMember, uint32 executionDelay);

function getTargetFunctionRole(address target, bytes4 selector)
    external view returns (uint64 roleId);

function canCall(address caller, address target, bytes4 selector)
    external view returns (bool immediate, uint32 delay);
```

`hasRole` with a non-zero `executionDelay` means the account must schedule the call in advance.

## Events and errors

The manager emits OpenZeppelin's `AccessManager` events, including `RoleGranted`, `RoleRevoked`, `TargetFunctionRoleUpdated`, `OperationScheduled`, `OperationExecuted`, and `OperationCanceled`, and one of its own:

```solidity
event PermissionsConfigured(
    address notaToken,
    address veNota,
    address validatorStaking,
    address notaRegistry,
    address verificationEngine,
    address slashingManager,
    address feeManager
);
```

A restricted function called without the required role reverts on the target contract with `AccessManagedUnauthorized(address caller)`. A call to the manager itself without the required role reverts with `AccessManagerUnauthorizedAccount(address msgsender, uint64 roleId)`.

## SDK usage

The TypeScript SDK has no access client. It exports `NotareumAccessManagerABI`, which works with any ethers `Contract`.

```typescript
import { Contract, id, type InterfaceAbi } from "ethers";
import { NotareumAccessManagerABI } from "@notareum/sdk";

const access = new Contract(
  contracts.accessManager,
  NotareumAccessManagerABI as InterfaceAbi,
  provider,
);

const ROLE_OPERATOR = 6n;

// Does the verification engine hold ROLE_OPERATOR?
const [isMember, executionDelay] = await access.hasRole(
  ROLE_OPERATOR,
  contracts.verificationEngine,
);

// Which role does setMintFee require on the registry?
const selector = id("setMintFee(uint256)").slice(0, 10);
const role: bigint = await access.getTargetFunctionRole(contracts.notaRegistry, selector);
```

## Related pages

- [Smart Contracts Overview](overview.md)
- [NotaRegistry](nota-registry.md)
- [ConformanceGate](conformance-gate.md)
- [SlashingManager](slashing-manager.md)
- [Governance](../protocol/governance.md)
- [Security](../protocol/security.md)
