# SDK Overview

Notareum has three SDKs: TypeScript, Python, and Rust. They do not implement the same protocol version, and the difference matters before you pick one.

- The **TypeScript SDK 2.x** implements protocol v1.1 (draft). A `.nota` file is a binary container that is created by minting it through the registry.
- The **Python and Rust SDKs** implement protocol v1.0, where a `.nota` file is a signed JSON document that is registered in a separate step. They cannot read v1.1 files or call the v1.1 contracts.

v1.1 is not wire-compatible with v1.0. A v1.0 parser cannot read a v1.1 file, and a v1.0 JSON document is not a valid v1.1 file. If you are starting a new integration, use the TypeScript SDK.

## At a glance

| SDK | Package | Protocol | Install from | Runtime |
|-----|---------|----------|--------------|---------|
| TypeScript | `@notareum/sdk` 2.x | v1.1 (draft) | npm | Node.js 18 or newer, modern browsers, ESM only |
| Python | `notareum` 0.1.0 | v1.0 | The git repository. Not on PyPI. | Python 3.10 or newer |
| Rust | `notareum` 0.1.0 | v1.0 | The git repository. Not on crates.io. | Rust edition 2021, Tokio |

## Installing

**TypeScript:**

```bash
npm install @notareum/sdk ethers
```

**Python** (from the repository, because the package is not published on PyPI):

```bash
pip install git+https://github.com/notareum/notareum-py-sdk.git
```

**Rust** (from the repository, because the crate is not published on crates.io):

```toml
[dependencies]
notareum = { git = "https://github.com/notareum/notareum-rs-sdk" }
ethers = "2"
tokio = { version = "1", features = ["full"] }
```

## What each SDK covers

| Capability | TypeScript 2.x (v1.1 draft) | Python (v1.0) | Rust (v1.0) |
|------------|:---------------------------:|:-------------:|:-----------:|
| Mint a `.nota` file (`compose`, `check`, `sign`, `mint`) | Yes | No | No |
| Read a v1.1 binary container under the reader trust rules | Yes | No | No |
| Reconstruct a file from its `NotaMinted` event | Yes | No | No |
| Import a v1.0 JSON document as a draft | Yes | No | No |
| Registry records by `notaId`, head and canonical files, aliases | Yes | No | No |
| Social verification by `notaId` | Yes | No | No |
| v1.0 JSON documents: create, sign (EIP-191), parse | Parse and import only | Yes | Yes |
| v1.0 registry (`register`, `proofHash`) | No. Removed in v1.1. | Yes | Yes |
| Validator staking and tiers | Yes | 1.x-style client | 1.x-style client |
| veNOTA locks and voting power | Yes | 1.x-style client | 1.x-style client |
| Fee manager reads | Yes | 1.x-style client | 1.x-style client |

The Python and Rust `.nota`, registry, and verification clients target the v1.0 contracts. Their staking, governance, and fee clients have the same shape as the TypeScript 1.x clients, with method names such as `unstake`, `claim_stake`, `lock`, and `unlock`. The staking and veNOTA contracts name those functions `requestUnstake`, `completeUnstake`, `createLock`, and `withdraw`, which is what TypeScript 2.x calls. Check a method against the contract before you rely on it.

## The TypeScript SDK in one paragraph

`Notareum(config)` returns six sub-clients that share a provider and an optional signer: `ntm.nota` (files: compose, sign, mint, read, verify, import legacy documents), `ntm.registry` (the registry and its Conformance Gate), `ntm.verification` (social verification), `ntm.staking`, `ntm.governance` (veNOTA), and `ntm.fee`.

```typescript
import { Notareum } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

// A file exists once it is minted. create() composes, preflights, signs, mints, and writes it.
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Treasury",
});

// Reading a file tells you what may be said about it.
const { standing } = await ntm.nota.verify(minted.file);
console.log(standing.label); // "Registered. Not socially verified."
```

Two points carry through every page of the TypeScript documentation:

- **`notaId` identifies a file. `resourceId` identifies the resource the file describes.** Several files can describe one resource.
- **A registered file is not a verified one.** Every minted file is registered. Only a file that a quorum of staked validators approved is `VERIFIED`.

> **Testnet only.** Protocol v1.1 is a draft. Its contracts are deployed on Ethereum Sepolia, Polygon Amoy, BNB testnet, and Base Sepolia. Pass the addresses from [Contract Addresses](../reference/contract-addresses.md) wherever a code sample uses `contracts` or a `"0x..."` placeholder.

## Entry points

```typescript
// TypeScript, protocol v1.1 (draft)
import { Notareum } from "@notareum/sdk";
const ntm = Notareum({ provider, signer, contracts });
```

```python
# Python, protocol v1.0
from notareum import Notareum
ntm = Notareum(provider=w3, contracts=addresses, account=acct)
```

```rust
// Rust, protocol v1.0
use notareum::Notareum;
let ntm = Notareum::new(config)?;
```

## Related pages

- [TypeScript: Getting Started](typescript/getting-started.md)
- [TypeScript: Migrating from 1.x](typescript/migrating-from-1x.md)
- [Python: Getting Started](python/getting-started.md)
- [Rust: Getting Started](rust/getting-started.md)
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md)
- [.nota File Format](../protocol/nota-file-format.md)
