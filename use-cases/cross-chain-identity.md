# Cross-Chain Identity

A single entity usually operates on multiple chains. A DAO has a treasury on Ethereum, operations accounts on Arbitrum, grants on Base, a Solana program, and a Bitcoin cold vault. Today, linking these addresses to one identity depends on convention: a social media bio, a governance forum post, a page on the website. None of those can be checked by software. With Notareum, one **issuer account** mints a `.nota` file for each of those addresses, and the registry gives every reader the same list.

This page describes protocol v1.1 (draft). Code uses the TypeScript SDK 2.x.

## The model

```mermaid
flowchart TB
    Issuer[Issuer account on the registry chain] --> E[File: Ethereum address]
    Issuer --> A[File: Arbitrum address]
    Issuer --> B[File: Base address]
    Issuer --> S[File: Solana address]
    Issuer --> BTC[File: Bitcoin address]
    E --> Registry[NotaRegistry]
    A --> Registry
    B --> Registry
    S --> Registry
    BTC --> Registry
    Registry --> Reader[Any reader: list by issuer, check each file]
```

Three facts about v1.1 make this work:

- **The registry lives on one chain, and files describe resources on any chain.** The file's `chain` object says where the resource is. The mint happens on the registry chain.
- **Every file is signed by its issuer**, an account on the registry chain, as EIP-712 typed data (or through ERC-1271 for a contract account). The issuer owns the record. It is fixed at mint and cannot be changed.
- **The issuer account is the common anchor.** Files with the same issuer were all created by whoever controls that account.

What the shared issuer does *not* show is that the issuer controls each address it has minted a file for. That is a separate question, answered per file.

## Control, chain by chain

The Conformance Gate records a control proof for every file: `SELF` when it could establish on-chain that the issuer controls the resource, `CLAIMED` otherwise.

| The file describes | Control proof | Why |
|---|---|---|
| The issuer's own address, where the issuer is an externally owned account, on any EVM chain | `SELF` | An externally owned account's key is the same on every EVM chain, so its signature proves control of that address everywhere. |
| The issuer's own address, where the issuer is a contract account, on the registry chain | `SELF` | The contract's ERC-1271 check runs on the registry chain. |
| The issuer's own address, where the issuer is a contract account, on another chain | `CLAIMED` | A contract exists only where it is deployed. The same address elsewhere may be a different contract or nothing at all. |
| Any other EVM address | `CLAIMED` | A different key controls it. |
| A Bitcoin, Solana, Cosmos, or other non-EVM address | `CLAIMED` | The gate cannot evaluate those chains' keys or address formats. |

`CLAIMED` is the normal state for most of a multi-chain footprint. Control of a claimed address is established by social verification: validators look for evidence, and approve only if they find it.

## Chain identifier conventions

| Chain family | `chainId` | `chainName` | Identifier |
|---|---|---|---|
| EVM (Ethereum, L2s, sidechains) | The EIP-155 chain ID | Lowercase name: `ethereum`, `polygon`, `arbitrum`, `base` | Address with its EIP-55 checksum |
| Chains without an EIP-155 chain ID (Bitcoin, Solana, Cosmos chains) | `0` | Lowercase name: `bitcoin`, `solana`, `cosmos` | The chain's native address, 1 to 128 printable ASCII characters |

`chainName` is lowercase letters, digits, and hyphens, at most 32 characters. `network` is `mainnet`, `testnet`, or `devnet`. For non-EVM chains the gate checks only the character set of the identifier. Whether the string is a valid Bitcoin or Solana address is a delegated check: the specification assigns it to the SDK before signing and to validators.

## Minting a file per chain

```typescript
import { Notareum } from "@notareum/sdk";

// issuerSigner is the entity's issuer account on the registry chain.
const ntm = Notareum({ provider, signer: issuerSigner, contracts });

async function publishAddress(params: {
  chainId: number;
  chainName: string;
  identifier: string;
  role: "treasury" | "ops" | "grants" | "cold";
  metadata?: Record<string, unknown>;
}) {
  return ntm.nota.create({
    type: "address",
    chainId: params.chainId,
    chainName: params.chainName,
    identifier: params.identifier,
    name: `Acme DAO ${params.role}`,
    description: `${params.chainName} ${params.role} wallet`,
    issuerName: "Acme DAO",
    issuerEntityType: "organization",
    metadata: { role: params.role, ...params.metadata },
  });
}

const eth = await publishAddress({ chainId: 1, chainName: "ethereum", identifier: ethAddr, role: "treasury" });
const arb = await publishAddress({ chainId: 42161, chainName: "arbitrum", identifier: arbAddr, role: "ops" });
```

Each call is one mint transaction on the registry chain. Each file is `REGISTERED` once minted. Everything in it, including the `role` in the metadata, is public and permanent.

## Proving control of a non-EVM address

Claiming an address on another chain is cheap. To back the claim, the address's own key signs a fixed message that names the resource and the issuer, and the result goes into the file's metadata under the reserved member name `controlProof`:

```typescript
import { ResourceType } from "@notareum/sdk";

const issuerAccount = await issuerSigner.getAddress();
const resourceId = ntm.registry.computeResourceId(ResourceType.ADDRESS, 0, solAddr);

// One line, exactly as the specification gives it.
const message =
  `Notareum v1.1 control proof | resource: ${resourceId} | issuer: ${issuerAccount}`;

// Sign `message` with the Solana key, using your Solana tooling.
const nativeSignature = await signWithSolanaKey(message);

const sol = await publishAddress({
  chainId: 0,
  chainName: "solana",
  identifier: solAddr,
  role: "treasury",
  metadata: {
    controlProof: {
      algorithm: "EdDSA",
      curve: "ed25519",
      publicKey: solAddr,
      message,
      signature: nativeSignature,
    },
  },
});
```

The gate does not evaluate this proof. The file is still `CLAIMED` when it is minted. Validators evaluate it during social verification, and a reader who wants to can check it too. The proof binds a resource to an issuer account, not to one file, so it stays valid when the issuer later replaces the file with a successor.

## Getting the files verified

A list of registered, `CLAIMED` files from one issuer says only that one account made a set of claims. To turn it into something a counterparty can rely on, the issuer requests social verification for the files that matter. Validators then check, for each file, that the address exists, that the evidence of control holds, and that the name does not impersonate another entity. See [Requesting Verification](../guides/requesting-verification.md).

A natural first file is one for the issuer account itself: an address file minted by its own key, with an alias such as `acme-dao.nota`, socially verified. That gives readers a named, verified starting point from which to find the issuer account.

## Consumer resolution

A consumer handling a request like "send to Acme DAO's Arbitrum treasury" starts from the entity's alias, finds the issuer account, and looks for that issuer's file on the right chain:

```typescript
import { Notareum, NOTA_ZERO_HASH } from "@notareum/sdk";

const ntm = Notareum({ provider, contracts }); // read-only

async function resolveIssuerAddress(alias: string, chainId: number, role: string, fromBlock: number) {
  // 1. The entity's identity file names the issuer account.
  const anchorId = await ntm.registry.resolveAlias(alias);
  if (anchorId === NOTA_ZERO_HASH) throw new Error("Unknown alias.");
  const anchor = await ntm.nota.verify(await ntm.registry.reconstruct(anchorId, { fromBlock }));
  if (anchor.standing.state !== "socially-verified") {
    throw new Error(`Identity file: ${anchor.standing.label}`);
  }
  const issuer = anchor.file.content.issuer.account;

  // 2. That issuer's address files on the requested chain, newest first.
  const minted = await ntm.registry.listMinted({ issuer, fromBlock });
  const candidates = minted.filter((m) => m.type === "address" && m.chain.chainId === BigInt(chainId));

  // 3. Verify each candidate and pick the one with the requested role.
  for (const m of candidates) {
    const { file, standing } = await ntm.nota.verify(
      await ntm.registry.reconstruct(m.notaId, { fromBlock }),
    );
    if (standing.state === "warning" || standing.state === "invalid") continue;
    if (file.metadata?.role !== role) continue;
    return {
      address: file.content.resource.identifier,
      state: standing.state,   // show this. "registered" is not "verified".
      label: standing.label,
      controlProof: standing.controlProof,
    };
  }
  throw new Error("No usable file for that chain and role.");
}

const acmeArb = await resolveIssuerAddress("acme-dao.nota", 42161, "treasury", deploymentBlock);
```

`listMinted` reads event logs directly and is not an index. A product that does this often should index the registry's `NotaMinted` and `StatusChanged` events.

The function returns the file's state so the caller can decide. A wallet moving meaningful value should require `socially-verified` for the destination file itself, not only for the identity file.

## Where DIDs fit

Protocol v1.1 does not anchor identity in DID documents. The anchor is the issuer account. An entity that maintains a DID can publish it as a file of type `metadata`, whose identifier is a URI such as `did:web:acmedao.example`. Like any file that is not an address minted by its own key, it is `CLAIMED`.

## Revocation

Revocation is per file:

1. **Revoke one file** with `ntm.registry.revoke(notaId)`. Only that chain and address pair is affected. Readers show the file as a warning.
2. **Replace a file** by minting a successor, for example when the role changes.
3. **Retire an address** by revoking its file and minting a file for the new address.

There is no single switch that revokes everything an issuer has minted, and the issuer of existing records cannot be changed. An issuer who loses its key can no longer revoke or replace anything. This is why the specification recommends that organizations issue from a contract account on the registry chain: signing authority can be rotated behind a stable address.

## Integration patterns

- **Wallets** can show "Acme DAO" with the chains it has verified files on, then route a send to the right chain and address.
- **Block explorers** that index mints can group addresses by issuer account across chains.
- **Cross-chain bridges** can check that a destination address has a file from the same issuer as the source, as an anti-phishing aid.
- **Compliance tooling** can build entity-level views spanning chains without manual mapping.

## Related pages

- [.nota File Format](../protocol/nota-file-format.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [Institutional Treasuries](institutional-treasuries.md)
- [Wallet Address Sharing](wallet-address-sharing.md)
- [Resource Registry](../protocol/resource-registry.md)
