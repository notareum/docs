# TypeScript: Getting Started

`@notareum/sdk` 2.x is the TypeScript client for protocol v1.1. This page installs it, connects it to a registry, mints your first `.nota` file, and reads it back.

> **Coming from 1.x?** Version 2 is not compatible with 1.x. A `.nota` file is now a binary container that is created by minting it, `registerResource` and `proofHash` are gone, and signing is EIP-712. See [Migrating from 1.x](migrating-from-1x.md).

## Three things to know first

- **A file exists only once it is minted.** The `mint` transaction passes the content through the on-chain Conformance Gate and writes the registry record. Content that has not been minted is a *draft*, and a draft must not be saved or shared as a `.nota` file.
- **Two identifiers.** `notaId` identifies one minted file. `resourceId` identifies the resource (an address, a contract, a transaction, an NFT, a CID) that the file describes. Several files can describe one resource.
- **Two stages of verification.** *Registry verification* is automatic: every file is on the registry, and anyone can confirm that with one read. *Social verification* is optional: staked validators attest to the file, and `VERIFIED` is the result. A registered file is not a verified one.

## Install

```bash
npm install @notareum/sdk ethers
```

`ethers` 6.13 or newer is a runtime dependency of the SDK. Install it yourself as well so that your code and the SDK use the same copy.

## Requirements

- Node.js 18 or newer, or a modern browser through a bundler.
- ESM only. A CommonJS project needs a bundler or a dynamic `import()`.
- TypeScript 5.0 or newer if you use the types.
- A JSON-RPC endpoint for the chain the registry is deployed on.
- A signer for anything that writes: minting, revoking, requesting verification, attesting, staking, locking.

## Create a client

```typescript
import { JsonRpcProvider, Wallet } from "ethers";
import { Notareum } from "@notareum/sdk";

const provider = new JsonRpcProvider(process.env.RPC_URL);
const signer = new Wallet(process.env.PRIVATE_KEY!, provider);

const ntm = Notareum({
  provider,
  signer,
  contracts: {
    notaRegistry:       "0x958E9052b50C1b3a70AbFACEd6f58D806B63BEBE",
    verificationEngine: "0xfF4d06aeA585187c230796A3924Ce4e335F3FD30",
    validatorStaking:   "0xdC3096A4ff8bb3D54391E4c098E2bD80F7837E8D",
    veNota:             "0x467a6C975DA7bf8EFedA119e4BD36Cdc2257602B",
    notaToken:          "0xb20b635fA6ffb22524AA2c741b75Ff036f49E3D4",
    feeManager:         "0x10a59BA9Bd853d253743655D20D38A365fd80D06",
    slashingManager:    "0xdE83f3943E80318144EEEF9bc510C6d9b3E82261",
    accessManager:      "0x432aD3CE16Fc6058e6fA6C730f40e7bBa0336959",
    // conformanceGate is optional: the registry names its current gate.
  },
  confirmations: 1,
});
```

> **Testnet only.** These are the Ethereum Sepolia addresses. The contracts are also deployed on Polygon Amoy, BNB testnet, and Base Sepolia, and not on any mainnet. See [Contract Addresses](../../reference/contract-addresses.md). For a local chain, pass the addresses the deploy script prints.

Configuration options:

| Option | Required | Meaning |
|--------|----------|---------|
| `provider` | Yes | An ethers v6 `Provider` on the registry chain. Enough for every read. |
| `signer` | No | An ethers v6 `Signer`. Write methods throw `SignerRequiredError` without it. |
| `contracts` | Yes | The deployed addresses. `conformanceGate` is optional. |
| `confirmations` | No | How many confirmations a mint needs before its file is written. Default 1. Raise it on a chain where finality is probabilistic. |
| `pollingInterval` | No | Milliseconds between checks while a mint is confirming. Default 1000. |
| `trustedRegistries` | No | Other registry deployments this client accepts files from. A file from any registry not listed is refused. |

## Mint your first file

`ntm.nota.create()` runs the whole mint flow: it composes the content, runs the gate's free preflight, asks the signer for an EIP-712 signature, sends the `mint` transaction, waits for it to confirm, and writes the file from the `NotaMinted` event.

```typescript
import { writeFile } from "node:fs/promises";

const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Treasury",
  description: "Operating account",
  issuerName: "Example Labs",
  issuerEntityType: "organization",
});

console.log(minted.notaId);          // the file's identity in the registry
console.log(minted.resourceId);      // the resource it describes
console.log(minted.transactionHash);

await writeFile(minted.fileName, minted.file); // minted.file is a Uint8Array
```

The result is a file with status `REGISTERED`. It is on the registry, signed by its issuer, and has passed the gate. It has not been socially verified.

Things to know before you mint for real:

- **Everything is public.** Content and metadata are published on-chain permanently. Revocation marks a record; it does not erase it. Do not put personal data or secrets in a file.
- **Fees.** The registry collects `mintFee` (0 initially) and, when the mint binds a new alias, `aliasFee`, from the account that submits the transaction. If the total is not zero, approve that much NOTA to the registry first. See [Registry: quoting fees](registry.md#quoting-fees).
- **Content is immutable.** To change a name or a description, mint a successor. `compose` fills in `supersedes` for you.

Each step of the flow is also available on its own. See [.nota Files](nota-files.md).

## Read a file

Use `verify` for any file you did not just mint yourself. It applies all five reader trust rules and returns the state you are allowed to show.

```typescript
import { readFile } from "node:fs/promises";

const bytes = new Uint8Array(await readFile("treasury.nota"));
const { file, standing } = await ntm.nota.verify(bytes);

console.log(file.content.resource.identifier);
console.log(standing.state);        // "registered"
console.log(standing.label);        // "Registered. Not socially verified."
console.log(standing.controlProof); // "self" or "claimed"
```

`standing.state` is one of `unconfirmed`, `registered`, `socially-verified`, `warning`, or `invalid`. Show the user the state you were given and nothing stronger. The full table is in [.nota Files](nota-files.md#standing-states).

## Request social verification

Social verification is optional. Any account can request and pay for it. The engine pulls the fee in NOTA, so approve it first.

```typescript
import { Contract } from "ethers";
import { NotareumNOTATokenABI, VerificationLevel } from "@notareum/sdk";

const fee = await ntm.verification.getVerificationFee(VerificationLevel.BASIC); // 100 NOTA
const nota = new Contract("0x...", NotareumNOTATokenABI, signer);               // the NOTA token
await (await nota.approve(ntm.verification.address, fee)).wait();

await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
```

The file moves to `PENDING`. When a quorum of validators approves, it becomes `VERIFIED` and canonical for its resource. See [Verification](verification.md).

## Read-only use

Leave out `signer` to read without a wallet.

```typescript
const reader = Notareum({ provider, contracts });

const record = await reader.registry.getNota("0x...notaId");
const head = await reader.registry.resolveAlias("example-treasury.nota");
```

Both calls return `null` or the zero hash when there is nothing, instead of throwing.

## Write methods return a transaction hash

Every write method except the mint flow returns the transaction hash as a string. Each one simulates the call first, so a revert is reported before the wallet is asked to send anything. The mint methods (`create`, `mint`, `fromTransaction`) wait for the configured confirmations and return a `MintResult` with the file.

The other write methods return as soon as the transaction is sent. When a later step depends on one, wait for it with `provider.waitForTransaction(hash)`.

## Related pages

- [.nota Files](nota-files.md)
- [Registry](registry.md)
- [Verification](verification.md)
- [Staking](staking.md)
- [Governance](governance.md)
- [API Reference](api-reference.md)
- [Migrating from 1.x](migrating-from-1x.md)
- [Minting and the Conformance Gate](../../protocol/minting-and-conformance-gate.md)
