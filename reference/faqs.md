# FAQs

Frequently asked questions about the Notareum protocol, token, validator economics, and integration patterns. Each answer links to the canonical doc for further reading.

Answers describe protocol v1.1. The contracts are deployed on four testnets: see [Contract Addresses](contract-addresses.md).

## Protocol basics

### What is a `.nota` file?

A `.nota` file is a portable container for a blockchain resource: a wallet address, a smart contract, a transaction, an NFT, or an IPFS CID. It is a binary file with a JSON content layer inside it. The content states the resource, its chain, and the issuer; the file also carries the issuer's signature over that content and the receipt of the transaction that created it.

A file exists only once its content has been minted through the registry, so every `.nota` file has an on-chain record that anyone can check. See [.nota File Format](../protocol/nota-file-format.md).

### What is minting?

Minting is how a `.nota` file is created. The issuer composes the content, signs it as EIP-712 typed data, and the signed content is sent to `mint()` on the registry. The registry passes it through the Conformance Gate, a contract that accepts the content only if it is well-formed, free of unsafe characters, and signed by the issuer it names. If the gate accepts, the registry writes the record and the file can be written. If it refuses, no file exists.

Until it is minted, content is a draft. A draft is not a `.nota` file and must not be saved or shared as one. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).

### What is the difference between a registered file and a verified one?

Every minted file is **registered**. That is registry verification, and it is automatic: the content passed the gate, and anyone can confirm the record with one read call. It tells you the file is well-formed and that the issuer named in it signed it. It does not tell you the content is true. Anyone can mint a file about any resource.

A file is **verified** only after social verification: the issuer, or anyone willing to pay the fee, submits the file to the Verification Engine, and a quorum of staked validators checks that the resource exists, that the issuer controls it, that the name does not impersonate anyone, and that the resource is not known to be malicious. Its status is then `VERIFIED`.

A registered file is not a verified one. Wallets and other readers must show the two differently, and must not describe a registered file as verified or safe. See [Verification Engine](../protocol/verification-engine.md).

### Why can't I edit a `.nota` file?

The content is immutable once minted: the file's identity, its `notaId`, is a hash of the content, and the issuer's signature covers all of it. To change a name, a description, or anything else, the issuer mints a successor whose `supersedes` field names the current file. The registry tracks the chain of versions, and an alias follows the issuer to the new file.

A registered predecessor becomes `SUPERSEDED` at once. A verified predecessor stays `VERIFIED` until the successor is itself verified, so correcting a description does not cost the resource its verified file. See [Resource Registry](../protocol/resource-registry.md).

### What in a `.nota` file is public?

Everything. Minting publishes the full content and metadata on-chain, in calldata and event logs, permanently. Revocation marks a record; it does not erase it. Do not put personal data, secrets, or anything you may need to retract in a file. See [Security](../protocol/security.md).

### Is Notareum just ENS?

No. ENS resolves names to addresses on Ethereum. Notareum differs in four ways:

1. It is chain-agnostic: a file names its chain, and EVM and non-EVM chains are both supported.
2. A file describes more than an address: contracts, transactions, NFTs, and IPFS CIDs are resource types too.
3. Every file is signed by its issuer and admitted by an on-chain gate, and the registry records whether the issuer's control of the resource was established on-chain (`SELF`) or only asserted (`CLAIMED`).
4. Staked validators can verify a file, and a file can be revoked.

Notareum has its own aliases, such as `alice.nota`. An alias must end in `.nota`, so an ENS name cannot be used as one, though a file's metadata can record an ENS name. See [Wallet Address Sharing](../use-cases/wallet-address-sharing.md).

### Which chains does Notareum support?

The registry itself runs on four testnets today: Ethereum Sepolia, Polygon Amoy, BNB testnet, and Base Sepolia. What a file can *describe* is a separate matter.

The format is chain-agnostic. A file names its chain with `chain.name` and `chain.chainId`, where the chain ID is the EIP-155 ID for an EVM chain and `0` for a chain that has none, such as Bitcoin or Solana.

What the gate can check differs by chain. For EVM resources it checks the identifier in full, including the EIP-55 checksum. For chains without an EIP-155 chain ID it checks only the character set; whether the string is a valid address on that chain is checked by the SDK before signing and by validators during social verification. The control proof can be `SELF` only for an EVM address that signed its own file. Every other resource is `CLAIMED` until validators have verified it. See [Cross-Chain Identity](../use-cases/cross-chain-identity.md).

### Why does the protocol need a token?

The `$NOTA` token has three functions:

1. **Fee payment.** Social verification and alias registration are paid in NOTA, and governance may set a mint fee. Collected fees are split between a burn, the treasury, and validator rewards.
2. **Validator collateral.** Validators stake NOTA, and the stake is slashed if they are found to have approved a file they should not have. The stake is what makes an attestation costly to give falsely.
3. **Governance.** NOTA locked as veNOTA carries voting power.

See [$NOTA Token](../token/nota-token.md).

### How is the protocol decentralized?

In some respects it is, and in others it is not yet:

1. **Minting is open.** Anyone can mint a file. The rules are public and a contract applies them identically to every issuer.
2. **The validator set is permissionless.** Any account that stakes 10,000 NOTA is a validator, and tiers follow from stake.
3. **Administration starts centralized.** In the first phase of the governance roadmap a foundation multisig holds the administrative roles, and veNOTA votes are for signalling. Later phases move parameter changes to on-chain votes. Dispute arbitration is likewise held by a single role, intended for a multisig, as a bootstrapping compromise.
4. **The code is open source.** The specification, contracts, and SDKs are MIT-licensed.

Whoever controls the denylist and gate replacement can stop a resource or an issuer from minting. The protocol does not claim to be censorship-resistant at the mint boundary; it makes every such action a public event. See [Governance](../protocol/governance.md).

### What is the verification quorum?

The quorum is the number of validator attestations a social verification request needs, and the threshold is the share of them that must approve:

| Level | Validators | Approval | Fee |
|---|---:|---:|---:|
| Basic | 3 | 67% | 100 NOTA |
| Enhanced | 7 | 75% | 500 NOTA |
| Institutional | 15 | 75% | 2,000 NOTA |

See [VerificationEngine](../smart-contracts/verification-engine.md).

## Versions and SDKs

### Is protocol v1.1 final?

v1.1 is the active version of the protocol and supersedes v1.0. The reference contracts and the TypeScript SDK 2.x implement it, and a few rules written after that implementation are specified but not enforced yet: request expiry for social verification, the 4,096-byte limit on a signature, the dedicated role for replacing the Conformance Gate, and content reports. See the [Changelog](changelog.md).

### Which SDKs support v1.1?

Only the TypeScript SDK, from version 2.0.0. The Python and Rust SDKs implement protocol v1.0: they cannot create or read v1.1 files and cannot call the v1.1 contracts. See the [SDK Overview](../sdks/overview.md).

### I have a v1.0 `.nota` file. Is it still valid?

No. A v1.0 file is a JSON document, and a v1.1 reader does not accept it as a `.nota` file. It must never be shown as registered or verified on the strength of the `verification` block inside it, which its author could write freely.

It can be migrated. The TypeScript SDK imports a v1.0 document as a draft, mapping its fields onto the v1.1 content; the issuer then signs the draft and mints it. See [Migrating from 1.x](../sdks/typescript/migrating-from-1x.md).

## Costs and gas

### What does it cost to create a `.nota` file?

Minting is a transaction, so it always costs gas on the registry chain. On top of gas:

- `mintFee` is 0 NOTA initially. Governance may raise it, up to a hard cap of 10 NOTA.
- `aliasFee` is charged when the mint registers a new alias. Its amount is set by governance.
- Social verification is optional and costs 100, 500, or 2,000 NOTA depending on the level.

The account that submits the mint pays the gas and the fees, and it need not be the issuer. A wallet or integrator can relay a mint so that creating a file costs the issuer nothing. See [Fee Model](../protocol/fee-model.md).

### Are fees paid in NOTA or in gas?

Both. Gas is the transaction fee of the registry chain, paid in its native asset. Protocol fees are paid in NOTA through an ERC-20 allowance: approve the registry for mint and alias fees, and the Verification Engine for verification fees, before sending the transaction.

### Do I need NOTA to read a `.nota` file?

No. Parsing a file, checking its signature, and confirming its record on the registry need no NOTA and no transaction, only a read call. NOTA is needed to register an alias, to request social verification, to stake as a validator, and to post a bond.

## Revocation and lifecycle

### How does revocation work?

The issuer calls `revoke(notaId)` on the registry. The file's status becomes `REVOKED`, which is terminal, and if the file was canonical for its resource the canonical pointer is cleared. Readers show a prominent warning on a revoked file and do not offer it as a transaction destination.

An issuer can revoke a file that is `REGISTERED` or `VERIFIED`. A file that is `PENDING` or `DISPUTED` cannot be revoked until that process ends. See [NotaRegistry](../smart-contracts/nota-registry.md).

A file can also be revoked against its issuer's will, when a content report against it is upheld.

> **Specified, not yet implemented.** Content reports are part of the v1.1 specification. The reference `NotareumSlashingManager` handles disputes against validators only.

### Can a revoked file be un-revoked?

No. Revocation is terminal for that `notaId`, and the record stays in the registry permanently. The issuer can mint a new file for the same resource, which is a new record with its own `notaId` and starts at `REGISTERED`.

### What happens to validator attestations when a file is revoked?

They stay in the event log as history. When an issuer revokes their own file, nobody is penalized. When a verified file is revoked because a content report was upheld, the upheld report is evidence: anyone may then open a dispute against each validator who approved the file.

### Does a file expire?

Only if its issuer set `expiresAt`. Expiry is not a status. An expired file keeps its status, but it is no longer live: it cannot be submitted for verification, it cannot be canonical, and readers warn on it.

## Validator economics

### How do validators earn rewards?

Two ways:

1. **Verification fees.** When a request is approved, its full fee is divided equally among the validators who approved it.
2. **Distributed fees.** Fees that reach the `NotareumFeeManager`, such as the half of a rejected request's fee that is not refunded, are split between a burn (10% by default), the treasury (20%), and validators (70%). A validator claims their share with `claimReward()`.

See [Fee Model](../protocol/fee-model.md) and [Staking and Tiers](../protocol/staking-and-tiers.md).

### What happens if a validator goes offline?

Nothing is slashed for inactivity. Slashing follows only from a guilty verdict in a dispute. A validator who does not attest earns nothing, and a request that never reaches quorum is meant to expire after `requestTimeout` (7 days by default), with the requester refunded in proportion to the attestations that were not delivered.

> **Specified, not yet implemented.** Request expiry (`expireRequest`, `requestTimeout`) is in the v1.1 specification. In the reference `NotareumVerificationEngine` a request has no deadline.

### Can a validator exit the network?

Yes. Call `requestUnstake(amount)`, wait the 14-day unbonding period, then call `completeUnstake()`. The stake leaves `stakedAmount` when the request is made, so the validator's tier is recalculated immediately. Tokens already in the unbonding queue are not slashable in this version, which the specification records as a known limitation. See [ValidatorStaking](../smart-contracts/validator-staking.md).

## Governance

### Who controls protocol parameters?

Privileged functions are restricted to named roles in `NotareumAccessManager`. `ROLE_PROTOCOL_ADMIN` sets fees, limits, resource types, and the burn and treasury rates; `ROLE_SLASHING_ARBITRATOR` resolves disputes; `ROLE_PAUSER` can pause contracts. In the first phase of the roadmap these roles are held by a foundation multisig; later phases put parameter changes behind veNOTA votes.

Some values are contract constants that no function sets: the quorums, thresholds, and fees of the three verification levels, and the 10 NOTA cap on the mint fee. Changing one takes a contract upgrade.

Replacing the Conformance Gate changes what content can exist, so the specification gives it a role of its own, `ROLE_GATE_ADMIN`, with a 7-day execution delay.

> **Specified, not yet implemented.** In the reference contracts `setConformanceGate` answers to `ROLE_PROTOCOL_ADMIN`; `ROLE_GATE_ADMIN` and its delay do not exist yet.

See [Governance](../protocol/governance.md) and [AccessManager](../smart-contracts/access-manager.md).

### Are the contracts upgradeable?

Seven of the nine are, through UUPS proxies. An upgrade keeps a contract's address and its stored state, so files keep their `notaId` and balances do not move. It can change any rule of the contract, so upgrades have a role of their own, `ROLE_UPGRADER`, and the specification requires a public delay of at least 7 days before one takes effect. The Conformance Gate and the access manager are replaced rather than upgraded.

The testnet contracts on Polygon Amoy predate this and are not upgradeable. See [Upgrades](../smart-contracts/overview.md#upgrades).

### How do I vote?

1. Hold NOTA.
2. Call `createLock(amount, duration)` on `NotareumVeNOTA` to lock it for between 91 days and 1,461 days (4 years). Each lock is an NFT.
3. The lock's voting power is highest when it is created and decays linearly to zero at expiry. A longer lock gives more.

In the first phase of the governance roadmap, veNOTA votes are signalling votes and are not binding. See [veNOTA](../smart-contracts/venota.md) and [Participating in Governance](../guides/participating-in-governance.md).

### When will mainnet launch?

No date is published. The contracts run on four [testnets](contract-addresses.md) today. The specification sets requirements that must be met before a mainnet deployment, among them three independent audits, formal verification of the core contracts, a published conformance test suite for the file format, and a bug bounty that has run on testnet for at least 30 days. See [Security](../protocol/security.md) and the [Changelog](changelog.md).

## Licensing and usage

### What is the license?

The protocol specification, the smart contracts, the SDKs, the dApp, and the whitepaper are MIT-licensed. The code is free to fork, modify, and deploy for any purpose including commercial. See the `LICENSE` file in each repository.

### Can I fork the protocol?

Yes. The MIT license permits full forks. Anyone can deploy their own instance. A file is bound to the registry that minted it, and a reader trusts only the registries on its own pinned list, so files from a fork are not accepted by readers of the canonical deployment.

### Can I use `.nota` files in my closed-source product?

Yes. The MIT license permits use in proprietary software. You are not required to open-source your integration.

### Are there trademark restrictions?

The protocol name and logo (see [Brand Assets](../resources/brand-assets.md)) are subject to the brand usage guidelines: you can reference "Notareum" as an integrated protocol, but cannot claim endorsement or use the logo in a way that suggests official affiliation without permission.

## Integration

### How do wallets integrate Notareum?

A wallet is a reader. The minimum integration:

1. Detect a `.nota` file (upload, QR code, or a `nota:` reference).
2. Verify it with the SDK. `ntm.nota.verify(bytes)` parses the file strictly, recomputes its identifiers, checks the signature, checks that the file names a registry the wallet trusts, and confirms the record on-chain.
3. Show the state that was established and nothing stronger: not confirmed, registered, socially verified, or a warning. Show `SELF` and `CLAIMED` control differently.
4. Do not offer a file as a transaction destination when its state is a warning (disputed, revoked, superseded, or expired) unless the user explicitly overrides.

See [Integrating Notareum](../guides/integrating-notareum.md) and [Wallet Address Sharing](../use-cases/wallet-address-sharing.md).

### How do exchanges integrate Notareum?

An exchange mints a file for an address it wants customers to rely on and requests social verification for it. A customer's wallet verifies the file before sending. Minting publishes the content permanently, so a file must not carry customer data. See [Exchange Deposits](../use-cases/exchange-deposits.md).

### Can I use Notareum without the on-chain registry?

Not to create a file: minting is the only way a file comes into existence. For reading, the offline checks (strict parse, recomputed identifiers, signature, pinned registry) show that a file is well-formed and signed by its issuer. They do not show that it was minted, because a receipt can be fabricated. Until the registry has been consulted a reader must present the file as "Not confirmed".

### Is there a hosted service I can call?

The protocol is a set of contracts, and reading from it needs only an RPC endpoint for the registry chain. A file can also be shared by reference and rebuilt from its mint event, so a lost file can be recovered from the chain. The reference dApp is linked from the top of this site.

## Security and audits

### Has the protocol been audited?

No audit report has been published. The specification requires three independent audits before any mainnet deployment. See [Security](../protocol/security.md).

### How do I report a vulnerability?

Follow the [Security Disclosure policy](../resources/security-disclosure.md). Do not open a public issue for a security finding.

## Related pages

- [Glossary](glossary.md)
- [Error Codes](error-codes.md)
- [Contract Addresses](contract-addresses.md)
- [Changelog](changelog.md)
- [Security Disclosure](../resources/security-disclosure.md)
