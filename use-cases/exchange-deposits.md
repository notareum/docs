# Exchange Deposits

Centralized exchange deposit addresses are a prime target. Phishing pages clone exchange interfaces and substitute attacker-controlled addresses. Malware swaps copied addresses at paste time. Support impersonators message users with "deposit addresses". In every one of these the exchange itself is never compromised: the attack happens between the exchange and the user's wallet. Notareum gives exchanges a way to publish deposit addresses as `.nota` files that a wallet checks against an on-chain registry before a transaction is signed.

This page describes protocol v1.1 (draft). Code uses the TypeScript SDK 2.x.

## The problem

A user wants to deposit USDC to an exchange. The legitimate flow is:

1. The user navigates to the exchange deposit page.
2. The exchange displays a deposit address.
3. The user copies the address into their wallet.
4. The user sends funds.

Each of the first three steps can be attacked independently: DNS hijack, an extension that rewrites the page, a clipboard swap, screen-scraping malware. The wallet sees a bare address and has no way to know the exchange produced it.

## The shape of the solution

Under v1.1 a `.nota` file is created by minting it, and the record's owner is the **issuer**: the account that signed the content. Nobody can mint a file in the exchange's name without the exchange's signing key. That gives a wallet two things to check for a deposit file:

1. **The file's own standing**, from the registry: registered, socially verified, or a warning.
2. **Who issued it.** The issuer account of the file is the exchange's account.

The exchange sets this up in two layers.

**An identity file, once.** The exchange mints an address file for its issuer account from that account, so the gate records the control proof `SELF`. It registers an alias, for example `coolexchange.nota`, and requests social verification at the Institutional level: a quorum of 15 validators checks that the name does not impersonate anyone. This file is the anchor.

**Deposit files, as needed.** For each deposit address it wants to publish, the exchange mints an address file with the same issuer account. These files are `CLAIMED`: the issuer is not the deposit address, so the gate cannot establish control on-chain. For a long-lived address the exchange requests social verification of the file. For short-lived addresses that is rarely practical, and the wallet relies on the issuer check instead.

```mermaid
sequenceDiagram
    participant Exchange
    participant Registry as NotaRegistry
    participant Wallet
    participant Chain as Deposit chain

    Note over Exchange,Registry: Once
    Exchange->>Registry: mint identity file (alias coolexchange.nota, control SELF)
    Exchange->>Registry: social verification, Institutional
    Note over Exchange,Wallet: Per deposit address
    Exchange->>Registry: mint deposit file (same issuer, expiresAt set)
    Exchange->>Wallet: deliver the file or a reference
    Wallet->>Registry: read the deposit file's record
    Wallet->>Registry: read the identity file's record
    Wallet->>Wallet: show the standing and the issuer
    Wallet->>Chain: submit the deposit
```

The wallet does not trust the page, the clipboard, or the messaging channel. It trusts the registry and its own list of exchanges.

## What this costs, and what it reveals

Two properties of v1.1 shape the design, and an exchange should weigh them before adopting it:

- **Every file is a transaction.** Minting costs gas on the registry chain, plus `mintFee`, which is 0 NOTA initially. The specification recommends deploying the registry on a chain where a typical mint is cheap enough to sponsor.
- **Every file is public and permanent.** A deposit file publishes the fact that an address is a deposit address of the exchange. It must never contain a user identifier, an account reference, or any other personal data. Revocation does not erase a record.

For exchanges that give each user a fresh address per deposit, publishing a file per address may not be worth either cost. Publishing files for long-lived addresses is the simpler starting point.

## Exchange-side implementation

```typescript
import { getAddress } from "ethers";
import { Notareum } from "@notareum/sdk";

// hsmSigner is the exchange's issuer account.
const ntm = Notareum({ provider, signer: hsmSigner, contracts });

async function issueDepositFile(depositAddress: string, chainId: number, chainName: string) {
  const now = await ntm.registry.chainTime();

  return ntm.nota.create({
    type: "address",
    chainName,
    chainId,
    identifier: getAddress(depositAddress), // EIP-55 checksum required
    name: "CoolExchange deposit address",
    description: "Deposit address. Valid for 24 hours.",
    issuerName: "CoolExchange",
    issuerEntityType: "organization",
    expiresAt: now + 86_400, // readers warn on the file after this time
  });
}

const minted = await issueDepositFile(userDepositAddress, 1, "ethereum");
// Deliver minted.file, or the reference `nota:<registry-chain-id>/<notaId>`.
```

Nothing about the user goes into the file. The exchange keeps the mapping from `minted.notaId` to the user in its own systems.

An exchange should hold its issuer key the way it holds any high-value key. The specification recommends that organizations issue from a contract account on the registry chain, which signs through ERC-1271, so that signing authority can be rotated behind a stable issuer address. An issuer account cannot be changed on existing records.

## Wallet-side verification

```typescript
import { Notareum, NOTA_ZERO_HASH, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, contracts }); // read-only

/**
 * exchangeAlias comes from the wallet's own list of exchanges, or from the
 * user's choice of where they are depositing. Never from the file itself.
 */
async function verifyDepositFile(bytes: Uint8Array, exchangeAlias: string) {
  // 1. The deposit file, under all five reader trust rules.
  const deposit = await ntm.nota.verify(bytes); // throws on an invalid file
  const state = deposit.standing.state;
  if (deposit.file.content.type !== "address") throw new Error("Not an address file.");
  if (state !== "registered" && state !== "socially-verified") {
    // unconfirmed, warning (expired, revoked, disputed, superseded), or invalid
    throw new Error(`Do not deposit: ${deposit.standing.label}`);
  }

  // 2. The exchange's identity file.
  const anchorId = await ntm.registry.resolveAlias(exchangeAlias);
  if (anchorId === NOTA_ZERO_HASH) throw new Error("Unknown exchange.");
  const anchor = await ntm.nota.verify(await ntm.registry.reconstruct(anchorId));

  const anchorIsSound =
    anchor.file.content.type === "address" &&
    anchor.standing.state === "socially-verified" &&
    anchor.standing.record?.level === VerificationLevel.INSTITUTIONAL &&
    anchor.standing.controlProof === "self";
  if (!anchorIsSound) throw new Error("The exchange's identity file is not in good standing.");

  // 3. The wallet's policy: the deposit file was issued by that same account.
  if (deposit.file.content.issuer.account !== anchor.file.content.resource.identifier) {
    throw new Error("This file was not issued by the exchange's verified account.");
  }

  return {
    address: deposit.file.content.resource.identifier,
    chainId: deposit.file.content.chain.chainId,
    exchange: anchor.file.content.resource.name,
    depositFileStanding: deposit.standing.label,
    expiresAt: deposit.file.content.expiresAt,
  };
}
```

The wallet then shows both facts, each under its own name:

```
Deposit address issued by CoolExchange
Issuer: socially verified (institutional)
This address: Registered. Not socially verified.
Expires: 2026-04-23 14:30 UTC
```

Step 3 is a policy the wallet applies, built from fields of the registry record. It is not a protocol state. The deposit file is registered, and the wallet says so. It must not show the deposit address as verified because its issuer is. If the exchange has had the deposit file itself socially verified, the second line reads "Socially verified" with its level.

## Delivery channels

The file is the payload, and any channel can carry it:

- **QR code** on the deposit page. A typical file fits in one binary-mode QR code.
- **A reference.** `nota:` followed by the registry chain ID, a slash, and the `notaId`. The wallet rebuilds the file from the chain, so the channel carries only a few dozen characters.
- **A file attachment** by email or in-app message.

A compromised channel cannot alter the file without being detected, and it cannot produce a different file from the exchange's issuer account. It can deliver a different, genuine-looking file from another issuer, which is exactly what step 3 above refuses.

## Rotation and expiry

- **Short-lived addresses.** Mint the file with `expiresAt`. After that time every reader shows a warning, and a stolen copy of the file is of no use.
- **Long-lived addresses.** Mint without an expiry, and consider social verification of the file itself.
- **Compromise.** Revoke the file with `ntm.registry.revoke(notaId)`. Readers show a revoked file as a warning.

An issuer has one current file per resource. If the exchange issues a new file for the same deposit address, it replaces the previous one.

## Withdrawal allowlists

The inverse flow works too. A user mints an address file for their own withdrawal address from that address, which gives the control proof `SELF`: the address's key created the file. The user gives the exchange the file or its `notaId`. The exchange verifies it, checks that the control proof is `self`, and stores the address as an allowlist entry. Before each withdrawal it reads the record again and refuses if the file has been revoked.

`SELF` shows that whoever asked for the allowlist entry holds the key to that address. It does not show that they are the exchange's customer, so the exchange still binds the request to the account through its own authentication.

## Integration patterns

- **Wallets** keep a list of exchange aliases they recognize and apply the issuer check before accepting a deposit file.
- **Exchanges** publish one identity file and document its alias on their own site.
- **Block explorers** that index mints can show which issuer published a file for an address, labelled with the file's state.
- **Custodians** use the same pattern for receive addresses.

## Related pages

- [Wallet Address Sharing](wallet-address-sharing.md)
- [Payment Requests](payment-requests.md)
- [Institutional Treasuries](institutional-treasuries.md)
- [Integrating Notareum](../guides/integrating-notareum.md)
- [Verification Engine](../protocol/verification-engine.md)
