# Verification Engine

The Verification Engine performs **social verification**: the process by which staked validators attest to a minted `.nota` file. An issuer, or anyone else, submits a file to the engine; independent validators check it and vote; once a quorum approves, the file's registry status becomes `VERIFIED`. This page describes social verification as of protocol v1.1 (draft): the request lifecycle, the three levels, what validators are required to check, how a request resolves, and how fees settle.

## Two kinds of verification

Every `.nota` file is registered when it is created, and the [Conformance Gate](minting-and-conformance-gate.md) has already established that its content is well-formed, inert, and signed. That leaves the questions a contract cannot answer: is the content true, does the issuer control the resource, and is the resource something a person should be directed to?

v1.1 therefore has two kinds of verification, and the protocol keeps their names apart:

* **Registry verification** is automatic. Every file passed the gate at mint, and any recipient can confirm a file against the registry with one read call. It is mechanical: a contract evaluates rules.
* **Social verification** is optional. A file is submitted to the Verification Engine and independent staked validators reach consensus on it. The judgment comes from a quorum of accountable participants, not from a rule.

A socially verified file has registry status `VERIFIED`. A file that has only been minted has status `REGISTERED`. A registered file is not a verified one.

Social verification is what v1.0 called simply verification. Its levels, quorums, thresholds, and fees are unchanged, and so are the contract identifiers (`requestVerification`, `submitAttestation`, `VerificationLevel`, `VERIFIED`). What changes in v1.1 is the subject: a minted file, identified by `notaId`, where v1.0 verified a resource by `resourceId`.

## The three verification levels

| Level | Quorum | Approval threshold | Fee |
|---|---|---|---|
| `BASIC` | 3 validators | 67% (6700 bps) | 100 NOTA |
| `ENHANCED` | 7 validators | 75% (7500 bps) | 500 NOTA |
| `INSTITUTIONAL` | 15 validators | 75% (7500 bps) | 2,000 NOTA |

These are constants in `NotareumVerificationEngine`: `QUORUM_BASIC`, `QUORUM_ENHANCED`, `QUORUM_INSTITUTIONAL`, `THRESHOLD_BASIC`, `THRESHOLD_ENHANCED`, `THRESHOLD_INSTITUTIONAL`, `FEE_BASIC`, `FEE_ENHANCED`, `FEE_INSTITUTIONAL`.

## Verification sequence

```mermaid
sequenceDiagram
    participant R as Requester
    participant E as VerificationEngine
    participant G as NotaRegistry
    participant V as Validators

    R->>E: requestVerification(notaId, level)
    E->>E: transfer fee from requester
    E->>G: setStatus(notaId, PENDING)
    E-->>V: VerificationRequested event
    loop Until quorum reached
        V->>E: submitAttestation(notaId, approved)
        E->>E: increment approvals or rejections
    end
    alt Approved
        E->>G: setVerified(notaId, level)
        E->>V: distribute fee to approvers
    else Rejected
        E->>G: setStatus(notaId, REGISTERED)
        E->>R: refund 50% of fee
        E->>E: forward 50% to FeeManager
    end
    E-->>R: VerificationResolved event
```

## Prerequisites

There is no registration step. A file that exists is already in the registry with status `REGISTERED`.

A request can be submitted for a file only when all of the following hold:

* its status is `REGISTERED`;
* it is live, that is, not expired;
* it is the issuer's [head](resource-registry.md#head-and-canonical-pointers) for its resource, that is, it has not been superseded;
* the resource's [canonical slot](resource-registry.md#the-canonical-slot) is free, or is held by a file from the same issuer.

The last condition means a resource has at most one verified issuer at a time. A second issuer who believes the canonical file is wrong uses the [content report](dispute-resolution.md#content-reports) process, not a competing request.

## Request submission

```solidity
function requestVerification(bytes32 notaId, VerificationLevel level)
    external returns (uint256 requestId);
```

Any account may submit and pay for a request. It need not be the issuer.

Effects:

* Transfers the level's fee in NOTA from the requester to the engine.
* Creates a `VerificationRequest` record with zero tallies and a `deadline` of `block.timestamp + requestTimeout`.
* Sets the file's status to `PENDING` in the registry.
* Emits `VerificationRequested(requestId, notaId, level, requester, fee, deadline)`.

Only one active request per file is permitted. A second request while one is active reverts with `AlreadyPendingVerification`. A request that fails a prerequisite reverts with `NotVerifiable(notaId)`.

> **Specified, not yet implemented.** The `deadline` field and the `deadline` event argument belong to request expiry, described [below](#expiry). The reference `NotareumVerificationEngine` does not have them yet: its `VerificationRequested` event ends at `fee`.

## What validators check

A validator [reconstructs](minting-and-conformance-gate.md#reconstruction) the file from its `NotaMinted` event and approves only if every item below holds. These are the checks the gate delegates.

| Check | Requirement |
|---|---|
| Conformance | The reconstructed container parses under the strict rules of the [file format](nota-file-format.md#reading-a-file). Metadata is valid JSON and matches the schema for the file's type. Strings are in Unicode NFC. |
| Identifier | The identifier is valid for its chain, including chain-native checksums and encodings that the gate cannot evaluate. |
| Existence | The resource exists on the named chain: the contract is deployed, the transaction is mined, the token is minted, the CID resolves. |
| Control | If the control proof is `CLAIMED`, the issuer's association with the resource is established by evidence: a valid native `controlProof` in metadata, an ERC-1271 check on the resource's own chain, a contract's deployer or owner, a transaction's sender, a token's current owner. |
| Identity | The name and issuer name do not impersonate another entity. Mixed-script and confusable names are treated as suspect. |
| Safety | The resource is not known to be a phishing address, a drainer contract, or a counterfeit of another asset. |

`ENHANCED` and `INSTITUTIONAL` requests carry the same checks at a higher quorum.

A validator who approves a file that fails any of these checks is subject to [dispute](dispute-resolution.md).

## Attestation submission

```solidity
function submitAttestation(bytes32 notaId, bool approved) external;
```

Rules:

* The caller must be an active validator, with at least 10,000 NOTA staked in `NotareumValidatorStaking`.
* Each validator votes once per request. A duplicate vote reverts with `AlreadyVoted`.
* An attestation submitted after the request's `deadline` reverts with `RequestExpired`.
* The validator's daily verification count is incremented via `staking.recordVerification(msg.sender)`.
* Approvals and rejections are tallied independently.

After each attestation, the engine attempts to resolve the request.

## Resolution

Resolution triggers when `approvals + rejections` reaches the level's quorum. Then:

```
verified = (approvals * 10000) / total >= thresholdForLevel(level)
```

**If verified:**

* The file's status is set to `VERIFIED` and its level is recorded, through `setVerified(notaId, level)` on the registry.
* The file becomes canonical for its resource. If the file has a `VERIFIED` predecessor, the predecessor becomes `SUPERSEDED`.
* The full fee is distributed equally among the approving validators.

**If not verified:**

* The file's status returns to `REGISTERED`.
* 50% of the fee (`REJECTION_REFUND_BPS = 5000`) is refunded to the requester.
* The remaining 50% is forwarded to the fee manager.

**If the slot was taken meanwhile.** Two issuers may have requests open for the same resource at once. If, when a request reaches an approving quorum, another issuer's file has already taken the canonical slot, the request is settled as not verified: the file returns to `REGISTERED`, the requester receives the rejection refund, and the approving validators receive nothing from that request.

Resolution emits `VerificationResolved(requestId, notaId, verified, approvals, rejections)`.

A file's level is fixed by the request that verified it. To raise the level, the issuer mints a successor and requests verification of the successor at the higher level. The predecessor stays `VERIFIED` and canonical until the successor is verified, so the resource is never without a verified file during the change.

## Expiry

A request that validators never complete would leave its file `PENDING` indefinitely, and a `PENDING` file can be neither revoked nor superseded. Every request therefore has a deadline.

```solidity
function expireRequest(bytes32 notaId) external;
```

* Callable by any account once the request's `deadline` has passed and the request is unresolved. Before the deadline it reverts with `RequestNotExpired`.
* The file's status returns to `REGISTERED`. Its issuer can then revoke it, supersede it, or request again.
* The fee is divided by how much of the quorum was delivered:

```
refund    = feeDeposited * (quorum - votes) / quorum   -> requester
remainder = feeDeposited - refund                      -> feeManager
```

* Emits `VerificationExpired(requestId, notaId, approvals, rejections, refund)`.

A request that drew no attestations is refunded in full. Otherwise the requester pays for the validator capacity the request consumed, which stops a stalled request from being a free way to use up validators' daily limits.

| Parameter | Initial value | Bounds | Adjustable by |
|---|---|---|---|
| `requestTimeout` | 7 days | 1 day to 30 days | Governance, through `setRequestTimeout` |

A request's deadline is fixed when it is submitted. Changing `requestTimeout` does not move the deadline of an open request.

> **Specified, not yet implemented.** Request expiry (`deadline`, `expireRequest`, `setRequestTimeout`, the `RequestExpired` and `RequestNotExpired` errors, and the `VerificationExpired` event) is in the specification. The reference `NotareumVerificationEngine` does not implement it yet, so a request there stays open until it reaches quorum.

## The trust ladder

A file is always in one of these positions. Each adds to the one before.

| Position | Established by | What it tells a recipient |
|---|---|---|
| Registered | Conformance Gate, on-chain | The file is well-formed, inert, signed by its issuer, and not denylisted. |
| Registered, control `SELF` | Conformance Gate, on-chain | Additionally, the issuer controls the address in the file. |
| Socially verified (`VERIFIED`) | Verification Engine: validator quorum | Additionally, staked validators have checked existence, control, identity, and safety. |

The first two positions are registry verification and hold for files without any further action. The third is social verification and is optional.

## Consensus model

Consensus is a binary classifier over validator attestations. Let `C(v_i, n_j) ∈ {0, 1}` where `C = 1` denotes approval by validator `v_i` for file `n_j`. Consensus is reached when:

```
sum(w_i * C(v_i, n_j)) / sum(w_i) >= Q
```

Where `w_i` is the validator's weight and `Q ∈ [0.67, 0.75]`. As in v1.0, each validator's vote counts as 1. Future versions may introduce stake-proportional weighting.

For `n` validators with independent failure probability `p`, the probability that all fail is `p^n`. At `p = 0.05` and `n = 15` that is `3.05e-20`.

## VerificationRequest struct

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
```

The reference contract's struct has every field except `deadline`.

## Querying state

```solidity
function getAttestations(bytes32 notaId)
    external view returns (uint256 requestId, uint256 approvals, uint256 rejections, bool resolved);

function getRequest(uint256 requestId) external view returns (VerificationRequest memory);
```

## Example

```typescript
import { VerificationLevel } from "@notareum/sdk";

// `minted` is the result of ntm.nota.create(). The file is REGISTERED.
// The requester needs a NOTA allowance to the Verification Engine for the fee.
const fee = await ntm.verification.getVerificationFee(VerificationLevel.ENHANCED);
console.log("Fee:", fee); // 500 NOTA, in wei

await ntm.verification.requestVerification(minted.notaId, VerificationLevel.ENHANCED);

const counts = await ntm.verification.getAttestations(minted.notaId);
console.log(counts.approvals, counts.rejections, counts.resolved);
```

A validator votes with `ntm.verification.submitAttestation(notaId, true)` after checking the file. The Python and Rust SDKs implement v1.0 and verify by `resourceId`; they cannot be used against the v1.1 contracts.

## Security considerations

**Sybil attacks.** Validators must stake at least 10,000 NOTA. For `INSTITUTIONAL` verification, which requires 15 attestations, an attacker must control validators staking a combined minimum of 150,000 NOTA and absorb slashing losses if detected.

**Collusion.** Colluding validators risk slashing through the dispute mechanism. Slash rates of up to 75% make collusion expensive relative to the gain from a false verification.

**Front-running.** Attestations are visible in the mempool. A malicious party could watch approvals accumulate and submit a rejection. The approval threshold means this requires controlling several validators.

**Fee griefing.** An attacker could submit many low-level requests to consume validators' daily limits. Fees of 100 to 2,000 NOTA per request make that expensive. Because any account may pay for a request on any registered file, an attacker can also force a file through verification its issuer did not ask for. The outcome is still decided by validators, and a rejection leaves the file `REGISTERED`.

**Stalled requests.** Validators could withhold attestations so that a request expires, denying a file verification without casting a rejection. Doing so forfeits the fee they would have earned and leaves the issuer free to request again.

**Occupying the canonical slot.** An attacker who obtains verification for a resource they do not control blocks the rightful issuer from requesting verification until the false file is revoked. Obtaining that verification requires a quorum of validators to approve a `CLAIMED` file without evidence of control, each of whom is then exposed to slashing. The rightful issuer's remedy is a content report.

**Verification is of content at a point in time.** Validators attest to a specific file as it stood when they voted. A contract can be upgraded and an address can be compromised afterwards. `expiresAt` lets an issuer bound how long a file is relied on.

## Related pages

* [Minting and the Conformance Gate](minting-and-conformance-gate.md) for what the gate has already checked
* [Resource Registry](resource-registry.md) for status, succession, and the canonical slot
* [Staking and Tiers](staking-and-tiers.md) for validator economics
* [Dispute Resolution](dispute-resolution.md) for challenging a validator or a file
* [Fee Model](fee-model.md) for fee flow
* [VerificationEngine contract](../smart-contracts/verification-engine.md)
* [Requesting Verification guide](../guides/requesting-verification.md)
