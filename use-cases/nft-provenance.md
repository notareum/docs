# NFT Provenance

NFTs are trivial to clone. The token standard binds a contract and a token ID to a URI, but nothing at the protocol level says the artist is who the listing claims, or that the same work has not been minted on five other chains by impostors. Notareum lets a creator mint a `.nota` file for a collection, lets staked validators attest that the creator really is behind it, and gives marketplaces and wallets one place to check before they render, list, or buy.

This page describes protocol v1.1 (draft). Code uses the TypeScript SDK 2.x.

## What gets described

The protocol has two resource types that matter here:

1. **`contract`**, for the deployed ERC-721 or ERC-1155 contract. This is the collection-level statement: "this collection is ours". The identifier is the contract address.
2. **`nft`**, for one token. The identifier is the contract address, a slash, and the decimal token ID, for example `0xfB6916095ca1df60bB79Ce92cE3Ea74c37c5d359/7`.

Both kinds of file start as `REGISTERED` with the control proof `CLAIMED`: the gate cannot establish on-chain who controls a contract or a token, so the file records only that the issuer asserts it. Anyone can mint a file about any collection. What separates the creator's file from an impostor's is social verification, where validators look for evidence:

| File | What validators check for control |
|---|---|
| `contract` (collection) | The issuer is the contract's deployer or owner. |
| `nft` (token) | The issuer is the token's current owner. |

So the creator's lasting provenance statement is the **collection file**, verified against the contract's deployer or owner. A token file speaks for whoever owns the token now.

```mermaid
flowchart TB
    Artist[Creator's account] -->|mints| ColNota[Collection file: type contract]
    Owner[Token owner's account] -->|mints| TokNota[Token file: type nft]
    ColNota --> Registry[NotaRegistry]
    TokNota --> Registry
    Registry -->|optional| VE[Social verification]
    VE -->|deployer or owner confirmed| Canon[VERIFIED and canonical]
    Canon --> Market[Marketplace / Wallet]
```

## Minting a collection file

Mint from the account that deployed or owns the NFT contract. That is the evidence validators will look for.

```typescript
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer: artistSigner, contracts });

const collection = await ntm.nota.create({
  type: "contract",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0xfB6916095ca1df60bB79Ce92cE3Ea74c37c5d359", // the NFT contract, EIP-55
  name: "Meridian by Alba Ruiz",
  description: "50-piece generative series, 2026.",
  alias: "meridian-alba.nota",
  issuerName: "Alba Ruiz",
  issuerEntityType: "individual",
  metadata: {
    standard: "ERC-721",
    totalSupply: 50,
    artistSite: "https://albaruiz.example",
    metadataBaseUri: "ipfs://bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi/",
    licenseSpdx: "CC-BY-NC-4.0",
  },
});

// Optional second stage. Approve the fee in NOTA to the Verification Engine first.
await ntm.verification.requestVerification(collection.notaId, VerificationLevel.ENHANCED);
```

The metadata is the issuer's own statement, and it is public and permanent. `metadataBaseUri` lets a marketplace compare the contract's `tokenURI` output with what the creator published. The gate does not check that any of it is true.

The name and description must not contain a link or anything that looks like an address. Links go in metadata.

## Minting a token file

The current owner of a token can mint a file for it, for example to share it or to list it.

```typescript
const token = await ntm.nota.create({
  type: "nft",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0xfB6916095ca1df60bB79Ce92cE3Ea74c37c5d359/7", // contract address, "/", token ID
  name: "Meridian #7",
  description: "Edition 7 of 50.",
  metadata: {
    collection: "Meridian by Alba Ruiz",
    tokenId: "7",
    metadataUri: "ipfs://bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi/7.json",
  },
});
```

The token ID is decimal with no leading zeros. Because a resource has exactly one valid identifier spelling, every token has exactly one `resourceId`.

A token file is tied to its issuer, and the issuer of a record cannot be changed. When the token is sold, the seller should revoke their file, and the buyer mints their own. Setting `expiresAt` on a token file bounds how long it can be relied on in any case. A buyer who finds a previous owner's verified file still in place challenges it with a content report (specified, not yet implemented in the reference contracts).

## Detecting fakes

A marketplace renders a listing by looking up the canonical file for the collection contract. The canonical file is the one socially verified, unexpired file for a resource.

```typescript
import { Notareum, NOTA_ZERO_HASH, ResourceType } from "@notareum/sdk";

const ntm = Notareum({ provider, contracts }); // read-only

async function renderListing(chainId: number, contractAddr: string, tokenUri: string) {
  // 1. Collection-level check
  const resourceId = ntm.registry.computeResourceId(ResourceType.CONTRACT, chainId, contractAddr);
  const canonical = await ntm.registry.canonicalOf(resourceId);
  if (canonical === NOTA_ZERO_HASH) {
    return { badge: "none", warning: "No socially verified file exists for this collection." };
  }

  const bytes = await ntm.registry.reconstruct(canonical);
  const { file, standing } = await ntm.nota.verify(bytes);
  if (standing.state !== "socially-verified") {
    return { badge: "none", warning: standing.label };
  }

  // 2. Compare the token's URI with what the creator published
  const base = file.metadata?.metadataBaseUri;
  if (typeof base === "string" && !tokenUri.startsWith(base)) {
    return { badge: "mismatch", warning: "tokenURI is outside the base URI the creator published." };
  }

  return {
    badge: "socially-verified",
    level: standing.level,
    creator: file.content.issuer.name,
    creatorAccount: file.content.issuer.account,
    license: file.metadata?.licenseSpdx,
  };
}
```

`contractAddr` must carry its EIP-55 checksum, and `tokenUri` is read from the NFT contract on its own chain.

A copy of the collection deployed by someone else is a different contract address, so it is a different resource with no verified file. An impostor can mint a file for their copy, and it will be registered. It will also be `CLAIMED`, and to get it verified they would need a quorum of validators to accept that the impostor's name does not impersonate the original. Approving such a file exposes each validator to a dispute and to slashing.

The honest display for an unverified collection is "no verified creator", not a warning that it is fake. Most collections will simply not have a file.

## Cross-chain provenance

A creator often deploys the same work on several chains. Each deployment is its own resource: the same address on Ethereum and on Polygon gives two different `resourceId` values, because the chain ID is part of the computation. The creator mints one collection file per deployment from the same issuer account and has each verified.

A consumer can list everything an issuer has minted and see the deployments side by side:

```typescript
const files = await ntm.registry.listMinted({ issuer: creatorAccount, fromBlock: deploymentBlock });
const collections = files.filter((f) => f.type === "contract");
```

`listMinted` reads event logs directly. It is not an index, and the range it can cover is whatever the RPC endpoint allows. Each result still needs its status read from the registry before it is shown as anything.

## Creator workflows

- **Identity first.** The creator mints an address file for their own account, with an alias such as `alba.nota`. That file's control proof is `SELF`. Collection files then come from the same issuer account, which a marketplace can compare.
- **Studios.** A studio can issue from a contract account such as a multisig on the registry chain, which signs through ERC-1271. Signing authority can then change hands behind a stable issuer address.
- **License metadata.** An SPDX license code in the metadata gives marketplaces a machine-readable license statement from the creator.
- **Corrections.** Content is immutable. To fix a description or add metadata, mint a successor. A verified file stays verified until its successor is verified.

## Sale receipts

The sale transaction on its own chain is the record of a sale. A marketplace that wants to publish a signed statement about a sale can mint a file of type `transaction` whose identifier is the transaction hash, with the price and royalty details as metadata. Such a file is public and permanent like any other, so it should contain nothing the buyer or seller has not agreed to publish.

## Integration patterns

- **Marketplaces** check the collection's canonical file before rendering a creator badge, and label the badge with the verification level.
- **Wallets** show the creator name from a verified collection file and nothing from an unverified one.
- **Aggregators** can use the absence of any file, or a warning state, as one signal when filtering spam airdrops.
- **IP tooling** reads the license code from the collection file's metadata.

## Related pages

- [.nota File Format](../protocol/nota-file-format.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [Smart Contract Verification](smart-contract-verification.md)
- [Cross-Chain Identity](cross-chain-identity.md)
- [NotaRegistry Contract](../smart-contracts/nota-registry.md)
