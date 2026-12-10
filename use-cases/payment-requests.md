# Payment Requests

A payment request tells a customer where to send money and how much. The dangerous half is the "where". Notareum lets a merchant publish its receiving address as a `.nota` file, so the customer's wallet can check the destination against the registry and show who it belongs to before anything is signed.

This page describes protocol v1.1 (draft). Code uses the TypeScript SDK 2.x.

## The problem with traditional payment links

Today's payment flows rely on user trust:

- The merchant publishes an address in plain text.
- The customer copies it or scans a QR code.
- Nothing links the merchant's identity to the address.
- A phishing page substitutes an attacker-controlled address, and the wallet has no way to notice.

## What goes in the file, and what stays out

Under v1.1 a `.nota` file is created by minting it, and minting publishes the whole content on-chain, permanently. Three consequences shape how payment requests work:

- **The destination belongs in the file.** It is public anyway, and it is the part that must not be substituted.
- **The terms of an individual order do not.** An amount, an order number, or a customer reference would be published for everyone, forever. The specification says to keep confidential terms out of the file.
- **A file is not a per-order object.** Content is immutable, and an issuer has one current file per resource. A new file for the same address replaces the previous one.

So the pattern is: one long-lived file for the merchant's receiving address, and the order's terms sent alongside it through the merchant's normal checkout channel.

## The payment flow

```mermaid
sequenceDiagram
    participant M as Merchant
    participant R as NotaRegistry
    participant V as Validators
    participant C as Customer wallet
    participant Chain as Payment chain

    M->>R: mint a file for the receiving address (once)
    M->>V: request social verification (once, optional)
    Note over M,C: At checkout
    M->>C: file or reference, plus amount and order reference
    C->>R: read the record
    R-->>C: status, level, control proof
    C->>C: show merchant name, standing, and amount
    C->>Chain: submit the payment
    Chain-->>M: payment confirmed
```

## Merchant: publish the receiving address

The merchant mints the file from the receiving address itself, so the gate records the control proof `SELF`: the address signed its own file.

```typescript
import { writeFile } from "node:fs/promises";
import { Notareum } from "@notareum/sdk";

// merchantSigner is the receiving address's own key.
const ntm = Notareum({ provider, signer: merchantSigner, contracts });

const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await merchantSigner.getAddress(),
  name: "Acme Coffee payments",
  description: "Receiving address for Acme Coffee online orders",
  alias: "acme-coffee.nota",
  issuerName: "Acme Coffee",
  issuerEntityType: "organization",
  metadata: {
    // Public and permanent. Only what the merchant is content to publish.
    tokens: ["USDC", "ETH"],
  },
});

await writeFile(minted.fileName, minted.file);
```

If the receiving address is a multisig or another contract account, it signs through ERC-1271 instead, and the control proof is `SELF` only when the address is on the registry chain. Otherwise the file is `CLAIMED`, and establishing control is the validators' job.

A merchant that wants customers to see more than "registered" requests social verification of this file. See [Requesting Verification](../guides/requesting-verification.md).

## Customer wallet: check the destination, then show the terms

At checkout the merchant's page hands the wallet two things: a reference to the file, and the terms of this order.

```typescript
import { Notareum, NOTA_ZERO_HASH } from "@notareum/sdk";

const ntm = Notareum({ provider, contracts }); // read-only

interface PaymentTerms {
  amount: string;   // "5.50"
  token: string;    // "USDC"
  orderRef: string; // "12345"
}

async function preparePayment(alias: string, terms: PaymentTerms) {
  const notaId = await ntm.registry.resolveAlias(alias);
  if (notaId === NOTA_ZERO_HASH) throw new Error("Unknown merchant alias.");

  const bytes = await ntm.registry.reconstruct(notaId);
  const { file, standing } = await ntm.nota.verify(bytes);

  if (file.content.type !== "address") throw new Error("Not an address file.");
  if (standing.state === "invalid" || standing.state === "warning") {
    throw new Error(`Do not pay: ${standing.label}`);
  }

  return {
    // From the file and the registry:
    payTo: file.content.resource.identifier,
    chainId: file.content.chain.chainId,
    merchant: file.content.resource.name,
    standing: standing.label,       // e.g. "Socially verified (enhanced)"
    controlProof: standing.controlProof,
    // From the checkout page. Not part of the file, and not covered by its signature:
    terms,
  };
}

const payment = await preparePayment("acme-coffee.nota", {
  amount: "5.50",
  token: "USDC",
  orderRef: "12345",
});
```

The wallet displays, for example:

```
Pay:     Acme Coffee payments
Status:  Socially verified (enhanced)
Amount:  5.50 USDC
Order:   12345
```

The destination and the merchant name come from the file. The amount comes from the checkout page, and the wallet should present it as what the page is asking for. A tampered page can change the amount it asks for. It cannot change where a verified file says the money goes.

If the file is only registered, the wallet says so: "Registered. Not socially verified." A registered file shows that the address's key minted it when the control proof is `self`. It does not show that the address belongs to a business called Acme Coffee. That is what validators check.

## Verification levels for merchants

| Merchant type | Suggested level | Quorum | Threshold | Fee |
|---------------|-----------------|--------|-----------|-----|
| Individual seller | Basic | 3 validators | 67% | 100 NOTA |
| Registered business | Enhanced | 7 validators | 75% | 500 NOTA |
| Payment processor | Institutional | 15 validators | 75% | 2,000 NOTA |

The fee is paid once per file, not per payment. The suggestions are a starting point; the levels differ only in how many independent validators must agree.

## Rotating the receiving address

A new receiving address is a new resource, so it gets a new file. Revoke the old file when the old address should no longer be paid:

```typescript
await ntm.registry.revoke(oldNotaId);
```

Wallets show a revoked file as a warning and do not offer it as a destination. To give a file a planned end date instead, mint it with `expiresAt`.

## Receipts

The payment transaction on the payment chain is the record that the payment happened. A merchant that wants a published, signed statement about a payment can additionally mint a file of type `transaction` whose identifier is the transaction hash. Such a file is public like any other, its control proof is `CLAIMED`, and it is a good fit only where the parties want the receipt to be public, as a treasury or a grant programme might. It is not a place for a customer's name or order details.

## Integration benefits

- **Substitution resistance.** The destination comes from a signed file with a registry record, not from text on a page.
- **Unified UX.** One file format works across chains and wallets.
- **Revocation.** A merchant can retire an address, and every reader sees the warning.
- **Honest status.** The customer sees whether the merchant's file is registered or socially verified, and at what level.

## Related pages

- [.nota File Format](../protocol/nota-file-format.md)
- [Verification Engine](../protocol/verification-engine.md)
- [Wallet Address Sharing](wallet-address-sharing.md)
- [Exchange Deposits](exchange-deposits.md)
