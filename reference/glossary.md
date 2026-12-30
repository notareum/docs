# Glossary

Canonical definitions for every Notareum term. Use this page as the shared vocabulary between protocol, contracts, SDKs, and integrations. Terms are grouped alphabetically.

Definitions follow protocol v1.1. Where a term changed from v1.0, the entry says so.

> **Specified, not yet implemented.** Four things on this page are in the v1.1 specification but not in the reference contracts yet: content reports, request expiry, the 4,096-byte signature limit, and `ROLE_GATE_ADMIN`. Each entry that depends on one of them says so.

## A

### `.nota` file
A binary container that holds a JSON content layer describing a blockchain resource, the issuer's signature over that content, and the receipt of the mint transaction that created it. Every `.nota` file has a registry record: content that has not been minted is a draft, not a `.nota` file. A typical file is 1.2 to 2 KB; the maximum is 65,536 bytes. In v1.0 a `.nota` file was a signed JSON document. See [.nota File Format](../protocol/nota-file-format.md).

### AccessManager
`NotareumAccessManager` extends OpenZeppelin's `AccessManager`. It holds the protocol's named roles and the function-level permissions of every other contract. See [AccessManager](../smart-contracts/access-manager.md).

### Alias
A name such as `alice.nota`, bound in the registry to a `(resourceId, issuer)` pair. It is lowercase ASCII with a mandatory `.nota` suffix and must match `[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.nota`. An alias is registered by minting a file that carries it, for `aliasFee` NOTA. It is permanent and not transferable, and it resolves to that issuer's head file for the resource. Resolving an alias is not verification. In v1.0 an alias was registered with a separate call and resolved to a `resourceId`. See [Resource Registry](../protocol/resource-registry.md).

### Annex
Any revision of a `.nota` file after revision 0. An annex carries cached snapshots of registry state (`STAT` objects). It is append-only and never alters the minted body. A snapshot is a hint, not a proof: the registry is authoritative. See [.nota File Format](../protocol/nota-file-format.md).

### Attestation
A vote submitted by a validator on a pending social verification request: approval (`true`) or rejection (`false`), through `submitAttestation(notaId, approved)`. Each validator votes once per request. See [Verification Engine](../protocol/verification-engine.md).

## B

### BASIC (tier)
The lowest validator tier. Minimum stake 10,000 NOTA, up to 100 verifications per day, 25% slash rate, 1.0x reward multiplier. See [Staking and Tiers](../protocol/staking-and-tiers.md).

### BASIC (verification level)
The lowest level of social verification: a quorum of 3 validators, a 67% approval threshold, and a fee of 100 NOTA. See [Verification Engine](../protocol/verification-engine.md).

### Bond
NOTA posted by the reporter of a validator dispute or a content report. For a validator dispute the bond is 1,000, 5,000, or 25,000 NOTA depending on the accused validator's tier; it is returned with a reward of 10% of the slashed amount on a guilty verdict, burned on an innocent verdict, and returned on dismissal. For a content report the bond is 1,000 NOTA; it is returned if the report is upheld or dismissed and burned if it is rejected. See [Dispute Resolution](../protocol/dispute-resolution.md).

### Burn rate
The share of collected protocol fees that is permanently removed from supply. Default 10% (1000 bps), maximum 50% (5000 bps), adjustable by governance. See [Fee Model](../protocol/fee-model.md).

### Byzantine fault tolerance
The system's ability to reach a correct outcome although some validators fail or act maliciously. For `n` validators that fail independently with probability `p`, the probability that all fail is `p^n`: about `3.05e-20` for the 15-validator `INSTITUTIONAL` quorum at `p = 0.05`. See [Verification Engine](../protocol/verification-engine.md).

## C

### Canonical file
The file that holds a resource's canonical slot: its socially verified (`VERIFIED`), unexpired file, returned by `canonicalOf(resourceId)`. A resource has at most one. See [Resource Registry](../protocol/resource-registry.md).

### Chain ID
The EIP-155 integer that identifies an EVM-compatible network, stored in a file as `chain.chainId`. It is `0` for chains that have no EIP-155 chain ID. It is one of the three inputs of the resource ID.

### Chain name
The canonical lowercase name of the resource's chain (`ethereum`, `polygon`, `bitcoin`, `solana`), stored as `chain.name`. It must match `[a-z0-9-]{1,32}`.

### Conformance Gate
The `NotareumConformanceGate` contract. Every mint passes through it. It validates the content layer on-chain: format, field limits, text safety, identifier and alias grammar, metadata binding, time window, signature, uniqueness, succession, denylist, and alias availability (rules G1 to G13). It can also be called for free as a `check()` preflight. Passing the gate means the content is well-formed, inert, and signed by its issuer. It does not mean the content is true. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md) and the [ConformanceGate contract](../smart-contracts/conformance-gate.md).

### Container
The binary structure of a `.nota` file: a 16-byte header, numbered typed objects, cross-reference tables, and 64-byte trailers, arranged in revisions. See [.nota File Format](../protocol/nota-file-format.md).

### Content layer
The `CONT` object of a `.nota` file: a JSON object that states the resource, its chain, the issuer, and the validity period. It is what the issuer signs. Hashed as EIP-712 typed data, it gives the `notaId`. See [.nota File Format](../protocol/nota-file-format.md).

### Content report
A bonded challenge to a minted file, as opposed to a validator. The reporter gives a reason (`NON_CONFORMING`, `FALSE_CONTROL`, `IMPERSONATION`, or `MALICIOUS_RESOURCE`) and posts 1,000 NOTA. The file is `DISPUTED` while the report is open. If the report is upheld the file is revoked, and its resource or issuer may be added to the denylist. Content reports are specified in v1.1 and not yet implemented in the reference contracts. See [Dispute Resolution](../protocol/dispute-resolution.md).

### Content Safety Rules
The character-level rules (T1 to T6) that every string in a `.nota` file must satisfy: well-formed UTF-8, no control characters, no bidirectional controls, no invisible or formatting characters, no spaces other than U+0020, and no private-use code points or noncharacters. The gate enforces them at mint and every reader enforces them when parsing. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).

### Control proof
The gate's on-chain finding about whether the issuer controls the resource. `SELF` means the gate established it: the file describes an address, and that address signed the file. `CLAIMED` means the issuer asserts an association that nothing on-chain establishes, which is the normal state of a contract, an NFT, a transaction, or any non-EVM resource. Readers must show the two differently. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).

## D

### Daily limit
The maximum number of attestations a validator may submit per calendar day (UTC): 100 for `BASIC`, 500 for `PROFESSIONAL`, 2,500 for `ENTERPRISE`, and unlimited for `INSTITUTIONAL`. See [Staking and Tiers](../protocol/staking-and-tiers.md).

### Denylist
The registry's list of resource IDs and issuer accounts that can no longer be minted. An entry blocks future mints; it does not alter existing records. Entries are added by `ROLE_SLASHING_ARBITRATOR` or `ROLE_PROTOCOL_ADMIN` and removed only by `ROLE_PROTOCOL_ADMIN`. Every change emits an event.

### Dispute
A formal allegation of validator misconduct, submitted to `NotareumSlashingManager` with `reportValidator(validator, notaId, evidence)` and a bond. It is resolved as guilty, innocent, or dismissed. A dispute is against a validator; a content report is against a file. See [Dispute Resolution](../protocol/dispute-resolution.md).

### Dispute level
The level that sets the bond for a validator dispute: `BASIC` (1,000 NOTA), `ENHANCED` (5,000 NOTA), or `INSTITUTIONAL` (25,000 NOTA). It is determined by the accused validator's tier.

### Draft
Content that has not been minted. A draft is not a `.nota` file, must not be saved with the `.nota` extension, and must not be distributed as one. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).

## E

### ENHANCED (verification level)
The middle level of social verification: a quorum of 7 validators, a 75% approval threshold, and a fee of 500 NOTA.

### ENTERPRISE (tier)
The third validator tier. Minimum stake 250,000 NOTA, up to 2,500 verifications per day, 50% slash rate, 2.5x reward multiplier.

### Evidence hash
The `keccak256` hash of the evidence submitted with a validator dispute or a content report. The hash is stored on-chain; the evidence itself is kept off-chain, for example on IPFS.

## F

### Fee Manager
The `NotareumFeeManager` contract. It collects protocol fees and splits them between a burn, the treasury, and validator rewards. The defaults are 10% burn, 20% treasury, and 70% validators. See [FeeManager](../smart-contracts/fee-manager.md).

## G

### Global Identity Registry
The on-chain `NotareumNotaRegistry`: one record per minted file, plus the canonical file and alias for each resource. It is the authoritative source for the status of a file. See [Resource Registry](../protocol/resource-registry.md).

## H

### HD derivation
Hierarchical-deterministic key derivation, used by exchanges to generate a deposit address per user. Each derived address is an ordinary resource and can be described by its own minted `.nota` file; the custody model does not change.

### Head
An issuer's current open file for a resource, returned by `headOf(resourceId, issuer)`. An issuer has at most one per resource. A successor must name the head in `supersedes`. See [Resource Registry](../protocol/resource-registry.md).

## I

### Identifier
The string that identifies the resource inside a file, stored as `resource.identifier`. Its grammar depends on the type: an EIP-55 checksummed address for `address` and `contract`, a 32-byte lowercase hex hash for `transaction`, an address, `/`, and a decimal token ID for `nft`, a bare CID for `ipfs`, and a URI for `metadata`. Each resource has exactly one valid spelling, so it has exactly one resource ID.

### INSTITUTIONAL (tier)
The highest validator tier. Minimum stake 1,000,000 NOTA, no daily limit, 75% slash rate, 4.0x reward multiplier.

### INSTITUTIONAL (verification level)
The highest level of social verification: a quorum of 15 validators, a 75% approval threshold, and a fee of 2,000 NOTA.

### Issuer
The account that signs a file's content and owns its registry record. It is named by `issuer.account`, is established by the signature and never by who submits the transaction, and is fixed at mint. An issuer's display name (`issuer.name`) is a claim, not an identity. In v1.0 the field was `issuer.address`, and a file could carry a self-asserted `issuer.verified` flag, which v1.1 removes.

## L

### Lock (veNOTA)
An amount of NOTA committed to `NotareumVeNOTA` for a duration between 91 days and 1,461 days (4 years). Each lock is an ERC-721 position whose voting power decays linearly to zero at expiry. The NOTA cannot be withdrawn before the lock expires.

## M

### Metadata
The optional `META` object of a `.nota` file: a canonical JSON object of type-specific data, at most 32,768 bytes, bound to the content by `metadataHash`. In v1.0 it was the `resource.metadata` member of the JSON document.

### Mint
The transaction that creates a `.nota` file: `mint(nota, metadata, signature)` on the registry. It passes the content through the Conformance Gate and writes the registry record, with status `REGISTERED`. Minting replaces v1.0's separate `register()` call: there is no unregistered `.nota` file. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).

## N

### NOTA
The ERC-20 utility and governance token of the protocol. It pays fees, collateralizes validator stakes, is posted as dispute and report bonds, and when locked produces veNOTA voting power. Initial supply 1,000,000,000.

### `notaId`
The `bytes32` identity of a minted file: the EIP-712 digest of its content layer under the registry's domain (name `Notareum`, version `1.1`, the registry's chain ID and address). The issuer's signature is over the `notaId`. It identifies a file, where the resource ID identifies the resource the file describes. See [.nota File Format](../protocol/nota-file-format.md).

### NotaRegistry
The `NotareumNotaRegistry` contract. It mints files and keeps one record per file, keyed by `notaId`. It tracks succession, the canonical file of each resource, aliases, expiry, and the denylist. See [NotaRegistry](../smart-contracts/nota-registry.md).

## P

### PROFESSIONAL (tier)
The second validator tier. Minimum stake 50,000 NOTA, up to 500 verifications per day, 35% slash rate, 1.5x reward multiplier.

## Q

### Quorum
The number of attestations a social verification request needs before it can resolve: 3 for `BASIC`, 7 for `ENHANCED`, 15 for `INSTITUTIONAL`. See [VerificationEngine](../smart-contracts/verification-engine.md).

## R

### Receipt
The `RCPT` object of a `.nota` file. It names the registry, the `notaId`, the resource ID, the ruleset, and the control proof, and locates the mint transaction. It is a locator, not a proof: a receipt can be fabricated, so a reader confirms the record on-chain before presenting a file as registered. See [.nota File Format](../protocol/nota-file-format.md).

### Registered
The status of a file that has been minted and not socially verified. It means the file passed the Conformance Gate: the content is well-formed, inert, and signed by its issuer. It does not mean the content is true, and a registered file is not a verified one. `REGISTERED` replaces v1.0's `UNVERIFIED` and keeps its value (0). See [Resource Registry](../protocol/resource-registry.md).

### Registry verification
Confirmation that a file is a genuine minted file: its content passed the Conformance Gate at mint, and anyone can read its record from the registry. It is automatic for every file and costs a reader one read call. It is distinct from social verification. See [.nota File Format](../protocol/nota-file-format.md).

### Resource
A blockchain entity that one or more `.nota` files describe: an address, a transaction, a contract, an IPFS CID, an NFT, or metadata.

### Resource ID
The deterministic `bytes32` identifier of a resource, computed as `keccak256(abi.encodePacked(uint8(resourceType), uint256(chainId), bytes(identifier)))`. It is identical across SDKs and contracts and unchanged from v1.0. It identifies a resource, where `notaId` identifies a file: several files can describe one resource.

### Resource type
One of six built-in categories: `address` (0), `transaction` (1), `contract` (2), `ipfs` (3), `nft` (4), `metadata` (5). Governance can add types. The content layer names its type as a lowercase string.

### Revision
A run of objects in a `.nota` file that ends in a cross-reference table and a trailer. Revision 0 is the minted body and is immutable; later revisions are annexes.

### Revocation
The terminal transition of a file to `REVOKED`. The issuer can revoke their own file with `revoke(notaId)` while it is `REGISTERED` or `VERIFIED`; an upheld content report also revokes a file. A revoked record stays in the registry permanently: revocation marks a record, it does not erase it.

### Ruleset
The version number of the Conformance Gate rules a file passed at mint. It is stored in the registry record and in the file's receipt. The current ruleset is 1.

## S

### Signature
The `SIGN` object of a `.nota` file. For an externally owned account it is a 65-byte ECDSA (secp256k1) signature over the `notaId`, made as an EIP-712 typed-data signature; for a contract account on the registry chain it is an ERC-1271 signature. The signer must equal `issuer.account`. v1.0 signed an EIP-191 message built from part of the file; v1.1 signs the whole content layer.

### Slashing
The reduction of a validator's staked NOTA as the penalty of a guilty verdict in a dispute. The rate depends on the validator's tier: 25% for `BASIC`, 35% for `PROFESSIONAL`, 50% for `ENTERPRISE`, 75% for `INSTITUTIONAL`. The reporter receives 10% of the slashed tokens and the rest is burned. See [Slashing](../protocol/slashing.md).

### Social verification
Verification of a minted file by the Verification Engine: independent staked validators check the file and reach a quorum. It is optional, and it is what v1.0 called simply verification. Its outcome is the status `VERIFIED`. See [Verification Engine](../protocol/verification-engine.md).

### Socially verified
The state of a file that has completed social verification. Its registry status is `VERIFIED`, at the level of the request that verified it.

### Staking
Bonding NOTA in `NotareumValidatorStaking` to act as a validator. The stake gates attestation rights, determines the tier, and is exposed to slashing. See [Staking and Tiers](../protocol/staking-and-tiers.md).

### Succession
Replacing a minted file by minting a new one whose `supersedes` names it. Content is immutable once minted, so succession is the only way to change a name, a description, or any other part of a file. See [Resource Registry](../protocol/resource-registry.md).

## T

### Threshold
The minimum share of approvals among the attestations cast for a request to resolve as verified: 67% (6700 bps) for `BASIC`, 75% (7500 bps) for `ENHANCED` and `INSTITUTIONAL`.

### Tier
A validator classification (`BASIC`, `PROFESSIONAL`, `ENTERPRISE`, `INSTITUTIONAL`) assigned automatically from staked NOTA. It determines the daily limit, the slash rate, and the reward multiplier.

### Travel Rule
FATF Recommendation 16, which requires originator and beneficiary information to accompany covered transfers between virtual asset service providers. Everything in a minted `.nota` file is public and permanent, so Travel Rule data must not be placed in one; it is exchanged out of band.

### Treasury
The governance-controlled address that receives the treasury share of collected fees: 20% by default. The address is set with `NotareumFeeManager.setTreasury`.

## U

### Unbonding period
The mandatory 14 days between `requestUnstake` and `completeUnstake`. It stops a validator from exiting immediately after misbehaving.

### Upgrade
Replacing the code behind a contract's proxy with `upgradeToAndCall`. The address and the stored state stay, so every `notaId` stays valid. Restricted to `ROLE_UPGRADER`, with an execution delay of at least 7 days in the specification. See [Upgrades](../smart-contracts/overview.md#upgrades).

### UTI (Universal Transfer Interface)
The design concept behind Notareum: a standard for sharing and verifying blockchain resources as portable, cryptographically signed, registry-backed files, on any chain.

## V

### Validator
An account with at least 10,000 NOTA staked in `NotareumValidatorStaking`, eligible to submit attestations on social verification requests. Validators are organized into four tiers.

### Verification Engine
The `NotareumVerificationEngine` contract, which performs social verification: it manages the lifecycle of a request, collects attestations, applies the quorum rules, and updates the file's status in the registry. See [VerificationEngine](../smart-contracts/verification-engine.md).

### Verification level
The level of social verification applied to a file: `BASIC`, `ENHANCED`, or `INSTITUTIONAL`. It determines the quorum, the approval threshold, and the fee. A file's level is fixed by the request that verified it.

### Verification status
The registry state of a file: `REGISTERED`, `PENDING`, `VERIFIED`, `DISPUTED`, `REVOKED`, or `SUPERSEDED`. `REGISTERED` replaces v1.0's `UNVERIFIED`, and `SUPERSEDED` is new in v1.1. Expiry is not a status: a file whose `expiresAt` has passed keeps its status and is treated as not live.

### veNOTA
Vote-escrowed NOTA. Each lock in `NotareumVeNOTA` is an ERC-721 position holding NOTA for 91 days to 4 years. Its voting power is `amount * timeRemaining * 10 / 1461 days`: 10 times the locked amount at the maximum lock, decaying linearly to zero at expiry. See [veNOTA](../smart-contracts/venota.md).

### Vote-escrow
The mechanism of locking a token for a period to receive time-weighted governance power. Popularized by Curve's veCRV; Notareum applies it to NOTA.

## W

### Whitepaper
"The Notareum Protocol: A Universal Transfer Interface for Verified Blockchain Resource Sharing", the paper that explains the design of the protocol. Version 1.1.1, December 2026, describes protocol v1.1. Where the paper and the specification differ, the specification is the authority. See [Whitepaper](../resources/whitepaper.md).

## Related pages

- [Protocol Overview](../protocol/overview.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [Smart Contracts Overview](../smart-contracts/overview.md)
- [FAQs](faqs.md)
- [Error Codes](error-codes.md)
