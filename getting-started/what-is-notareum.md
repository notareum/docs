# What is Notareum

Notareum is an open protocol for sharing blockchain resources as signed, registered files. It defines a file type, the `.nota` file, that describes a wallet address, a smart contract, a transaction, an NFT, an IPFS CID, or a piece of structured metadata, together with the chain it lives on, a human-readable name, the signature of the account that issued it, and the receipt of the on-chain transaction that created it. Any wallet, exchange, or dapp can read the file and ask the registry what is known about it before a user acts on it.

This page describes protocol v1.1, the active version.

The protocol has four parts:

- A **file format** defines the `.nota` container and how its content is signed.
- A **registry and Conformance Gate** create files. A file comes into existence through a *mint* transaction: the gate checks the content on-chain, and the registry records it. Every `.nota` file therefore has a registry record.
- A **Verification Engine** provides *social verification*: staked validators check a minted file and reach consensus on it. This step is optional.
- A **token and governance system** aligns validator incentives, funds the ecosystem, and lets the community adjust protocol parameters as the network matures.

## What a .nota file looks like

A `.nota` file is a small binary container, built along the lines of a PDF: a header that identifies the file type, a few numbered objects, an index, and a trailer. It starts with the bytes `89 4E 4F 54 41 0D 0A 1A 0A`, so software can recognize it without trusting the file extension. A typical file is 1.2 to 2 KB, small enough for a message attachment or a single QR code.

Inside the container, the **content layer** is plain JSON. It is the statement the issuer signed and the registry accepted:

```json
{
  "version": "1.1",
  "type": "address",
  "chain": { "name": "ethereum", "chainId": 1, "network": "mainnet" },
  "resource": {
    "identifier": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
    "name": "Example Treasury",
    "alias": "example-treasury.nota",
    "description": "Example receive address"
  },
  "issuer": {
    "account": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
    "name": "Example Labs",
    "entityType": "organization"
  },
  "metadataHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "supersedes": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "issuedAt": 1795564800,
  "expiresAt": 0
}
```

Next to the content, the container holds the issuer's signature, optional metadata, and a **receipt** that says which registry minted the file and in which transaction. It does not hold a "verified" flag. In v1.0 a file carried its own verification status, which anyone could edit. In v1.1 the status lives in the registry, and a reader looks it up.

Every field is defined in the [.nota File Format](../protocol/nota-file-format.md) specification.

## Two identifiers

- A **`notaId`** identifies one minted file. It is the digest of the file's content under the registry's signing domain.
- A **`resourceId`** identifies the resource a file describes, for example one address on one chain.

Several files can describe the same resource. Anyone can mint a file about any resource, which is why the existence of a file says nothing about who controls the resource.

## The core flow

```mermaid
flowchart LR
    A[Alice composes the content] --> B[Signs it and mints]
    B --> C{Conformance Gate}
    C -->|refused| X[No file exists]
    C -->|passes| D[File is REGISTERED]
    D --> E[Alice sends the file to Bob]
    E --> F[Bob's wallet parses it strictly]
    F --> G[Asks the registry for the record]
    G --> H{Status}
    H -->|REGISTERED| I[Registered, not socially verified]
    H -->|VERIFIED| J[Socially verified]
    H -->|DISPUTED, REVOKED, SUPERSEDED or expired| K[Warning]
```

Alice mints a file describing her Ethereum wallet and sends it to Bob. Bob's wallet checks that the file is well formed and signed by its issuer, then asks the registry for the file's record and shows Bob what has actually been established. The same flow works for contracts, transactions, NFTs, and every other resource type.

## Registered is not verified

A file can be in one of three positions, and each adds to the one before:

| Position | Established by | What it tells a recipient |
|---|---|---|
| Registered | The Conformance Gate, on-chain | The file is well formed, contains no active content, is signed by its issuer, and is not on the denylist. |
| Registered, control `SELF` | The Conformance Gate, on-chain | Additionally, the issuer controls the address in the file. |
| Socially verified (`VERIFIED`) | A quorum of staked validators | Additionally, validators have checked that the resource exists, that the issuer controls it, that the name does not impersonate anyone, and that the resource is not known to be malicious. |

The first two are *registry verification*. They happen automatically for every file. The third is *social verification*, and it is optional.

A contract can decide whether bytes follow a rule. It cannot decide whether a statement is true. A newly created scam address passes the gate like any other address. So a registered file must never be presented as safe or as verified, and a file whose control is only `CLAIMED` must never be presented as speaking for its resource.

## Why it matters

Blockchain addresses are unintelligible strings. People copy and paste them through messaging apps, emails, and screenshots with nothing that binds the address to an identity. Typos, clipboard hijacking, spoofing, and phishing all exploit that gap, and the resulting losses are irreversible. Notareum gives every resource a signed, self-describing file with a public record behind it, so software can check what it is about to act on.

## What Notareum is not

Notareum is not a KYC system, not a centralized name service, and not a blockchain. It is a protocol: a set of specifications, contracts, and SDKs that anyone can implement, integrate, or extend. Anyone can mint a file. The registry, the gate, and the Verification Engine are on-chain contracts. The token economics are designed to keep the validator network honest without requiring trust in any single entity.

It is also not private. Minting publishes a file's content and metadata on-chain permanently. Revocation marks a record and does not erase it, so nothing personal or confidential belongs in a `.nota` file.

## Next steps

* Read [Why Notareum](why-notareum.md) for the problem framing
* Read [The Trust Layer](the-trust-layer.md) for the architectural pitch
* Skip to the [Quick Start](quickstart.md) to ship code
* Dive into the [Protocol Overview](../protocol/overview.md) for the full picture
