# TypeScript: Registry

`RegistryClient`, reached as `ntm.registry`, wraps `NotareumNotaRegistry` and its Conformance Gate under protocol v1.1 (draft). The registry holds one record per minted file, keyed by `notaId`, and tracks for each resource which file is canonical. There is no separate registration step: minting is registration.

Two identifiers appear throughout:

| Identifier | Identifies | How it is computed |
|------------|------------|--------------------|
| `notaId` | One minted file | The EIP-712 digest of the content layer under the registry's domain |
| `resourceId` | One blockchain resource | `keccak256(abi.encodePacked(uint8(resourceType), uint256(chainId), bytes(identifier)))` |

## Minting

Most applications mint through `ntm.nota.create()` or `ntm.nota.mint()`, described in [.nota Files](nota-files.md). The registry client holds the calls that talk to the contracts.

### Preflight

```typescript
check(draft: NotaDraft, signature?: NotaSignature | string): Promise<PreflightResult>
```

`check` runs the gate's `check()` as a read call. It costs nothing and changes nothing.

- Without a signature, look at `readyToSign`. The gate evaluates the signature rule (G9) last, so a preflight that fails only on G9 has passed every other rule and the content is ready for the issuer to sign.
- With a signature, look at `ok`. It means the mint will be admitted.

```typescript
interface PreflightResult {
  ok: boolean;                 // every rule passed, the signature included
  readyToSign: boolean;        // every rule except G9 passed
  rule: number | null;         // 1 (G1) through 13 (G13), or null
  ruleId: string | null;       // "G8" and so on
  message: string | null;      // what the failed rule requires
  notaId: string;              // the file's identity under this registry's domain
  resourceId: string;
  controlProof: "self" | "claimed" | null;   // known only when ok
}
```

A refusal is returned, not thrown. `check` throws only when the call fails for another reason.

> **Specified, not yet implemented.** The specification caps a signature at 4,096 bytes under gate rule G2, so that a contract account's signature can never push a file past the 65,536-byte limit. The reference gate does not enforce the cap yet.

### Quoting fees

```typescript
quoteMintFees(draft: NotaDraft): Promise<MintFees>   // { mintFee, aliasFee, total }
```

The registry collects fees from the account that submits the mint, which may be a relayer. `mintFee` is charged on every mint and is 0 initially. `aliasFee` is charged only when the mint binds an alias that is not bound yet; a successor that keeps its alias pays nothing for it. The submitter must hold `total` NOTA and have approved it to the registry.

```typescript
import { Contract } from "ethers";
import { NotareumNOTATokenABI } from "@notareum/sdk";

const fees = await ntm.registry.quoteMintFees(draft);
if (fees.total > 0n) {
  const nota = new Contract("0x...", NotareumNOTATokenABI, signer);   // the NOTA token
  await (await nota.approve(ntm.registry.address, fees.total)).wait();
}
```

`mintFee()` and `aliasFee()` read the two current prices directly, as `bigint` values in NOTA with 18 decimals.

### Sending the mint

```typescript
mint(draft: NotaDraft, signature: NotaSignature | string, options?: MintOptions): Promise<MintResult>
mintedFromTransaction(transactionHash: string, options?: MintOptions & { notaId?: string }): Promise<MintResult>
```

`mint` runs the signed preflight, simulates the transaction, sends `mint(nota, metadata, signature)`, waits for the configured number of confirmations, and writes revision 0 of the container from the `NotaMinted` event. The configured signer submits and pays. It need not be the issuer: the record's owner is `issuer.account`, established by the signature.

It throws `ConformanceFailedError` when a gate rule fails and `ContractCallError` for any other revert, such as a fee the submitter cannot pay.

`mintedFromTransaction` is the last step alone, for a mint that a wallet library or a relayer sent. `ntm.nota.fromTransaction` calls it.

## Reading records

```typescript
getNota(notaId: string): Promise<NotaRecord | null>
getResource(resourceId: string): Promise<ResourceRecord | null>
```

`getNota` returns the registry's record of a file, or `null` if the `notaId` was never minted. The record's status and level are authoritative; a file's own annexes are not.

```typescript
interface NotaRecord {
  notaId: string;
  resourceId: string;
  issuer: string;              // signed the content and owns the record; fixed at mint
  metadataHash: string;
  supersedes: string;          // the file this one replaced, or the zero hash
  supersededBy: string;        // the successor, or the zero hash
  status: NotaStatus;          // REGISTERED, PENDING, VERIFIED, DISPUTED, REVOKED, SUPERSEDED
  level: VerificationLevel;    // meaningful only while status is VERIFIED
  controlProof: "self" | "claimed";
  ruleset: number;             // the gate ruleset that admitted the file
  mintedAt: number;            // Unix seconds
  expiresAt: number;           // Unix seconds, 0 for no expiry
  updatedAt: number;           // Unix seconds
}
```

`getResource` returns what the registry knows about a resource, or `null` if no file has been minted for it.

```typescript
interface ResourceRecord {
  resourceId: string;
  resourceType: number;            // uint8 type ID
  typeName: string | undefined;    // "address" and so on, when the ID is known locally
  chainId: bigint;
  identifier: string;
  canonical: string;               // the VERIFIED, unexpired file for the resource, or the zero hash
}
```

The record does not store names or descriptions. `notaId` commits to them and the `NotaMinted` event carries them; use `reconstruct` to get the file.

```typescript
import { NotaStatus } from "@notareum/sdk";

const record = await ntm.registry.getNota(notaId);
if (record === null) {
  console.log("Never minted on this registry.");
} else {
  console.log(NotaStatus[record.status], record.controlProof, record.issuer);
}
```

## Head and canonical files

```typescript
headOf(resourceId: string, issuer: string): Promise<string>
canonicalOf(resourceId: string): Promise<string>
isLive(notaId: string): Promise<boolean>
isVerifiable(notaId: string): Promise<boolean>
canonicalHeldByOther(notaId: string): Promise<boolean>
```

- **Head.** An issuer has at most one open file per resource. `headOf` returns its `notaId`, or the zero hash. The head may have expired.
- **Canonical.** A resource has one canonical slot, held by at most one file: the `VERIFIED`, unexpired one. `canonicalOf` returns it, or the zero hash.
- `isLive` is `true` while a file is `REGISTERED`, `PENDING`, `VERIFIED`, or `DISPUTED` and has not expired.
- `isVerifiable` is `true` when a social verification request may be opened for a file: it is `REGISTERED`, not expired, its issuer's head, and no other issuer holds the resource's canonical slot.
- `canonicalHeldByOther` is `true` when a live file of another issuer holds the canonical slot of the file's resource.

Anyone can mint a file about any resource, so the existence of a file says nothing about who controls the resource. Three signals do: `controlProof` is `"self"`, the file is `VERIFIED`, or the file is canonical for its resource.

## Aliases

```typescript
resolveAlias(alias: string): Promise<string>
aliasInfo(alias: string): Promise<AliasBinding | null>
```

An alias such as `alice.nota` is bound to a pair of `resourceId` and issuer. It is registered by minting a file whose `alias` is set; there is no separate call. An alias must match `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota`: lowercase letters, digits, and inner hyphens, followed by `.nota`. A pair has at most one alias. An alias is permanent and cannot be transferred.

`resolveAlias` returns the `notaId` the alias currently points to, which is the holder's head file for the resource, or the zero hash. `aliasInfo` returns the binding (`alias`, `resourceId`, `owner`, `notaId`), or `null` when the alias is unbound.

```typescript
const notaId = await ntm.registry.resolveAlias("example-treasury.nota");
const record = await ntm.registry.getNota(notaId);
```

Resolving an alias is not verification. Establish the file's status like any other before you show or use it.

## Revoking

```typescript
revoke(notaId: string): Promise<string>   // transaction hash
```

Only the issuer may revoke, and only while the file is `REGISTERED` or `VERIFIED`. A file that is `PENDING` or `DISPUTED` cannot be revoked until that process ends. Revocation marks the record `REVOKED`; the record and the published content stay on-chain permanently.

## Reconstructing and listing files

```typescript
reconstruct(notaId: string, range?: LogRange): Promise<Uint8Array>
listMinted(filter?: { issuer?: string; resourceId?: string } & LogRange): Promise<MintedNota[]>
```

`reconstruct` rebuilds a file from its `NotaMinted` event, given only its `notaId`. The result is byte-identical to the file the issuer's SDK wrote. This is how a lost file is recovered and how a `nota:` reference is resolved. It throws `NotaNotFoundError` when no event is found in the range.

`listMinted` returns decoded `NotaMinted` events, newest first, optionally for one issuer or one resource. It reads logs directly and is not an index: the range it can cover is whatever the RPC endpoint allows.

`LogRange` has `fromBlock` (default 0) and `toBlock` (default `"latest"`). On a public RPC endpoint, pass the registry's deployment block as `fromBlock`.

```typescript
const mine = await ntm.registry.listMinted({ issuer: await signer.getAddress(), fromBlock });
for (const m of mine) {
  console.log(m.notaId, m.type, m.identifier, m.alias);
}

const bytes = await ntm.registry.reconstruct(mine[0].notaId, { fromBlock });
```

## Computing identifiers

```typescript
computeResourceId(resourceType: number, chainId: number | bigint, identifier: string): string
computeResourceIdOnChain(resourceType: number, chainId: number | bigint, identifier: string): Promise<string>
computeNotaId(content: NotaContent): Promise<string>
hashNota(content: NotaContent): Promise<string>
```

`computeResourceId` and `computeNotaId` compute the value locally; `computeNotaId` needs only the registry's chain ID and address for the EIP-712 domain. `computeResourceIdOnChain` and `hashNota` ask the registry, and agree with the local results. Resource type IDs run from 0 through 254.

```typescript
import { ResourceType } from "@notareum/sdk";

const resourceId = ntm.registry.computeResourceId(ResourceType.ADDRESS, 1, "0x...");
const canonical = await ntm.registry.canonicalOf(resourceId);
```

The identifier must be in its one valid spelling, for example the EIP-55 checksummed form of an address. A different spelling gives a different `resourceId`.

## Deployment and gate

```typescript
deployment(): Promise<RegistryDeployment>   // { chainId, address }
conformanceGate(): Promise<string>
ruleset(): Promise<number>
chainTime(): Promise<number>
isContractAccount(account: string): Promise<boolean>
```

- `deployment` is the registry deployment content is signed under, and the entry on this client's pinned list.
- `conformanceGate` is the address of the gate mints currently pass through. It is read from the registry unless you configured one.
- `ruleset` is the gate ruleset stored in each record the gate admits.
- `chainTime` is the registry chain's clock in Unix seconds. The gate compares `issuedAt` and `expiresAt` with this clock, not the local one.
- `isContractAccount` is `true` when the account has code on the registry chain. The gate checks such an account's signature through ERC-1271.

> **Specified, not yet implemented.** The specification gives gate replacement a role of its own, `ROLE_GATE_ADMIN`, with a 7-day execution delay. In the reference contracts `setConformanceGate` still answers to `ROLE_PROTOCOL_ADMIN`.

## Resource types

```typescript
isValidResourceType(typeId: number): Promise<boolean>
getResourceTypeName(typeId: number): Promise<string>
addResourceType(typeId: number, name: string): Promise<string>     // governance
removeResourceType(typeId: number): Promise<string>                // governance
```

The six built-in types are `address` (0), `transaction` (1), `contract` (2), `ipfs` (3), `nft` (4), and `metadata` (5). Governance can add more. If you work with a governance-added type, register it locally with `registerResourceType(typeId, name)` so that `compose` and the reader recognize the name.

## Using the client on its own

```typescript
import { RegistryClient } from "@notareum/sdk";

const registry = new RegistryClient("0x...", provider, signer, {
  confirmations: 2,
});
```

The fourth argument takes `conformanceGate`, `confirmations`, `chainId`, and `pollingInterval`. The signer is optional; without it, `mint` and `revoke` throw `SignerRequiredError`.

## Related pages

- [.nota Files](nota-files.md)
- [Verification](verification.md)
- [API Reference](api-reference.md)
- [Resource Registry](../../protocol/resource-registry.md)
- [Minting and the Conformance Gate](../../protocol/minting-and-conformance-gate.md)
- [NotaRegistry contract](../../smart-contracts/nota-registry.md)
- [Registering a Resource](../../guides/registering-a-resource.md)
