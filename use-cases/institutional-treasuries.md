# Institutional Treasuries

Crypto treasuries, whether held by public companies, DAOs, foundations, or asset managers, face a recurring operational problem: showing auditors, counterparties, and stakeholders that a given on-chain address belongs to the institution. Spreadsheets, internal wikis, and signed PDFs fall apart at audit time. Notareum gives a treasury a public, machine-readable record instead: a `.nota` file for every treasury address, all issued by one account, each with a registry record that anyone can query without asking the treasury team for a screenshot.

This page describes protocol v1.1 (draft). Code uses the TypeScript SDK 2.x.

> **Everything here is public.** Minting publishes a file's content and metadata on-chain permanently, and revocation does not erase it. A treasury should mint only what it intends to disclose: its addresses, yes; internal approval notes, counterparties' names, or anything personal, no.

## What treasuries publish

A treasury publishes up to three classes of file:

1. **Address files** for every treasury wallet (hot, warm, cold, multisig).
2. **Contract files** for the treasury's deployed contracts (vaults, timelocks).
3. **Transaction files**, optionally, for transfers the institution wants to make a public statement about.

All of them share one **issuer account**. That account is the thread an auditor follows.

```mermaid
flowchart LR
    Treasury[Treasury issuer account] -->|mints| Addr[Address files]
    Treasury -->|mints| Con[Contract files]
    Treasury -->|optionally mints| Tx[Transaction files]
    Addr --> Registry[NotaRegistry]
    Con --> Registry
    Tx --> Registry
    Registry -->|social verification| VE[Validators]
    Registry -->|queried by issuer| Audit[Auditor / Counterparty]
```

## Choosing the issuer account

The issuer of a record is fixed at mint and cannot be transferred. An issuer who loses its key can no longer replace or revoke its files. For that reason the specification recommends that organizations issue from a **contract account on the registry chain**, such as a multisig. It signs through ERC-1271, and signing authority can be rotated behind a stable address.

## Control: `SELF` or `CLAIMED`

For each address file, the Conformance Gate records whether it could establish on-chain that the issuer controls the address:

| Situation | Control proof |
|---|---|
| An externally owned account mints a file for its own address, on any EVM chain | `SELF` |
| A contract account on the registry chain mints a file for its own address | `SELF` |
| The treasury issuer mints a file for a different address: another wallet, a multisig on another chain, a Bitcoin or Solana address | `CLAIMED` |

Most treasury files are `CLAIMED`, because one issuer account publishes many addresses. That is normal. It means the claim has to be established another way, and that way is social verification: validators look for evidence that the issuer is associated with the address. For a non-EVM address the evidence is a native control proof placed in the file's metadata, a signature by the address's own key over a fixed message that names the resource and the issuer.

## Minting an address file

```typescript
import { Contract, getAddress } from "ethers";
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer: treasuryIssuer, contracts });

async function publishTreasuryAddress(opts: {
  address: string;
  chainId: number;
  chainName: string;
  label: string; // at most 64 bytes, no links, nothing that looks like an address
  custodyType: "multisig" | "hsm" | "mpc" | "cold";
  signersPolicy?: { threshold: number; total: number };
}) {
  const minted = await ntm.nota.create({
    type: "address",
    chainName: opts.chainName,
    chainId: opts.chainId,
    identifier: getAddress(opts.address), // EIP-55 checksum required on EVM chains
    name: opts.label,
    description: `Treasury wallet, custody ${opts.custodyType}`,
    issuerName: "Acme Foundation Treasury",
    issuerEntityType: "organization",
    metadata: {
      classification: "treasury",
      custodyType: opts.custodyType,
      ...(opts.signersPolicy ? { signersPolicy: opts.signersPolicy } : {}),
    },
  });

  // Social verification at the Institutional level: 15 validators, 2,000 NOTA.
  const fee = await ntm.verification.getVerificationFee(VerificationLevel.INSTITUTIONAL);
  const nota = new Contract(
    contracts.notaToken,
    ["function approve(address spender, uint256 amount) returns (bool)"],
    treasuryIssuer,
  );
  await (await nota.approve(ntm.verification.address, fee)).wait();
  await ntm.verification.requestVerification(minted.notaId, VerificationLevel.INSTITUTIONAL);

  return minted;
}
```

Once validators approve, the file is `VERIFIED` at the Institutional level and is the canonical file for that address. A counterparty who looks the address up finds it, with the treasury's name and issuer account. Until then the file is registered and `CLAIMED`, and a reader shows it as exactly that.

If the treasury issuer is a contract account, `create()` cannot sign for it. Compose the draft, obtain the account's ERC-1271 signature, and pass those bytes to `ntm.registry.mint(draft, signature)`.

## Signer transparency

A treasury that wants to publish its multisig policy can put it in the address file's metadata. To go further and name the signers, each signer mints an address file for their own account, which is `SELF`, and the treasury's file references those files:

```json
{
  "classification": "treasury",
  "custodyType": "multisig",
  "signersPolicy": { "threshold": 3, "total": 5 },
  "signerFiles": [
    "nota:11155111/0x74820ee3bb5ccaf696c2792f648c4e4c931ea37415a3956c381592e00e42da95"
  ]
}
```

A reader resolves each `nota:` reference against its own pinned registry and checks that file's standing like any other. The member names here are a convention between the treasury and its readers; the protocol does not define them. Publishing signers is a disclosure decision, and it is permanent.

When a signer leaves, the treasury mints a successor to its address file with the updated list. Content is immutable, so the old list remains readable in the superseded file.

## Public transfer statements

The transfer itself is already on its chain. A treasury that wants to attach a signed, public statement to a transfer mints a file of type `transaction`:

```typescript
async function publishTransferStatement(opts: {
  txHash: string;
  chainId: number;
  chainName: string;
  purpose: "payroll" | "grant" | "investment" | "rebalance" | "operational";
  approvalRef: string; // e.g. a public governance proposal reference
}) {
  return ntm.nota.create({
    type: "transaction",
    chainName: opts.chainName,
    chainId: opts.chainId,
    identifier: opts.txHash.toLowerCase(), // 0x and 64 lowercase hex digits
    name: `Transfer, ${opts.purpose}`,
    issuerName: "Acme Foundation Treasury",
    issuerEntityType: "organization",
    metadata: {
      purpose: opts.purpose,
      approvalRef: opts.approvalRef,
    },
  });
}
```

The file's control proof is `CLAIMED`. If it is submitted for social verification, validators check that the transaction is mined and that the issuer is associated with it, for example as its sender. Amounts, sender, and recipient are in the transaction itself and do not need repeating.

DAOs can tie statements to governance in both directions: a proposal names the transfer it authorizes, and the statement's `approvalRef` names the proposal. An executed transfer with no statement, or a statement that points at a proposal that did not pass, is then visible to anyone.

## Audit queries

An auditor who knows the treasury's issuer account can enumerate what it has published without asking the treasury for anything:

```typescript
import { Notareum, NotaStatus } from "@notareum/sdk";

const ntm = Notareum({ provider, contracts }); // read-only

async function auditIssuer(issuer: string, fromBlock: number, fromTs: number, toTs: number) {
  // Every file this issuer has minted, newest first.
  const minted = await ntm.registry.listMinted({ issuer, fromBlock });

  const addresses = [];
  const statements = [];

  for (const m of minted) {
    const record = await ntm.registry.getNota(m.notaId); // authoritative status
    if (record === null) continue;

    if (m.type === "address" || m.type === "contract") {
      addresses.push({
        chain: m.chain.name,
        identifier: m.identifier,
        name: m.name,
        status: NotaStatus[record.status],
        controlProof: record.controlProof,
      });
    } else if (m.type === "transaction" && m.issuedAt >= fromTs && m.issuedAt <= toTs) {
      const bytes = await ntm.registry.reconstruct(m.notaId, { fromBlock });
      const { file } = await ntm.nota.verify(bytes);
      statements.push({ txHash: m.identifier, name: m.name, metadata: file.metadata });
    }
  }

  return { addresses, statements };
}
```

`listMinted` reads event logs directly. It is not an index, and the block range it can cover is whatever the RPC endpoint allows, so pass the registry's deployment block as `fromBlock`. For regular reporting, index the registry's `NotaMinted` and `StatusChanged` events instead.

The list includes superseded and revoked files, which is useful: the history of what the treasury published, and when it changed, is part of the record.

## Cold-wallet liveness

Cold wallets rarely move, which makes it hard to show that the institution still holds the key. Minting gives a way to do that without moving funds:

1. The treasury composes an address file whose issuer **is the cold address**.
2. The cold key signs the content as EIP-712 typed data, offline.
3. Any other account submits the mint and pays for it. This is relayed minting: the record's owner is the issuer, established by the signature, never by who sent the transaction.

```typescript
// Online machine: compose the draft and produce the signing request.
const draft = await relayerNtm.nota.compose({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: coldAddress,
  issuer: coldAddress,
  name: "Acme Foundation cold wallet",
  // A recent block and its hash: the signature cannot predate this block.
  metadata: { snapshotBlock: 19832144, snapshotBlockHash: recentBlockHash },
});
const typed = await relayerNtm.nota.typedData(draft); // { domain, types, primaryType, message }

// Offline signer: sign `typed` with the cold key (eth_signTypedData_v4) and carry the result back.

// Online machine: check the signature and submit the mint.
const signature = await relayerNtm.nota.signatureFromWallet(rawSignature, draft);
const minted = await relayerNtm.registry.mint(draft, signature);
```

The gate verifies the signature on-chain, and the file's control proof is `SELF`: the cold address signed its own file. What makes this a liveness check is the block hash in the metadata. The signature covers the metadata through `metadataHash`, so it cannot have been produced before that block existed. Without something unpredictable in the content, a signature could have been prepared long in advance. Repeating the exercise mints a successor to the previous file.

Anything else in the metadata, such as a balance figure, is the issuer's own statement. A reader checks balances against the chain.

## Operational controls

- **Address rotation.** A new address is a new resource and gets a new file. Revoke the old address's file when it should no longer be relied on. The revoked record stays queryable.
- **Segregation.** Separate files for operational, strategic, and grant-specific wallets, with a `classification` in the metadata, make the map readable by software.
- **Multiple entities.** A parent, a subsidiary, and a grant recipient each issue from their own account. Readers tell them apart by issuer.
- **Bounded validity.** Set `expiresAt` on files that should be re-affirmed periodically. Readers warn on an expired file.

## Integration patterns

- **Treasury dashboards** can list an issuer's files to render a labelled portfolio view.
- **Accounting tools** can use public transfer statements as tags on transactions.
- **Auditors and counterparties** query the registry by issuer account and check each file's status themselves.
- **DAO treasuries** link proposal outcomes to transfer statements for end-to-end transparency.

## Related pages

- [Exchange Deposits](exchange-deposits.md)
- [Cross-Chain Identity](cross-chain-identity.md)
- [Payment Requests](payment-requests.md)
- [Registering a Resource](../guides/registering-a-resource.md) for relayed minting and successors
- [Verification Engine](../protocol/verification-engine.md)
