# .nota File Format

A `.nota` file is a small binary container that carries a JSON description of a blockchain resource together with the proof that the description was minted through the Notareum registry. This page documents the format as of protocol v1.1: how the container is laid out, what the content layer holds, how the file's identity (`notaId`) is derived, and the rules a reader must follow before it shows anything to a user.

> **Not compatible with v1.0.** Protocol v1.1 is the active version. It is not wire-compatible with v1.0: a v1.0 `.nota` file was a JSON document, and a v1.1 reader does not accept one. See [Legacy v1.0 documents](#legacy-v1-0-documents).

## What changed from v1.0

In v1.0 a `.nota` file was a JSON text with a `.nota` extension. That had four structural problems:

1. **It was not a file type.** Nothing told a `.nota` file apart from any other JSON text.
2. **Signed and unsigned data shared one object.** Anyone could change `"status": "verified"` in a text editor without breaking the signature.
3. **The signature covered only part of the file.** The `type` and `chain` fields, which decide what the identifier means, were outside it.
4. **There was nowhere to put proofs.** Registry receipts and verification results could not be added without rewriting signed bytes.

v1.1 borrows the architecture of PDF (a magic header, numbered typed objects, an index, and append-only revisions) and none of its syntax or features. A `.nota` file has exactly one valid byte representation, a fixed set of object types, and no active content of any kind. JSON remains the content layer inside the container.

The other change is how a file comes to exist. A file is created by a `mint` transaction, and the registry receipt is part of the file. Content that has not been minted is a **draft**: it is not a `.nota` file and must not be saved or shared as one. See [Minting and the Conformance Gate](minting-and-conformance-gate.md).

## File type identification

| Property | Value |
|---|---|
| File extension | `.nota` |
| Media type | `application/vnd.notareum.nota` |
| Magic number | `89 4E 4F 54 41 0D 0A 1A 0A` at offset 0 |
| Apple UTI | `com.notareum.nota` (conforms to `public.data`) |
| Legacy media type | `application/vnd.notareum.nota+json` (v1.0 JSON documents only) |

The magic number follows PNG's design. The leading `0x89` keeps the file from being mistaken for text, `NOTA` makes the type visible in a hex dump, and the line-ending bytes detect a transfer that converted line endings.

### Serving and receiving files

Most servers do not know the media type yet and send `.nota` files as `application/octet-stream` or with no type at all. Declare it once.

Apache and LiteSpeed, in the server configuration or an `.htaccess` file:

```apache
AddType application/vnd.notareum.nota .nota
```

nginx, inside a `server` block:

```nginx
location ~ \.nota$ {
    types { }
    default_type application/vnd.notareum.nota;
}
```

In Node.js, set the header from the SDK's constant:

```typescript
import { NOTA_MIME_TYPE } from "@notareum/sdk";

res.setHeader("Content-Type", NOTA_MIME_TYPE);
res.setHeader("X-Content-Type-Options", "nosniff");
res.end(bytes);
```

When you receive a file, treat its media type and extension as hints. Identify it by the magic number and parse it strictly, and do not refuse a file only because it arrived as `application/octet-stream`.

Definitions for Linux, macOS, iOS, Windows, and the `file` command are in the [protocol repository](https://github.com/notareum/protocol/tree/main/v1.1/media-type). The type is in the vendor tree. Its registration was submitted to IANA on 2026-12-15 and is awaiting review.

Conventions used throughout the format:

* All integers are unsigned and big-endian.
* `CRC-32` is the IEEE 802.3 polynomial, as used by PNG and zlib.
* `keccak256` is Keccak-256 as used by the EVM.
* "Canonical JSON" means the RFC 8785 JSON Canonicalization Scheme, UTF-8 encoded, with no byte order mark and no duplicate member names.
* In JSON payloads a 32-byte value is `0x` followed by 64 lowercase hex digits, a signature is `0x` followed by lowercase hex digits, and an address carries its EIP-55 checksum. Each value has one spelling.

## Container layout

A file is a 16-byte header followed by one or more **revisions**. Revision 0 is the **minted body**. Every later revision is an **annex**. Each revision is a run of objects, then a cross-reference object, then a 64-byte trailer.

```
+--------------------------------------------------+ offset 0
| Header (16 bytes)                                |
+--------------------------------------------------+ offset 16
| Revision 0: minted body (immutable)              |
|   CONT #1   content layer        (JSON)          |
|   META #2   metadata, optional   (JSON)          |
|   SIGN #3   issuer signature     (JSON)          |
|   RCPT #4   registry receipt     (JSON)          |
|   XREF #5   cross-reference table                |
|   Trailer (64 bytes)                             |
+--------------------------------------------------+
| Revision 1: annex (append-only, optional)        |
|   STAT objects                                   |
|   XREF                                           |
|   Trailer (64 bytes)                             |
+--------------------------------------------------+
| ... further annexes ...                          |
+--------------------------------------------------+ end of file
```

### Header

| Offset | Size | Field | Value |
|---|---|---|---|
| 0 | 9 | `magic` | `89 4E 4F 54 41 0D 0A 1A 0A` |
| 9 | 1 | `versionMajor` | `0x01` |
| 10 | 1 | `versionMinor` | `0x01` |
| 11 | 1 | `flags` | `0x00`. All bits are reserved and must be zero. |
| 12 | 4 | `headerCrc` | CRC-32 of bytes 0 through 11 |

A reader rejects a file whose major version it does not implement. A reader that implements major version 1 accepts any minor version and applies the object-type rules below to anything it does not recognize.

### Objects

Every object has the same framing:

| Size | Field | Description |
|---|---|---|
| 4 | `type` | Four ASCII letters |
| 4 | `number` | Object number, unique within the file |
| 4 | `length` | Payload length in bytes |
| `length` | `payload` | Type-specific payload |
| 4 | `crc` | CRC-32 over `type`, `number`, `length`, and `payload` |

Object numbers strictly increase in file order and are never reused. An annex cannot redefine, replace, or shadow an earlier object. This is the structural defense against the incremental-update attacks that affect signed PDFs.

The case of the first letter of `type` carries meaning, as in PNG. An uppercase first letter marks a **critical** object: a reader that does not recognize it rejects the file. A lowercase first letter marks an **ancillary** object: a reader that does not recognize it ignores it. Ancillary objects never appear in revision 0.

| Type | Name | Revision | Count | Payload |
|---|---|---|---|---|
| `CONT` | Content layer | 0 | exactly 1 | Canonical JSON. See [Content layer](#content-layer). |
| `META` | Metadata | 0 | 0 or 1 | Canonical JSON object. See [Metadata](#metadata). |
| `SIGN` | Issuer signature | 0 | exactly 1 | Canonical JSON. See [Signature](#signature). |
| `RCPT` | Registry receipt | 0 | exactly 1 | Canonical JSON. See [Registry receipt](#registry-receipt). |
| `STAT` | Status snapshot | 1 and later | any | Canonical JSON. See [Annex objects](#annex-objects). |
| `XREF` | Cross-reference table | every | exactly 1 per revision | Binary |

`VIEW` (a presentation layer) and `ATCH` (attachments) are reserved for future versions and do not appear in a v1.1 file.

### Revision 0: the minted body

Revision 0 contains, in this order and with these object numbers: `CONT` #1, `META` #2 (if present), `SIGN` #3, `RCPT` #4, `XREF` #5. When there is no metadata, number 2 is left unused. The first object begins at offset 16.

Every byte of revision 0 is determined by the mint transaction. Two conforming implementations that build the file for the same mint produce byte-identical output, which is why a lost file can be rebuilt from the chain.

### Annex revisions

An annex appends state that was produced after minting: social verification results and status changes. An annex never contains `CONT`, `META`, `SIGN`, or `RCPT`. Its object numbers continue from the highest number already in the file, and it contains at least one object besides its `XREF`.

Annex objects are cached snapshots of registry state. They are hints, not proofs. See [Trust rules for readers](#trust-rules-for-readers).

### Cross-reference table and trailer

The `XREF` payload lists the other objects of its revision in file order: a 4-byte `count`, then one 16-byte entry per object (`type`, `number`, `offset`, `length`). It is the last object of its revision and is immediately followed by the trailer.

| Offset in trailer | Size | Field | Description |
|---|---|---|---|
| 0 | 4 | `tag` | ASCII `TRLR` |
| 4 | 4 | `revision` | Revision number, starting at 0 |
| 8 | 4 | `xrefOffset` | Offset of this revision's `XREF` object |
| 12 | 4 | `prevTrailer` | Offset of the previous revision's trailer. 0 in revision 0. |
| 16 | 4 | `size` | File length in bytes through the end of this trailer |
| 20 | 32 | `digest` | `keccak256` of every file byte before this trailer |
| 52 | 4 | `trailerCrc` | CRC-32 of trailer bytes 0 through 51 |
| 56 | 8 | `eof` | ASCII `NOTAEOF` followed by `0A` |

The file ends with the trailer of its last revision. No bytes may follow it.

## Reading a file

A reader locates the final 64 bytes, validates that trailer, follows `xrefOffset` to list the revision's objects, and follows `prevTrailer` back until it reaches revision 0.

A reader rejects the file if any of the following holds:

* The magic number, any CRC, or any trailer `digest` or `size` does not match, or a header flag bit is set.
* Any byte belongs to no structure (gaps, padding, trailing data), or two structures overlap.
* Object numbers are duplicated or out of order, or an `XREF` entry disagrees with the object it points to.
* A critical object type is unknown, an object appears in a revision it is not permitted in, or a required object is missing or duplicated.
* A JSON payload is not canonical JSON, or violates the [Content Safety Rules](minting-and-conformance-gate.md#content-safety-rules).
* The content, the metadata, or the receipt breaks one of the [rules enforced by readers](minting-and-conformance-gate.md#rules-enforced-by-readers).
* A `CONT`, `SIGN`, `RCPT`, or `STAT` payload lacks a required member or contains an undefined one.
* The file exceeds the [size limits](#size-limits).

There is no lenient mode. A reader never repairs or partially loads a malformed file.

## Content layer

The `CONT` payload is a JSON object. It is the complete, immutable statement the issuer signed and the registry accepted. Every member is required; a member that does not apply is present with its empty value (`""`, `0`, or the zero hash).

```json
{
  "version": "1.1",
  "type": "address",
  "chain": {
    "name": "ethereum",
    "chainId": 1,
    "network": "mainnet"
  },
  "resource": {
    "identifier": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
    "name": "Example Treasury",
    "alias": "example-treasury.nota",
    "description": "Example receive address for the v1.1 container test vector"
  },
  "issuer": {
    "account": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
    "name": "Example Labs",
    "entityType": "organization"
  },
  "metadataHash": "0xfec7845fe0e94f248568afe4d26e53b1c6cfbd643d12afdad01a8f6481a68604",
  "supersedes": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "issuedAt": 1795564800,
  "expiresAt": 0
}
```

The example is formatted for reading. The stored payload is the canonical JSON serialization: members sorted, no insignificant whitespace.

| Field | JSON type | Limit | Description |
|---|---|---|---|
| `version` | string | | Content schema version. Always `"1.1"`. |
| `type` | string | 32 bytes | Resource type name registered in the [registry](resource-registry.md#resource-types). |
| `chain.name` | string | 32 bytes | Canonical chain name, lowercase (`"ethereum"`, `"bitcoin"`, `"solana"`). |
| `chain.chainId` | integer | 2^53 - 1 | EIP-155 chain ID of the resource's chain. `0` for chains without one. |
| `chain.network` | string | 16 bytes | `"mainnet"`, `"testnet"`, or `"devnet"`. |
| `resource.identifier` | string | 256 bytes | The resource identifier. Its format depends on `type`; see the [identifier grammar](minting-and-conformance-gate.md#identifier-grammar). |
| `resource.name` | string | 64 bytes | Human-readable name. May be empty. |
| `resource.alias` | string | 68 bytes | Alias to register with the mint, such as `"alice.nota"`. May be empty. |
| `resource.description` | string | 512 bytes | Free-form description. May be empty. |
| `issuer.account` | string | | EIP-55 address of the account that signs the content and owns the registry record. |
| `issuer.name` | string | 64 bytes | Human-readable issuer name. May be empty. |
| `issuer.entityType` | string | | `""`, `"individual"`, or `"organization"`. |
| `metadataHash` | string | | `keccak256` of the `META` payload. The zero hash when there is no metadata. |
| `supersedes` | string | | `notaId` of the file this one replaces, or the zero hash. |
| `issuedAt` | integer | 2^53 - 1 | Unix time in seconds at which the issuer signed. |
| `expiresAt` | integer | 2^53 - 1 | Unix time in seconds after which the file is no longer valid. `0` for no expiry. |

Limits are in UTF-8 bytes. Every string must also satisfy the character-level [Content Safety Rules](minting-and-conformance-gate.md#content-safety-rules), which the on-chain gate enforces at mint and every reader enforces again when parsing. Readers also repeat the gate's other checks on the content: see [Rules enforced by readers](minting-and-conformance-gate.md#rules-enforced-by-readers).

### Changes from the v1.0 schema

| v1.0 | v1.1 |
|---|---|
| `resource.metadata` | Moved to the `META` object and bound by `metadataHash`. |
| `verification` | Removed from the content. Status lives in the registry; a snapshot may be cached in a `STAT` annex. |
| `signature` | Moved to the `SIGN` object. Signing is EIP-712 over the whole content. |
| `issuer.address` | Renamed `issuer.account`. It is always the signer and the record owner. |
| `issuer.verified` | Removed. An issuer cannot assert its own verification. |
| (none) | Added `metadataHash`, `supersedes`, `issuedAt`, `expiresAt`. |
| Optional members omitted | All members present, with empty values where unused. |

## Content hash and notaId

The content layer is hashed as EIP-712 typed data. The JSON object is exactly the EIP-712 `message`, so no byte-level canonicalization takes part in computing the hash.

```
Nota(string version,string type,Chain chain,Resource resource,Issuer issuer,bytes32 metadataHash,bytes32 supersedes,uint64 issuedAt,uint64 expiresAt)
Chain(string name,uint256 chainId,string network)
Issuer(address account,string name,string entityType)
Resource(string identifier,string name,string alias,string description)
```

The EIP-712 domain is:

| Member | Value |
|---|---|
| `name` | `"Notareum"` |
| `version` | `"1.1"` |
| `chainId` | Chain ID of the chain the registry is deployed on |
| `verifyingContract` | Address of `NotareumNotaRegistry` |

```
notaId = keccak256(0x1901 || domainSeparator || hashStruct(Nota))
```

`notaId` is the file's identity in the registry. Because the domain names the registry deployment, a signed mint request cannot be replayed against a different registry or chain. Because `metadataHash` is a member of `Nota`, `notaId` commits to the metadata as well.

`notaId` identifies a file. [`resourceId`](resource-registry.md#identifiers) identifies the resource the file describes. Several files may describe the same resource.

## Metadata

The optional `META` payload is a canonical JSON object of type-specific metadata (`ens`, `tags`, `abi`, `tokenId`, and so on). It is at most 32,768 bytes.

The member name `controlProof` is reserved. When present it carries a native-chain proof that the resource's own key authorizes the issuer, for resources whose control the registry chain cannot check by itself, such as a Solana or Bitcoin address:

```json
{
  "controlProof": {
    "algorithm": "EdDSA",
    "curve": "ed25519",
    "publicKey": "<native public key or address>",
    "message": "Notareum v1.1 control proof | resource: <resourceId> | issuer: <issuer.account>",
    "signature": "<native signature encoding>"
  }
}
```

Validators evaluate this proof during [social verification](verification-engine.md). It binds a resource to an issuer account, not to a single file, so it stays valid when the issuer supersedes the file.

## Signature

```json
{
  "scheme": "eip712-secp256k1",
  "signature": "0x<65 bytes: r, s, v>",
  "signer": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266"
}
```

| Field | Description |
|---|---|
| `scheme` | `"eip712-secp256k1"` for an externally owned account. `"erc1271"` for a contract account on the registry chain. |
| `signature` | For `eip712-secp256k1`: the 65-byte ECDSA signature over `notaId` as `r`, `s`, `v`, with low `s` and `v` equal to 27 or 28. For `erc1271`: the bytes passed to `isValidSignature(notaId, signature)`, at most 4,096 bytes. |
| `signer` | Always equal to `issuer.account`. |

For `eip712-secp256k1`, a reader recovers the signer from the signature and `notaId` and rejects the file on a mismatch. An `erc1271` signature cannot be checked offline; the reader relies on the registry record, which exists only if the gate's on-chain check passed.

Wallets present EIP-712 requests as structured fields, so the issuer sees the type, chain, identifier, and name they are signing. v1.0 signed an opaque string with EIP-191 `personal_sign`; that scheme is removed.

> **Specified, not yet implemented.** The 4,096-byte limit on a signature is in the specification. The reference Conformance Gate and the reference reader do not enforce it yet.

## Registry receipt

```json
{
  "registry": { "chainId": 11155111, "address": "0x..." },
  "notaId": "0x74820ee3bb5ccaf696c2792f648c4e4c931ea37415a3956c381592e00e42da95",
  "resourceId": "0x5e7876f6a775c7aa6499eeea02810c9278554263c4596e5d980d3ea9ce6739f1",
  "ruleset": 1,
  "controlProof": "self",
  "transactionHash": "0x...",
  "blockNumber": 7654321,
  "logIndex": 4,
  "mintedAt": 1795564812
}
```

The registry and transaction values above are placeholders. The registries of the v1.1 testnet deployments are in [Contract Addresses](../reference/contract-addresses.md).

| Field | Description |
|---|---|
| `registry` | The registry deployment that minted the file. `chainId` is greater than 0. |
| `notaId` | Equals the value recomputed from `CONT` under this registry's domain. |
| `resourceId` | Equals the value recomputed from `type`, `chain.chainId`, and `resource.identifier`. |
| `ruleset` | Version of the Conformance Gate ruleset the content passed. |
| `controlProof` | `"self"` or `"claimed"`. See [control proof](minting-and-conformance-gate.md#control-proof). |
| `transactionHash`, `blockNumber`, `logIndex` | Location of the `NotaMinted` event. |
| `mintedAt` | Timestamp of the block that included the mint. |

The receipt is a locator. It proves nothing by itself, because anyone can fabricate one. See the trust rules below.

## Annex objects

A `STAT` object caches the registry status of the file as of a block:

```json
{
  "asOfBlock": 7660000,
  "asOfTime": 1795650000,
  "status": "verified",
  "level": "basic",
  "requestId": 42,
  "approvals": 3,
  "rejections": 0,
  "transactionHash": "0x..."
}
```

`status` is one of `"registered"`, `"pending"`, `"verified"`, `"disputed"`, `"revoked"`, `"superseded"`. The other members describe the most recent resolved social verification request, and are empty when there is none. When a file holds several snapshots, the one with the highest `asOfBlock` is current. A snapshot dated before the mint is rejected.

Any holder of a file may append an annex that records what the registry currently reports. Appending never alters earlier bytes.

## Trust rules for readers

A reader establishes trust in this order:

1. **Parse strictly.** Apply every rejection rule in [Reading a file](#reading-a-file).
2. **Recompute.** Derive `notaId` from `CONT`, check `metadataHash` against `META`, derive `resourceId`, and compare all three with `RCPT`.
3. **Check the signature** as described under [Signature](#signature).
4. **Check the registry deployment.** `RCPT.registry` must match a deployment in the reader's own pinned list of canonical registries. A reader never queries, or extends trust to, a registry address merely because a file names it.
5. **Confirm on-chain.** Call `getNota(notaId)` on the registry. The record must exist, and its `issuer` and `resourceId` must match the file. The record's status and level are authoritative.

Steps 1 through 4 work offline. They show that the file is well-formed, internally consistent, and signed by `issuer.account`. They do not show that it was minted. Only step 5 does.

A reader presents one of the following states and never a stronger one than it has established:

| State | Condition | Presentation |
|---|---|---|
| Invalid | Any of steps 1 through 4 fails | Refuse to load. |
| Unconfirmed | Steps 1 through 4 pass; step 5 not performed | "Not confirmed". Never shown as registered or socially verified, whatever the annexes say. |
| Registered | Record exists; status `REGISTERED` or `PENDING` | Registered. Not socially verified. |
| Socially verified | Status `VERIFIED` | Socially verified, with level. |
| Warning | Status `DISPUTED`, `REVOKED`, or `SUPERSEDED`; or `expiresAt` has passed | Prominent warning. Not offered as a transaction destination without an explicit user override. |

Step 5 is **registry verification**. It is available for every file, to anyone, at the cost of one read call. **Social verification** is the optional further stage in which staked validators attest to the file; `VERIFIED` is its outcome. A registered file is not a verified one, and a reader must not describe a file as verified, without qualification, on the strength of registry verification alone.

Annex snapshots let a reader show the last known state while offline, labelled with its age. They are never treated as current, and a reader that has completed step 5 prefers the registry.

## Reference by URI

Because every file is on the registry, a file can be shared by reference where bytes are inconvenient, such as QR codes, NFC tags, and chat messages:

```
nota:<registry-chain-id>/<notaId>
nota:<alias>
```

A reader resolves the reference against its pinned registry deployment and rebuilds revision 0 from the `NotaMinted` event. An alias resolves to the head file of the issuer who holds the alias. The reader then establishes that file's status like any other. Resolving an alias is not verification.

## Size limits

| Item | Limit |
|---|---|
| Whole file | 65,536 bytes |
| `CONT` payload | 4,096 bytes |
| `META` payload | 32,768 bytes |
| Signature (`SIGN.signature`, decoded) | 4,096 bytes |
| JSON nesting depth (any payload) | 8, counting the top-level object as 1 |

A typical file is 1.2 to 2 KB. The specification's example file is 1,521 bytes and fits in a single binary-mode QR code.

## Legacy v1.0 documents

A file whose first byte is the opening brace of a JSON object is a v1.0 JSON document, not a v1.1 file. A reader may import it as a draft: map its fields onto the v1.1 content layer, have the issuer sign, and mint. A reader never presents a v1.0 document as registered or verified on the strength of its embedded `verification` block.

The TypeScript SDK does this with `ntm.nota.importLegacy()`. See [Migrating from 1.x](../sdks/typescript/migrating-from-1x.md).

## Create and read with the TypeScript SDK

The TypeScript SDK 2.x implements this format. The Python and Rust SDKs implement v1.0 and cannot create or read v1.1 files yet.

```typescript
import { readFile, writeFile } from "node:fs/promises";

// Create: compose, preflight, sign, mint, then write revision 0.
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Example Treasury",
  alias: "example-treasury.nota",
});
await writeFile(minted.fileName, minted.file);

// Read offline: trust rules 1 to 3. The state is always "unconfirmed".
const bytes = new Uint8Array(await readFile(minted.fileName));
const offline = ntm.nota.read(bytes);
console.log(offline.content.resource.identifier, offline.state);

// Verify: all five trust rules, including the registry lookup.
const { standing } = await ntm.nota.verify(bytes);
console.log(standing.state, standing.label);
```

## Security considerations

**One representation.** Signature-spoofing and shadow attacks on signed PDFs work because a signed document can be extended or re-read so that a viewer shows something other than what was signed. The container closes those routes structurally: object numbers are never reused, content-bearing object types are confined to revision 0, every byte belongs to exactly one structure, and JSON payloads have a single canonical serialization.

**No active content.** The format has no scripts, no actions, no embedded files, no compression, no encryption, and no reference that a reader resolves automatically. URLs that appear in metadata are data: a reader does not fetch them without a user action and renders them as plain text.

**Forged receipts and rogue registries.** An offline reader cannot tell a real receipt from a fabricated one, and a file can name any contract as its registry. Nothing is shown as registered before the on-chain check, and the check is made only against registries the reader already trusts.

**Stale annexes.** A `STAT` annex can be truthful when written and wrong a day later, after a revocation. Readers label offline snapshots with their age.

**Everything in the content layer is public.** Minting publishes the content and metadata on-chain permanently. Do not place personal data, secrets, or anything you may need to retract in a `.nota` file. Revocation marks a record; it does not erase it.

**Checksums are not authentication.** CRC-32 and the trailer `digest` detect corruption and truncation. Authenticity comes from the issuer signature and the registry record.

## Related pages

* [Minting and the Conformance Gate](minting-and-conformance-gate.md) for how a file is created
* [Resource Registry](resource-registry.md) for records, succession, and aliases
* [Verification Engine](verification-engine.md) for social verification
* [TypeScript SDK: .nota Files](../sdks/typescript/nota-files.md)
* [Integrating Notareum](../guides/integrating-notareum.md) for building a reader
