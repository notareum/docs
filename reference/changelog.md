# Changelog

All notable changes to the Notareum protocol specification, smart contracts, SDKs, and dApp are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com) and the protocol follows [Semantic Versioning](https://semver.org).

Sections per release cover, where relevant:

- **Protocol** (specification)
- **Contracts** (`github.com/notareum/contracts`)
- **TypeScript SDK** (`@notareum/sdk`)
- **Python SDK** (`notareum`)
- **Rust SDK** (`notareum`)
- **dApp** (`github.com/notareum/dapp`)

## Unreleased

### Protocol
- Drafting v1.1 schema for cross-chain attestation aggregation.
- Evaluating ZK attestation scheme for privacy-preserving verification.

### Contracts
- Hardhat to Foundry migration tracking in `contracts#42`.
- Formal verification targets for `NotaRegistry` invariants in progress.

### TypeScript SDK
- Native browser `fetchAddresses` with integrity verification.
- Streaming attestation subscription via WebSocket providers.

### Python SDK
- Async-first API refactor being evaluated.
- `pandas` accessors for registry exports.

### Rust SDK
- `no_std` feature flag for embedded targets under investigation.
- WebAssembly build matrix expanding to browser runtime.

### dApp
- Wallet integration rewrite on WalletConnect v2.
- Validator dashboard for stake, tier, and slash exposure.

## [1.0.0-alpha] – 2026-04

Initial public alpha. Targets Ethereum Sepolia for end-to-end testing. Mainnet deployment pending external audits.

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
- Package: `notareum`.
- Runtime support: Python 3.10+, type-hinted dataclasses, sync and async helpers.
- `web3.py` integration with `eth_account` for EVM signing.
- Ed25519 and Schnorr secp256k1 signers for Solana and Bitcoin resources.
- Full contract surface mirrored from TypeScript SDK.
- FastAPI-friendly dependency injection pattern documented.
- 189 tests passing across unit, integration, and protocol-round-trip suites.

### Rust SDK
- Crate: `notareum` (single crate, published on crates.io).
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

The protocol specification and SDKs share a major version. Breaking changes (schema, resource ID computation, canonical serialization, SDK entry point) increment the major version. Contract upgrades that do not change external selectors or storage layout are patch releases. Contract upgrades that change observable behavior are minor or major releases with coordinated SDK updates.

Pre-1.0 `alpha` and `beta` tags are used to signal non-production readiness. `1.0.0` designates the first production-ready release activated on mainnet.

## Related pages

- [Contract Addresses](contract-addresses.md)
- [FAQs](faqs.md)
- [Smart Contracts Overview](../smart-contracts/overview.md)
- [SDK Overview](../sdks/overview.md)
