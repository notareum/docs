# Changelog

Notable changes to the Notareum protocol specification, smart contracts, SDKs, and dApp are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com). The protocol specification is versioned MAJOR.MINOR; the SDK packages follow [Semantic Versioning](https://semver.org).

This page summarizes the changelogs kept in the repositories themselves, which are the authoritative record: the [protocol changelog](https://github.com/notareum/protocol/blob/main/CHANGELOG.md) and the [TypeScript SDK changelog](https://github.com/notareum/notareum-ts-sdk/blob/main/CHANGELOG.md).

| Component | Current version | Protocol version it implements |
|---|---|---|
| Protocol specification | v1.1 active, v1.0 superseded | |
| Contracts (`github.com/notareum/contracts`) | Pre-release, on testnets | v1.1 |
| TypeScript SDK (`@notareum/sdk`) | 2.1.0 | v1.1 |
| Python SDK (`notareum`) | 0.1.0, installed from its git repository | v1.0 |
| Rust SDK (`notareum`) | 0.1.0, installed from its git repository | v1.0 |

## Unreleased

### Protocol v1.1

- Contract upgrades are specified: `ROLE_UPGRADER`, a delay of at least 7 days, and threat T12. The security chapter said before that no contract was upgradeable. The file format, consensus rules, and rates are unchanged. See [Governance](../protocol/governance.md#upgrading-contracts).
- The reporter's reward on a guilty verdict is paid out of the slashed tokens, so 90% of a slash is burned. The specification burned all of it and paid a reward as well, without naming a source. See [Slashing](../protocol/slashing.md#reporter-reward).

### Contracts

- The reference contracts follow protocol v1.1. `NotareumNotaRegistry` mints files and keeps one record per file, keyed by `notaId`. `NotareumConformanceGate` is new. `NotareumVerificationEngine` takes requests and attestations by `notaId`.
- The four rules under "Specified, not yet implemented" in Protocol v1.1 below are not enforced.
- `NotareumFeeManager` now restricts `collectFee` and `distributeFees` to `ROLE_OPERATOR`, as the specification requires. `distributeFees` refuses an empty list and carries what it cannot split to the next distribution, and `NotareumVerificationEngine` pays the unrefunded part of a rejected fee in through `collectFee`. See [FeeManager](../smart-contracts/fee-manager.md).
- Seven of the nine contracts are upgradeable, through UUPS proxies. Upgrades answer to a new role, `ROLE_UPGRADER` (role 8). Every existing function and event is unchanged, so SDK 2.x works with them as it is. See [Upgrades](../smart-contracts/overview.md#upgrades).
- `NotareumSlashingManager` no longer pays a reporter's reward from the bonds of other open disputes. The fix is in the source and reaches the testnets with an upgrade. See [SlashingManager](../smart-contracts/slashing-manager.md#resolvedispute).
- `NotareumNOTAToken` mints the initial supply to an address given at initialization, and no longer to whoever deploys it.
- Deployed on Ethereum Sepolia, Polygon Amoy, BNB Smart Chain Testnet, and Base Sepolia, with verified sources. There is no mainnet deployment. **On 2026-12-30 the deployments on all four testnets were replaced by upgradeable contracts at new addresses.** See [Contract Addresses](contract-addresses.md).

### dApp

- Runs on the four testnets. The network is picked in the app, the contract addresses are built in, and the wallet is asked to switch before it signs or sends.
- Uses the upgradeable contracts on all four testnets since 2026-12-30.
- Event logs are read in pages within the limits of public RPC endpoints, and a list says so when part of the history could not be read.

### Python SDK and Rust SDK

- Both implement protocol v1.0. They cannot create or read v1.1 files and cannot call the v1.1 contracts.
- Neither package is published to PyPI or crates.io. Both are installed from their git repositories. See [Python: Getting Started](../sdks/python/getting-started.md) and [Rust: Getting Started](../sdks/rust/getting-started.md).

## Protocol v1.1 – 2026-12-29

v1.1 became the active version of the protocol on 2026-12-29 and supersedes v1.0. It makes two changes to the workflow: the `.nota` file becomes a structured binary container, and a file is created by minting it through the contracts.

**Compatibility.** v1.1 is not wire-compatible with v1.0. A v1.0 parser cannot read a v1.1 file, and a v1.0 JSON document is not a valid v1.1 file. Under the protocol's versioning policy a change to the `.nota` format is a MAJOR change. It is numbered 1.1 because v1.0 has only been deployed to testnet and no mainnet files exist to break. The number was kept when v1.1 became the active version. To migrate, a v1.0 document is imported as a draft, its fields are mapped onto the v1.1 content layer, and the issuer signs and mints it.

### Added

- **Binary container format.** Magic number `89 4E 4F 54 41 0D 0A 1A 0A`, numbered typed objects (`CONT`, `META`, `SIGN`, `RCPT`, `STAT`, `XREF`), a cross-reference table and a 64-byte trailer per revision, and append-only annex revisions. Media type `application/vnd.notareum.nota`. See [.nota File Format](../protocol/nota-file-format.md).
- **`notaId`**, the EIP-712 digest of the content layer under the registry's domain, as the identity of a file. Reader trust rules, the states a reader may present, and `nota:` reference URIs.
- **Minting and the Conformance Gate.** The mint flow, the `mint()` and `check()` interfaces, gate rules G1 to G13, Content Safety Rules T1 to T6, an identifier grammar per resource type, the control proof (`SELF` or `CLAIMED`), reconstruction of a file from its `NotaMinted` event, relayed minting, rulesets, and the denylist. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).
- **Registry records keyed by `notaId`**: the `headOf` and `canonicalOf` pointers, succession through `supersedes`, the `SUPERSEDED` status, expiry, and `resourceTypeIdByName`. See [Resource Registry](../protocol/resource-registry.md).
- **Content reports** (`reportNota`, `resolveReport`, `dismissReport`) with a 1,000 NOTA bond. See [Dispute Resolution](../protocol/dispute-resolution.md).
- **Fee type `MINT`.** See [Fee Model](../protocol/fee-model.md).
- **Threats T7 to T11** in the security model (parser differential, conforming but malicious content, forged receipt or rogue registry, gate and denylist capture, registry spam) and a privacy section. See [Security](../protocol/security.md).
- Two sample files and the script that generates and re-reads them.
- **Media type handling.** Rules for labelling a file with `application/vnd.notareum.nota` and for treating the label as a hint, with definitions of the type for web servers and operating systems. See [Serving and receiving files](../protocol/nota-file-format.md#serving-and-receiving-files).

### Changed

- A `.nota` file must contain a registry receipt. Unminted content is a draft and is not a `.nota` file.
- Verification has two stages. Registry verification is automatic for every file. Verification by the Verification Engine is the optional second stage and is named **social verification**. Its levels, quorums, fees, contract identifiers, and the `VERIFIED` status are unchanged.
- Signing moves from EIP-191 over a string built from the `resource` object to EIP-712 over the whole content layer.
- `UNVERIFIED` is renamed `REGISTERED`. Its value, 0, is unchanged.
- `requestVerification`, `submitAttestation`, and `reportValidator` take a `notaId` in place of a `resourceId`.
- A resource has at most one `VERIFIED` (canonical) file. `requestVerification` is refused while another issuer holds it.
- An alias binds to a `(resourceId, issuer)` pair, must match `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota`, and is registered at mint.
- An `ipfs` identifier is a bare CID. The `ipfs://` prefix is no longer permitted.
- Content schema: `resource.metadata` moves to the `META` object, `issuer.address` is renamed `issuer.account`, and every member is required.
- The design principle "Human Readable" becomes "Inspectable". "Registered by Construction" and "Inert and Unambiguous" are added.
- The specification now says that readers enforce every gate rule that can be checked from the file alone, and not only the Content Safety Rules. The TypeScript SDK already did. See [Rules enforced by readers](../protocol/minting-and-conformance-gate.md#rules-enforced-by-readers).

### Removed

- `register()`, `updateResource()`, `registerAlias()`, and `proofHash`.
- The `verification` and `signature` blocks and `issuer.verified` from the content. Status is read from the registry; snapshots of it are cached in annex objects.
- The media type `application/vnd.notareum.nota+json`, kept only to label legacy v1.0 documents.

### Specified, not yet implemented

The specification states these rules. The reference contracts do not enforce them yet.

- **Request expiry.** Every social verification request has a deadline of `requestTimeout` (7 days; governance may set 1 to 30 days). After it, `submitAttestation` reverts and anyone may call `expireRequest`, which returns the file to `REGISTERED` and refunds the fee in proportion to the attestations that were not delivered.
- **Signature size.** A signature is at most 4,096 bytes, under gate rule G2. The TypeScript SDK enforces it from 2.1.0, when reading a file and before minting one.
- **Gate replacement role.** `setConformanceGate` moves from `ROLE_PROTOCOL_ADMIN` to a dedicated `ROLE_GATE_ADMIN` (role 7), granted with a 7-day execution delay.
- **Content reports.** `reportNota` and its resolution functions are specified, and `NotareumSlashingManager` does not have them. The protocol changelog lists the first three items under this heading and counts content reports as added; the contracts README lists all four as not implemented.

### Parameters

| Parameter | Value |
|---|---|
| Maximum file size | 65,536 bytes |
| Maximum content layer | 4,096 bytes |
| Maximum metadata | 32,768 bytes |
| `mintFee` | 0 NOTA initially; cap 10 NOTA |
| `MINT_WINDOW` | 24 hours |
| `MAX_SIGNATURE_BYTES` | 4,096 |
| Gate replacement | `ROLE_GATE_ADMIN`, 7-day execution delay |
| `requestTimeout` | 7 days (1 to 30 days) |
| Content report bond | 1,000 NOTA |

All v1.0 parameters are unchanged.

## TypeScript SDK 2.1.0 – 2026-12-16

- A contract account's signature over 4,096 bytes is rejected when a file is read.
- A mint with such a signature is refused before anything is sent. The preflight reports rule G2, and `mintArguments` throws.
- `NOTA_MAX_SIGNATURE_BYTES` is exported.

## TypeScript SDK 2.0.0 – 2026-11-26

The first SDK release for protocol v1.1. It is not compatible with 1.x. See [Migrating from 1.x](../sdks/typescript/migrating-from-1x.md).

### Breaking changes

- **Files.** A `.nota` file is a binary container, not JSON. `NotaBuilder`, `parse`, `validate`, `isValid`, and `serialize` are removed. `create()` is asynchronous, mints, and returns the file as bytes: there is no unminted `.nota` file. The v1.0 builder, parser, validator, and EIP-191 signer remain only under the legacy namespace.
- **Registry.** `registerResource` and `revokeResource` are removed; minting is registration. `getResource` returns the v1.1 resource (type, chain, identifier, canonical file) or `null`, and `resolveAlias` returns a `notaId` instead of a `resourceId`.
- **Verification.** Methods take a `notaId` where they took a `resourceId`, and `VerificationRequest` carries `notaId` and `requestId`.
- **Staking.** `unstake()` and `claimStake()` are replaced by `requestUnstake(amount)` and `completeUnstake()`, and `getTierThreshold()` by `getTierMinimum()`. `ValidatorTier` (`BRONZE` to `PLATINUM`) is replaced by `StakingTier` (`BASIC` to `INSTITUTIONAL`).
- **Governance.** `lock()` and `unlock()` are replaced by `createLock()` and `withdraw(tokenId)`. `getTotalSupply()` is replaced by `getTotalVotingPower()` and `getLockCount()`.
- **Fees.** `getVerificationFee`, `getAliasFee`, `getDisputeBond`, `getFeeCollector`, `setVerificationFee`, and `setAliasFee` are removed from the fee client. Prices are read where they are charged: `RegistryClient.mintFee()` and `aliasFee()`, and `VerificationClient.getVerificationFee()`.
- **Types.** `VerificationStatus`, `NotaBuilder`, `ValidatorTier`, and the v1.0 `NotaFile` types are no longer exported. Use `NotaStatus` (`REGISTERED` replaces `UNVERIFIED`, `SUPERSEDED` is new), `StakingTier`, and the v1.1 types.
- **ABIs.** The registry ABI no longer contains `register`, `updateResource`, `registerAlias`, or `revokeResource`, and the Verification Engine ABI is keyed by `notaId`.

### Added

- Creating `.nota` files by minting, and verifying them on read.
- Minting and reading v1.1 file records through the registry client.
- Mint helpers that need no provider, for use with other wallet libraries or a relayer.
- The state a reader may present, derived from a file and its registry record.
- Errors for conformance failures, records that are not found, and untrusted registries, with protocol reverts decoded across contracts.
- ABIs regenerated from the v1.1 contracts.

### Fixed

- The staking client calls the functions the staking contract has.
- The governance client treats veNOTA locks as NFTs.
- The fee client reads the fee manager's actual interface.

## TypeScript SDK 1.0.0 – 2026-04-27

Initial release of `@notareum/sdk`, implementing protocol v1.0.

## [1.0.0-alpha] – 2026-04

Initial public alpha of protocol v1.0, in which a `.nota` file is a signed JSON document that is registered with `register()` and signed with EIP-191. Targets Ethereum Sepolia for end-to-end testing. This entry is kept as history; protocol v1.1 above replaces the file format and the registration flow it describes.

### Protocol
- Published v1.0 `.nota` file format specification.
- Canonical JSON serialization defined for cross-SDK signature reproducibility.
- Resource ID computation standardized: `keccak256(abi.encodePacked(uint8 type, uint256 chainId, bytes identifier))`.
- Verification levels finalized: Basic (3/67%), Enhanced (7/75%), Institutional (15/75%).
- Validator tiers finalized: Basic 10,000 NOTA, Professional 50,000 NOTA, Enterprise 250,000 NOTA, Institutional 1,000,000 NOTA.
- Slashing categories and rate schedules ratified.
- Governance model: veNOTA (up to 4-year lock) + AccessManager with delay-gated roles.
- DID integration pattern documented for cross-chain issuer identity.

### Contracts
- `NotareumAccessManager` deployed using OpenZeppelin v5 central role and timelock manager.
- `NotareumNotaRegistry` with registration, update, revocation, alias resolution, ownership transfer.
- `NotareumVerificationEngine` with request lifecycle, attestation, finalization, dispute open/resolve.
- `NotareumValidatorStaking` with four tiers, tier-derived cooldowns, attestation reward accounting, daily caps, freeze hooks.
- `NotareumNOTAToken` ERC-20 with EIP-2612 permit, 1B cap, governance-gated mint, protocol-only burn path.
- `NotareumVeNOTA` with 1-week to 4-year locks, linear decay, global and per-user checkpoints, non-transferable.
- `NotareumFeeManager` with per-operation fee table, three-way split (treasury/burn/validator pool), governance setters, partial refund on expired requests.
- `NotareumSlashingManager` with reason-indexed rates per tier, destination splits, freeze application, downtime auto-slash via watcher role.
- `NotareumGovernor` plugged into `AccessManager` as the sole authorized scheduler for timelocked operations.
- UUPS upgradeability on every state-bearing contract, authority routed through `AccessManager`.
- Subgraph schema published at `contracts/subgraph/notareum`.
- Deployment scripts produce canonical `addresses.json` with signed integrity.

### TypeScript SDK
- Package: `@notareum/sdk`.
- Runtime support: Node.js 20+, modern browsers (ESM), tree-shakeable build with full `.d.ts`.
- Fluent builder for `.nota` creation, validation, and signing.
- Byte-identical canonical serialization with Python and Rust SDKs.
- Full contract surface: `ntm.nota`, `ntm.registry`, `ntm.verification`, `ntm.staking`, `ntm.governance`, `ntm.fee`.
- `ethers` v6 provider/signer integration.
- Permit helpers for gasless approvals.
- `fetchAddresses` helper with release-tag pinning.
- 159 tests passing across unit, integration, and end-to-end suites.

### Python SDK
- Package: `notareum`. Not published to PyPI; installed from its git repository.
- Runtime support: Python 3.10+, type-hinted dataclasses, sync and async helpers.
- `web3.py` integration with `eth_account` for EVM signing.
- Ed25519 and Schnorr secp256k1 signers for Solana and Bitcoin resources.
- Full contract surface mirrored from TypeScript SDK.
- FastAPI-friendly dependency injection pattern documented.
- 189 tests passing across unit, integration, and protocol-round-trip suites.

### Rust SDK
- Crate: `notareum` (single crate). Not published to crates.io; installed from its git repository.
- Runtime support: Rust edition 2021 (stable), `tokio` async, `ethers` v2 for EVM transport and signing.
- Strongly typed errors via `thiserror`.
- `serde` serialization with custom canonicalization matching TS/Python outputs.
- Workspace collapsed: former `notareum-core` crate now lives at `notareum::core` and is re-exported transitively through the high-level clients.
- Suitable for validator nodes, indexers, and embedded agents.
- Approximately 127 tests passing across unit, integration, and property-based suites.

### dApp
- Scaffolded Next.js 14 + wagmi v2 + RainbowKit UI.
- Connect wallet, create `.nota`, sign with connected account.
- Register resource, view record state, request verification.
- Validator dashboard scaffold (stake, tier, pending unstake).
- veNOTA lock creation and balance display.
- Deployment under `app.notareum.org`; source at `github.com/notareum/dapp`.

### Documentation
- Published introduction, protocol, SDKs (TS/Python/Rust), smart contracts, use cases, reference, resources sections.
- Published whitepaper PDF build at `github.com/notareum/whitepaper`.
- Published glossary, error-codes, contract-addresses, FAQs, and changelog reference pages.
- Published community, brand assets, and security disclosure policy.

## Versioning policy

The protocol specification is numbered MAJOR.MINOR. A MAJOR change breaks the `.nota` format, the consensus rules, or the economic parameters. A MINOR change is a backward-compatible addition. Each version of the specification is kept in its own directory and older versions are never deleted. v1.1 is numbered as a minor version although it changes the file format; the compatibility note above explains why.

SDK packages are versioned independently of the protocol, with Semantic Versioning: a breaking change to an SDK's API is a new major version of that package. The TypeScript SDK 2.x implements protocol v1.1, and 1.x implemented v1.0.

## Related pages

- [Contract Addresses](contract-addresses.md)
- [FAQs](faqs.md)
- [Migrating from 1.x](../sdks/typescript/migrating-from-1x.md)
- [Smart Contracts Overview](../smart-contracts/overview.md)
- [SDK Overview](../sdks/overview.md)
