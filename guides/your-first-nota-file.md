# Your First .nota File

This guide takes you from an empty project to a `.nota` file you can share with anyone, and then to the other side: a recipient reading that file and finding out what may be said about it. By the end, you will have:

1. Minted a `.nota` file describing a wallet address.
2. Saved it to disk.
3. Handed it to a recipient.
4. Read it on the recipient side and confirmed it against the registry.

Under protocol v1.1 (draft) a file is created by minting it through the registry. Content that has not been minted is a *draft*. A draft is not a `.nota` file and must not be saved or shared with the `.nota` extension.

## Prerequisites

- Node.js 18 or newer.
- A deployment of the Notareum contracts and an RPC URL for its chain. The contracts are on four [testnets](../reference/contract-addresses.md). The [contracts repository](https://github.com/notareum/contracts) shows how to deploy everything to a local Hardhat node instead.
- A private key with gas on that chain. A throwaway key is fine for the tutorial.

The examples use the TypeScript SDK 2.x. The Python and Rust SDKs implement protocol v1.0 and cannot create or read v1.1 files yet.

## Step 1: Install the SDK

```bash
npm init -y
npm pkg set type=module
npm install @notareum/sdk ethers
```

The SDK is ESM only, which is why the project is set to `"type": "module"`.

## Step 2: Set up the client

Create `client.ts`. Both sides of the tutorial import it.

```typescript
import { ethers } from "ethers";
import { Notareum } from "@notareum/sdk";

export const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);

// Replace each placeholder with an address from your own deployment.
export const contracts = {
  notaRegistry:       "0x...",
  verificationEngine: "0x...",
  validatorStaking:   "0x...",
  veNota:             "0x...",
  notaToken:          "0x...",
  feeManager:         "0x...",
  slashingManager:    "0x...",
  accessManager:      "0x...",
};

/** A client that can mint. */
export function issuerClient(privateKey: string) {
  const signer = new ethers.Wallet(privateKey, provider);
  return { signer, ntm: Notareum({ provider, signer, contracts }) };
}

/** A read-only client: enough to read and verify files. */
export const reader = Notareum({ provider, contracts });
```

## Step 3: Mint the file

Create `alice.ts`:

```typescript
import { writeFile } from "node:fs/promises";
import { issuerClient } from "./client.js";

const { signer, ntm } = issuerClient(process.env.PRIVATE_KEY!);

const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Alice's hot wallet",
  description: "Primary personal wallet",
  issuerName: "Alice",
  issuerEntityType: "individual",
});

await writeFile("alice.nota", minted.file);

console.log("notaId:      ", minted.notaId);
console.log("resourceId:  ", minted.resourceId);
console.log("transaction: ", minted.transactionHash);
```

Run it:

```bash
RPC_URL=http://127.0.0.1:8545 PRIVATE_KEY=0x... npx tsx alice.ts
```

`create()` does five things in order:

1. **Compose.** Builds the content and checks it locally against every gate rule that can be decided without the chain.
2. **Preflight.** Calls the gate's `check()` as a read, at no cost, so non-conforming content is reported before anything is signed.
3. **Sign.** The issuer signs the content as EIP-712 typed data. The digest is the file's `notaId`.
4. **Mint.** Sends `mint(nota, metadata, signature)` to the registry and waits for it to confirm.
5. **Write.** Builds the `.nota` container from the `NotaMinted` event.

You now have `alice.nota` on disk. It is a binary file, not text. Open it in a hex viewer and the first bytes are `89 4E 4F 54 41`: a marker byte and the letters `NOTA`. The content layer inside it is readable JSON.

Two rules the gate enforces on display text are worth knowing now, because they are the usual reason a first mint is refused. A name, description, or issuer name must not contain a link (`://`) and must not contain something that looks like an address (`0x` followed by eight or more hex digits). A name is not a place for a second address.

> **Everything is public.** The content you just minted is on-chain permanently. Revoking the file later marks its record and does not erase it. Never put personal data or secrets in a `.nota` file.

## Step 4: Share the file

The file is safe to send over any channel:

- Attach it to an email or a chat message.
- Encode the bytes as a binary QR code. A typical file fits in one.
- Serve it from an HTTPS endpoint with the media type `application/vnd.notareum.nota`. See [Serving and receiving files](../protocol/nota-file-format.md#serving-and-receiving-files) for the server settings.
- Share a reference instead of the bytes. Because every file is on the registry, the `notaId` is enough for a recipient to rebuild the file from the chain.

```mermaid
sequenceDiagram
    participant Alice
    participant Registry
    participant Bob
    Alice->>Registry: mint (compose, preflight, sign, send)
    Registry-->>Alice: NotaMinted, status REGISTERED
    Alice->>Bob: send alice.nota (email, QR, HTTP)
    Bob->>Bob: strict parse, recompute, check signature
    Bob->>Registry: getNota(notaId)
    Registry-->>Bob: record and status
    Bob->>Bob: decide what to show
```

A channel that tampers with the file cannot go unnoticed. The container has checksums and a digest, the content is covered by the issuer's signature, and the registry record is keyed by a hash of the content.

## Step 5: Verify on the recipient side

Create `bob.ts`:

```typescript
import { readFile } from "node:fs/promises";
import { reader } from "./client.js";

const bytes = new Uint8Array(await readFile("alice.nota"));
const { file, standing } = await reader.nota.verify(bytes);

console.log(standing.label);
console.log("Resource:", file.content.resource.identifier);
console.log("Name:    ", file.content.resource.name);
console.log("Issuer:  ", file.content.issuer.account, file.content.issuer.name);
console.log("Control: ", standing.controlProof);
for (const note of standing.notes) console.log("Note:", note);
```

Run it:

```bash
RPC_URL=http://127.0.0.1:8545 npx tsx bob.ts
```

Bob sees:

```
Registered. Not socially verified.
```

`verify()` applies all five reader trust rules: strict parse, recomputation of the identifiers, the signature check, the check that the file names a registry Bob's client trusts, and the on-chain record. If the file was tampered with, it throws. If someone hand-built a file with a made-up receipt, the registry has no record of it and `standing.state` is `invalid`.

Read the label carefully. Alice's file is **registered**. It passed the Conformance Gate and it is on the registry. Because Alice minted a file for her own address with her own key, the gate also recorded the control proof `self`: the issuer controls the address. What the file is not is **socially verified**. No validator has looked at it.

## What you learned

- A `.nota` file is a binary container with a JSON content layer inside it.
- A file is created by minting. There is no unregistered `.nota` file.
- Signing is EIP-712 over the whole content, and the digest is the `notaId`.
- Reading is strict: a file either parses exactly or is rejected.
- The registry, not the file, says what a file's status is.

## Next

- [Registering a Resource](registering-a-resource.md) walks through the mint flow one step at a time, with aliases, fees, and successors.
- [Requesting Verification](requesting-verification.md) takes Alice's file from registered to socially verified.
- [Integrating Notareum](integrating-notareum.md) covers what a wallet must show for each state.
