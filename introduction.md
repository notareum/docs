# Notareum Documentation

## The Trust Layer for Web3

> Open protocol for verified blockchain resource sharing. One file format. Every chain. Cryptographically verifiable.

Notareum is a Universal Transfer Interface (UTI) protocol that replaces error-prone copy-paste address sharing with `.nota` files: portable, signed containers for a blockchain resource. A `.nota` file can describe a wallet address, a smart contract, a transaction, an NFT, an IPFS content identifier, or a piece of structured metadata. It carries the chain the resource lives on, the issuer's signature over the whole content, and the receipt of the transaction that created it.

A `.nota` file is created by **minting** it. The mint transaction passes the content through an on-chain Conformance Gate and writes a record in the registry, so every `.nota` file is registered from the moment it exists, and anyone can confirm it with one read call. That is *registry verification*, and it is automatic. *Social verification* is the optional second stage: staked validators check the file and reach consensus on it, and a file that completes it has the status `VERIFIED`. The protocol keeps the two apart everywhere, and so do these pages: a registered file is not a verified one.

The validator network is secured by the `$NOTA` token and governed through its vote-escrowed form, `veNOTA`. Notareum is open source. The protocol specification, the smart contracts, the SDKs, and a library of examples are all on GitHub. This documentation covers the protocol, the token design, developer tooling, operator guides, and integration patterns.

> **Protocol version.** These pages describe protocol v1.1, the active version. The contracts and the TypeScript SDK 2.x implement it. The Python and Rust SDKs still implement v1.0 and cannot create or read v1.1 files yet. The contracts are deployed on four testnets, and not on any mainnet: see [Contract Addresses](reference/contract-addresses.md).

## Architecture at a glance

```mermaid
flowchart TD
    A[Issuer] -->|compose and sign| B[Draft]
    B -->|mint transaction| C[NotaRegistry]
    C -->|every mint| D[Conformance Gate]
    D -->|content conforms| E[Record: REGISTERED]
    E -->|written from the mint event| F[.nota file]
    E -.->|optional request| G[Verification Engine]
    G -->|validator quorum approves| H[Record: VERIFIED]
    F -->|sent over any channel| I[Wallet, exchange or dapp]
    I -->|reads the record| C
```

A draft that fails the gate never becomes a file. A file that passes is `REGISTERED` at once. Social verification is a separate, optional step, and a reader always asks the registry what a file's status is instead of believing the file.

## Quick links

* [Quick Start](getting-started/quickstart.md): mint your first `.nota` file and read it back
* [What is Notareum](getting-started/what-is-notareum.md): the core idea in plain language
* [Protocol Overview](protocol/overview.md): the full architecture and layers
* [.nota File Format](protocol/nota-file-format.md): the binary container and its content layer
* [Minting and the Conformance Gate](protocol/minting-and-conformance-gate.md): how a file comes to exist
* [SDK Overview](sdks/overview.md): TypeScript, Python, and Rust
* [Use Cases](use-cases/wallet-address-sharing.md): concrete examples
* [Glossary](reference/glossary.md): every term, defined
* [Whitepaper](resources/whitepaper.md): the foundational research

## Who this is for

* **Wallet and dapp developers** integrating verified resource sharing.
* **Exchange and custodian teams** hardening deposit flows against phishing.
* **Validator operators** staking NOTA to attest to files.
* **Protocol designers** studying the economic and cryptographic model.
* **End users** who want to understand what `.nota` files are and why they matter.

## Repository map

| Repository | Description |
|---|---|
| `protocol` | Versioned protocol specification (v1.1, and v1.0, which it supersedes) |
| `contracts` | Solidity smart contracts (v1.1) |
| `core` | Reference implementation of the `.nota` format |
| `notareum-ts-sdk` | TypeScript SDK (`@notareum/sdk`), 2.x implements v1.1 |
| `notareum-py-sdk` | Python SDK (`notareum`), implements v1.0 |
| `notareum-rs-sdk` | Rust SDK (`notareum`), implements v1.0 |
| `whitepaper` | Protocol whitepaper (LaTeX) |
| `usecases-and-examples` | Runnable examples |

## Core principles

1. **Chain Agnostic.** Every major blockchain, every resource type.
2. **Inspectable.** The content of a file is JSON, stored uncompressed and unencrypted inside the container, so a person and a machine can both read it.
3. **Cryptographically Verifiable.** Every file carries the issuer's signature over its entire content.
4. **Registered by Construction.** Every file has a registry record, created by the same transaction that created the file.
5. **Inert and Unambiguous.** A file contains no active content and has exactly one valid byte representation.
6. **Extensible and Lightweight.** Versioned object types allow the format to grow. A typical file is under 2 KB, and any file can be shared by reference.

Dive in with [What is Notareum](getting-started/what-is-notareum.md), or jump straight to the [Quick Start](getting-started/quickstart.md).
