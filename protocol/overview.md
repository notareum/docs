# Protocol Overview

The Notareum Protocol is an open standard for a Universal Transfer Interface (UTI): a way to share blockchain resources as portable files that a recipient can check. This page describes protocol v1.1. It defines the `.nota` file as a binary container with a JSON content layer, a mint transaction through which every file is created and registered on-chain, optional social verification by staked validators, and a token model for validator incentives.

> **Active version.** v1.1 is the current version of the protocol and supersedes v1.0. The reference contracts and the TypeScript SDK 2.x implement it; the Python and Rust SDKs implement v1.0. The parameter values it introduces are initial values that have not been put to a governance vote. The contracts are deployed on testnets only: see [Contract Addresses](../reference/contract-addresses.md).

## What v1.1 changes

v1.0 defined a `.nota` file as a signed JSON document that could optionally be registered and then verified. v1.1 changes the workflow in two ways:

1. **The file is a real file type.** A `.nota` file is a binary container: a magic header, numbered typed objects, a cross-reference table, a trailer, and append-only revisions. JSON remains the content layer inside it. See [.nota File Format](nota-file-format.md).
2. **Creation goes through the contracts.** A file is created by a `mint` transaction. The registry's Conformance Gate validates the content on-chain, and a successful mint is the registry record. There is no such thing as an unregistered `.nota` file. See [Minting and the Conformance Gate](minting-and-conformance-gate.md).

That gives verification two stages:

* **Registry verification** is automatic. Every file passed the gate, and any recipient can confirm a file against the registry.
* **Social verification** is optional. The issuer submits the file to the Verification Engine, where independent staked validators reach consensus on it. This is what v1.0 called verification; it keeps its levels, quorums, and fees.

A registered file is not a verified one. The protocol insists on that distinction everywhere, and so should anything built on it.

## The file lifecycle

```mermaid
flowchart LR
    A[compose] --> B[preflight]
    B --> C[sign]
    C --> D[mint]
    D -->|passes the gate| E[REGISTERED]
    E -->|request social verification| F[PENDING]
    F -->|validator quorum approves| G[VERIFIED]
    F -->|quorum rejects| E
```

A draft that fails the gate never becomes a file. A file that passes is `REGISTERED` at once, and anyone can verify it against the registry. Social verification is optional; a file that completes it has status `VERIFIED`.

After that, a file can be challenged by a content report (`DISPUTED`), revoked by its issuer or by an upheld report (`REVOKED`), or replaced by a successor from the same issuer (`SUPERSEDED`). The full state machine is on the [Resource Registry](resource-registry.md#lifecycle) page.

## System model

Formally, the system is a tuple `N = (U, V, F, G, Sigma, Gamma)` where `U` is the set of issuers minting `.nota` files, `V` the validator set, `F` the mapping from issuers to the resources their files describe, `G` the Conformance Gate (a predicate over content that every file satisfies), `Sigma` the set of cryptographic signatures, and `Gamma` the governance and slashing ruleset.

## Architecture layers

```mermaid
flowchart TB
    subgraph L1["Layer 1: File format"]
        F1[.nota container]
        F2[Content layer, signature, receipt]
    end
    subgraph L2["Layer 2: Registry and Conformance Gate"]
        C1[NotaRegistry]
        C2[ConformanceGate]
    end
    subgraph L3["Layer 3: Social verification"]
        V1[VerificationEngine]
        V2[ValidatorStaking]
        V3[SlashingManager]
    end
    subgraph L4["Layer 4: Governance and economics"]
        G1[NOTA / veNOTA]
        G2[FeeManager]
        G3[AccessManager]
    end
    L1 --> L2 --> L3 --> L4
```

**Layer 1: File format.** The [`.nota` container](nota-file-format.md) is the foundational primitive. Revision 0 holds the content layer, optional metadata, the issuer's signature, and the registry receipt, and is immutable. Later revisions append cached snapshots of registry state without touching signed bytes. A file can be checked offline for integrity and authorship, and online for its registry status.

**Layer 2: Registry and Conformance Gate.** The [registry](resource-registry.md) holds one record per minted file, keyed by `notaId`, and tracks for each resource which file is canonical. The [Conformance Gate](minting-and-conformance-gate.md) is invoked by every mint. It enforces the format, a set of deterministic content safety rules, the issuer's signature, and a denylist. Aliases such as `alice.nota` are registered at mint for a NOTA fee.

**Layer 3: Social verification.** The [Verification Engine](verification-engine.md) provides decentralized trust through staked validator consensus on the questions the gate cannot answer: existence, control, identity, and safety. See [Staking and Tiers](staking-and-tiers.md) for validator economics and [Slashing](slashing.md) for penalties.

**Layer 4: Governance and economics.** The NOTA token powers validator staking, verification fees, alias registration, dispute bonds, and governance through vote-escrowed veNOTA. See [Governance](governance.md) and the [Fee Model](fee-model.md).

Applications reach these layers through an SDK. The [TypeScript SDK](../sdks/typescript/getting-started.md) 2.x implements v1.1. The Python and Rust SDKs implement v1.0 and cannot create or read v1.1 files yet. See the [SDK Overview](../sdks/overview.md).

## Component contracts

| Group | Contract | Role |
|---|---|---|
| Core | `NotareumNotaRegistry` | Minting, file records, succession, canonical files, aliases |
| Core | `NotareumConformanceGate` | On-chain content validation at mint (new in v1.1) |
| Core | `NotareumVerificationEngine` | Social verification request lifecycle and consensus |
| Core | `NotareumAccessManager` | Role-based access control across all contracts |
| Token | `NotareumNOTAToken` | ERC-20 governance and utility token (1B initial supply) |
| Token | `NotareumVeNOTA` | ERC-721 vote-escrow positions |
| Economics | `NotareumValidatorStaking` | Validator staking, tier management, unbonding |
| Economics | `NotareumFeeManager` | Fee collection, burn, treasury, validator distribution |
| Dispute | `NotareumSlashingManager` | Validator disputes and content reports |

See the [Smart Contracts](../smart-contracts/overview.md) section for per-contract details.

## Design principles

1. **Chain Agnostic.** All major networks are supported as resource contexts: EVM chains, Bitcoin, Solana, the Cosmos ecosystem, and Layer 2 networks.
2. **Inspectable.** The content of a `.nota` file is machine-parseable and readable by a person. The content layer is JSON, stored uncompressed and unencrypted.
3. **Cryptographically Verifiable.** Every file carries the issuer's signature over its entire content.
4. **Registered by Construction.** Every file has a registry record created by the same transaction that created the file.
5. **Inert and Unambiguous.** A file contains no active content and has exactly one valid byte representation.
6. **Extensible and Lightweight.** Versioned object types allow future enhancements. A typical file is under 2 KB, and any file can be shared by reference.

Principles 4 and 5 are new in v1.1. Principle 2 replaces v1.0's "Human Readable", which described a file that was nothing but JSON.

## Two identifiers

| Identifier | Identifies | Computation |
|---|---|---|
| `notaId` | One minted file | EIP-712 digest of the content layer under the registry's domain |
| `resourceId` | One blockchain resource | `keccak256(abi.encodePacked(uint8(resourceType), uint256(chainId), bytes(identifier)))` |

Several files may describe the same resource. At most one of them, the socially verified one, is canonical for it.

## Trust model

Let `P_err` denote the probability of sending funds to an incorrect address. In legacy copy-paste workflows:

```
P_err_legacy = P_input + P_spoof
```

A `.nota` file removes `P_input`: nothing is retyped, and the container's integrity checks detect corruption. What remains is substitution, and how much of it remains depends on what the recipient's reader has established:

```
P_err_nota = (1 - V_t) * P_spoof
```

where `V_t` is the trust coefficient of the file's position:

| Position | What bounds `V_t` |
|---|---|
| Registered, control `CLAIMED` | The gate only. `V_t` is low: the file is well-formed and signed, and anyone could have minted it. |
| Registered, control `SELF` | The address in the file signed the file. Substitution requires the recipient to accept a different, equally self-signed file. |
| Socially verified | Validator consensus. At `V_t = 0.98`, error probability falls by more than 98% relative to legacy flows. |

## Byzantine fault tolerance

For an `n`-validator quorum with independent failure probability `p`, the probability that all fail is `p^n`. At `p = 0.05` and `n = 15` that is `3.05e-20`.

## Key parameters

| Parameter | Value |
|---|---|
| Maximum file size | 65,536 bytes |
| Maximum content layer | 4,096 bytes |
| Maximum metadata | 32,768 bytes |
| `mintFee` | 0 NOTA initially; hard cap 10 NOTA |
| Mint window / clock skew | 24 hours / 15 minutes |
| Social verification quorum | 3 / 7 / 15 validators (BASIC / ENHANCED / INSTITUTIONAL) |
| Social verification fee | 100 / 500 / 2,000 NOTA |
| Social verification request timeout | 7 days (specified, not yet implemented) |
| Content report bond | 1,000 NOTA (specified, not yet implemented) |
| Validator minimum stake | 10,000 NOTA |
| Unbonding period | 14 days |

Values introduced in v1.1 are initial values. All v1.0 parameters are unchanged.

## Where the reference code trails the specification

The specification states a few rules that the reference contracts and SDK do not enforce yet. The pages that describe them say so where it matters.

* **Request expiry.** A social verification request has no deadline in the contracts, and there is no `expireRequest`. See [Verification Engine](verification-engine.md#expiry).
* **Signature size.** The gate does not cap a signature at 4,096 bytes.
* **Gate replacement role.** `setConformanceGate` answers to `ROLE_PROTOCOL_ADMIN`; the dedicated `ROLE_GATE_ADMIN` with its 7-day delay does not exist. See [Governance](governance.md#replacing-the-conformance-gate).
* **Content reports.** `NotareumSlashingManager` handles disputes against validators only. See [Dispute Resolution](dispute-resolution.md#content-reports).
* **Mint fee type.** `NotareumFeeManager` has no `MINT` fee type. See [Fee Model](fee-model.md#fee-types).

## Where to go next

* [.nota File Format](nota-file-format.md) for the container and the reader trust rules
* [Minting and the Conformance Gate](minting-and-conformance-gate.md) for how a file is created
* [Resource Registry](resource-registry.md) for records, succession, canonical files, and aliases
* [Verification Engine](verification-engine.md) for social verification
* [Validator Network](validator-network.md) for the validator role
* [Staking and Tiers](staking-and-tiers.md) for validator economics
* [Slashing](slashing.md) and [Dispute Resolution](dispute-resolution.md) for misbehavior and content reports
* [Fee Model](fee-model.md) for fee economics
* [Governance](governance.md) for veNOTA and parameter management
* [Security](security.md) for the threat model
