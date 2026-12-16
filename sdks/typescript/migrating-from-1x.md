# TypeScript: Migrating from 1.x

`@notareum/sdk` 2.x implements protocol v1.1 (draft). It is not compatible with 1.x, which implemented protocol v1.0, because the protocol itself changed underneath it. This page lists what changed and shows how to move each piece of 1.x code.

## What changed in the protocol

| | v1.0 (SDK 1.x) | v1.1 draft (SDK 2.x) |
|---|---|---|
| The file | A JSON document with a `.nota` extension | A binary container with a JSON content layer inside |
| Creating a file | Build, sign, serialize. Registration was a separate, optional call. | Mint it. The mint transaction passes the content through the Conformance Gate and writes the registry record. Unminted content is a draft, not a file. |
| Signing | EIP-191 over a string built from the `resource` object | EIP-712 over the whole content layer |
| Registry key | `resourceId` | `notaId` for a file. `resourceId` still identifies the resource. |
| Initial status | `UNVERIFIED` | `REGISTERED` (same value, 0). `SUPERSEDED` (5) is new. |
| Verification | One stage | Two stages: registry verification (automatic) and social verification (optional, by validators) |
| Changing a file | `updateResource()` | Mint a successor that names its predecessor in `supersedes` |
| Aliases | `registerAlias()`, or an argument to `register()` | Part of the content; bound when the file is minted. Must end in `.nota`. |

v1.1 files are not readable by v1.0 parsers, and v1.0 JSON documents are not valid v1.1 files. A v1.0 document can be imported as a draft and minted.

## Method by method

| 1.x | 2.x |
|-----|-----|
| `ntm.nota.create(opts)` returned a `NotaBuilder`; `.sign()` used EIP-191; `.serialize()` returned JSON | `await ntm.nota.create(opts)` mints and returns a `MintResult` with `file` (a `Uint8Array`), `notaId`, and more. There is no unminted `.nota` file. |
| `NotaBuilder.validate()`, `.build()` | `ntm.nota.compose(opts)` validates and returns a draft. |
| `ntm.nota.parse(json)`, `validate`, `isValid`, `serialize` | `ntm.nota.read(bytes)` or `ntm.nota.verify(bytes)`. For old JSON documents, `ntm.nota.importLegacy`. |
| `CreateNotaOptions.resourceMetadata` | `CreateNotaOptions.metadata`. It becomes the `META` object, bound by `metadataHash`. |
| `registry.registerResource(type, chainId, identifier, proofHash, alias)` | Removed. Minting is registration. The alias is part of the content. `proofHash` no longer exists. |
| `registry.getResource(resourceId)` returned owner, alias, and status | `registry.getNota(notaId)` returns the file's record. `registry.getResource(resourceId)` returns type, chain, identifier, and the canonical file. Both return `null` when there is nothing. |
| `registry.resolveAlias(alias)` returned a `resourceId` | Returns the `notaId` the alias currently points to. |
| `registry.revokeResource(resourceId)` | `registry.revoke(notaId)` |
| `verification.requestVerification(resourceId, level)`, `submitAttestation(resourceId, ok)` | The same calls, by `notaId`. |
| `verification.getVerificationRequest(id)` returned a request keyed by `resourceId` | The request carries `notaId` and `requestId`, and the call returns `null` for an unknown ID. `getAttestations(notaId)` and `getQuorum(level)` are new. |
| `VerificationStatus.UNVERIFIED` | `NotaStatus.REGISTERED`. `NotaStatus.SUPERSEDED` is new. |
| `staking.unstake()`, `claimStake()`, `getTierThreshold()` | `requestUnstake(amount)`, `completeUnstake()`, `getTierMinimum()`. The 1.x names called functions the contract never had. |
| `ValidatorTier.BRONZE` to `PLATINUM` | `StakingTier.BASIC`, `PROFESSIONAL`, `ENTERPRISE`, `INSTITUTIONAL` |
| `governance.lock()`, `unlock()`, `getTotalSupply()` | `createLock()`, `withdraw(tokenId)`, `getTotalVotingPower()`, `getLockCount()`. Each lock is an NFT with a `tokenId`. |
| `governance.getVotingPower(address)` as one contract call | Same name; now summed over the account's lock NFTs. |
| `fee.getVerificationFee()`, `getAliasFee()`, `getDisputeBond()`, `getFeeCollector()` | Prices live where they are charged: `registry.mintFee()`, `registry.aliasFee()`, `verification.getVerificationFee(level)`. `fee` covers the fee manager's split and rewards. |
| `fee.setVerificationFee()`, `setAliasFee()` | Removed. `fee.setBurnRate()` and `setTreasuryRate()` remain for governance. |
| `ContractAddresses` | Adds an optional `conformanceGate`. |
| Top-level `computeResourceId` | `ntm.registry.computeResourceId(...)`, or `computeNotaResourceId(content)`. |
| A missing record surfaced as a failed call | `getNota` and `getResource` return `null`; `reconstruct` throws `NotaNotFoundError`. `ResourceNotFoundError` is still exported, but no client throws it. |

## Step by step

### 1. Update the package

```bash
npm install @notareum/sdk@^2 ethers
```

2.x is ESM only and needs Node.js 18 or newer and `ethers` 6.13 or newer.

### 2. Point the client at a v1.1 deployment

The 1.x and 2.x SDKs talk to different contracts. `NotareumNotaRegistry` and `NotareumVerificationEngine` have new interfaces, and `NotareumConformanceGate` is new. A 2.x client cannot use a v1.0 deployment.

```typescript
const ntm = Notareum({
  provider,
  signer,
  contracts: { /* the v1.1 addresses; conformanceGate is optional */ },
  confirmations: 1,
});
```

The v1.1 contracts are deployed on four testnets: see [Contract Addresses](../../reference/contract-addresses.md). There is no mainnet deployment.

### 3. Replace create, sign, and serialize with a mint

1.x:

```typescript
// 1.x: removed
const built = await ntm.nota.create(opts).validate().sign(signer);
const json = built.serialize();
```

2.x:

```typescript
const minted = await ntm.nota.create(opts);
await writeFile(minted.fileName, minted.file);   // bytes, not JSON
```

`create` now sends a transaction. If your 1.x code built files without touching the chain, for example in a browser before a wallet was connected, split the flow: `compose` and `ntm.registry.check` need no signature, and you can hold the draft until the issuer is ready to sign and mint. Do not save or share the draft as a `.nota` file.

The options object is nearly the same. `resourceMetadata` is now `metadata`. `issuer`, `supersedes`, `issuedAt`, and `expiresAt` are new and optional. An alias must end in `.nota`, and identifiers must be in their one valid spelling: an EIP-55 checksummed address, a bare CID with no `ipfs://` prefix, a lowercase transaction hash.

### 4. Remove the registration step

Delete every call to `registerResource` and every computation of a `proofHash`. The record exists as soon as `create` or `mint` returns.

```typescript
// 1.x: removed
const proofHash = keccak256(toUtf8Bytes(built.serialize()));
await ntm.registry.registerResource(ResourceType.ADDRESS, 1n, address, proofHash, "alice.nota");
```

```typescript
// 2.x
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: address,
  alias: "alice.nota",
});
```

If the registry charges a mint fee or the mint binds a new alias, approve the NOTA to the registry first. `ntm.registry.quoteMintFees(draft)` returns the amount.

### 5. Replace parse and validate with read and verify

```typescript
// 1.x: removed
const nota = ntm.nota.parse(json);
ntm.nota.validate(nota);
```

```typescript
// 2.x
const { file, standing } = await ntm.nota.verify(bytes);
```

In 1.x a valid signature was the most a parse could tell you, and the file's own `verification` block was whatever its author wrote. In 2.x `verify` reads the registry and returns a `standing` whose `state` is what you may show: `unconfirmed`, `registered`, `socially-verified`, `warning`, or `invalid`. Use `read` only when you cannot reach the registry, and show its result as "Not confirmed".

Change any UI text that called a registered resource "verified". A registered file is not a verified one.

### 6. Switch registry lookups to `notaId`

```typescript
// 1.x
const resourceId = await ntm.registry.resolveAlias("alice.nota");
const info = await ntm.registry.getResource(resourceId);
console.log(info.owner, info.verificationStatus);
```

```typescript
// 2.x
const notaId = await ntm.registry.resolveAlias("alice.nota");
const record = await ntm.registry.getNota(notaId);
if (record !== null) {
  console.log(record.issuer, NotaStatus[record.status], record.controlProof);
}
```

Where 1.x code stored a `resourceId` as the key for a file, store the `notaId`. Keep the `resourceId` when you mean the resource: `headOf(resourceId, issuer)` gives an issuer's current file for it, and `canonicalOf(resourceId)` gives the verified file that speaks for it.

`owner` is now `issuer`. It is fixed at mint and cannot be transferred.

### 7. Update verification calls

The calls keep their names and take a `notaId`.

```typescript
await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
await ntm.verification.submitAttestation(notaId, true);
```

Check `ntm.registry.isVerifiable(notaId)` before requesting. A request is refused when another issuer's file already holds the resource's canonical slot.

### 8. Rename staking, governance, and fee calls

```typescript
// 1.x                                   // 2.x
await ntm.staking.unstake();             await ntm.staking.requestUnstake(amount);
await ntm.staking.claimStake();          await ntm.staking.completeUnstake();
await ntm.staking.getTierThreshold(t);   ntm.staking.getTierMinimum(t);        // local lookup, not a Promise

await ntm.governance.lock(a, d);         await ntm.governance.createLock(a, d);
await ntm.governance.unlock(id);         await ntm.governance.withdraw(tokenId);
await ntm.governance.getTotalSupply();   await ntm.governance.getTotalVotingPower();

await ntm.fee.getAliasFee();             await ntm.registry.aliasFee();
await ntm.fee.getVerificationFee(l);     await ntm.verification.getVerificationFee(l);
```

`ValidatorInfo` has different members in 2.x, matching the contract: `stakedAmount`, `tier`, `accuracyNumerator`, `accuracyDenominator`, `verificationCount`, `rewardsAccrued`, `dailyVerifications`, and `lastResetDay`. Unbonding amounts are read with `getUnbondingRequests(address)`. `getDailyVerificationsRemaining` returns `null`, not a very large number, for the unlimited tier.

### 9. Update error handling

| 1.x | 2.x |
|-----|-----|
| Catch a failed call for a missing record | Check for `null` |
| `ContractCallError` wrapping the raw error | `ContractCallError` with the decoded `revertName` and `revertArgs` |
| `AliasAlreadyTaken` | `ConformanceFailedError` with `rule` 13 |
| Validation errors from `validate()` | `NotaConformanceError` with `rule` and `field` from `compose`; `NotaContainerError` with `code` from `read` |

### 10. Bring old files across

A v1.0 JSON document cannot be converted in place: the issuer has to sign the v1.1 content and mint it.

```typescript
if (ntm.nota.isLegacy(bytes)) {
  const { draft, issues, notes } = ntm.nota.importLegacy(bytes);
  if (issues.length === 0) {
    const minted = await ntm.nota.mint(draft);   // signs as the issuer, then mints
  }
}
```

The import drops the v1.0 `verification` block, the EIP-191 signature, and `issuer.verified`. Verification does not carry over: the new file starts at `REGISTERED` and is verified on its own. Never show a v1.0 document as registered or verified on the strength of what it says about itself. See the legacy documents section of [.nota Files](nota-files.md).

## Removed with no replacement

- `proofHash`. The `notaId` commits to the whole content and the metadata.
- `updateResource()`. Content is immutable; mint a successor.
- `registerAlias()` as a separate call. Mint a successor that carries the alias.
- The `verification` and `signature` blocks and `issuer.verified` inside the file's content. Status is read from the registry.
- The media type `application/vnd.notareum.nota+json`, except as a label for v1.0 documents. v1.1 files are `application/vnd.notareum.nota`.

## Related pages

- [Getting Started](getting-started.md)
- [.nota Files](nota-files.md)
- [Registry](registry.md)
- [API Reference](api-reference.md)
- [SDK Overview](../overview.md)
- [.nota File Format](../../protocol/nota-file-format.md)
- [Minting and the Conformance Gate](../../protocol/minting-and-conformance-gate.md)
