# NotaRegistry

`NotareumNotaRegistry` is the on-chain record of every `.nota` file and of the resources those files describe. A file is created by calling `mint`, which passes its content through the [Conformance Gate](conformance-gate.md) and writes one record, keyed by `notaId`. The registry also tracks which file is an issuer's current one for a resource, which file is canonical for a resource, the alias bound to each claim, and a denylist.

This page describes the contract as specified in protocol v1.1. The protocol-level explanation is in [Resource Registry](../protocol/resource-registry.md).

> **Changed from v1.0.** The v1.0 registry was keyed by resource and filled by an optional `register()` call. In v1.1 minting is registration. `register()`, `updateResource()`, `registerAlias()`, and `proofHash` are removed, and `UNVERIFIED` is renamed `REGISTERED`.

## What the registry answers

- **Is this file real?** A record exists for its `notaId`.
- **Which file speaks for this resource?** At most one file per resource is canonical: the one that has been socially verified.
- **What is the current version?** Content is immutable once minted. To change anything, the issuer mints a successor, and the registry tracks the chain.

A record existing means the file was minted. It does not mean the file is verified. `REGISTERED` and `VERIFIED` are different statuses, and a contract that reads the registry must check which one it has.

## Types

The content layer, the enums, and the record structs live in `NotareumNotaTypes.sol` and are shared with the gate and the verification engine.

```solidity
struct Chain    { string name; uint256 chainId; string network; }
struct Resource { string identifier; string name; string alias_; string description; }
struct Issuer   { address account; string name; string entityType; }

struct Nota {
    string   version;
    string   type_;
    Chain    chain;
    Resource resource;
    Issuer   issuer;
    bytes32  metadataHash;
    bytes32  supersedes;
    uint64   issuedAt;
    uint64   expiresAt;
}

enum ControlProof { CLAIMED, SELF }
enum NotaStatus { REGISTERED, PENDING, VERIFIED, DISPUTED, REVOKED, SUPERSEDED }
enum VerificationLevel { BASIC, ENHANCED, INSTITUTIONAL }
```

`type_` and `alias_` carry a trailing underscore because `type` and `alias` are reserved words in Solidity. The EIP-712 type string uses the JSON member names `type` and `alias`.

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

A `NotaRecord` is written by `mint`. A `ResourceInfo` is written the first time any file is minted for a resource. The record does not store names or descriptions: `notaId` commits to them, and the `NotaMinted` event carries them. `issuer` is fixed at mint and cannot be transferred.

## Identifiers

| Identifier | Identifies | Computation |
|---|---|---|
| `notaId` | One minted file | `keccak256(0x1901, domainSeparator, hashStruct(Nota))`, the EIP-712 digest of the content |
| `resourceId` | One blockchain resource | `keccak256(abi.encodePacked(uint8(resourceType), uint256(chainId), bytes(identifier)))` |

The EIP-712 domain is name `Notareum`, version `1.1`, the chain ID of the registry's chain, and the registry's own address. Because the domain names the deployment, a signed mint request cannot be replayed against another registry or another chain.

```solidity
function hashNota(Nota calldata nota_) external view returns (bytes32 notaId);
function hashNotaStruct(Nota calldata nota_) external pure returns (bytes32);
function NOTA_TYPEHASH() external pure returns (bytes32);
function domainSeparator() external view returns (bytes32);
function computeResourceId(uint8 resourceType, uint256 chainId, bytes calldata identifier)
    external pure returns (bytes32 resourceId);
```

`hashNota` returns the `notaId` of a content layer under this registry's domain. `hashNotaStruct` is the EIP-712 `hashStruct` alone, independent of any domain.

## Minting

```solidity
function mint(Nota calldata nota_, bytes calldata metadata, bytes calldata signature)
    external
    whenNotPaused
    returns (bytes32 notaId);
```

`mint` is callable by any account. The record's owner is `nota_.issuer.account`, established by the signature, never `msg.sender`. That is what allows a relayer to submit and pay for a mint on the issuer's behalf.

In one transaction, `mint`:

1. Reverts with `ConformanceGateNotSet` if no gate is installed.
2. Calls `check(nota_, metadata, signature)` on the gate. If any rule fails, the gate reverts with `ConformanceFailed(rule)` and no file exists.
3. Recomputes `notaId` and `resourceId` itself and reverts with `ConformanceGateMismatch` if the gate returned different values.
4. Enforces the rules that protect its own state, G10 through G13, whatever gate is installed. A failure reverts with `ConformanceFailed(rule)`.
5. Writes the `ResourceInfo` if this is the first file for the resource, and the `NotaRecord` with status `REGISTERED`, level `BASIC`, the gate's `controlProof`, and the current `ruleset`.
6. Makes the new file the issuer's head for the resource and links the predecessor to it. See [Succession](#succession).
7. Binds the alias, if the content carries one that is not bound yet.
8. Emits `NotaMinted` with the content, metadata, and signature.
9. Collects `mintFee`, plus `aliasFee` when step 7 bound a new alias, from `msg.sender`.

Steps 3 and 4 mean a faulty replacement gate could admit bad content but could not corrupt registry state.

### State rules

```solidity
function mintStateRule(
    bytes32 notaId,
    bytes32 resourceId,
    address issuer,
    bytes32 supersedes,
    string calldata alias_
) external view returns (uint8 rule);
```

Returns 0 if rules G10 through G13 all pass, otherwise the number of the first that fails. The gate calls this view during `check`, and `mint` evaluates the same rules again internally.

| Rule | Returns | Fails when |
|---|---|---|
| G10 Uniqueness | 10 | A record already exists for `notaId`. |
| G11 Succession | 11 | `supersedes` is not the issuer's head for the resource (zero when there is none), or the head is `PENDING` or `DISPUTED`. |
| G12 Denylist | 12 | The resource or the issuer account is on the denylist. |
| G13 Alias availability | 13 | The alias is bound to a different `(resourceId, issuer)` pair, or it is unbound but this pair already has another alias. |

### Fees

| Fee | Charged | Value |
|---|---|---|
| `mintFee` | On every mint | 0 at deployment. `setMintFee` reverts above `MAX_MINT_FEE`, 10 NOTA. |
| `aliasFee` | When a mint binds a new alias | Set at initialization and by `setAliasFee`. No cap. |

Both are paid in NOTA by `msg.sender` in one `transferFrom` to `feeCollector`, so the submitter must have approved the registry for the total. A mint that owes nothing makes no transfer. A submitter who cannot pay makes the token transfer revert, and with it the mint.

> **Specified, not yet implemented.** The specification says the fee collector should be `NotareumFeeManager` and that mint fees are accounted there as `FeeType.MINT`. The registry sends fees with a plain token transfer, `FeeType` has no `MINT` member, and the fee manager does not add tokens received this way to the balance it distributes. See [FeeManager](fee-manager.md).

## Status

| Name | Value | Meaning |
|---|---|---|
| `REGISTERED` | 0 | Minted. Passed the Conformance Gate. Not socially verified. |
| `PENDING` | 1 | A social verification request is open. |
| `VERIFIED` | 2 | Socially verified: validator consensus reached. |
| `DISPUTED` | 3 | A content report is open against the file. |
| `REVOKED` | 4 | Revoked by the issuer or by an upheld report. Terminal. |
| `SUPERSEDED` | 5 | Replaced by a successor from the same issuer. Terminal. |

There is no status for an unminted file, because an unminted file is not a `.nota` file.

```mermaid
stateDiagram-v2
    [*] --> REGISTERED: mint passes the gate
    REGISTERED --> PENDING: requestVerification
    PENDING --> VERIFIED: quorum approves
    PENDING --> REGISTERED: quorum rejects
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

### `setStatus`

```solidity
function setStatus(bytes32 notaId, NotaStatus status) external restricted whenNotPaused;
```

Restricted to `ROLE_OPERATOR`. Permitted transitions:

| From | To | When |
|---|---|---|
| `REGISTERED` | `PENDING` | A verification request is opened. Reverts with `NotVerifiable` unless the file is [verifiable](#revocation-and-expiry). |
| `PENDING` | `REGISTERED` | The quorum rejected the request. |
| `REGISTERED`, `VERIFIED` | `DISPUTED` | A content report is opened. The registry remembers the status the file was disputed from. |
| `DISPUTED` | `REGISTERED` or `VERIFIED` | The report was rejected or dismissed. The target must be the status the file was disputed from, with the one exception under [The canonical slot](#the-canonical-slot). |
| `DISPUTED` | `REVOKED` | The report was upheld. |

Anything else reverts with `InvalidStatusTransition`. Succession and issuer revocation are made by `mint` and `revoke`, not by this function.

> **Specified, not yet implemented.** The transitions into and out of `DISPUTED` exist in the registry, but content reports are not implemented in `NotareumSlashingManager`, so no contract makes them yet. See [SlashingManager](slashing-manager.md).

### `setVerified`

```solidity
function setVerified(bytes32 notaId, VerificationLevel level) external restricted whenNotPaused;
```

Restricted to `ROLE_OPERATOR`. Moves a `PENDING` file to `VERIFIED`, records the level, and makes the file canonical for its resource. It is separate from `setStatus` because that function cannot carry a level, and `setStatus` refuses this transition.

- If the canonical slot is held by an unexpired file of another issuer, it reverts with `CanonicalSlotTaken`.
- If the slot is held by the same issuer's earlier `VERIFIED` file, that file becomes `SUPERSEDED`.
- It emits `StatusChanged` and `CanonicalChanged`.

## Head and canonical pointers

```solidity
function headOf(bytes32 resourceId, address issuer) external view returns (bytes32 notaId);
function canonicalOf(bytes32 resourceId) public view returns (bytes32 notaId);
```

- **Head.** An issuer has at most one open file per resource, and `headOf` returns it, or zero. A file is open while its status is `REGISTERED`, `PENDING`, `VERIFIED`, or `DISPUTED`, whether or not it has expired.
- **Canonical.** A resource has one canonical slot. `canonicalOf` returns its holder while that file is `VERIFIED` and unexpired, and zero otherwise.

## Succession

To change anything in a minted file, the issuer mints a successor whose `supersedes` names their current head (rule G11):

- If the issuer has a head for the resource, `supersedes` must equal it, and the head must be `REGISTERED` or `VERIFIED`. A file that is `PENDING` or `DISPUTED` cannot be superseded until that process ends.
- If the issuer has no head, `supersedes` must be zero.

The successor becomes the head and the predecessor's `supersededBy` is set. What happens to the predecessor's status depends on what it was:

| Predecessor status | Effect |
|---|---|
| `REGISTERED` | Becomes `SUPERSEDED` immediately. |
| `VERIFIED` | Stays `VERIFIED` and canonical until the successor is itself verified. Then it becomes `SUPERSEDED` and the canonical pointer moves. |

Verification attaches to specific content, so a successor starts at `REGISTERED` and is verified on its own. An issuer does not lose a verified standing by correcting a description.

## The canonical slot

- **Taking the slot.** A file takes the slot when `setVerified` moves it to `VERIFIED`.
- **Concurrent requests.** While the slot is free, requests from different issuers may be open at once. The first to be approved takes the slot. The verification engine settles the other as not verified.
- **Holder under report.** While the holder is `DISPUTED`, `canonicalOf` returns zero and the slot stays reserved. If the report is rejected or dismissed, the holder is canonical again. If it is upheld, the slot is released.
- **Expired holder.** An expired holder no longer reserves the slot, and another issuer's file may take it. The displaced file keeps the status `VERIFIED`, so "at most one `VERIFIED` file per resource" holds for unexpired files only.
- **Successor verified during a report.** If an issuer's successor is verified while their earlier file is `DISPUTED`, the slot moves to the successor at once. If the report is then rejected or dismissed, the earlier file becomes `SUPERSEDED`, not `VERIFIED`.
- **Revoking a successor.** If an issuer revokes their head while their earlier `VERIFIED` file still holds the slot, the earlier file becomes the head again and its `supersededBy` is cleared.

## Aliases

An alias is a name such as `alice.nota`, bound to a `(resourceId, issuer)` pair.

```solidity
function resolveAlias(string calldata alias_) external view returns (bytes32 notaId);
function aliasInfo(string calldata alias_) external view returns (bytes32 resourceId, address owner);
```

- An alias is registered by minting a file whose `resource.alias` is non-empty. If the alias is unbound, `aliasFee` is collected and the alias is bound to the file's resource and issuer.
- If the alias is already bound to the same pair, the mint succeeds and no fee is charged. Successors keep their alias.
- If it is bound to anything else, the mint reverts with `ConformanceFailed(13)`.
- An alias must match `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota` (gate rule G5).
- A pair has at most one alias. Aliases are permanent and not transferable.
- `resolveAlias` returns the head of the pair the alias is bound to, or zero. `aliasInfo` returns the pair itself; `owner` is zero if the alias is unbound.

To add an alias to an existing file, the issuer mints a successor that carries it. Resolving an alias is not verification: check the status of the file it resolves to.

## Revocation and expiry

```solidity
function revoke(bytes32 notaId) external whenNotPaused;
function isLive(bytes32 notaId) external view returns (bool);
function isVerifiable(bytes32 notaId) external view returns (bool);
function canonicalHeldByOther(bytes32 notaId) external view returns (bool);
```

`revoke` is callable only by the file's issuer (`NotIssuer` otherwise) and only while the file is `REGISTERED` or `VERIFIED` (`InvalidStatusTransition` otherwise). Revoking a canonical file clears the canonical pointer. A revoked record stays in the registry permanently.

Expiry is not a status. A file whose `expiresAt` is non-zero and has passed is not live, cannot be submitted for verification, and cannot be canonical. It remains the issuer's head, so a successor must still name it in `supersedes`.

| View | True when |
|---|---|
| `isLive` | The file exists, has not expired, and is not `REVOKED` or `SUPERSEDED`. |
| `isVerifiable` | The file is `REGISTERED`, not expired, its issuer's head, and no other issuer's unexpired file holds the canonical slot. |
| `canonicalHeldByOther` | An unexpired file of another issuer holds the canonical slot of this file's resource. |

## Reading records

```solidity
function getNota(bytes32 notaId) external view returns (NotaRecord memory);
function getResource(bytes32 resourceId) external view returns (ResourceInfo memory);
```

`getNota` returns a record with every field zero if `notaId` was never minted. It does not revert. A caller confirms that a file exists by checking that `mintedAt` is non-zero. `getResource` returns the stored type, chain ID, and identifier, with `canonical` set to the value of `canonicalOf(resourceId)`.

`getResource` gives other contracts on-chain access to an identifier. A contract that pays `alice.nota` resolves the alias to a file, reads the file's `resourceId`, and reads the identifier from `ResourceInfo`. Such a contract must check the file's status itself.

## Resource types

```solidity
uint8 public constant TYPE_ADDRESS     = 0;
uint8 public constant TYPE_TRANSACTION = 1;
uint8 public constant TYPE_CONTRACT    = 2;
uint8 public constant TYPE_IPFS        = 3;
uint8 public constant TYPE_NFT         = 4;
uint8 public constant TYPE_METADATA    = 5;

mapping(uint8 => bool) public validResourceTypes;
mapping(uint8 => string) public resourceTypeNames;
mapping(bytes32 => uint8) public resourceTypeIdByName; // keccak256(name) => typeId + 1; 0 if unknown
uint8 public resourceTypeCount;

function addResourceType(uint8 typeId, string calldata name) external restricted;
function removeResourceType(uint8 typeId) external restricted;
```

The content layer names its type as a string: `address`, `transaction`, `contract`, `ipfs`, `nft`, or `metadata`. `resourceTypeIdByName` lets the gate resolve that name on-chain. Because it stores `typeId + 1`, type ID 255 cannot be used. A type name must match `[a-z0-9-]{1,32}`. Removing a type does not affect existing records.

## Denylist

```solidity
mapping(bytes32 => bool) public isDenied;       // by resourceId
mapping(address => bool) public isIssuerDenied; // by issuer account

function denyResource(bytes32 resourceId) external restricted;            // add only
function denyIssuer(address issuer) external restricted;                  // add only
function setDenied(bytes32 resourceId, bool denied) external restricted;  // add or remove
function setIssuerDenied(address issuer, bool denied) external restricted;
```

`denyResource` and `denyIssuer` are for `ROLE_SLASHING_ARBITRATOR`, as the outcome of an upheld content report. `setDenied` and `setIssuerDenied` are for `ROLE_PROTOCOL_ADMIN`. They are separate functions because the access manager assigns one role per function. The denylist blocks future mints (rule G12). It does not alter existing records.

## Configuration

```solidity
function setConformanceGate(address gate) external restricted;
function setMintFee(uint256 newFee) external restricted;
function setAliasFee(uint256 newFee) external restricted;
function setFeeCollector(address newCollector) external restricted;
function setMaxMetadataBytes(uint32 newMax) external restricted;
function pause() external restricted;
function unpause() external restricted;
```

`setConformanceGate` requires a contract address whose `RULESET()` is non-zero, stores that ruleset, and emits `ConformanceGateUpdated`. A new ruleset applies to later mints and never alters an existing record. `setMaxMetadataBytes` cannot exceed `FORMAT_MAX_METADATA_BYTES`, 32,768.

Configuration functions are not blocked by a pause. `mint`, `revoke`, `setStatus`, and `setVerified` are.

## Access control

| Function | Role |
|---|---|
| `setStatus`, `setVerified` | `ROLE_OPERATOR` |
| `setConformanceGate` | `ROLE_GATE_ADMIN`, with a 7-day execution delay |
| `setMintFee`, `setAliasFee`, `setFeeCollector`, `setMaxMetadataBytes` | `ROLE_PROTOCOL_ADMIN` |
| `addResourceType`, `removeResourceType` | `ROLE_PROTOCOL_ADMIN` |
| `denyResource`, `denyIssuer` | `ROLE_SLASHING_ARBITRATOR` |
| `setDenied`, `setIssuerDenied` | `ROLE_PROTOCOL_ADMIN` |
| `pause`, `unpause` | `ROLE_PAUSER` |
| `upgradeToAndCall` | `ROLE_UPGRADER`, with an execution delay of at least 7 days |

`mint` and `revoke` are open to any account. `mint` is authorized by the issuer's signature and `revoke` by being the issuer.

> **Specified, not yet implemented.** `ROLE_GATE_ADMIN` does not exist in `NotareumAccessManager`. The code assigns `setConformanceGate` to `ROLE_PROTOCOL_ADMIN`, and no execution delay is configured. See [AccessManager](access-manager.md).

## Events

```solidity
event NotaMinted(
    bytes32 indexed notaId,
    bytes32 indexed resourceId,
    address indexed issuer,
    uint16 ruleset,
    ControlProof controlProof,
    Nota nota,
    bytes metadata,
    bytes signature
);
event StatusChanged(bytes32 indexed notaId, NotaStatus oldStatus, NotaStatus newStatus);
event NotaRevoked(bytes32 indexed notaId, address indexed issuer);
event CanonicalChanged(bytes32 indexed resourceId, bytes32 indexed notaId);
event AliasRegistered(bytes32 indexed resourceId, address indexed owner, string alias_);
event MintFeesCollected(bytes32 indexed notaId, address indexed payer, uint256 mintFee, uint256 aliasFee);
event ConformanceGateUpdated(address indexed gate, uint16 ruleset);
event MintFeeUpdated(uint256 newFee);
event AliasFeeUpdated(uint256 newFee);
event FeeCollectorUpdated(address newCollector);
event MaxMetadataBytesUpdated(uint32 newMax);
event ResourceDenylistUpdated(bytes32 indexed resourceId, bool denied, address indexed by);
event IssuerDenylistUpdated(address indexed issuer, bool denied, address indexed by);
event ResourceTypeAdded(uint8 indexed typeId, string name);
event ResourceTypeRemoved(uint8 indexed typeId);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

`NotaMinted` carries everything in revision 0 of the container. Given a `notaId`, anyone can fetch the log and rebuild the file byte for byte. In `CanonicalChanged`, `notaId` is zero when the slot is cleared. `NotaRevoked` is emitted for issuer revocations and for revocations made through `setStatus`.

## Errors

| Error | Raised when |
|---|---|
| `ConformanceFailed(uint8 rule)` | A gate rule failed. `rule` is 1 (G1) through 13 (G13). |
| `ConformanceGateNotSet()` | `mint` was called before a gate was installed. |
| `ConformanceGateMismatch()` | The gate returned a `notaId` or `resourceId` that differs from the registry's own derivation. |
| `InvalidConformanceGate(address gate)` | `setConformanceGate` was given an address without code or a gate whose `RULESET()` is zero. |
| `NotaNotFound(bytes32 notaId)` | No record exists for `notaId`. |
| `NotIssuer(bytes32 notaId, address caller)` | `revoke` was called by an account other than the issuer. |
| `InvalidStatusTransition(bytes32 notaId, NotaStatus from, NotaStatus to)` | The requested status change is not permitted. |
| `NotVerifiable(bytes32 notaId)` | A verification request was opened for a file that is not verifiable. |
| `CanonicalSlotTaken(bytes32 resourceId, bytes32 canonical)` | `setVerified` found the slot held by another issuer's unexpired file. |
| `MintFeeTooHigh(uint256 fee, uint256 max)` | `setMintFee` above `MAX_MINT_FEE`. |
| `MaxMetadataBytesTooHigh(uint32 value, uint32 max)` | `setMaxMetadataBytes` above the format limit. |
| `InvalidResourceTypeId(uint8 typeId)` | `addResourceType` with type ID 255. |
| `InvalidResourceTypeName(string name)` | A type name that does not match `[a-z0-9-]{1,32}`. |
| `ResourceTypeNameTaken(string name)` | A type name that is already registered. |
| `UnknownResourceType(string name)` | `mint` with a type name the registry does not know. |
| `ZeroAddress()` | A zero address where one is not allowed, including a zero `issuer.account`. |

`addResourceType` and `removeResourceType` also revert with the strings `Type already exists` and `Type does not exist`. Restricted functions called without the required role revert with OpenZeppelin's `AccessManagedUnauthorized(address caller)`, and paused functions with `EnforcedPause()`.

## Constants and public state

| Name | Value or meaning |
|---|---|
| `MAX_MINT_FEE` | `10 * 10**18`. Hard cap on `mintFee`. A contract constant, not a governance parameter: only an [upgrade](overview.md#upgrades) can change it. |
| `FORMAT_MAX_METADATA_BYTES` | 32,768. `maxMetadataBytes` cannot exceed it. |
| `nota` | The NOTA token fees are paid in. Set at initialization; no function changes it. |
| `mintFee`, `aliasFee` | Current fees, in NOTA with 18 decimals. |
| `feeCollector` | Address that receives mint and alias fees. |
| `conformanceGate` | The gate every mint must pass. |
| `ruleset` | `RULESET` of the current gate, stored in each record it admits. |
| `maxMetadataBytes` | Largest metadata payload a mint may carry. 32,768 at deployment. |

## SDK usage

The TypeScript SDK wraps the registry as `ntm.registry`.

```typescript
import { Notareum, NotaStatus } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

// Mint: compose, preflight, sign, mint.
const draft = await ntm.nota.compose({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Treasury",
});

const preflight = await ntm.registry.check(draft);
if (!preflight.readyToSign) throw new Error(`${preflight.ruleId}: ${preflight.message}`);

const fees = await ntm.registry.quoteMintFees(draft); // { mintFee, aliasFee, total }

const signature = await ntm.nota.sign(draft);
const { notaId } = await ntm.registry.mint(draft, signature);

// Read the record. getNota returns null when there is no record.
const record = await ntm.registry.getNota(notaId);
if (record && record.status === NotaStatus.REGISTERED) {
  console.log("Registered. Not socially verified.");
}

// Pointers and aliases. Each returns the zero hash when there is nothing to point to.
const head = await ntm.registry.headOf(record!.resourceId, record!.issuer);
const canonical = await ntm.registry.canonicalOf(record!.resourceId);
const viaAlias = await ntm.registry.resolveAlias("alice.nota");

// Revoke, as the issuer.
await ntm.registry.revoke(notaId);
```

## Related pages

- [ConformanceGate](conformance-gate.md)
- [VerificationEngine](verification-engine.md)
- [AccessManager](access-manager.md)
- [Resource Registry](../protocol/resource-registry.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [TypeScript SDK: Registry](../sdks/typescript/registry.md)
