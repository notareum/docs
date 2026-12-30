# Security

This page describes the Notareum Protocol's security model as of protocol v1.1: the contract architecture, access control, the threats the protocol is designed against, and the emergency procedures. v1.1 adds two attack surfaces to those of v1.0. The protocol now decides on-chain which content may exist as a `.nota` file, and it ships a binary file format that wallets will parse from untrusted sources.

## What the protocol guarantees, and what it does not

* **Admission control.** No content becomes a `.nota` file without passing the [Conformance Gate](minting-and-conformance-gate.md), and readers re-apply the same rules when parsing.
* **Honest states.** A reader never presents a file as registered before checking the registry, and never presents a registered file as socially verified.
* **Economic security.** Validators stake NOTA, and a false attestation can cost 25% to 75% of that stake.
* **Access control.** Every privileged operation is gated through `NotareumAccessManager` with named roles.
* **Emergency stop.** Every contract can be paused by `ROLE_PAUSER`.

The gate does not decide whether content is true. A file that has only been minted is `REGISTERED`, which means it is well-formed, inert, and signed by its issuer. Only `VERIFIED` means staked validators have checked it. Integrations must never describe a registered file as safe.

## Contract architecture

**Core**

* `NotareumNotaRegistry`: minting, file records, succession, and aliases
* `NotareumConformanceGate`: on-chain validation of content at mint (replaceable; versioned by ruleset)
* `NotareumVerificationEngine`: social verification lifecycle and consensus
* `NotareumAccessManager`: role-based access control

**Token**

* `NotareumNOTAToken`: ERC-20 with votes, permit, and pause
* `NotareumVeNOTA`: ERC-721 vote-escrow

**Economics**

* `NotareumValidatorStaking`: validator staking and tier management
* `NotareumFeeManager`: fee collection and distribution

**Dispute**

* `NotareumSlashingManager`: validator disputes and content reports

Every contract with privileged functions extends `AccessManaged` and delegates authorization to the central `NotareumAccessManager`. The Conformance Gate is stateless and has no privileged functions; it is replaced, not reconfigured.

## Cryptographic primitives

| Primitive | Algorithm | Purpose |
|---|---|---|
| Issuer signature | EIP-712 typed data, ECDSA secp256k1 with low `s`; ERC-1271 for contract accounts | Prove that `issuer.account` signed the whole content layer |
| File identity | `keccak256` EIP-712 digest under the registry's domain | `notaId`; binds a file to one registry on one chain |
| Resource identity | `keccak256(abi.encodePacked(uint8, uint256, bytes))` | `resourceId` |
| Integrity | CRC-32 per object, `keccak256` digest per trailer | Detect corruption and truncation; not authentication |

v1.0 signed a string built from part of the file with EIP-191 `personal_sign`. That scheme is removed. The EIP-712 signature covers every field, and a wallet shows the issuer the structured fields they are signing.

## Access control

Role definitions are on the [Governance](governance.md#access-control-roles) page. Function-level permissions are configured by `configureAllPermissions()`:

| Contract | Function | Required role |
|---|---|---|
| Every upgradeable contract | `upgradeToAndCall` | `ROLE_UPGRADER` (7-day execution delay) |
| NOTAToken | `mint`, `burn` | `ROLE_OPERATOR` |
| NOTAToken, VeNOTA | `pause` / `unpause` | `ROLE_PAUSER` |
| ValidatorStaking | `slash` | `ROLE_SLASHING_ARBITRATOR` |
| ValidatorStaking | `accrueRewards`, `recordVerification` | `ROLE_OPERATOR` |
| NotaRegistry | `setStatus`, `setVerified` | `ROLE_OPERATOR` |
| NotaRegistry | `setAliasFee`, `setMintFee`, `setMaxMetadataBytes` | `ROLE_PROTOCOL_ADMIN` |
| NotaRegistry | `setConformanceGate` | `ROLE_GATE_ADMIN` (7-day execution delay) |
| NotaRegistry | `denyResource`, `denyIssuer` (add only) | `ROLE_SLASHING_ARBITRATOR` |
| NotaRegistry | `setDenied`, `setIssuerDenied` (add and remove) | `ROLE_PROTOCOL_ADMIN` |
| VerificationEngine | `setFeeManager`, `setRequestTimeout` | `ROLE_PROTOCOL_ADMIN` |
| SlashingManager | `resolveDispute`, `dismissDispute` | `ROLE_SLASHING_ARBITRATOR` |
| SlashingManager | `resolveReport`, `dismissReport` | `ROLE_SLASHING_ARBITRATOR` |
| FeeManager | `setBurnRate`, `setTreasuryRate` | `ROLE_PROTOCOL_ADMIN` |
| FeeManager | `collectFee`, `distributeFees` | `ROLE_OPERATOR` |

> **Specified, not yet implemented.** Some rows describe the specification ahead of the reference contracts. `setConformanceGate` is still assigned to `ROLE_PROTOCOL_ADMIN` (there is no `ROLE_GATE_ADMIN`). `setRequestTimeout`, `resolveReport`, and `dismissReport` do not exist yet.

## Threat model

### T1: Smart contract exploit

**Risk:** reentrancy, logic errors. **Impact:** critical, up to the loss of all staked NOTA.

* All token transfers use OpenZeppelin `SafeERC20`.
* Contracts use Solidity 0.8.27, with built-in overflow protection.
* Independent audits are required before mainnet deployment.

### T2: Validator collusion

**Risk:** a quorum of validators colludes to verify a false file. **Impact:** high; a false verification misleads users.

* At least 3 validators for a `BASIC` quorum, 15 for `INSTITUTIONAL`.
* Slash rates of 25% to 75% make coordinated fraud expensive.
* A reporter reward of 10% of the slash pays for whistleblowing.
* Daily limits bound high-volume campaigns.

### T3: Sybil attack on validators

**Risk:** an attacker creates many validators with minimal stakes to control a quorum. **Impact:** medium.

* Minimum 10,000 NOTA per validator, so a `BASIC` quorum puts at least 30,000 NOTA at risk.
* Higher levels require proportionally more capital.

### T4: Governance attack

**Risk:** a large holder accumulates veNOTA to pass hostile votes. **Impact:** high.

* A timelock of at least 48 hours is recommended on governance actions.
* A foundation multisig veto during bootstrapping.
* The 4-year maximum lock commits attacking capital for years.

### T5: Price manipulation

**Risk:** NOTA price manipulation distorts staking economics. **Impact:** medium.

* Fees are denominated in NOTA, so the protocol depends on no price oracle.
* Fee amounts are adjustable by governance.

### T6: Denial of service on verification

**Risk:** an attacker floods the engine with requests to exhaust validators' daily limits. **Impact:** medium.

* Fees of 100 to 2,000 NOTA per request make flooding expensive.
* Daily limits per tier bound the impact.
* A request that stalls short of quorum expires after `requestTimeout` and is charged for the attestations it drew (specified; see [expiry](verification-engine.md#expiry)).

### T7: Parser differential

**Risk:** two readers interpret the same `.nota` bytes differently, so that a wallet displays one address and a signer or validator sees another. This is the mechanism behind the published signature-spoofing and shadow attacks on signed PDFs. **Impact:** critical.

* One canonical byte representation; every deviation is a rejection, with no lenient mode.
* Object numbers are never reused and content objects are confined to revision 0, so an appended revision cannot shadow signed content.
* The content hash is computed over typed values (EIP-712), not over bytes, so no reader's JSON parser takes part in deciding identity.
* A shared conformance test suite of valid and deliberately malformed files that every SDK must pass before release.

### T8: Conforming but malicious content

**Risk:** a file passes the gate and describes a phishing address, a drainer contract, or an impersonated entity. **Probability:** high. The gate cannot evaluate truth, and minting is open to anyone. **Impact:** high if readers present a registered file as trustworthy; low if they do not.

* `REGISTERED` and `VERIFIED` are distinct states, and readers must present them differently.
* The [control proof](minting-and-conformance-gate.md#control-proof) distinguishes an address minted by its own key from a claim about someone else's resource.
* [Content reports](dispute-resolution.md#content-reports) revoke files and populate the denylist.
* [Display string rules](minting-and-conformance-gate.md#display-string-rules) remove the cheapest attacks, an address or a link inside a name, at mint.

### T9: Forged receipt or rogue registry

**Risk:** an attacker hand-builds a container with a fabricated receipt, or one that names a registry contract the attacker deployed and that reports every file as verified. **Probability:** high; it is trivial to attempt. **Impact:** high if a reader trusts the file's own claims.

* Readers show nothing stronger than "Not confirmed" until they have queried the registry.
* Readers query only registry deployments on their own pinned list, never an address taken from the file.
* Annex snapshots are hints and are labelled with their age when shown offline.

### T10: Gate and denylist capture

**Risk:** whoever controls gate replacement or the denylist blocks a legitimate issuer or resource from minting, or installs a gate that admits unsafe content. **Impact:** high.

* Gate replacement has a role of its own with a 7-day execution delay, and the new source must be published first (specified; see [Governance](governance.md#replacing-the-conformance-gate)).
* A ruleset never relaxes the Content Safety Rules or the signature requirement.
* Every denylist change is an event; removals require `ROLE_PROTOCOL_ADMIN`.
* Existing records are never invalidated by a ruleset change.
* An upgrade of the registry could bypass all of these, so upgrades carry at least the same delay (T12).

### T11: Registry spam

**Risk:** an attacker mints large numbers of files to bloat state, pollute indexers, or bury a legitimate issuer's file among look-alikes. **Impact:** medium.

* Every mint costs gas linear in content size, and governance may set a non-zero `mintFee`.
* An issuer holds at most one open file per resource.
* Look-alike files are `REGISTERED` and `CLAIMED`. The canonical pointer and verification status are what readers and indexers rank by.

### T12: Malicious or faulty upgrade

**Risk:** whoever controls `ROLE_UPGRADER` installs an implementation that takes staked or locked NOTA, rewrites file records, or removes a limit. Or an honest upgrade corrupts stored state through an incompatible storage layout. **Impact:** critical. An upgrade can change any rule of a contract, including its constants.

* Upgrades have a role of their own with a 7-day execution delay, and the new source must be published and verified first. See [Governance](governance.md#upgrading-contracts).
* An upgrade is a public on-chain operation for the whole delay and can be cancelled during it.
* The storage layout of a new implementation is checked against the deployed one before the upgrade is scheduled.
* An implementation cannot be initialized on its own, and a proxy is initialized in the transaction that creates it.

The delay gives notice, and not always an exit. A stake takes 14 days to unbond and a veNOTA lock can run for four years, so a participant who objects to an upgrade cannot always withdraw in time.

## Privacy

Minting publishes the full content layer and metadata in calldata and event logs. This is permanent and is not undone by revocation. Do not include personal data or anything confidential in a `.nota` file. A private-mint mode, in which the issuer proves conformance without revealing content, is future work.

## Emergency procedures

### Pause

Every protocol contract exposes `pause()`, restricted to `ROLE_PAUSER`. When paused:

* `mint`, `requestVerification`, `submitAttestation`, `stake`, `requestUnstake`, `createLock`, and other state-changing operations revert.
* Configuration functions, including `setConformanceGate` and the denylist, and upgrades remain callable, since the incident procedure depends on them.
* Read operations remain available.

While the registry is paused no `.nota` file can be created. Pausing halts the protocol's primary function and should be as brief as the incident allows.

### Fixing a contract

Seven of the nine contracts are [upgradeable](../smart-contracts/overview.md#upgrades). A defect in one of them is fixed by deploying a corrected implementation and upgrading the proxy to it. A defect in the Conformance Gate is fixed by deploying a corrected gate and calling `setConformanceGate`.

Neither is exempt from its delay in an emergency. For an actively exploited defect, the affected contracts are paused for the duration of the delay.

A `notaId` is bound to the registry's address through the EIP-712 domain. An upgrade keeps the address, so every `notaId` stays valid. Migrating the registry to a new address changes the identity of every file. Any registry migration must carry forward a mapping from old to new `notaId` and is treated as a major protocol version.

## Before mainnet

The specification requires, before any mainnet deployment:

1. Three independent smart contract audits.
2. Formal verification of `NotareumVerificationEngine` and `NotareumValidatorStaking`, and of the gate's text-safety and signature rules.
3. A published conformance test suite for the container format, passed by every official SDK, and differential fuzzing of the SDK parsers against each other and against the gate.
4. A bug bounty program active for at least 30 days on testnet.
5. An insurance fund capitalized at 5% of the TVL target.
6. An emergency multisig with at least 3-of-5 signers, geographically distributed.

No audit report has been published for protocol v1.1, and it is deployed on [testnets](../reference/contract-addresses.md) only.

## Reporting a vulnerability

Report security vulnerabilities privately to `security@notareum.com`, following the [security disclosure](../resources/security-disclosure.md) process. Please do not open a public issue.

## Related pages

* [Minting and the Conformance Gate](minting-and-conformance-gate.md)
* [.nota File Format](nota-file-format.md#trust-rules-for-readers) for the reader trust rules
* [Dispute Resolution](dispute-resolution.md)
* [Slashing](slashing.md)
* [Governance](governance.md)
* [Security Disclosure](../resources/security-disclosure.md)
