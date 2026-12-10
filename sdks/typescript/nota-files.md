# TypeScript: .nota Files

`NotaFileClient`, reached as `ntm.nota`, creates and reads `.nota` files under protocol v1.1 (draft). Creating a file means minting it. Reading a file means deciding what you are allowed to say about it.

In v1.1 a `.nota` file is a binary container. Revision 0 holds the content layer (`CONT`), optional metadata (`META`), the issuer's signature (`SIGN`), and the registry receipt (`RCPT`). Later revisions, called annexes, append cached status snapshots. See [.nota File Format](../../protocol/nota-file-format.md).

> **Drafts are not files.** Until the mint transaction is final, what you hold is a draft. Do not write a draft with the `.nota` extension and do not hand it to anyone as a `.nota` file.

## The mint flow

`create()` runs every step. Each step is also a method of its own, so you can put a review screen, a wallet prompt, or a relayer between them.

| Step | Call | What happens |
|------|------|--------------|
| 1. Compose | `ntm.nota.compose(input)` | Builds the content layer and canonical metadata and checks every gate rule that can be decided locally. Returns a draft. |
| 2. Preflight | `ntm.registry.check(draft)` | Calls the gate's `check()` as a read, at no cost. |
| 3. Sign | `ntm.nota.sign(draft)` | The issuer signs the content as EIP-712 typed data. The digest is the `notaId`. |
| 4. Mint | `ntm.nota.mint(draft, signature)` | Sends `mint(nota, metadata, signature)` and waits for the configured confirmations. |
| 5. Write | Inside `mint` | Writes revision 0 from the `NotaMinted` event and checks it with the strict reader. |

```typescript
const draft = await ntm.nota.compose({
  type: "contract",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0x...",          // EIP-55 checksummed
  name: "Vault",
  alias: "vault.nota",
});

const preflight = await ntm.registry.check(draft);
if (!preflight.readyToSign) {
  throw new Error(`${preflight.ruleId}: ${preflight.message}`);
}

const fees = await ntm.registry.quoteMintFees(draft);
// The submitter must hold fees.total NOTA and have approved it to the registry.

const signature = await ntm.nota.sign(draft);
const { file, notaId, fileName } = await ntm.nota.mint(draft, signature);
```

## Composing a draft

```typescript
compose(input: CreateNotaOptions | NotaDraftInput): Promise<NotaDraft>
```

`compose` accepts the flat `CreateNotaOptions` shape shown below, or the nested `NotaDraftInput` shape that mirrors the content layer.

```typescript
interface CreateNotaOptions {
  type: string;                 // "address", "transaction", "contract", "ipfs", "nft", "metadata"
  chainName: string;            // lowercase: "ethereum", "bitcoin", "solana"
  chainId: number;              // EIP-155 chain ID of the resource's chain, 0 if it has none
  network?: string;             // "mainnet" (default), "testnet", or "devnet"
  identifier: string;
  name?: string;
  alias?: string;               // for example "alice.nota"; costs aliasFee when newly bound
  description?: string;
  issuer?: string;              // defaults to the configured signer's address
  issuerName?: string;
  issuerEntityType?: "" | "individual" | "organization";
  metadata?: Record<string, unknown> | null;
  supersedes?: string;          // defaults to the issuer's current file for the resource
  issuedAt?: number;            // Unix seconds; defaults to the registry chain's clock
  expiresAt?: number;           // Unix seconds; defaults to 0, no expiry
}
```

What `compose` does for you:

- Normalizes every string to Unicode NFC and writes `issuer.account` with its EIP-55 checksum.
- Serializes `metadata` as canonical JSON and sets `metadataHash`.
- Fills every member the content layer requires. Members you leave out take their empty value.
- With a registry configured, takes `issuedAt` from the registry chain's clock instead of the local one, and sets `supersedes` to the issuer's current file for the resource (`headOf`). The gate requires a successor to name that file.
- Validates the result against the gate rules that can be decided locally: G1 through G7, with the Content Safety Rules T1 through T6 standing in for G3. The time window (G8) and the rules that depend on registry state (G10 through G13) are checked by the preflight.

It throws `NotaConformanceError`, carrying the `rule` and the `field`, when the content would be refused.

The result is a `NotaDraft`: `content` (the content layer, which is exactly the EIP-712 message) and `metadata` (the canonical bytes, or `null`).

Identifier spellings are strict. Each resource has one valid spelling: an EIP-55 address for `address` and `contract` on EVM chains, `0x` plus 64 lowercase hex digits for `transaction`, an address, a slash, and a decimal token ID for `nft`, a bare CID for `ipfs` (no `ipfs://` prefix), and a URI for `metadata`. Names and descriptions may not contain `://` or `0x` followed by eight or more hex digits. The full rules are in [Minting and the Conformance Gate](../../protocol/minting-and-conformance-gate.md).

## Signing

```typescript
sign(draft: NotaDraft | NotaContent, signer?: Signer): Promise<NotaSignature>
```

The issuer signs the content as EIP-712 typed data under the registry's domain (name `Notareum`, version `1.1`, the registry chain's ID, and the registry address). The wallet shows the type, chain, identifier, and name as structured fields. The signer must be `issuer.account`; otherwise `sign` throws `NotaSignatureError`.

`sign` signs as an externally owned account. For a contract account, obtain its ERC-1271 signature from the account and pass the bytes to `mint`.

### Signing with another wallet library

`typedData` returns the request in the shape `eth_signTypedData_v4`, wagmi, and viem take. `signatureFromWallet` turns the wallet's answer into a `NotaSignature` and checks that it is the issuer's.

```typescript
import { mintArguments, NotareumNotaRegistryABI } from "@notareum/sdk";

const draft = await ntm.nota.compose({ ...input, issuer: account });
const typed = await ntm.nota.typedData(draft);   // domain, types, primaryType, message
const raw = await walletClient.signTypedData({ account, ...typed });
const signature = await ntm.nota.signatureFromWallet(raw, draft);

const hash = await walletClient.writeContract({
  address: registryAddress,
  abi: NotareumNotaRegistryABI,
  functionName: "mint",
  args: mintArguments(draft, signature),
});

const minted = await ntm.nota.fromTransaction(hash); // waits, then writes the file
```

The same building blocks are exported without a client for fully offline use: `composeNotaDraft`, `notaTypedData`, `signatureFromWallet`, `mintArguments`, `findNotaMintedLog`, and `notaFileFromMintLog`.

## Minting

```typescript
mint(draft: NotaDraft, signature?: NotaSignature | string, options?: MintOptions): Promise<MintResult>
create(input: CreateNotaOptions | NotaDraftInput, options?: MintOptions): Promise<MintResult>
fromTransaction(transactionHash: string, options?: MintOptions & { notaId?: string }): Promise<MintResult>
```

- `mint` submits a draft. When `signature` is left out, the configured signer signs as the issuer first. It runs the signed preflight, simulates the transaction, sends it, waits, and writes the file.
- `create` is `compose`, `check`, `sign`, and `mint` in one call. The configured signer is both the issuer and the submitter. It throws before anything is signed if the content is refused.
- `fromTransaction` writes the file of a mint that something else sent: a wallet library or a relayer.

`MintOptions` has two members: `confirmations`, which overrides the client's confirmation depth for this mint, and `timeout`, a number of milliseconds after which the SDK stops waiting.

```typescript
interface MintResult {
  notaId: string;
  resourceId: string;
  transactionHash: string;
  blockNumber: number;
  file: Uint8Array;   // revision 0 of the container; save it with the .nota extension
  nota: NotaFile;     // the same file as read back by the strict reader
  fileName: string;   // the alias if there is one, otherwise the start of the notaId plus ".nota"
}
```

**Relayed minting.** The account that submits the transaction need not be the issuer. The record's owner is `issuer.account`, established by the signature. Collect the issuer's signature in one place, then call `mint(draft, signature)` on a client whose signer is the relayer. The relayer pays the gas and the fees.

**Finality.** A file written before its mint is final can end up with a receipt that points at nothing after a reorganization. Set `confirmations` to the depth you treat as final on the registry chain.

**Fees.** The registry collects `mintFee` and, for a newly bound alias, `aliasFee` from the submitter. A missing allowance surfaces as a `ContractCallError` with `revertName` equal to `"ERC20InsufficientAllowance"` during simulation, before anything is sent.

## Changing a file

Content is immutable once minted. To change a name, a description, or the metadata, mint a successor for the same resource from the same issuer. `compose` sets `supersedes` to the current file, so the call looks like any other:

```typescript
const next = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Treasury (operations)",
  alias: "example-treasury.nota",   // the same alias is kept at no charge
});
```

A `REGISTERED` predecessor becomes `SUPERSEDED` at once. A `VERIFIED` predecessor stays `VERIFIED` and canonical until the successor is itself verified. A file that is `PENDING` or `DISPUTED` cannot be superseded until that process ends; the mint fails with gate rule G11.

## Reading a file

Three methods read a file. They differ in how much they establish.

| Method | Trust rules applied | Needs a registry | Result |
|--------|---------------------|------------------|--------|
| `read(bytes, options?)` | 1 to 3: strict parse, recompute the identifiers, check the signature. Rule 4 only when `options.trustedRegistries` is given. | No | A `NotaFile`. Always `unconfirmed`. |
| `open(bytes)` | 1 to 4: also checks that the file's registry is the configured one or one of `trustedRegistries`. | Only to know its own deployment | A `NotaFile`. Still `unconfirmed`. |
| `verify(bytes)` | 1 to 5: also reads the record from the registry. | Yes | The `NotaFile` and a `NotaStanding`. |

```typescript
read(file: Uint8Array, options?: ReadNotaOptions): NotaFile
open(file: Uint8Array): Promise<NotaFile>
verify(file: Uint8Array): Promise<NotaVerification>   // { file, standing }
```

```typescript
const { file, standing } = await ntm.nota.verify(bytes);

if (standing.state === "socially-verified") {
  show(`Socially verified (${standing.level})`, file.content.resource.identifier);
} else if (standing.state === "registered") {
  show("Registered. Not socially verified.", file.content.resource.identifier);
} else {
  warn(standing.label, standing.notes);
}
```

There is no lenient mode. A file that breaks any container or content rule throws `NotaContainerError` or `NotaConformanceError`; the SDK never repairs or partially loads a file. A file that names a registry this client does not trust throws `UntrustedRegistryError`: a reader must not query a registry merely because a file names it.

### Standing states

`verify` returns a `standing` whose `state` is the strongest thing a reader may present.

| `standing.state` | When | Presentation |
|------------------|------|--------------|
| `unconfirmed` | The file is well formed and signed, but the registry was not consulted or could not be reached. `standing.notes` says why. | "Not confirmed". Never as registered or verified, whatever the file's annexes say. |
| `registered` | The registry holds the record, with status `REGISTERED` or `PENDING`. | "Registered. Not socially verified." |
| `socially-verified` | Status `VERIFIED`. | "Socially verified", with `standing.level`. |
| `warning` | Status `DISPUTED`, `REVOKED`, or `SUPERSEDED`, or `expiresAt` has passed. | A prominent warning. Do not offer the resource as a transaction destination without an explicit user override. |
| `invalid` | The registry has no record for the file, or the record names a different issuer or resource. The receipt was fabricated. | Refuse to load. |

`standing` also carries:

| Member | Meaning |
|--------|---------|
| `label` | One line for the state, in the specification's wording. |
| `notes` | Why the state is `invalid` or `warning`, and anything else the user must be told. |
| `confirmed` | `true` once the registry record was found and matched the file. |
| `record` | The registry record, when confirmed. |
| `status` | The record's `NotaStatus`, when confirmed. |
| `level` | `"basic"`, `"enhanced"`, or `"institutional"` while the status is `VERIFIED`. |
| `controlProof` | `"self"` when the gate established that the issuer controls the resource, `"claimed"` when the issuer only asserts it. Show the two differently. |
| `expired` | `true` when `expiresAt` has passed. |
| `canonical` | `true` when the file is the canonical file for its resource. `null` when that was not established. |
| `supersededBy` | The `notaId` of a successor the issuer has minted, or `null`. |

If you have already read the record yourself, `deriveNotaStanding(file, evidence)` makes the same decision as a pure function.

### What a read returns

A `NotaFile` exposes the parsed container:

| Member | Meaning |
|--------|---------|
| `content` | The content layer: `version`, `type`, `chain`, `resource`, `issuer`, `metadataHash`, `supersedes`, `issuedAt`, `expiresAt`. |
| `metadata`, `metadataBytes` | The parsed `META` payload and its bytes, or `null`. |
| `signature` | The `SIGN` payload: `scheme`, `signature`, `signer`. |
| `receipt` | The `RCPT` payload: `registry`, `notaId`, `resourceId`, `ruleset`, `controlProof`, `transactionHash`, `blockNumber`, `logIndex`, `mintedAt`. |
| `notaId`, `resourceId` | Recomputed from the content. They equal the values in the receipt. |
| `signatureVerified` | `true` when the signer was recovered from the signature. `false` for `erc1271`, which cannot be checked offline. |
| `registryPinned` | `true` when the receipt's registry matched a pinned list. |
| `annexObjects`, `statusSnapshot` | The `STAT` snapshots in the file, and the one with the highest `asOfBlock`. |
| `fileHash` | `keccak256` of the whole file. |
| `state` | Always `"unconfirmed"`. An offline read cannot establish more. |

The receipt is a locator, not a proof, and a status snapshot is a cached copy of registry state, not current state. Label a snapshot with its `asOfTime` if you show it offline, and prefer the registry as soon as you can reach it.

## Recovering a file from the chain

The `NotaMinted` event carries everything in revision 0, so any file can be rebuilt from its `notaId`. The result is byte-identical to the file the issuer's SDK wrote.

```typescript
const bytes = await ntm.registry.reconstruct(notaId, { fromBlock: deploymentBlock });
```

See [Registry](registry.md).

## Annexes

An annex appends a `STAT` snapshot of what the registry reported at a block. Appending never changes earlier bytes. The SDK exports the functions as top-level helpers; the client does not append annexes on its own.

```typescript
import { appendAnnex, buildStatusSnapshot, collapseAnnexes, NotaStatus } from "@notareum/sdk";

const snapshot = buildStatusSnapshot({
  asOfBlock: blockNumber,
  asOfTime: blockTimestamp,
  status: NotaStatus.REGISTERED,
});

const withAnnex = appendAnnex(file, [{ type: "STAT", snapshot }]);
const tidy = collapseAnnexes(withAnnex);   // revision 0 plus the newest snapshot only
```

A snapshot with status `verified` must also describe the resolved request (`level`, `requestId`, `approvals`, `rejections`, and the resolving `transactionHash`) through the `request` member of the input.

## Legacy v1.0 documents

A v1.0 `.nota` file is a JSON document. It is not a v1.1 file, and it must never be shown as registered or verified on the strength of its embedded `verification` block. The SDK can import one as a draft.

```typescript
isLegacy(file: Uint8Array | string): boolean
importLegacy(document: string | Uint8Array, options?: LegacyImportOptions): LegacyImport
```

```typescript
if (ntm.nota.isLegacy(bytes)) {
  const { draft, issues, notes } = ntm.nota.importLegacy(bytes);
  // notes: what was changed while mapping. issues: what stops the draft from being minted.
  if (issues.length === 0) {
    const minted = await ntm.nota.mint(draft);   // signs as the issuer, then mints
  }
}
```

The import maps `resource.metadata` to the `META` payload, takes `issuer.address` (or, failing that, the v1.0 signer) as `issuer.account`, removes an `ipfs://` prefix, rewrites an EVM address with its checksum, and gives every omitted member its empty value. It drops the v1.0 `verification` block, the EIP-191 signature, and `issuer.verified`. The draft is not signed and not minted.

Two details to watch:

- `issuedAt` is the import time on the local clock unless you pass `options.issuedAt`. The gate compares it with the registry chain's clock.
- `supersedes` is empty. If the issuer already has a file for the resource, compose a successor with the imported values instead of minting the draft as it stands.

v1.0 accepted content that v1.1 refuses, so a non-empty `issues` list is normal for some documents. Each issue names the `rule`, the `field`, and a `message`.

## Errors

| Error | When |
|-------|------|
| `NotaConformanceError` | Content the gate would refuse, found locally, or a payload that does not match its schema. Carries `rule` (`G1` to `G9`, `T1` to `T6`, `SCHEMA`, `NFC`, `SIGNATURE`, `RECEIPT`, `REGISTRY`, `ANNEX`) and `field`. |
| `ConformanceFailedError` | The gate or the registry refused the content on-chain. Carries `rule` (1 to 13), `ruleId`, and `requirement`. |
| `NotaContainerError` | The strict reader rejected a file. Carries `code`, and `offset` when there is one. |
| `NotaSignatureError` | Signing failed, the signature is malformed, or the signer is not the issuer. |
| `UntrustedRegistryError` | A file names a registry that is not pinned. Carries `registry`. |
| `NotaParseError` | `importLegacy` was given something that is not a v1.0 JSON document. |
| `SignerRequiredError`, `ConfigurationError` | A write without a signer; a method that needs a registry or an issuer that was not configured. |

## Related pages

- [Registry](registry.md)
- [Verification](verification.md)
- [API Reference](api-reference.md)
- [Migrating from 1.x](migrating-from-1x.md)
- [.nota File Format](../../protocol/nota-file-format.md)
- [Minting and the Conformance Gate](../../protocol/minting-and-conformance-gate.md)
- [Your First .nota File](../../guides/your-first-nota-file.md)
