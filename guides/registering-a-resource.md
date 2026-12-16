# Registering a Resource

Under protocol v1.1 (draft) there is no separate registration step. A `.nota` file is created by **minting** it, and the mint is the registry record. So "registering a resource" means minting a file that describes it.

[Your First .nota File](your-first-nota-file.md) did this in one call with `ntm.nota.create()`. This guide takes the same flow apart: compose, preflight, fees, sign, mint. It then covers what comes after: looking a file up, replacing it, and revoking it.

Examples use the TypeScript SDK 2.x and reuse `provider`, `signer`, `contracts`, and `ntm` from the [Quick Start](../getting-started/quickstart.md). The Python and Rust SDKs implement v1.0 and cannot mint.

## What minting gives you

- **A record.** The registry stores one record per file, keyed by the file's `notaId`. The record's owner is the issuer named in the content. It is fixed at mint and cannot be transferred.
- **A baseline anyone can check.** The content passed the on-chain Conformance Gate, so it is well formed, contains no active content, and is signed by its issuer. This is registry verification, and every file has it.
- **Recoverability.** The mint event carries everything in the file. A lost file can be rebuilt from the chain, byte for byte, from its `notaId` alone.
- **An alias, if you want one.** A name such as `acme-vault.nota` can be registered in the same transaction.
- **A lifecycle.** The issuer can replace the file with a successor or revoke it.

What minting does not give you is social verification. A minted file has the status `REGISTERED`. It is not `VERIFIED` until validators approve it, which is a separate, optional step.

## Prerequisites

- A deployment of the Notareum contracts: one of the [testnets](../reference/contract-addresses.md), or a local one from the [contracts repository](https://github.com/notareum/contracts).
- An account with gas on the registry chain to submit the transaction.
- NOTA for the fees, if any apply: `mintFee` is 0 initially, and `aliasFee` is charged when the mint registers a new alias.

## The flow

```mermaid
flowchart LR
    A[Compose] --> B[Preflight: check]
    B --> C[Quote and approve fees]
    C --> D[Sign: EIP-712]
    D --> E[mint transaction]
    E --> F{Conformance Gate}
    F -->|refused| X[Reverts. No file exists]
    F -->|passes| G[Record: REGISTERED]
    G --> H[Write the .nota file]
```

## Step 1: Compose a draft

```typescript
const draft = await ntm.nota.compose({
  type: "contract",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed", // EIP-55 checksum required
  name: "Acme Vault v2",
  description: "ERC-4626 vault operated by Acme DAO",
  alias: "acme-vault.nota",
  issuerName: "Acme DAO",
  issuerEntityType: "organization",
  metadata: { sourceRepo: "github.com/acme/contracts" },
});

console.log(draft.content);
```

`compose` builds the content layer and the canonical metadata bytes and checks them locally. It also fills in three things for you:

- `issuer` defaults to the configured signer's address.
- `issuedAt` is taken from the registry chain's clock.
- `supersedes` is set to the issuer's current file for this resource, if there is one. The gate requires a successor to name the file it replaces.

If something does not conform, `compose` throws a `NotaConformanceError` that names the rule and the field. The rules most often hit:

| Rule | What it requires |
|---|---|
| G4, identifier grammar | An EVM address carries its EIP-55 checksum. A transaction hash is `0x` and 64 lowercase hex digits. An NFT is an address, `/`, and a decimal token ID. An IPFS identifier is a bare CID with no `ipfs://` prefix. |
| G5, alias grammar | An alias is lowercase letters, digits, and hyphens, followed by `.nota`. |
| G6, display strings | `name`, `description`, and `issuerName` contain no `://`, nothing that looks like an address, no leading or trailing space, and no double spaces. |
| G2, field limits | `name` and `issuerName` are at most 64 bytes, `description` 512, metadata 32,768. |

The result is a **draft**. A draft is not a `.nota` file. Do not save it or share it with the `.nota` extension.

## Step 2: Preflight

```typescript
const preflight = await ntm.registry.check(draft);

if (!preflight.readyToSign) {
  throw new Error(`${preflight.ruleId}: ${preflight.message}`);
}
console.log("notaId will be:", preflight.notaId);
```

`check` calls the gate as a read, so it costs nothing. It evaluates the rules that need the chain: whether the content was already minted, whether `supersedes` is right, whether the resource or issuer is denylisted, and whether the alias is free. The gate evaluates the signature rule last, so an unsigned draft with `readyToSign` has passed every other rule.

## Step 3: Quote and approve the fees

The registry collects fees in NOTA from the account that *submits* the mint.

```typescript
import { Contract } from "ethers";

const fees = await ntm.registry.quoteMintFees(draft); // { mintFee, aliasFee, total }

if (fees.total > 0n) {
  const nota = new Contract(
    contracts.notaToken,
    ["function approve(address spender, uint256 amount) returns (bool)"],
    signer,
  );
  await (await nota.approve(ntm.registry.address, fees.total)).wait();
}
```

- `mintFee` is charged on every mint. It is 0 NOTA initially and can never exceed 10 NOTA.
- `aliasFee` is charged only when the mint binds an alias that is not bound yet. It is set by governance.

If the allowance is missing, the SDK reports it before sending anything: a `ContractCallError` whose `revertName` is `ERC20InsufficientAllowance`.

## Step 4: Sign

```typescript
const signature = await ntm.nota.sign(draft);
```

The issuer signs the content as EIP-712 typed data. A wallet shows the request as structured fields (type, chain, identifier, name), not as an opaque string. The digest of the request is the file's `notaId`. Because the signing domain names the registry's chain and address, the signature cannot be replayed against another registry.

`sign` signs as an externally owned account. For a contract account such as a multisig, obtain its ERC-1271 signature and pass those bytes to `mint` instead.

## Step 5: Mint

```typescript
import { writeFile } from "node:fs/promises";

const minted = await ntm.registry.mint(draft, signature);
await writeFile(minted.fileName, minted.file);

console.log("notaId:", minted.notaId);
```

`mint` runs the signed preflight, simulates the transaction, sends it, waits for the configured number of confirmations, and writes the container from the `NotaMinted` event. The file is `REGISTERED` from that moment.

A signed draft does not keep. The gate accepts a mint only within 24 hours of `issuedAt`, so sign and mint in the same session.

> **Finality.** A file written before its mint is final can end up with a receipt that points at nothing after a chain reorganization. Set `confirmations` in `Notareum({ ... })` to the depth you consider final on the registry chain. The default is 1.

## `SELF` and `CLAIMED`

The signature shows who issued the file. Whether the issuer controls the *resource* is a separate question, and the gate records its answer in the file's control proof:

| Control proof | Meaning | When |
|---|---|---|
| `SELF` | The gate established on-chain that the issuer controls the resource. | The type is `address`, the chain has an EIP-155 chain ID, and the identifier is the issuer's own account. |
| `CLAIMED` | The issuer asserts an association with the resource. Nothing on-chain establishes it. | Every other case: a contract, an NFT, a transaction, someone else's address, any non-EVM resource. |

The vault file above is `CLAIMED`. That is not a defect. It is the normal state of a contract. It does mean a reader will say so, and it is what validators examine if you request social verification: they look for evidence such as the contract's deployer or owner.

For a contract account, `SELF` applies only when the address is on the registry chain itself, because a contract's signature can only be checked where the contract is deployed.

## Looking a file up

Anyone can read the registry. No signer is needed.

```typescript
// By notaId
const record = await ntm.registry.getNota(minted.notaId);
console.log(record?.status, record?.controlProof, record?.issuer);

// By alias: returns the notaId the alias currently points to
const notaId = await ntm.registry.resolveAlias("acme-vault.nota");

// Rebuild the file from the chain
const bytes = await ntm.registry.reconstruct(notaId);
const { file, standing } = await ntm.nota.verify(bytes);
console.log(standing.label);
```

`getNota` returns `null` when the `notaId` was never minted. `resolveAlias` returns the zero hash when the alias is unbound. Resolving an alias is not verification: always establish the status of the file it points to.

## Aliases

- An alias is bound to a pair: one issuer's files about one resource. It resolves to that issuer's current file for the resource.
- It must match `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota`. Lowercase ASCII only, so that two aliases cannot look alike.
- It is first come, first served, permanent, and not transferable. A claim has at most one alias.
- A pending mint reveals the alias it is about to register, and someone watching can try to take it first. For a contested name, submit through a private transaction relay.

## Changing a file: mint a successor

Minted content is immutable. To change a name, a description, or metadata, mint a new file for the same resource. `compose` sets `supersedes` to your current file automatically.

```typescript
const next = await ntm.nota.create({
  type: "contract",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed",
  name: "Acme Vault v2",
  description: "ERC-4626 vault operated by Acme DAO. Audited in 2026.",
  alias: "acme-vault.nota", // already bound to this claim: no fee
  issuerName: "Acme DAO",
  issuerEntityType: "organization",
});
```

What happens to the old file depends on its status:

- If it was `REGISTERED`, it becomes `SUPERSEDED` at once.
- If it was `VERIFIED`, it stays `VERIFIED` until the successor is itself verified. Verification attaches to specific content, so the successor starts at `REGISTERED`, and the resource is never left without a verified file while you correct a description.

A file that is `PENDING` or `DISPUTED` cannot be superseded until that process ends. To add an alias to an existing file, mint a successor that carries it.

## Expiry

Pass `expiresAt` (Unix seconds) to bound how long a file should be relied on. After that time readers show a warning, the file cannot be submitted for social verification, and it cannot be the canonical file for its resource. Expiry is not a status: the record stays as it is.

## Revoking

```typescript
await ntm.registry.revoke(minted.notaId);
```

Only the issuer can revoke, and only while the file is `REGISTERED` or `VERIFIED`. Revocation is terminal, and readers warn on a revoked file. The record stays in the registry permanently.

## Relayed minting

The submitter of a mint does not have to be the issuer. The record's owner is the issuer, established by the signature, never by who sent the transaction. A wallet or integrator can therefore sponsor mints so that creating a file costs the issuer no gas and no NOTA.

```typescript
// Issuer side: compose and sign. No transaction is sent.
const draft = await issuerNtm.nota.compose({ /* ... */ });
const signature = await issuerNtm.nota.sign(draft);

// Relayer side: a client whose signer is the relayer submits and pays.
const minted = await relayerNtm.registry.mint(draft, signature);
```

A relayer cannot alter the content, change the issuer, or mint the same request twice. It can decline or delay. If it does, the issuer can submit the same signed request directly until the 24-hour window closes.

## Everything is public

Minting publishes the full content and metadata in the transaction and in event logs. That is permanent, and revocation does not undo it. Do not put personal data, secrets, or anything you may need to retract in a `.nota` file.

## Common errors

| Error | Cause |
|---|---|
| `NotaConformanceError` | `compose` found content the gate would refuse. `rule` and `field` say what. |
| `ConformanceFailedError`, rule 8 | `issuedAt` is outside the mint window. Compose and sign again. |
| `ConformanceFailedError`, rule 10 | This exact content was already minted. |
| `ConformanceFailedError`, rule 11 | `supersedes` does not name your current file for the resource, or that file is `PENDING` or `DISPUTED`. |
| `ConformanceFailedError`, rule 12 | The resource or the issuer is on the registry's denylist. |
| `ConformanceFailedError`, rule 13 | The alias is bound to another resource or another issuer. Choose a different one. |
| `ContractCallError` with `revertName: "ERC20InsufficientAllowance"` | The submitter has not approved enough NOTA to the registry. |

## Next step

To have validators attest to the file, continue to [Requesting Verification](requesting-verification.md).

## Related pages

- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [Resource Registry](../protocol/resource-registry.md)
- [.nota File Format](../protocol/nota-file-format.md)
- [TypeScript SDK: Registry](../sdks/typescript/registry.md)
