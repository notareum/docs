# Requesting Verification

Every `.nota` file is registered when it is minted. That is registry verification: the content passed the Conformance Gate, and anyone can confirm the file against the registry. It says the file is well formed and signed. It does not say the content is true.

**Social verification** is the optional second stage. You submit a minted file to the Verification Engine, independent staked validators check it, and if a quorum approves, the file's status becomes `VERIFIED`. This guide covers the three levels, what validators check, and the request flow under protocol v1.1 (draft).

Examples use the TypeScript SDK 2.x and reuse `provider`, `signer`, `contracts`, and `ntm` from the [Quick Start](../getting-started/quickstart.md).

## The three levels

| Level | On-chain value | Quorum | Approval threshold | Fee |
|-------|----------------|--------|--------------------|-----|
| `BASIC` | 0 | 3 validators | 67% | 100 NOTA |
| `ENHANCED` | 1 | 7 validators | 75% | 500 NOTA |
| `INSTITUTIONAL` | 2 | 15 validators | 75% | 2,000 NOTA |

Any active validator can attest at any level. The levels differ in how many validators must vote and how many of them must approve. The checks are the same at every level; a higher level puts more independent, staked parties behind the result.

## What validators check

Validators rebuild the file from its mint event and approve only if all of the following hold. These are the questions the gate cannot answer.

| Check | Requirement |
|---|---|
| Conformance | The file parses under the strict reader rules, and its metadata is valid for its type. |
| Identifier | The identifier is valid for its chain, including chain-native checksums the gate cannot evaluate. |
| Existence | The resource exists: the contract is deployed, the transaction is mined, the token is minted, the CID resolves. |
| Control | If the file's control proof is `CLAIMED`, evidence establishes the issuer's association with the resource: a native control proof in the metadata, a contract's deployer or owner, a transaction's sender, a token's current owner. |
| Identity | The name and issuer name do not impersonate another entity. |
| Safety | The resource is not known to be a phishing address, a drainer contract, or a counterfeit of another asset. |

If your file is `CLAIMED`, the control check is where a request most often fails. Make the evidence easy to find before you pay the fee.

## When a request is allowed

A request can be opened for a file only when all of these hold:

- Its status is `REGISTERED`.
- It has not expired.
- It is the issuer's current file for the resource. A superseded file cannot be verified.
- The resource's canonical slot is free, or is held by a file from the same issuer.

The last condition means a resource has at most one verified file at a time. If another issuer's file is already `VERIFIED` for the same resource, you cannot open a competing request. The route for a rightful issuer who finds the slot wrongly occupied is a content report against the occupying file (see [Dispute Resolution](../protocol/dispute-resolution.md)).

Any account may submit and pay for a request. It does not have to be the issuer.

## The flow

```mermaid
sequenceDiagram
    participant Requester
    participant Engine as VerificationEngine
    participant Registry as NotaRegistry
    participant Validators
    Requester->>Engine: requestVerification(notaId, level)
    Note right of Engine: Pulls the fee in NOTA
    Engine->>Registry: status PENDING
    Engine-->>Validators: event VerificationRequested
    loop Until quorum is reached
        Validators->>Engine: submitAttestation(notaId, approved)
    end
    alt Approved
        Engine->>Registry: setVerified(notaId, level)
        Engine->>Validators: fee split among approvers
    else Rejected
        Engine->>Registry: status REGISTERED
        Engine->>Requester: 50% of the fee refunded
    end
    Engine-->>Requester: event VerificationResolved
```

## Step 1: Check that the file can be verified

```typescript
const notaId = "0x..."; // the file's notaId, from the mint result

if (!(await ntm.registry.isVerifiable(notaId))) {
  throw new Error("This file cannot be submitted for social verification right now.");
}
```

`isVerifiable` evaluates the four conditions above.

## Step 2: Check the fee

```typescript
import { VerificationLevel } from "@notareum/sdk";
import { formatUnits } from "ethers";

const level = VerificationLevel.ENHANCED;
const fee = await ntm.verification.getVerificationFee(level);
console.log(`Fee: ${formatUnits(fee, 18)} NOTA`); // 500.0
```

## Step 3: Approve NOTA

The Verification Engine pulls the fee from the requester, so approve it first.

```typescript
import { Contract } from "ethers";

const nota = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 amount) returns (bool)"],
  signer,
);
await (await nota.approve(ntm.verification.address, fee)).wait();
```

## Step 4: Request verification

```typescript
const txHash = await ntm.verification.requestVerification(notaId, level);
await provider.waitForTransaction(txHash);
console.log("Verification requested:", txHash);
```

The file's status becomes `PENDING`, and the engine emits `VerificationRequested` with a numeric `requestId`. Only one request can be open per file. While a file is `PENDING` its issuer can neither revoke it nor supersede it.

## Step 5: Track progress

```typescript
const counts = await ntm.verification.getAttestations(notaId);
console.log(counts.requestId, counts.approvals, counts.rejections);
```

`getAttestations` reports the file's open request. Once the request resolves there is no open request and `requestId` is 0. To look at a resolved request, keep the `requestId` and call `ntm.verification.getVerificationRequest(requestId)`.

## Step 6: Confirm the result on the registry

```typescript
import { NotaStatus } from "@notareum/sdk";

const record = await ntm.registry.getNota(notaId);

if (record?.status === NotaStatus.VERIFIED) {
  console.log("Socially verified at level", VerificationLevel[record.level]);
}
```

The registry record is what every wallet and explorer reads. When the status is `VERIFIED`, the file is also the **canonical** file for its resource: `ntm.registry.canonicalOf(resourceId)` returns it.

## How a request resolves

A request resolves as soon as the number of votes reaches the quorum. It is approved if the share of approvals meets the threshold.

- **Approved.** The file becomes `VERIFIED` at the requested level and canonical for its resource. The full fee is divided equally among the validators who approved.
- **Rejected.** The file returns to `REGISTERED`. Half of the fee is refunded to the requester, and the other half goes to the fee manager. You can fix what was wrong, usually by minting a successor, and request again.
- **Slot taken meanwhile.** Two issuers can have requests open for the same resource at once. The first to be approved takes the canonical slot. The other is settled as not verified, with the rejection refund.

A request that validators never complete does not stay open forever.

> **Specified, not yet implemented.** The specification gives every request a deadline of `requestTimeout` (7 days initially). After it, attestations are refused and anyone may call `expireRequest`, which returns the file to `REGISTERED` and refunds the fee in proportion to the attestations that were not delivered. The reference contracts and the SDK do not implement request expiry yet: a request there stays open until it reaches quorum.

## Raising the level

A file's level is fixed by the request that verified it. To move from Basic to Enhanced, mint a successor and request verification of the successor at the higher level. The earlier file stays `VERIFIED` and canonical until the successor is verified, so the resource is never without a verified file during the change.

## After verification

Verification is of specific content at a point in time. A contract can be upgraded and an address can be compromised afterwards. Two things follow:

- Use `expiresAt` when you mint to bound how long a file should be relied on.
- A verified file can be challenged at any time through a content report. If the report is upheld, the file is revoked, and the validators who approved it can then be disputed.

> **Specified, not yet implemented.** Content reports (`reportNota` and its resolution functions) are part of the v1.1 specification. The reference `NotareumSlashingManager` contract and the SDK do not implement them yet.

## Next steps

- [Verification Engine protocol page](../protocol/verification-engine.md)
- [Validator Network](../protocol/validator-network.md)
- [Becoming a Validator](becoming-a-validator.md) to attest yourself
- [Fee Model](../protocol/fee-model.md)
