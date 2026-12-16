# Quick Start

This guide takes you from an empty project to a `.nota` file you minted yourself, and then reads it back the way a recipient would. It uses the TypeScript SDK 2.x, which implements protocol v1.1 (draft).

Under v1.1 a `.nota` file is created by **minting** it: a transaction that passes the content through the on-chain Conformance Gate and writes the registry record. There is no such thing as an unregistered `.nota` file, so even the first example needs a chain to talk to.

## What you need

- Node.js 18 or newer.
- An RPC URL for a chain the contracts are deployed on. This guide uses Ethereum Sepolia. The contracts are also on Polygon Amoy, BNB testnet, and Base Sepolia: see [Contract Addresses](../reference/contract-addresses.md). To work offline, deploy them to a local Hardhat node from the [contracts repository](https://github.com/notareum/contracts).
- An account with gas on that chain. Use a key that holds nothing of value. Minting costs gas. The protocol's own `mintFee` is 0 NOTA initially.

> **Python and Rust.** The Python and Rust SDKs implement protocol v1.0. They cannot create or read v1.1 files yet, so this guide is TypeScript only. See the [SDK Overview](../sdks/overview.md).

## Install the SDK

```bash
npm install @notareum/sdk ethers
```

The SDK is ESM only and uses `ethers` v6.

## Configure the client

```typescript
import { ethers } from "ethers";
import { Notareum } from "@notareum/sdk";

// The provider points at the chain the registry is deployed on.
const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
const signer = new ethers.Wallet(process.env.PRIVATE_KEY!, provider);

// Ethereum Sepolia. Other networks: reference/contract-addresses.
const contracts = {
  notaRegistry:       "0xD3246f4524E97224ddEe101Cf17869515EB65B08",
  verificationEngine: "0x270EA2Da0dF1f63bEe78c3bED4921Ad5cf149978",
  validatorStaking:   "0xF8b94cb73dB1Ce15DFaC3Af055cC109d16c43ab1",
  veNota:             "0xb8F446e4C6a2ac9dCae42dc9F87C73d6868b540f",
  notaToken:          "0x1c8b99e850Ecf2dCEe1895D98eBC4f8f9fa51010",
  feeManager:         "0xF9E1bA65374Bf1190BAd900bc98AD7D10cc1A08A",
  slashingManager:    "0xD887c7f4eC6493cE7a828676A06e0BD011AD7Bad",
  accessManager:      "0x75A8431b6C1371A1388d82B2B55Cb454689615d4",
  // conformanceGate is optional: the registry names its current gate.
};

const ntm = Notareum({ provider, signer, contracts });
```

The later guides reuse `provider`, `signer`, `contracts`, and `ntm` from this block.

## Create a .nota file

`ntm.nota.create()` runs the whole mint flow in one call: it composes the content, runs a free preflight against the gate, asks the signer for an EIP-712 signature, sends the mint transaction, waits for it to confirm, and writes the file from the mint event.

```typescript
import { writeFile } from "node:fs/promises";

const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "My Main Wallet",
});

await writeFile(minted.fileName, minted.file);

console.log("notaId:", minted.notaId);
console.log("minted in:", minted.transactionHash);
```

`minted.file` is a `Uint8Array`: the binary `.nota` container. Save it with the `.nota` extension, attach it to a message, or encode it into a QR code. `minted.notaId` is the file's identity in the registry.

Three things to know before you mint anything real:

- **Everything in the file is public and permanent.** The content and metadata are published on-chain. Revoking a file marks its record; it does not erase it. Keep personal data and secrets out.
- **Content cannot be edited.** To change a name or description you mint a successor that replaces the file.
- **An alias costs NOTA.** Adding `alias: "me.nota"` registers the alias in the same transaction and charges `aliasFee`. [Registering a Resource](../guides/registering-a-resource.md) shows how to quote and approve it.

## Read and verify a file

A recipient does not take a file at its word. `ntm.nota.verify()` parses the bytes strictly, recomputes the identifiers, checks the signature, checks that the file names a registry this client trusts, and then asks that registry for the record.

```typescript
import { readFile } from "node:fs/promises";

const bytes = new Uint8Array(await readFile(minted.fileName));
const { file, standing } = await ntm.nota.verify(bytes);

console.log(standing.label);                    // "Registered. Not socially verified."
console.log("Resource:", file.content.resource.identifier);
console.log("Chain:", file.content.chain.name, file.content.chain.chainId);
console.log("Issuer:", file.content.issuer.account);
console.log("Control:", standing.controlProof); // "self" or "claimed"
```

A malformed or tampered file throws. Otherwise `standing.state` tells you what you may show the user:

| `standing.state` | What it means |
|---|---|
| `unconfirmed` | Well formed and signed, but the registry could not be consulted. Show "Not confirmed". |
| `registered` | The registry holds the record. Registered, and not socially verified. |
| `socially-verified` | A quorum of staked validators approved the file. |
| `warning` | Disputed, revoked, superseded, or expired. Do not offer it as a destination without an explicit override. |
| `invalid` | The registry has no matching record. Refuse to load it. |

The file you just minted is **registered**. That means it is well formed, signed by its issuer, and on the registry. It does not mean validators have looked at it.

In this example the issuer is the address in the file, so the gate could establish on-chain that the issuer controls it, and `standing.controlProof` is `"self"`. A file about a contract, an NFT, or somebody else's address is `"claimed"`.

## End-to-end flow

```mermaid
sequenceDiagram
    participant A as Alice
    participant S as SDK
    participant R as NotaRegistry
    participant G as Conformance Gate
    participant B as Bob's wallet

    A->>S: ntm.nota.create(...)
    S->>G: check(), a free preflight
    A->>S: sign the content (EIP-712)
    S->>R: mint(nota, metadata, signature)
    R->>G: check(nota, metadata, signature)
    R-->>S: NotaMinted event, status REGISTERED
    S-->>A: .nota file
    A->>B: send the file over any channel
    B->>S: ntm.nota.verify(bytes)
    S->>R: getNota(notaId)
    R-->>B: record and status
```

## Optional: request social verification

Social verification asks staked validators to check the file and vote on it. It costs a fee in NOTA, which the Verification Engine pulls from the account that makes the request, so approve the fee first.

```typescript
import { Contract } from "ethers";
import { VerificationLevel } from "@notareum/sdk";

const fee = await ntm.verification.getVerificationFee(VerificationLevel.BASIC); // 100 NOTA

const nota = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 amount) returns (bool)"],
  signer,
);
await (await nota.approve(ntm.verification.address, fee)).wait();

await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
```

> **On a local deployment.** The deploy script grants no roles. Until the Verification Engine holds `ROLE_OPERATOR` it cannot change a file's status, and `requestVerification` reverts. The contracts repository's README shows the two grants to make.

The file moves to `PENDING`. Validators reconstruct it from the chain, run their checks, and submit attestations. When a quorum approves, the status becomes `VERIFIED` and `ntm.nota.verify()` reports `socially-verified`. If the quorum rejects, the file goes back to `REGISTERED`.

## What to read next

* [Your First .nota File](../guides/your-first-nota-file.md) for a fuller tutorial
* [.nota File Format](../protocol/nota-file-format.md) for the container and the content layer
* [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md) for what the gate checks
* [Registering a Resource](../guides/registering-a-resource.md) for the mint flow step by step
* [Requesting Verification](../guides/requesting-verification.md) for social verification
* [SDK Overview](../sdks/overview.md) for all three languages
