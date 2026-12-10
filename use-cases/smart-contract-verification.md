# Smart Contract Verification

A deployed smart contract is bytecode at an address. Nothing in that bytecode tells a user who wrote it, which source it was compiled from, or whether it has been audited. Block explorers partly solve this with source uploads, but that is per-chain and tells you nothing about who stands behind the contract. Notareum lets a team mint a `.nota` file for a contract address that names the issuer and points to the source and audits, and lets staked validators attest that the issuer really is the party behind the contract.

This page describes protocol v1.1 (draft). Code uses the TypeScript SDK 2.x.

## What a contract file says

A `.nota` file of type `contract` carries:

- The chain and the contract address.
- The issuer: the account that signed the file and owns its registry record.
- A name and description.
- Metadata chosen by the issuer, for example a source repository and commit, compiler settings, and pointers to audit reports.

And the registry holds, for that file:

- Its status: `REGISTERED` once minted, `VERIFIED` if validators have approved it.
- Its control proof.

## A contract file starts as a claim

The control proof of a contract file is always `CLAIMED`. The Conformance Gate can establish control on-chain in exactly one case: an address file minted by that address's own key. For a contract it cannot, so the gate records that the issuer *asserts* an association with the contract, and nothing more.

This matters because anyone can mint a file about any contract. A registered contract file tells you the file is well formed and signed by its issuer. It does not tell you the issuer deployed, owns, or has anything to do with the contract. A wallet must not present a registered, `CLAIMED` file as speaking for the contract.

Social verification is what closes the gap. When the issuer requests it, validators check:

- **Existence.** A contract is deployed at that address on the named chain.
- **Control.** Evidence ties the issuer to the contract: the issuer is the contract's deployer or its owner.
- **Identity.** The name and issuer name do not impersonate another project.
- **Safety.** The contract is not a known drainer or a counterfeit of another asset.

A file that passes becomes `VERIFIED` and is the one canonical file for that contract.

## Trust model

```mermaid
flowchart LR
    subgraph Developer
        A[Source commit] --> B[Build and deploy]
        B --> C[Contract address]
    end
    subgraph Minting
        C --> D[Compose the content]
        D --> E[Sign and mint]
        E --> F[REGISTERED, control CLAIMED]
    end
    subgraph Social["Social verification"]
        F --> G[requestVerification]
        G --> H[Validators check existence, control, identity, safety]
        H --> I[VERIFIED and canonical]
    end
    subgraph Consumer
        I --> J[Wallet or dapp]
    end
```

## Minting the contract file

Mint from the account that can be shown to control the contract: the deployer, or the contract's owner. That is the evidence validators will look for.

```typescript
import { Contract } from "ethers";
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer: deployer, contracts });

const minted = await ntm.nota.create({
  type: "contract",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed", // EIP-55 checksum required
  name: "Acme Vault v2",
  description: "ERC-4626 vault. Upgradeable through a 7-day timelock.",
  alias: "acme-vault-v2.nota",
  issuerName: "Acme DAO",
  issuerEntityType: "organization",
  metadata: {
    sourceRepo: "github.com/acme/contracts",
    sourceCommit: "9a7f2c1e4b0d5e8fa3b2c7d1e0f6a9b4c8d2e5f7",
    compiler: "solc-0.8.27",
    optimizer: { enabled: true, runs: 200 },
    upgradeable: true,
    proxyType: "UUPS",
    timelockSeconds: 604800,
    audits: [
      { auditor: "Example Audits", reportCid: "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi", date: "2026-03-12" },
    ],
  },
});

// Optional second stage: ask validators to attest to the file.
const fee = await ntm.verification.getVerificationFee(VerificationLevel.ENHANCED);
const nota = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 amount) returns (bool)"],
  deployer,
);
await (await nota.approve(ntm.verification.address, fee)).wait();
await ntm.verification.requestVerification(minted.notaId, VerificationLevel.ENHANCED);
```

Two things to keep in mind about the metadata:

- **It is the issuer's statement.** The gate checks that metadata is structurally sound and free of unsafe characters. It does not check that a commit hash or an audit entry is true. A consumer who cares follows the pointers and checks for itself.
- **It is public and permanent**, like everything else in the file.

Links belong in metadata, not in the name or description. The gate refuses a display string that contains `://` or anything that looks like an address.

## Consumer verification

A wallet or dapp that wants to gate an interaction on a contract's standing looks up the canonical file for the address and checks it:

```typescript
import { Notareum, NOTA_ZERO_HASH, ResourceType, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, contracts }); // read-only

async function assertContractTrusted(
  chainId: number,
  address: string, // EIP-55 checksummed
  required: VerificationLevel = VerificationLevel.ENHANCED,
) {
  // 1. Is there a socially verified file for this contract?
  const resourceId = ntm.registry.computeResourceId(ResourceType.CONTRACT, chainId, address);
  const canonical = await ntm.registry.canonicalOf(resourceId);
  if (canonical === NOTA_ZERO_HASH) {
    throw new Error("No socially verified file exists for this contract.");
  }

  // 2. Rebuild it from the chain and apply all five reader trust rules.
  const bytes = await ntm.registry.reconstruct(canonical);
  const { file, standing } = await ntm.nota.verify(bytes);

  // 3. Require the state and the level.
  if (standing.state !== "socially-verified" || standing.record === null) {
    throw new Error(`Not usable: ${standing.label}`);
  }
  if (standing.record.level < required) {
    throw new Error(`Verified at ${standing.level}, below the required level.`);
  }

  return {
    name: file.content.resource.name,
    issuer: file.content.issuer.name,
    issuerAccount: file.content.issuer.account,
    level: standing.level,
    metadata: file.metadata, // the issuer's statements: source, audits
    notes: standing.notes,
  };
}
```

`provider` here is the registry chain's provider. To also confirm that code still exists at the address, query the contract's own chain with a provider for that chain.

A dapp can then display "Acme Vault v2, issued by Acme DAO, socially verified (enhanced)" on its confirm screen, with links to the source commit and audit reports taken from the metadata and shown as plain text.

If you are handed a file instead of an address, call `ntm.nota.verify(bytes)` on it directly and apply the same checks. A file whose state is `registered` should be shown as registered and `claimed`, never as verified.

## Proxy and upgradeable contracts

Upgradeable contracts complicate things because the logic behind a proxy can change. A proxy address and an implementation address are two different resources, so they get two files:

1. **A proxy file** for the proxy address. Its metadata can describe the upgrade process: proxy type, timelock, admin.
2. **An implementation file** for the current logic contract. Each upgrade deploys a new implementation, which is a new resource and gets a new file.

A wallet can require both: the proxy has a verified file, and the proxy's current implementation has a verified file.

```typescript
async function checkProxyAndImpl(chainId: number, proxyAddr: string, implAddr: string) {
  const proxy = await assertContractTrusted(chainId, proxyAddr);
  const impl = await assertContractTrusted(chainId, implAddr);
  return { proxy, impl };
}
```

Remember that verification is of a file as it stood when validators voted. A proxy that is verified today can be pointed at a different implementation tomorrow. That is why the implementation gets its own file, and why an issuer can set `expiresAt` to bound how long a file should be relied on.

## Changing a file

Minted content is immutable. To update a description or the metadata, for instance to add a new audit, the issuer mints a successor for the same contract. If the current file is `VERIFIED`, it stays verified and canonical until the successor is itself verified, so the contract is never without a verified file during the change.

## Publishing audit reports

Audit information in a contract file's metadata is the issuer's own statement. One way to give it independent weight uses nothing but ordinary files:

- The auditor publishes the report to IPFS and mints a file of type `ipfs` whose identifier is the report's CID. The issuer of that file is the auditor's account.
- The contract file's metadata references the report by CID.
- A consumer rebuilds the report file from the chain, checks its standing, and checks that its issuer is the account the auditor is known by.

Validators do not vote on audit findings. An attestation is a single approve-or-reject vote on a file, against the checks listed above.

## Revocation and reports

- **Issuer revocation.** If a vulnerability is found, the issuer revokes the file with `ntm.registry.revoke(notaId)`. Readers show a revoked file as a warning, so consumers stop routing users to the contract.
- **Key hygiene.** The issuer of a record cannot be changed, and an issuer who loses its key can no longer revoke or replace its files. Organizations should mint from a contract account on the registry chain, so that signing authority can be rotated behind a stable address.
- **Third-party challenge.** Someone other than the issuer who believes a file is false or describes a malicious contract challenges it with a content report. If the report is upheld, the file is revoked.

> **Specified, not yet implemented.** Content reports (`reportNota`, `resolveReport`, `dismissReport`) are part of the v1.1 specification. The reference `NotareumSlashingManager` contract and the SDK do not implement them yet.

## Integration patterns

- **Block explorers** look up the canonical file for a contract address and show its name, issuer, and level.
- **Wallets** require a socially verified file at a chosen level before enabling approval-heavy actions such as `approve(max)` or permit signatures.
- **DEX aggregators** can prefer routes through contracts that have a verified file.
- **Security products** subscribe to the registry's `StatusChanged` and `NotaRevoked` events to surface warnings quickly after an incident.

## Related pages

- [Resource Registry](../protocol/resource-registry.md)
- [Verification Engine](../protocol/verification-engine.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [NFT Provenance](nft-provenance.md)
- [Exchange Deposits](exchange-deposits.md)
- [NotaRegistry Contract](../smart-contracts/nota-registry.md)
