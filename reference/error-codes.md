# Error Codes

This page lists the errors of protocol v1.1 in three layers:

1. **Conformance Gate rules.** A mint that breaks a rule reverts with `ConformanceFailed(rule)`, where `rule` is a number from 1 to 13.
2. **Contract errors.** Every contract reverts with Solidity custom errors. The name of the custom error is the identifier.
3. **SDK errors.** The TypeScript SDK 2.x throws typed error classes, some for things it finds locally and some that wrap a contract revert.

## Conformance Gate rules

```solidity
error ConformanceFailed(uint8 rule);
```

The gate reverts with the number of the first rule that fails. The registry raises the same error for rules 10 through 13, which it enforces itself. Rules are evaluated in the order G1 through G8, then G10 through G13, then G9.

| `rule` | ID | Name | What failed | What to do |
|---|---|---|---|---|
| 1 | G1 | Envelope | `version` is not `"1.1"`, `type` is not a registered resource type, `chain.name` is not lowercase letters, digits, and hyphens, `chain.network` is not `mainnet`, `testnet`, or `devnet`, or `issuer.entityType` is not empty, `individual`, or `organization`. | Correct the field. |
| 2 | G2 | Field limits | A string, the chain ID, or the metadata is over its size limit. | Shorten the field. Limits are on the [ConformanceGate](../smart-contracts/conformance-gate.md) page. |
| 3 | G3 | Text safety | A string or the metadata contains a character the Content Safety Rules refuse. | Remove control, bidirectional, invisible, exotic-space, and private-use characters. |
| 4 | G4 | Identifier grammar | The identifier is not written in the one spelling its type and chain allow. | Use an EIP-55 checksummed address, a lowercase transaction hash, a bare CID, and so on. |
| 5 | G5 | Alias grammar | The alias is not empty and does not match `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota`. | Use lowercase letters, digits, and hyphens, ending in `.nota`. |
| 6 | G6 | Display strings | A name or description begins or ends with a space, contains two spaces in a row, contains `://`, or contains `0x` followed by eight or more hex digits. | Take links and addresses out of names and descriptions. |
| 7 | G7 | Metadata binding | `metadataHash` is not the hash of the metadata, or the metadata is not one well-formed object. | Hash the exact canonical bytes you submit. Use the zero hash when there is no metadata. |
| 8 | G8 | Time window | `issuedAt` is more than 24 hours in the past or more than 15 minutes ahead of the registry chain's clock, or `expiresAt` is neither zero nor in the future. | Compose and sign again. A signed request expires 24 hours after `issuedAt`. |
| 9 | G9 | Signature | The signature is not the issuer account's signature of this exact content. | Sign the EIP-712 typed data as `issuer.account`. An unsigned preflight that stops here has passed every other rule. |
| 10 | G10 | Uniqueness | This exact content has already been minted. | The file exists. Rebuild it from its `NotaMinted` event. |
| 11 | G11 | Succession | `supersedes` does not name the issuer's current file for the resource, or that file is awaiting verification or under dispute. | Set `supersedes` to the issuer's head, or to zero when there is none. Wait for an open request or report to end. |
| 12 | G12 | Denylist | The resource or the issuer is on the registry denylist. | The mint cannot proceed. |
| 13 | G13 | Alias availability | The alias is bound to another resource or issuer, or this issuer's files for the resource already carry a different alias. | Choose another alias, or keep the one already bound. |

`ConformanceFailed(3)` does not say which Content Safety Rule was broken. The SDK reports that when it checks content locally, and the gate's `textRule` view returns it for a single string:

| Rule | Refuses |
|---|---|
| T1 | Malformed UTF-8 |
| T2 | Control characters |
| T3 | Bidirectional controls |
| T4 | Invisible and formatting characters |
| T5 | Spaces other than U+0020 |
| T6 | Private-use code points and noncharacters |

## Contract errors

### NotaRegistry

| Error | Raised when |
|---|---|
| `ConformanceFailed(uint8 rule)` | A gate rule failed. See above. |
| `ConformanceGateNotSet()` | `mint` was called before a gate was installed. |
| `ConformanceGateMismatch()` | The gate returned a `notaId` or `resourceId` that differs from the registry's own derivation. |
| `InvalidConformanceGate(address gate)` | `setConformanceGate` was given an address without code, or a gate whose `RULESET()` is zero. |
| `NotaNotFound(bytes32 notaId)` | No record exists for the `notaId`. |
| `NotIssuer(bytes32 notaId, address caller)` | `revoke` was called by an account other than the file's issuer. |
| `InvalidStatusTransition(bytes32 notaId, NotaStatus from, NotaStatus to)` | The status change is not permitted, for example revoking a file that is `PENDING`. |
| `NotVerifiable(bytes32 notaId)` | The file cannot be submitted for social verification: it is not `REGISTERED`, has expired, has been superseded, or another issuer holds the canonical slot. |
| `CanonicalSlotTaken(bytes32 resourceId, bytes32 canonical)` | Another issuer's unexpired file already holds the resource's canonical slot. |
| `MintFeeTooHigh(uint256 fee, uint256 max)` | `setMintFee` above the 10 NOTA cap. |
| `MaxMetadataBytesTooHigh(uint32 value, uint32 max)` | `setMaxMetadataBytes` above 32,768. |
| `InvalidResourceTypeId(uint8 typeId)` | `addResourceType` with type ID 255. |
| `InvalidResourceTypeName(string name)` | A type name that does not match `[a-z0-9-]{1,32}`. |
| `ResourceTypeNameTaken(string name)` | A type name that is already registered. |
| `UnknownResourceType(string name)` | The content names a type the registry does not know. |
| `ZeroAddress()` | A zero address where one is not allowed. |

### ConformanceGate

| Error | Raised when |
|---|---|
| `ConformanceFailed(uint8 rule)` | `check` found a rule that fails. |
| `ZeroAddress()` | The constructor was given a zero registry address. |

### VerificationEngine

| Error | Raised when |
|---|---|
| `NotVerifiable(bytes32 notaId)` | The file does not meet the prerequisites for a request. |
| `AlreadyPendingVerification(bytes32 notaId)` | The file already has an open request. |
| `NotAValidator(address validator)` | The caller of `submitAttestation` has less than 10,000 NOTA staked. |
| `AlreadyVoted(uint256 requestId, address validator)` | The validator has already voted on this request. |
| `RequestNotFound(uint256 requestId)` | The file has no open request. |
| `RequestAlreadyResolved(uint256 requestId)` | The request has already been resolved. |
| `ZeroAddress()` | A zero address was passed to `initialize` or to `setFeeManager`. |

> **Specified, not yet implemented.** The specification adds `RequestExpired`, for an attestation submitted after a request's deadline, and `RequestNotExpired`, for `expireRequest` called before it. Request expiry is not in the contract yet.

### ValidatorStaking

| Error | Raised when |
|---|---|
| `ZeroAmount()` | `stake` or `requestUnstake` with an amount of zero. |
| `BelowMinimumStake(uint256 provided, uint256 minimum)` | `stake` would leave the total below 10,000 NOTA. |
| `NotAValidator(address validator)` | The account has no stake. |
| `InsufficientStake(uint256 requested, uint256 available)` | `requestUnstake` for more than is staked. |
| `NothingToClaim()` | `completeUnstake` with no matured request, or `claimRewards` with nothing accrued. |
| `DailyLimitExceeded(address validator, uint256 limit)` | The validator has reached the tier's daily attestation limit. It surfaces from `submitAttestation`. |
| `ZeroAddress()` | `initialize` was given a zero token address. |

### SlashingManager

| Error | Raised when |
|---|---|
| `NotAValidator(address validator)` | The reported address is not an active validator. |
| `InvalidEvidence()` | `reportValidator` with empty evidence. |
| `DisputeNotFound(uint256 disputeId)` | No dispute has this ID. |
| `DisputeAlreadyResolved(uint256 disputeId)` | The dispute is no longer open. |
| `ZeroAddress()` | A zero address was passed to `initialize` or to `setBurnAddress`. |

### FeeManager

| Error | Raised when |
|---|---|
| `ZeroAmount()` | `collectFee` with an amount of zero. |
| `RateExceedsMax(uint256 rate, uint256 max)` | A burn or treasury rate above 5000 bps. |
| `CombinedRateExceedsBps(uint256 combined)` | The burn and treasury rates together would exceed 10,000 bps. |
| `NoValidators()` | `distributeFees` with an empty list. |
| `NothingToDistribute()` | `distributeFees` with no pending fees. |
| `NothingToClaim()` | `claimReward` with a zero balance. |
| `ZeroAddress()` | A zero address was passed to `initialize`, `setTreasury`, or `setBurnAddress`, or appears in the list given to `distributeFees`. |

### NOTA Token

| Error | Raised when |
|---|---|
| `ZeroAddress()` | The restricted `mint` was given the zero address. |
| `InsufficientBalance(uint256 requested, uint256 available)` | The restricted `burn` asked for more than the account holds. |

### veNOTA

| Error | Raised when |
|---|---|
| `ZeroAmount()` | `createLock` or `increaseLockAmount` with an amount of zero. |
| `DurationTooShort(uint256 provided, uint256 minimum)` | A lock duration below 91 days. |
| `DurationTooLong(uint256 provided, uint256 maximum)` | A lock duration above 1,461 days. |
| `NotLockOwner(uint256 tokenId, address caller)` | The caller does not own the lock token. |
| `LockNotExpired(uint256 tokenId, uint256 expiry, uint256 current)` | `withdraw` before the lock has expired. |
| `NewDurationNotLonger(uint256 newEnd, uint256 currentEnd)` | `extendLock` would not move the expiry later. |
| `ZeroAddress()` | `initialize` was given a zero token address. |

### Errors from OpenZeppelin

These come from the libraries the contracts are built on and can surface from any of them.

| Error | Raised when |
|---|---|
| `AccessManagedUnauthorized(address caller)` | A restricted function was called by an account without the required role. |
| `InvalidInitialization()` | `initialize` was called on a contract that is already initialized, or on an implementation directly. |
| `EnforcedPause()` | The function is blocked because the contract is paused. |
| `ERC20InsufficientAllowance(address spender, uint256 allowance, uint256 needed)` | The payer has not approved the contract for the fee, stake, bond, or lock amount. |
| `ERC20InsufficientBalance(address sender, uint256 balance, uint256 needed)` | The payer does not hold enough NOTA. |
| `ERC721NonexistentToken(uint256 tokenId)` | A veNOTA lock token that does not exist. |

### Removed in v1.1

`ResourceAlreadyExists` and `AliasAlreadyTaken` no longer exist. A resource can have many files, so there is nothing to collide with, and an alias conflict reverts with `ConformanceFailed(13)`.

## TypeScript SDK errors

These are the error classes of `@notareum/sdk` 2.x. Each is a subclass of `Error` and is exported from the package root.

| Class | When | Carries |
|---|---|---|
| `NotaConformanceError` | Content the gate would refuse, or a payload that does not match its schema, found locally before anything is sent. | `rule`, `field` |
| `ConformanceFailedError` | The gate or the registry refused a mint on-chain with `ConformanceFailed(rule)`. | `rule` (1 to 13), `ruleId` (`G1` to `G13`), `requirement` |
| `NotaContainerError` | The strict reader rejected a file. There is no lenient mode. | `code`, `offset`, and `rule` for a content safety failure |
| `UntrustedRegistryError` | A file names a registry that is not the configured one or one of `trustedRegistries`. | `registry`, with `chainId` and `address` |
| `ContractCallError` | Any other failed contract call. | `contractMethod`, `revertName` and `revertArgs` when the revert is one of the custom errors above, and the original error as `cause` |
| `NotaNotFoundError` | No `NotaMinted` event was found for a `notaId`, for example in `reconstruct`. | `notaId` |
| `NotaSignatureError` | Signing failed, or the signer is not `issuer.account`. | |
| `NotaParseError` | A legacy v1.0 JSON document could not be parsed for import. | |
| `NotaValidationError` | A field failed validation. `NotaConformanceError` is a subclass. | `field` |
| `CanonicalJsonError` | A value cannot be serialized as canonical JSON, or bytes are not canonical JSON. | `reason` |
| `SignerRequiredError` | A write method was called on a client configured without a signer. | |
| `ConfigurationError` | A client was used without something it needs, such as an issuer account. | |

`NotaConformanceError.rule` is a gate rule that can be decided locally (`G1` to `G9`), a Content Safety Rule (`T1` to `T6`), or one of `SCHEMA`, `NFC`, `SIGNATURE`, `RECEIPT`, `REGISTRY`, and `ANNEX`.

Record lookups do not throw when there is nothing to find: `registry.getNota` and `registry.getResource` return `null`. `ResourceNotFoundError` is still exported, and the 2.x clients do not raise it.

Reading a file with `ntm.nota.verify` throws for a file that fails the offline checks. A well-formed file whose registry has no matching record does not throw: its `standing.state` is `invalid`, which means the receipt is fabricated and the file must not be loaded.

### Container error codes

`NotaContainerError.code` is one of:

| Code | Meaning |
|---|---|
| `BAD_MAGIC` | The magic number does not match. |
| `LEGACY_DOCUMENT` | The file starts with an opening brace: it is a v1.0 JSON document, not a v1.1 container. |
| `UNSUPPORTED_VERSION` | The major version is not one the library implements. |
| `BAD_FLAGS` | A reserved header flag bit is set. |
| `BAD_CRC` | A header, object, or trailer CRC-32 does not match. |
| `BAD_TRAILER` | A trailer is malformed, or the chain of trailers is inconsistent. |
| `BAD_DIGEST` | A trailer digest does not match the bytes before it. |
| `BAD_SIZE` | A trailer size does not match. |
| `TRUNCATED` | The file ends before a complete structure. |
| `TRAILING_DATA` | Bytes follow the final trailer. |
| `GAP` | Bytes that belong to no structure. |
| `OVERLAP` | Two structures overlap. |
| `XREF_MISMATCH` | A cross-reference table is malformed or disagrees with the object it points to. |
| `BAD_OBJECT_TYPE` | An object type is not four ASCII letters. |
| `BAD_OBJECT_NUMBER` | An object number is duplicated, out of order, or not the required number. |
| `UNKNOWN_CRITICAL_TYPE` | A critical object type the reader does not recognize. |
| `MISPLACED_OBJECT` | An object appears in a revision it is not permitted in. |
| `BAD_OBJECT_ORDER` | The objects of revision 0 are not in the required order. |
| `MISSING_OBJECT` | A required object is missing. |
| `DUPLICATE_OBJECT` | An object that may appear once appears more than once. |
| `EMPTY_ANNEX` | An annex revision carries no objects. |
| `NON_CANONICAL_JSON` | A JSON payload is not canonical JSON (RFC 8785). |
| `BAD_PAYLOAD` | A JSON payload is not a JSON object. |
| `CONTENT_SAFETY` | A JSON payload violates Content Safety Rules T1 through T6. `rule` says which. |
| `SIZE_LIMIT` | The file, a payload, or the JSON nesting depth exceeds a size limit. |

## Handling errors

Minting:

```typescript
import {
  ConformanceFailedError,
  ContractCallError,
  NotaConformanceError,
} from "@notareum/sdk";

try {
  const minted = await ntm.nota.create(input);
} catch (err) {
  if (err instanceof NotaConformanceError) {
    // Found locally, before anything was sent.
    console.error(`${err.rule} in ${err.field}: ${err.message}`);
  } else if (err instanceof ConformanceFailedError) {
    // The gate or the registry refused the mint.
    console.error(`${err.ruleId}: ${err.requirement}`);
  } else if (err instanceof ContractCallError && err.revertName === "ERC20InsufficientAllowance") {
    // Approve NOTA to the registry for the mint and alias fees, then retry.
  } else {
    throw err;
  }
}
```

Reading:

```typescript
import { NotaContainerError, UntrustedRegistryError } from "@notareum/sdk";

try {
  const { standing } = await ntm.nota.verify(bytes);
  console.log(standing.state, standing.label);
} catch (err) {
  if (err instanceof NotaContainerError) {
    console.error(`Not a valid .nota file: ${err.code}`);
  } else if (err instanceof UntrustedRegistryError) {
    console.error(`Minted on a registry this reader does not trust: ${err.registry.address}`);
  } else {
    throw err;
  }
}
```

Write methods simulate before they send, so a revert is reported before the wallet is asked to sign a transaction.

## Python and Rust SDKs

The Python and Rust SDKs implement protocol v1.0 and have their own error types. See the [Python API reference](../sdks/python/api-reference.md) and the [Rust API reference](../sdks/rust/api-reference.md).

## Related pages

- [ConformanceGate](../smart-contracts/conformance-gate.md)
- [NotaRegistry](../smart-contracts/nota-registry.md)
- [Smart Contracts Overview](../smart-contracts/overview.md)
- [TypeScript SDK: API Reference](../sdks/typescript/api-reference.md)
- [Glossary](glossary.md)
- [FAQs](faqs.md)
