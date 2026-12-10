# Resource Registry

The Notareum Resource Registry is the on-chain record of every `.nota` file and of the resources those files describe. It is implemented by the `NotareumNotaRegistry` contract. This page describes the registry as of protocol v1.1 (draft): the two identifiers, the record structure, the status lifecycle, how a file is replaced, which file speaks for a resource, and how aliases work.

## What the registry answers

In v1.0 the registry was keyed by resource and filled by an optional `register()` call. In v1.1 [minting](minting-and-conformance-gate.md) is the only way to create a file, so the registry holds one record per file. It answers three questions:

* **Is this file real?** A record exists for its `notaId`.
* **Which file speaks for this resource?** Several issuers may mint files about the same contract or address. The registry designates at most one as **canonical**: the one that has been [socially verified](verification-engine.md).
* **What is the current version?** Content is immutable once minted, so an issuer who needs to change a name or description mints a successor. The registry tracks the chain of versions.

Keying by file also removes the v1.0 squatting problem, where the first account to register a resource owned its record permanently. In v1.1 a competing claim blocks no one. It is simply another unverified file.

A record in the registry means a file was minted. It does not mean the file's content is true. A registered file is not a verified one.

## Identifiers

| Identifier | Identifies | Computation |
|---|---|---|
| `notaId` | One minted file | EIP-712 digest of the [content layer](nota-file-format.md#content-hash-and-notaid) under the registry's domain |
| `resourceId` | One blockchain resource | `keccak256(abi.encodePacked(uint8(resourceType), uint256(chainId), bytes(identifier)))` |

```mermaid
flowchart LR
    A[uint8 resourceType] --> D[abi.encodePacked]
    B[uint256 chainId] --> D
    C[bytes identifier, UTF-8] --> D
    D --> E[keccak256]
    E --> F[bytes32 resourceId]
```

`resourceId` is unchanged from v1.0. `resourceType` is the `uint8` type ID, `chainId` is `chain.chainId`, and `identifier` is the UTF-8 bytes of `resource.identifier`. Because v1.1 fixes one valid spelling per identifier, a resource has exactly one `resourceId`. The same identifier on a different chain is a different resource.

```typescript
import { keccak256, solidityPacked, toUtf8Bytes } from "ethers";

function computeResourceId(resourceType: number, chainId: bigint, identifier: string): string {
  return keccak256(
    solidityPacked(["uint8", "uint256", "bytes"], [resourceType, chainId, toUtf8Bytes(identifier)])
  );
}
```

## Resource types

The six well-known types and the governance-managed type registry are unchanged from v1.0:

| Constant | ID | `.nota` type name | Description |
|---|---|---|---|
| `TYPE_ADDRESS` | 0 | `address` | Wallet addresses |
| `TYPE_TRANSACTION` | 1 | `transaction` | Transaction hashes and payment requests |
| `TYPE_CONTRACT` | 2 | `contract` | Smart contract addresses |
| `TYPE_IPFS` | 3 | `ipfs` | IPFS content identifiers |
| `TYPE_NFT` | 4 | `nft` | Non-fungible tokens |
| `TYPE_METADATA` | 5 | `metadata` | Arbitrary structured data and credentials |

```solidity
mapping(uint8 => bool) public validResourceTypes;
mapping(uint8 => string) public resourceTypeNames;
mapping(bytes32 => uint8) public resourceTypeIdByName; // keccak256(name) => typeId + 1; 0 if unknown

function addResourceType(uint8 typeId, string calldata name) external restricted;
function removeResourceType(uint8 typeId) external restricted;
```

The content layer names its type as a string. `resourceTypeIdByName` is new in v1.1 and lets the gate resolve that name on-chain. Because it stores `typeId + 1`, type ID 255 cannot be used: valid type IDs are 0 through 254. Type names are lowercase and match `[a-z0-9-]{1,32}`. Adding and removing types is restricted to `ROLE_PROTOCOL_ADMIN`.

## Status

```solidity
enum NotaStatus { REGISTERED, PENDING, VERIFIED, DISPUTED, REVOKED, SUPERSEDED }
```

| Name | Value | Meaning |
|---|---|---|
| `REGISTERED` | 0 | Minted. Passed the Conformance Gate. Not socially verified. |
| `PENDING` | 1 | A social verification request is open. |
| `VERIFIED` | 2 | Socially verified: validator consensus reached. |
| `DISPUTED` | 3 | A content report is open against the file. |
| `REVOKED` | 4 | Revoked by the issuer or by an upheld report. Terminal. |
| `SUPERSEDED` | 5 | Replaced by a successor from the same issuer. Terminal. |

`REGISTERED` replaces v1.0's `UNVERIFIED` and keeps its value. `SUPERSEDED` is appended so existing values do not move. There is no status for an unminted file, because an unminted file is not a `.nota` file.

Verification levels are unchanged: `BASIC` (0), `ENHANCED` (1), `INSTITUTIONAL` (2). See [Verification Engine](verification-engine.md).

## Records

```solidity
struct NotaRecord {
  bytes32 resourceId;
  address issuer;
  bytes32 metadataHash;
  bytes32 supersedes;
  bytes32 supersededBy;
  NotaStatus status;
  VerificationLevel level;
  ControlProof controlProof;
  uint16 ruleset;
  uint64 mintedAt;
  uint64 expiresAt;
  uint64 updatedAt;
}

struct ResourceInfo {
  uint8 resourceType;
  uint256 chainId;
  bytes identifier;
  bytes32 canonical; // notaId of the VERIFIED file for this resource, or zero
}
```

A `NotaRecord` is written by `mint`. A `ResourceInfo` is written the first time any file is minted for a resource. The record does not store names or descriptions: `notaId` commits to them, and the `NotaMinted` event carries them.

`issuer` is fixed at mint and cannot be transferred. `controlProof` is `SELF` when the gate established that the issuer controls the resource and `CLAIMED` otherwise; see [control proof](minting-and-conformance-gate.md#control-proof).

## Minting

`mint(nota, metadata, signature)` is described in [Minting and the Conformance Gate](minting-and-conformance-gate.md). It replaces v1.0's `register()`, `updateResource()`, and `proofHash`, all of which are removed. A new record has status `REGISTERED` and level `BASIC`.

## Head and canonical pointers

```solidity
function headOf(bytes32 resourceId, address issuer) external view returns (bytes32 notaId);
function canonicalOf(bytes32 resourceId) external view returns (bytes32 notaId);
```

* **Head.** An issuer has at most one open file per resource, and `headOf` returns it. A file is *open* while its status is `REGISTERED`, `PENDING`, `VERIFIED`, or `DISPUTED`, whether or not it has expired. A file is *live* when it is open and has not expired.
* **Canonical.** A resource has one canonical slot, held by at most one file. `canonicalOf` returns the holder while it is `VERIFIED` and unexpired, and zero otherwise.

## Succession

Minted content cannot be edited. To change anything, the issuer mints a successor whose `supersedes` names the current head (gate rule G11):

* If the issuer has a head for the resource, `supersedes` must equal it, and the head's status must be `REGISTERED` or `VERIFIED`. A file that is `PENDING` or `DISPUTED` cannot be superseded until that process ends.
* If the issuer has no head, `supersedes` must be zero.

On a successful mint the successor becomes the head and the predecessor's `supersededBy` is set. What happens to the predecessor's status depends on what it was:

| Predecessor status | Effect |
|---|---|
| `REGISTERED` | Becomes `SUPERSEDED` immediately. |
| `VERIFIED` | Stays `VERIFIED` and canonical until the successor is itself verified. At that moment the predecessor becomes `SUPERSEDED` and the canonical pointer moves. |

Verification attaches to specific content, so a successor starts at `REGISTERED` and is verified on its own. The second row means an issuer does not lose a verified standing by correcting a description: the resource keeps a canonical file throughout.

A reader that opens a `VERIFIED` file with a non-zero `supersededBy` should tell the user that a newer version exists and is awaiting verification.

## The canonical slot

Each resource has one canonical slot. These rules settle the cases in which two files could contend for it.

* **Taking the slot.** A file takes the slot when `setVerified` moves it from `PENDING` to `VERIFIED`. If the slot is held by an unexpired file of another issuer, `setVerified` reverts with `CanonicalSlotTaken`.
* **Concurrent requests.** While the slot is free, requests from different issuers for the same resource may be open at the same time. The first to be approved takes the slot. The Verification Engine settles the other as not verified.
* **Holder under report.** While the holder is `DISPUTED`, `canonicalOf` returns zero and the slot stays reserved: no other issuer can open a request until the report ends. If the report is rejected or dismissed, the holder is `VERIFIED` and canonical again. If it is upheld, the slot is released.
* **Expired holder.** An expired holder no longer reserves the slot. `canonicalOf` returns zero, and another issuer's file may take the slot. The displaced file keeps the status `VERIFIED`, because no status describes it. "At most one `VERIFIED` file per resource" therefore holds for unexpired files only, and readers warn on any expired file.
* **Successor verified during a report.** If an issuer's successor is verified while their earlier file is `DISPUTED`, the slot moves to the successor at once. If the report is then rejected or dismissed, the earlier file becomes `SUPERSEDED`, not `VERIFIED`.
* **Revoking a successor.** If an issuer revokes their head while their earlier `VERIFIED` file still holds the slot, the earlier file becomes the head again and its `supersededBy` is cleared.

## Aliases

An alias is a name such as `alice.nota`, bound to a pair `(resourceId, issuer)`.

```solidity
function resolveAlias(string calldata alias_) external view returns (bytes32 notaId);
function aliasInfo(string calldata alias_) external view returns (bytes32 resourceId, address owner);
```

* An alias is registered by minting a file whose `resource.alias` is non-empty. If the alias is unbound, `aliasFee` NOTA is collected from the account that submits the mint, and the alias is bound to the file's resource and issuer.
* If the alias is already bound to the same resource and issuer, the mint succeeds and no fee is charged. Successors therefore keep their alias.
* If the alias is bound to anything else, the mint reverts with `ConformanceFailed(13)`.
* An alias matches `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota` (gate rule G5). v1.0 recommended the suffix; v1.1 enforces it, and restricts the label to lowercase ASCII so that two aliases cannot look alike.
* A `(resourceId, issuer)` pair has at most one alias. Aliases are permanent and not transferable.
* `resolveAlias` returns the alias holder's head file for the resource.

The separate `registerAlias()` call of v1.0 is removed. An issuer adds an alias to an existing file by minting a successor that carries it.

An alias is not an identity. Readers show the status of the file an alias resolves to and never treat resolution as verification.

```typescript
const notaId = await ntm.registry.resolveAlias("alice.nota");
const record = await ntm.registry.getNota(notaId);
console.log(record?.issuer, record?.status, record?.controlProof);
```

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> REGISTERED: mint passes the gate
    REGISTERED --> PENDING: requestVerification
    PENDING --> VERIFIED: quorum approves
    PENDING --> REGISTERED: quorum rejects, or the request expires
    REGISTERED --> DISPUTED: content report opened
    VERIFIED --> DISPUTED: content report opened
    DISPUTED --> REGISTERED: report rejected or dismissed
    DISPUTED --> VERIFIED: report rejected or dismissed
    DISPUTED --> REVOKED: report upheld
    REGISTERED --> SUPERSEDED: successor minted
    VERIFIED --> SUPERSEDED: successor verified
    REGISTERED --> REVOKED: issuer revokes
    VERIFIED --> REVOKED: issuer revokes
```

A rejected or dismissed report restores exactly the status the file was disputed from.

Status changes other than mint, succession, and issuer revocation are made through `setStatus(notaId, status)`, restricted to `ROLE_OPERATOR` (held by `NotareumVerificationEngine` and `NotareumSlashingManager`). The one exception is the transition from `PENDING` to `VERIFIED`, which carries a level: it is made through `setVerified(notaId, level)`, which records the level and sets the canonical pointer.

> **Specified, not yet implemented.** Two transitions in the diagram depend on functions the reference contracts do not have yet. Request expiry (`expireRequest` on the Verification Engine) and content reports (`reportNota` on the Slashing Manager) are in the specification. The registry itself already accepts the transitions they would make.

## Revocation and expiry

```solidity
function revoke(bytes32 notaId) external; // issuer only
function isLive(bytes32 notaId) external view returns (bool);
```

The issuer may revoke a file whose status is `REGISTERED` or `VERIFIED`. A file that is `PENDING` or `DISPUTED` cannot be revoked until that process ends. Revoking a canonical file clears the canonical pointer. A revoked record stays in the registry permanently.

Expiry is not a status. A file whose `expiresAt` is non-zero and has passed is treated as not live: `isLive` returns `false`, it cannot be submitted for verification, and it cannot be canonical. It remains the issuer's head, so a successor must still name it in `supersedes`. Readers warn on an expired file.

## Views

```solidity
function getNota(bytes32 notaId) external view returns (NotaRecord memory);
function getResource(bytes32 resourceId) external view returns (ResourceInfo memory);
function computeResourceId(uint8 resourceType, uint256 chainId, bytes calldata identifier)
  external pure returns (bytes32);
function hashNota(Nota calldata nota) external view returns (bytes32 notaId);
```

`getResource` gives other contracts on-chain access to an identifier. A contract that pays `alice.nota` resolves the alias to a file, reads the file's `resourceId`, and reads the identifier from `ResourceInfo`. Such a contract must check the file's status itself.

## Restricted functions

| Function | Role |
|---|---|
| `setStatus(bytes32, NotaStatus)` | `ROLE_OPERATOR` |
| `setVerified(bytes32, VerificationLevel)` | `ROLE_OPERATOR` |
| `setConformanceGate(address)` | `ROLE_GATE_ADMIN`, with a 7-day execution delay |
| `setMintFee(uint256)`, `setAliasFee(uint256)`, `setFeeCollector(address)` | `ROLE_PROTOCOL_ADMIN` |
| `setMaxMetadataBytes(uint32)` | `ROLE_PROTOCOL_ADMIN` |
| `addResourceType`, `removeResourceType` | `ROLE_PROTOCOL_ADMIN` |
| `denyResource`, `denyIssuer` (add only) | `ROLE_SLASHING_ARBITRATOR` |
| `setDenied`, `setIssuerDenied` (add and remove) | `ROLE_PROTOCOL_ADMIN` |
| `pause`, `unpause` | `ROLE_PAUSER` |

> **Specified, not yet implemented.** In the reference contracts `setConformanceGate` is restricted to `ROLE_PROTOCOL_ADMIN`. The dedicated `ROLE_GATE_ADMIN` and its delay are specified in [Governance](governance.md#replacing-the-conformance-gate).

## Security considerations

**Competing claims.** Anyone can mint a file about any resource. The existence of a file therefore says nothing about who controls the resource. Three signals do: the control proof is `SELF`, the file is `VERIFIED`, or the file is canonical for its resource. A reader never presents a `REGISTERED`, `CLAIMED` file as speaking for the resource.

**Displacing a wrong canonical file.** `requestVerification` is refused for a resource whose canonical slot is held by a different issuer. A rightful issuer who finds the slot occupied files a [content report](dispute-resolution.md#content-reports) against the occupying file. If the report is upheld, the file is revoked, the slot is cleared, and the validators who approved it are open to dispute.

**Alias squatting.** Aliases are first come, first served. The lowercase-ASCII rule removes look-alike aliases but not opportunistic ones.

**Issuer key loss.** `issuer` cannot be transferred. An issuer who loses their key can no longer supersede or revoke their files. Organizations should mint from a contract account on the registry chain so that signing authority can be rotated behind a stable address.

**Registry growth.** Every file is a record. Record size is fixed and small, and content lives in logs, but the registry grows without bound. Gas cost and `mintFee` are the only controls on growth in v1.1.

## Related pages

* [Minting and the Conformance Gate](minting-and-conformance-gate.md)
* [.nota File Format](nota-file-format.md)
* [Verification Engine](verification-engine.md)
* [NotaRegistry contract](../smart-contracts/nota-registry.md)
* [Registering a Resource guide](../guides/registering-a-resource.md)
