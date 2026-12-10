# ConformanceGate

`NotareumConformanceGate` is the on-chain validator that every mint passes through. The registry calls it with the full content of a draft, and the gate accepts the content only if it is well formed, inert, authentically signed by its issuer, and admissible under the registry's current state. If any rule fails, the mint reverts and no file exists.

The gate is new in protocol v1.1 (draft). The protocol-level explanation is in [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).

Passing the gate means the content obeys the rules. It does not mean the content is true. A new phishing address passes the gate. That is why a minted file is `REGISTERED`, not `VERIFIED`, and why the two must never be presented as the same thing.

## Design

- **Stateless.** The gate has no storage. Its only state is an immutable reference to the registry it validates for.
- **Bound to one registry.** The `notaId` it computes is the EIP-712 digest under that registry's domain, so a gate cannot be shared between registries.
- **No privileged functions.** Nothing on the gate is restricted, so it is not access managed and cannot be paused.
- **Replaceable.** The gate is a separate contract so that rules can evolve without redeploying the registry. Each gate reports a `RULESET` number, which the registry stores in every record it admits and the file carries in its receipt.
- **Also a free preflight.** `check` is a view. An SDK calls it with `eth_call` before anything is signed, at no cost.

```solidity
constructor(address registry_);

INotareumGateRegistry public immutable registry;
```

The constructor reverts with `ZeroAddress()` if `registry_` is zero. The gate reads three things from the registry: `resourceTypeIdByName`, `maxMetadataBytes`, and `mintStateRule`.

## `check`

```solidity
function check(Nota calldata nota, bytes calldata metadata, bytes calldata signature)
    external
    view
    returns (bytes32 notaId, bytes32 resourceId, ControlProof controlProof);

error ConformanceFailed(uint8 rule);
```

| Parameter | Meaning |
|---|---|
| `nota` | The content layer. The `Nota` struct is shown on the [NotaRegistry](nota-registry.md) page. |
| `metadata` | The canonical metadata bytes, or empty when there is no metadata. |
| `signature` | The issuer's signature over `notaId`. |

On success it returns the `notaId`, the `resourceId`, and the [control proof](#control-proof). On failure it reverts with `ConformanceFailed(rule)`, where `rule` is the number of the first rule that failed: 1 for G1 through 13 for G13.

### Order of evaluation

Rules are evaluated in the order G1 through G8, then G10 through G13, then G9. The signature rule comes last on purpose. An unsigned preflight that reverts with `ConformanceFailed(9)` has passed every other rule and is ready to sign.

## Gate rules

| Rule | Name | Requirement |
|---|---|---|
| G1 | Envelope | `version` is `"1.1"`. `type` is a registered resource type. `chain.name` matches `[a-z0-9-]{1,32}`. `chain.network` is `mainnet`, `testnet`, or `devnet`. `issuer.entityType` is empty, `individual`, or `organization`. |
| G2 | Field limits | Every string is within its byte limit. `chain.chainId` is at most 2^53 - 1. `metadata` is at most `maxMetadataBytes`. `signature` is at most `MAX_SIGNATURE_BYTES`. |
| G3 | Text safety | Every string, and the metadata bytes, satisfy the [Content Safety Rules](#content-safety-rules). |
| G4 | Identifier grammar | `resource.identifier` matches the grammar for its type and chain. See [Identifier grammar](#identifier-grammar). |
| G5 | Alias grammar | `resource.alias` is empty or matches `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota`. |
| G6 | Display strings | `resource.name`, `resource.description`, and `issuer.name` satisfy the [Display string rules](#display-string-rules). |
| G7 | Metadata binding | Either `metadata` is empty and `metadataHash` is zero, or `metadata` is non-empty, `keccak256(metadata)` equals `metadataHash`, and `metadata` passes the [structural scan](#metadata-structural-scan). |
| G8 | Time window | `issuedAt` is no more than `MINT_WINDOW` in the past and no more than `MAX_CLOCK_SKEW` in the future. `expiresAt` is zero, or later than the block timestamp and at most 2^53 - 1. |
| G9 | Signature | `signature` is a valid signature of `notaId` by `issuer.account`: a 65-byte ECDSA signature with low `s` for an account without code, ERC-1271 for an account with code. |
| G10 | Uniqueness | No record exists for `notaId`. |
| G11 | Succession | The issuer's current file for this resource, if any, is named by `supersedes`, and is not `PENDING` or `DISPUTED`. |
| G12 | Denylist | Neither `resourceId` nor `issuer.account` is on the registry denylist. |
| G13 | Alias availability | `resource.alias` is empty, unbound, or already bound to this `(resourceId, issuer)` pair. |

G10 through G13 depend on registry state. The gate reads them from the registry's `mintStateRule` view, and the registry enforces them again itself during `mint`, whatever gate is installed.

Fees are not a gate rule. `check` is a view and cannot know who will submit the mint. The registry collects `mintFee` and any `aliasFee` from `msg.sender` in the mint transaction.

> **Specified, not yet implemented.** The signature size limit in G2 is not enforced. `MAX_SIGNATURE_BYTES` (4,096) is not a constant of the contract, and a contract account's ERC-1271 signature of any length is accepted.

### Field limits

Limits are in UTF-8 bytes.

| Field | Limit |
|---|---|
| `resource.identifier` | 256 bytes |
| `resource.name` | 64 bytes |
| `resource.alias` | 68 bytes |
| `resource.description` | 512 bytes |
| `issuer.name` | 64 bytes |
| `chain.chainId` | 2^53 - 1 |
| `metadata` | `maxMetadataBytes`, read from the registry. 32,768 at deployment. |

`version`, `type`, `chain.name`, `chain.network`, and `issuer.entityType` need no separate limit because G1 admits only fixed or registered values for them.

## Content Safety Rules

These apply to every string in the content layer and to the metadata bytes. Readers enforce the same rules when they parse a file, so that a file with a fabricated receipt cannot deliver content the gate would have refused.

| Rule | Requirement | Code points refused |
|---|---|---|
| T1 | Well-formed UTF-8 | Overlong encodings, surrogates (U+D800 to U+DFFF), anything above U+10FFFF |
| T2 | No control characters | U+0000 to U+001F, U+007F to U+009F |
| T3 | No bidirectional controls | U+061C, U+200E, U+200F, U+202A to U+202E, U+2066 to U+2069 |
| T4 | No invisible or formatting characters | U+00AD, U+034F, U+180E, U+200B to U+200D, U+2028, U+2029, U+2060 to U+2064, U+FEFF, U+FFF9 to U+FFFB, U+E0000 to U+E007F |
| T5 | No exotic spaces | U+00A0, U+1680, U+2000 to U+200A, U+202F, U+205F, U+3000. U+0020 is the only space. |
| T6 | No private-use or noncharacters | U+E000 to U+F8FF, U+FDD0 to U+FDEF, U+FFFE, U+FFFF, U+F0000 to U+10FFFF, and the last two code points of every plane |

T3 exists because a right-to-left override can make an address render with its characters reordered, so that the address a person reads is not the address in the file. T4 and T5 exist because invisible characters let two different strings look identical.

T4 refuses U+200C and U+200D, which have legitimate uses in Persian, several Indic scripts, and emoji sequences. v1.1 accepts that cost for display fields.

A violation of any of T1 through T6 inside `check` is reported as `ConformanceFailed(3)`. To find out which rule a string breaks, use the `textRule` helper below.

## Identifier grammar

| `type` | `chain.chainId` | `resource.identifier` must be |
|---|---|---|
| `address`, `contract` | greater than 0 | `0x` and 40 hex digits with a valid EIP-55 checksum |
| `transaction` | greater than 0 | `0x` and 64 lowercase hex digits |
| `nft` | greater than 0 | An EIP-55 address, `/`, and a decimal token ID with no leading zeros, at most 2^256 - 1 |
| `ipfs` | any | A bare CID: CIDv0 (`Qm` and 44 base58btc characters) or CIDv1 in lowercase base32 (`b` and characters from `a-z2-7`). No `ipfs://` prefix. |
| `metadata` | any | A URI: a scheme matching `[a-z][a-z0-9+.-]*`, a colon, and one or more printable ASCII characters |
| `address`, `contract`, `transaction`, `nft` | 0 | 1 to 128 printable ASCII characters |
| governance-added types | any | One or more printable ASCII characters, unless the ruleset defines a grammar for the type |

Printable ASCII means U+0021 through U+007E. The space is excluded. Each resource has exactly one valid identifier spelling, so it has exactly one `resourceId`.

For chains without an EIP-155 chain ID the gate checks only the character set. Whether a string is a valid Bitcoin or Solana address is left to the SDK before signing and to validators during social verification.

## Display string rules

`resource.name`, `resource.description`, and `issuer.name`:

- must not begin or end with a space, and must not contain two consecutive spaces;
- must not contain `://`;
- must not contain `0x` or `0X` followed by eight or more hex digits.

A name is not a place for a link or a second address. A file whose identifier is one address and whose name displays another is the simplest substitution attack there is, and this rule removes it at mint. Links belong in metadata, where readers treat them as inert text.

## Metadata structural scan

The gate does not parse JSON. It makes one pass over the metadata bytes and requires that:

- the first byte is an opening brace, and the object it opens closes on the last byte;
- braces and brackets outside strings are balanced, each closed by its own kind, and never nest deeper than `MAX_METADATA_DEPTH` (8), counting the top-level object as 1;
- a backslash does not appear outside a string;
- every string is terminated;
- inside a string, a backslash is followed only by a double quote or another backslash.

The last point follows from canonical JSON, which escapes nothing except the double quote, the backslash, and control characters, and T2 already refuses control characters. A `\u` escape can therefore never be legitimate, and refusing it stops a forbidden code point from being smuggled past T2 through T6 in escaped form.

The scan does not establish that the metadata is canonical JSON, or JSON at all. `{"b":1, "a":2}` passes it. Readers require canonical JSON, so a mint whose metadata passes the scan but is not canonical creates a registry record for which no valid file exists. A conforming SDK always canonicalizes, so this happens only to an issuer who bypasses the SDK.

## Control proof

The signature shows that `issuer.account` signed the content. Whether the issuer controls the resource is a separate question, and the gate records its answer:

| Value | Meaning | When |
|---|---|---|
| `SELF` | The gate established on-chain that the issuer controls the resource. | `type` is `address`, `chain.chainId` is greater than 0, the identifier equals `issuer.account`, and either the issuer signed as an externally owned account or `chain.chainId` is the registry's chain. |
| `CLAIMED` | The issuer asserts an association with the resource. Nothing on-chain establishes it. | Every other case. |

An externally owned account's key is the same on every EVM chain, so its signature proves control of that address everywhere. A contract account exists only where it is deployed, so ERC-1271 proves control only on the registry's chain. Any account with code is treated as a contract account. That includes an externally owned account that has delegated to code under EIP-7702.

`CLAIMED` is not a defect. It is the normal state of a contract, an NFT, a transaction, or any non-EVM resource. Establishing control for those is the work of validators during social verification. Readers must display the two values differently.

## Constants

| Constant | Value | Meaning |
|---|---|---|
| `RULESET` | 1 | Version number of the rules this gate enforces. |
| `MINT_WINDOW` | 24 hours | A signed request can be minted for this long after `issuedAt`. |
| `MAX_CLOCK_SKEW` | 15 minutes | `issuedAt` may be at most this far ahead of the block timestamp. |
| `MAX_SAFE_INTEGER` | 9,007,199,254,740,991 | 2^53 - 1, the largest integer a JSON number carries exactly. |
| `MAX_METADATA_DEPTH` | 8 | Deepest nesting of objects and arrays allowed in metadata. |

These are fixed per ruleset. Changing one means deploying a new gate.

## Helper views

Three pure functions expose individual checks, for tools and tests:

```solidity
function textRule(bytes calldata text) external pure returns (uint8 rule);
function isDisplayString(bytes calldata text) external pure returns (bool);
function isStructuredObject(bytes calldata metadata) external pure returns (bool);
```

| Function | Returns |
|---|---|
| `textRule` | 0 if `text` satisfies T1 through T6, otherwise the number (1 to 6) of the rule broken by the first offending code point. |
| `isDisplayString` | Whether `text` satisfies the display string rules (G6). |
| `isStructuredObject` | Whether `metadata` passes the structural scan (G7). |

## Replacing the gate

The registry holds the address of its current gate. `setConformanceGate(address)` on the registry installs a new one.

- `setConformanceGate` is restricted to `ROLE_GATE_ADMIN`, a role that exists for this one function and carries an execution delay of at least 7 days. A replacement is scheduled, is public for the whole delay, and is executed afterwards.
- The new gate's source must be published and verified before the replacement is scheduled.
- A new ruleset applies to mints after it takes effect. It never invalidates an existing record.
- A ruleset may tighten rules. It must not relax T1 through T6 or G9.

The registry accepts only a contract address whose `RULESET()` is non-zero, and it never takes the gate's word for identifiers or state: it recomputes `notaId` and `resourceId` and re-applies G10 through G13 on every mint.

> **Specified, not yet implemented.** `ROLE_GATE_ADMIN` does not exist in `NotareumAccessManager`. The code assigns `setConformanceGate` to `ROLE_PROTOCOL_ADMIN`, and no execution delay is configured. See [AccessManager](access-manager.md).

## What the gate does not decide

The following are outside what a contract can evaluate and are delegated:

| Check | Performed by |
|---|---|
| Full JSON grammar and the type-specific schema of metadata | SDK before signing; validators |
| Unicode NFC normalization; mixed-script and confusable names | SDK before signing; validators |
| Validity of non-EVM identifiers | SDK before signing; validators |
| The resource exists on its chain | Validators |
| Control of a `CLAIMED` resource | Validators |
| The name is not an impersonation of another entity | Validators; content reports |
| The resource is not a phishing address, drainer contract, or scam token | Denylist; content reports; validators |

`REGISTERED` is what a contract can vouch for: registry verification. `VERIFIED` is what staked validators vouch for: social verification. Integrators must not describe a registered file as safe.

## SDK usage

The TypeScript SDK reaches the gate through the registry client. `check` runs the preflight as a read call and decodes the revert into a result.

```typescript
import { Notareum } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

const draft = await ntm.nota.compose({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Treasury",
});

// Unsigned preflight: every rule except G9.
const preflight = await ntm.registry.check(draft);
if (!preflight.readyToSign) {
  throw new Error(`${preflight.ruleId}: ${preflight.message}`);
}

// Signed preflight: ok means the mint will be admitted.
const signature = await ntm.nota.sign(draft);
const signed = await ntm.registry.check(draft, signature);
console.log(signed.ok, signed.controlProof); // true, "self"
```

`contracts.conformanceGate` is optional in the SDK configuration. When it is omitted the SDK asks the registry for its current gate, which stays correct after a replacement.

A mint refused on-chain surfaces as `ConformanceFailedError`, with `rule` (1 to 13), `ruleId`, and `requirement`. See [Error Codes](../reference/error-codes.md).

## Related pages

- [NotaRegistry](nota-registry.md)
- [AccessManager](access-manager.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [.nota File Format](../protocol/nota-file-format.md)
- [Error Codes](../reference/error-codes.md)
