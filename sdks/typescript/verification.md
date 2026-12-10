# TypeScript: Verification

`VerificationClient`, reached as `ntm.verification`, wraps `NotareumVerificationEngine` under protocol v1.1 (draft). It handles **social verification**: staked validators attest to a minted file, and a quorum decides. Requests and attestations are keyed by `notaId`.

## Two stages, kept apart

| Stage | What establishes it | Result | SDK call |
|-------|---------------------|--------|----------|
| Registry verification | The Conformance Gate at mint, and a read of the record | The file is `REGISTERED`: well formed, inert, signed by its issuer, and not denylisted | `ntm.nota.verify(bytes)` or `ntm.registry.getNota(notaId)` |
| Social verification | A quorum of staked validators | The file is `VERIFIED` at a level, and canonical for its resource | `ntm.verification.requestVerification(notaId, level)` |

Registry verification is automatic and holds for every file. Social verification is optional. A registered file is not a verified one, and an application must not describe it as verified.

## Levels

```typescript
enum VerificationLevel {
  BASIC = 0,
  ENHANCED = 1,
  INSTITUTIONAL = 2,
}
```

| Level | Quorum | Approval threshold | Fee |
|-------|--------|--------------------|-----|
| `BASIC` | 3 validators | 67% | 100 NOTA |
| `ENHANCED` | 7 validators | 75% | 500 NOTA |
| `INSTITUTIONAL` | 15 validators | 75% | 2,000 NOTA |

The level changes the quorum and the fee. Validators make the same checks at every level.

## When a request can be opened

A request is accepted only when all of these hold. `ntm.registry.isVerifiable(notaId)` checks them in one call.

- The file's status is `REGISTERED`.
- The file has not expired.
- The file is its issuer's head for the resource; it has not been superseded.
- The resource's canonical slot is free, or is held by a file from the same issuer.

The last condition means a resource has at most one verified issuer at a time. An issuer who believes the canonical file is wrong challenges it with a content report instead of a competing request.

## Requesting verification

```typescript
requestVerification(notaId: string, level: VerificationLevel): Promise<string>   // transaction hash
```

Any account may submit and pay for a request; it need not be the issuer. The engine pulls the level's fee in NOTA from the caller, so approve it to the engine first. The file's status becomes `PENDING`.

```typescript
import { Contract } from "ethers";
import { NotareumNOTATokenABI, VerificationLevel } from "@notareum/sdk";

if (!(await ntm.registry.isVerifiable(notaId))) {
  throw new Error("This file cannot be submitted for verification right now.");
}

const level = VerificationLevel.ENHANCED;
const fee = await ntm.verification.getVerificationFee(level);   // 500 NOTA, in wei

const nota = new Contract("0x...", NotareumNOTATokenABI, signer);   // the NOTA token
await (await nota.approve(ntm.verification.address, fee)).wait();

const txHash = await ntm.verification.requestVerification(notaId, level);
```

The call simulates first. A file that fails a prerequisite reverts with `NotVerifiable`, and a file that already has an open request with `AlreadyPendingVerification`; both arrive as a `ContractCallError` whose `revertName` names the error.

The request ID is not returned. Read it from the file's open request:

```typescript
const { requestId, approvals, rejections, resolved } = await ntm.verification.getAttestations(notaId);
```

## Attesting as a validator

```typescript
submitAttestation(notaId: string, approved: boolean): Promise<string>   // transaction hash
```

The caller must be an active validator, which means at least 10,000 NOTA staked. Each validator votes once per request. The vote counts against the validator's daily limit.

```typescript
if (!(await ntm.staking.isValidator(await signer.getAddress()))) {
  throw new Error("This account is not an active validator.");
}

// Rebuild the file from the chain and check it before voting.
const bytes = await ntm.registry.reconstruct(notaId);
const { file, standing } = await ntm.nota.verify(bytes);

const approved = await runYourChecks(file, standing);
await ntm.verification.submitAttestation(notaId, approved);
```

The gate has already established that the content is well formed, inert, and signed. Validators answer the questions a contract cannot: whether the identifier is valid for its chain, whether the resource exists, whether the issuer controls it when `controlProof` is `"claimed"`, whether the name impersonates another entity, and whether the resource is known to be malicious. A validator who approves a file that fails these checks can be disputed and slashed. See [Verification Engine](../../protocol/verification-engine.md).

## How a request resolves

A request resolves on the attestation that brings the count to the level's quorum.

| Outcome | File status | Fee |
|---------|-------------|-----|
| Approvals reach the threshold | `VERIFIED` at the requested level. The file becomes canonical for its resource. A `VERIFIED` predecessor from the same issuer becomes `SUPERSEDED`. | The whole fee is split equally among the approving validators. |
| Approvals fall short | Back to `REGISTERED`. | 50% is refunded to the requester. The rest goes to the fee manager. |
| Another issuer took the canonical slot meanwhile | Back to `REGISTERED`. | As for a rejection. The approving validators receive nothing from that request. |

A file's level is fixed by the request that verified it. To raise the level, mint a successor and request verification of the successor at the higher level. The predecessor stays `VERIFIED` and canonical until the successor is verified.

> **Specified, not yet implemented.** The specification gives every request a deadline of `requestTimeout` (7 days; governance may set 1 to 30 days). After it, `submitAttestation` reverts and anyone may call `expireRequest(notaId)`, which returns the file to `REGISTERED` and refunds the fee in proportion to the attestations that were not delivered. The reference `NotareumVerificationEngine` has no `deadline` and no `expireRequest` yet, so the SDK has no method for it and `VerificationRequest` has no `deadline` member. Until it is implemented, a request that never reaches quorum leaves its file `PENDING`.

## Reading requests

```typescript
getAttestations(notaId: string): Promise<AttestationCounts>
getVerificationRequest(requestId: bigint | number): Promise<VerificationRequest | null>
getVerificationFee(level: VerificationLevel): Promise<bigint>
getQuorum(level: VerificationLevel): Promise<number>
```

`getAttestations` returns the counts of a file's open request. `requestId` is `0n` when the file has none, which is also the case once a request has resolved.

`getVerificationRequest` returns a request by ID, or `null` if there is no such request:

```typescript
interface VerificationRequest {
  requestId: bigint;
  notaId: string;
  level: VerificationLevel;
  requester: string;
  feeDeposited: bigint;
  approvals: bigint;
  rejections: bigint;
  resolved: boolean;
}
```

## Reading the result

The registry is the authority on a file's status. After a request resolves, read the record or verify the file:

```typescript
import { NotaStatus, VerificationLevel } from "@notareum/sdk";

const record = await ntm.registry.getNota(notaId);
if (record?.status === NotaStatus.VERIFIED) {
  console.log("Socially verified at", VerificationLevel[record.level]);
}

const { standing } = await ntm.nota.verify(bytes);
console.log(standing.state, standing.level, standing.canonical);
```

A file can carry a `STAT` annex that caches the result for offline display. An annex is a snapshot, not a proof; see [.nota Files](nota-files.md#annexes).

## Disputes and content reports

The SDK has no client for `NotareumSlashingManager`. Its ABI is exported as `NotareumSlashingManagerABI`, so a dispute against a validator can be filed with an ethers `Contract`: `reportValidator(validator, notaId, evidence)`, with a NOTA bond approved to the slashing manager.

> **Specified, not yet implemented.** Content reports (`reportNota`, `respondToReport`, `resolveReport`, `dismissReport`), the process by which a minted file is challenged and revoked, are in the specification but not in the reference `NotareumSlashingManager`, and the SDK has no methods for them.

See [Dispute Resolution](../../protocol/dispute-resolution.md).

## Using the client on its own

```typescript
import { VerificationClient } from "@notareum/sdk";

const verification = new VerificationClient("0x...", provider, signer);
```

## Related pages

- [Registry](registry.md)
- [Staking](staking.md)
- [.nota Files](nota-files.md)
- [API Reference](api-reference.md)
- [Verification Engine](../../protocol/verification-engine.md)
- [Fee Model](../../protocol/fee-model.md)
- [Requesting Verification](../../guides/requesting-verification.md)
