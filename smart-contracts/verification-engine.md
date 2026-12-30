# VerificationEngine

`NotareumVerificationEngine` runs social verification. Any account can ask for a minted file to be verified at one of three levels. Staked validators vote on the request, and once enough votes are in the engine resolves it. An approved file becomes `VERIFIED` in the registry and canonical for its resource.

This page describes the contract as specified in protocol v1.1. The protocol-level explanation is in [Verification Engine](../protocol/verification-engine.md).

> **Changed from v1.0.** `requestVerification`, `submitAttestation`, and `getAttestations` take a `notaId` in place of a `resourceId`: the subject of verification is a minted file. What v1.0 called verification is now named social verification. Levels, quorums, thresholds, and fees are unchanged.

## Two kinds of verification

- **Registry verification** is automatic. Every file passed the [Conformance Gate](conformance-gate.md) at mint, and anyone can confirm a file against the registry with one read call. A contract evaluates rules.
- **Social verification** is optional, and it is what this contract does. Independent staked validators judge the questions a contract cannot answer: does the resource exist, does the issuer control it, is the name an impersonation, is the resource safe to direct someone to.

A file that has only been minted is `REGISTERED`. Only a file this engine has approved is `VERIFIED`.

## Levels

| Level | Value | Quorum | Approval threshold | Fee |
|---|---|---|---|---|
| `BASIC` | 0 | 3 validators | 67% (6700 bps) | 100 NOTA |
| `ENHANCED` | 1 | 7 validators | 75% (7500 bps) | 500 NOTA |
| `INSTITUTIONAL` | 2 | 15 validators | 75% (7500 bps) | 2,000 NOTA |

These are constants of the contract:

```solidity
uint256 public constant QUORUM_BASIC = 3;
uint256 public constant QUORUM_ENHANCED = 7;
uint256 public constant QUORUM_INSTITUTIONAL = 15;

uint256 public constant THRESHOLD_BASIC = 6700;
uint256 public constant THRESHOLD_ENHANCED = 7500;
uint256 public constant THRESHOLD_INSTITUTIONAL = 7500;

uint256 public constant FEE_BASIC = 100 * 10 ** 18;
uint256 public constant FEE_ENHANCED = 500 * 10 ** 18;
uint256 public constant FEE_INSTITUTIONAL = 2000 * 10 ** 18;

uint256 public constant REJECTION_REFUND_BPS = 5000;
```

Every validator's vote counts as one. Any active validator can vote on a request at any level.

## Lifecycle

```mermaid
sequenceDiagram
    participant R as Requester
    participant E as VerificationEngine
    participant G as NotaRegistry
    participant S as ValidatorStaking
    participant V as Validators

    R->>E: requestVerification(notaId, level)
    E->>G: isVerifiable(notaId)
    E->>E: pull the fee from the requester
    E->>G: setStatus(notaId, PENDING)
    loop Until quorum is reached
        V->>E: submitAttestation(notaId, approved)
        E->>S: recordVerification(validator)
    end
    alt Approved
        E->>G: setVerified(notaId, level)
        E->>V: fee split equally among approvers
    else Not verified
        E->>G: setStatus(notaId, REGISTERED)
        E->>R: 50% of the fee refunded
        E->>E: remainder sent to the fee manager
    end
```

## Requesting verification

```solidity
function requestVerification(bytes32 notaId, VerificationLevel level)
    external
    whenNotPaused
    returns (uint256 requestId);
```

Any account may submit and pay for a request. It need not be the issuer.

There is no registration step, because a file that exists is already in the registry. A request may be opened only when all of the following hold, which is what the registry's `isVerifiable(notaId)` reports:

- the file's status is `REGISTERED`;
- it has not expired;
- it is its issuer's head for the resource, that is, it has not been superseded;
- the resource's canonical slot is free, or is held by a file from the same issuer.

The last condition means a resource has at most one verified issuer at a time. A second issuer who believes the canonical file is wrong uses the content report process, not a competing request.

Effects:

- Transfers the level's fee in NOTA from the caller to the engine. The caller must have approved the engine for that amount.
- Creates a `VerificationRequest` with zero tallies. Request IDs start at 1.
- Sets the file's status to `PENDING` in the registry.
- Emits `VerificationRequested`.

It reverts with `AlreadyPendingVerification(notaId)` if the file already has an open request, and with `NotVerifiable(notaId)` if a prerequisite fails.

## Submitting an attestation

```solidity
function submitAttestation(bytes32 notaId, bool approved) external whenNotPaused;
```

The engine finds the open request from the `notaId`.

- The caller must be an active validator: at least 10,000 NOTA staked in `NotareumValidatorStaking`. Otherwise it reverts with `NotAValidator`.
- Each validator votes once per request. A second vote reverts with `AlreadyVoted`.
- If the file has no open request, it reverts with `RequestNotFound`.
- The validator's daily count is incremented through `staking.recordVerification`, which reverts with `DailyLimitExceeded` once the tier's limit is reached.
- Approvals and rejections are tallied separately, and `AttestationSubmitted` is emitted.

After each attestation the engine tries to resolve the request.

A validator is expected to rebuild the file from its `NotaMinted` event and approve only if the file conforms, the identifier is valid for its chain, the resource exists, control is established when the control proof is `CLAIMED`, the names do not impersonate another entity, and the resource is not known to be malicious. A validator who approves a file that fails any of these is open to dispute. See [SlashingManager](slashing-manager.md).

## Resolution

A request resolves when `approvals + rejections` reaches the level's quorum. Then:

```
verified = (approvals * 10000) / (approvals + rejections) >= threshold
```

**Verified**

- The registry's `setVerified(notaId, level)` sets the status to `VERIFIED`, records the level, and makes the file canonical for its resource. If the issuer's earlier `VERIFIED` file held the slot, it becomes `SUPERSEDED`.
- The whole fee is divided equally among the approving validators and transferred to them.

**Not verified**

- The file returns to `REGISTERED`.
- 50% of the fee (`REJECTION_REFUND_BPS`) is refunded to the requester.
- The remaining 50% is paid into the fee manager through its `collectFee`, so it is counted in `pendingFees` and can be distributed. The engine needs `ROLE_OPERATOR` for that call, and a rejection cannot resolve while the fee manager is paused.

**Slot taken meanwhile**

Two issuers may have requests open for the same resource at once. If, when a request reaches an approving quorum, another issuer's file already holds the canonical slot, the request is settled as not verified: the file returns to `REGISTERED`, the requester receives the rejection refund, and the approving validators receive nothing from that request.

Either way the open request is cleared and `VerificationResolved` is emitted.

A file's level is fixed by the request that verified it. To raise the level, the issuer mints a successor and requests verification of the successor at the higher level. The predecessor stays `VERIFIED` and canonical until the successor is verified.

## Expiry

A request that validators never complete would leave its file `PENDING` indefinitely, and a `PENDING` file can be neither revoked nor superseded. The specification therefore gives every request a deadline.

```
expireRequest(bytes32 notaId)
```

- A request's `deadline` is `block.timestamp + requestTimeout` at submission. `requestTimeout` is 7 days initially, and governance may set it between 1 and 30 days through `setRequestTimeout`. Changing it does not move the deadline of an open request.
- An attestation submitted after the deadline reverts with `RequestExpired`.
- Once the deadline has passed, anyone may call `expireRequest`. Before it, the call reverts with `RequestNotExpired`.
- The file returns to `REGISTERED`, and the fee is divided by how much of the quorum was delivered: the requester is refunded `feeDeposited * (quorum - votes) / quorum` and the remainder goes to the fee manager. A request that drew no attestations is refunded in full.
- `VerificationExpired(requestId, notaId, approvals, rejections, refund)` is emitted.

> **Specified, not yet implemented.** Nothing in this section exists in the contract yet. `VerificationRequest` has no `deadline`, the `VerificationRequested` event does not carry one, and there is no `expireRequest`, `setRequestTimeout`, `RequestExpired`, `RequestNotExpired`, or `VerificationExpired`. A request that never reaches quorum leaves its file `PENDING`.

## Data and views

```solidity
struct VerificationRequest {
    bytes32 notaId;
    VerificationLevel level;
    address requester;
    uint256 feeDeposited;
    uint256 approvals;
    uint256 rejections;
    uint64 deadline;
    bool resolved;
}

function getAttestations(bytes32 notaId)
    external view
    returns (uint256 requestId, uint256 approvals, uint256 rejections, bool resolved);

function getRequest(uint256 requestId) external view returns (VerificationRequest memory);
```

`getAttestations` reports the file's open request. It returns zeros when the file has none, which includes the moment after a request resolves. To read a resolved request, call `getRequest` with the ID from the `VerificationRequested` or `VerificationResolved` event. `getRequest` returns a zeroed struct for an unknown ID.

The `deadline` member is part of the specified struct and is not in the contract yet.

## Events

```solidity
event VerificationRequested(
    uint256 indexed requestId,
    bytes32 indexed notaId,
    VerificationLevel level,
    address requester,
    uint256 fee
);
event AttestationSubmitted(uint256 indexed requestId, address indexed validator, bool approved);
event VerificationResolved(
    uint256 indexed requestId,
    bytes32 indexed notaId,
    bool verified,
    uint256 approvals,
    uint256 rejections
);
event FeeManagerUpdated(address newFeeManager);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

The specification adds a trailing `uint64 deadline` to `VerificationRequested`, together with request expiry.

## Errors

| Error | Raised when |
|---|---|
| `NotVerifiable(bytes32 notaId)` | The file does not meet the prerequisites for a request. |
| `AlreadyPendingVerification(bytes32 notaId)` | The file already has an open request. |
| `NotAValidator(address validator)` | The caller of `submitAttestation` is not an active validator. |
| `AlreadyVoted(uint256 requestId, address validator)` | The validator has already voted on this request. |
| `RequestNotFound(uint256 requestId)` | The file has no open request. |
| `RequestAlreadyResolved(uint256 requestId)` | The request has already been resolved. |
| `ZeroAddress()` | A zero address was passed to `initialize` or to `setFeeManager`. |

## Configuration and access control

```solidity
IERC20 public nota;                        // set at initialization
NotareumNotaRegistry public registry;      // set at initialization
NotareumValidatorStaking public staking;   // set at initialization
address public feeManager;

function setFeeManager(address newFeeManager) external restricted;
function pause() external restricted;
function unpause() external restricted;
```

| Function | Role |
|---|---|
| `setFeeManager`, `setRequestTimeout` | `ROLE_PROTOCOL_ADMIN` |
| `pause`, `unpause` | `ROLE_PAUSER` |
| `upgradeToAndCall` | `ROLE_UPGRADER`, with an execution delay of at least 7 days |

`requestVerification` and `submitAttestation` are open to any account and are blocked while the contract is paused.

`feeManager` must be a `NotareumFeeManager` on which the engine holds `ROLE_OPERATOR`. Pointing it at any other address would stop rejected requests from resolving.

The engine itself must hold `ROLE_OPERATOR`. Without it the engine cannot call `setStatus` or `setVerified` on the registry or `recordVerification` on the staking contract, and `requestVerification` reverts. The deployment script does not grant this role. See [AccessManager](access-manager.md).

## SDK usage

The TypeScript SDK wraps the engine as `ntm.verification`. Write methods return the transaction hash.

```typescript
import { Contract } from "ethers";
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

// The file must be REGISTERED, unexpired, and its issuer's current file.
if (!(await ntm.registry.isVerifiable(notaId))) {
  throw new Error("This file cannot be submitted for social verification.");
}

// The engine pulls the fee, so approve it first.
const fee = await ntm.verification.getVerificationFee(VerificationLevel.BASIC);
const token = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 value) returns (bool)"],
  signer,
);
await (await token.approve(contracts.verificationEngine, fee)).wait();

await ntm.verification.requestVerification(notaId, VerificationLevel.BASIC);

// A validator votes on the open request.
await ntm.verification.submitAttestation(notaId, true);

// Tallies of the open request. requestId is 0 when there is none.
const counts = await ntm.verification.getAttestations(notaId);
console.log(counts.approvals, counts.rejections);
```

## Related pages

- [NotaRegistry](nota-registry.md)
- [ValidatorStaking](validator-staking.md)
- [SlashingManager](slashing-manager.md)
- [FeeManager](fee-manager.md)
- [Verification Engine](../protocol/verification-engine.md)
- [TypeScript SDK: Verification](../sdks/typescript/verification.md)
