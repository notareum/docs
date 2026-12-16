# Integrating Notareum

This guide is for teams building wallets, exchanges, block explorers, marketplaces, and custody platforms that want to read `.nota` files and show their users what is known about them. The integration is entirely read-side: you do not run validators, mint files, or hold NOTA.

It describes protocol v1.1 (draft) and uses the TypeScript SDK 2.x. The Python and Rust SDKs implement v1.0 and cannot read v1.1 files yet.

## What a reader is responsible for

A `.nota` file arrives from an untrusted place: a chat message, a QR code, a web page. Your product is the thing that decides what the user is told about it. The protocol is strict about this, because the protection it offers depends on readers being honest:

- A reader establishes trust in a fixed order, the five trust rules.
- A reader presents one of five states and **never a stronger state than it has established**.
- A registered file is not a verified one. Showing the two alike is the most damaging mistake an integration can make.

## The five trust rules

| # | Rule | What it shows | Needs the chain |
|---|---|---|---|
| 1 | **Parse strictly.** The container has one valid byte representation. Reject anything else. There is no lenient mode and no repair. | The file is well formed. | No |
| 2 | **Recompute.** Derive `notaId` from the content, check the metadata hash, derive `resourceId`, and compare all three with the receipt. | The file is internally consistent. | No |
| 3 | **Check the signature.** The signer must be the issuer named in the content. | The issuer signed this content. | No |
| 4 | **Check the registry deployment.** The registry named in the receipt must be on your own pinned list. | The file points at a registry you trust. | No |
| 5 | **Confirm on-chain.** Call `getNota(notaId)` on that registry. The record must exist, and its issuer and `resourceId` must match the file. | The file was really minted. Its status and level are authoritative. | Yes |

Rules 1 to 4 work offline. They do not show that the file was minted: a receipt is only a locator, and anyone can fabricate one. Only rule 5 shows that.

The SDK maps onto the rules like this:

| Call | Rules applied | Strongest result |
|---|---|---|
| `ntm.nota.read(bytes)` | 1 to 3 | Unconfirmed |
| `ntm.nota.open(bytes)` | 1 to 4 | Unconfirmed |
| `ntm.nota.verify(bytes)` | 1 to 5 | Any state |

## The five display states

`ntm.nota.verify()` returns a `standing` whose `state` is the state you may present.

| State | `standing.state` | Condition | What you must show |
|---|---|---|---|
| Invalid | throws, or `invalid` | Any of rules 1 to 4 fails, or the registry has no matching record. | Refuse to load the file. |
| Unconfirmed | `unconfirmed` | Rules 1 to 4 pass and rule 5 was not performed. | "Not confirmed". Never registered or verified, whatever the file's annexes say. |
| Registered | `registered` | The record exists with status `REGISTERED` or `PENDING`. | Registered. Not socially verified. |
| Socially verified | `socially-verified` | Status `VERIFIED`. | Socially verified, with the level. |
| Warning | `warning` | Status `DISPUTED`, `REVOKED`, or `SUPERSEDED`, or the file has expired. | A prominent warning. Do not offer the resource as a transaction destination without an explicit user override. |

Two more facts belong on the screen next to the state:

- **Control proof.** `standing.controlProof` is `"self"` when the Conformance Gate established on-chain that the issuer controls the resource, and `"claimed"` when the issuer only asserts it. Display the two differently. A `registered`, `claimed` file must not be presented as speaking for its resource: anyone could have minted it.
- **Canonical.** `standing.canonical` is `true` when the file is the one socially verified, unexpired file for its resource.

`standing.label` is a one-line description in the specification's wording, and `standing.notes` carries what else the user must be told, for example that a newer version of a verified file is awaiting verification.

## Pinned registries

A file names the registry that minted it. A rogue file can name any contract, including one that reports every file as verified. So a reader keeps its own list of registry deployments it trusts and never queries an address just because a file names it.

With the SDK, the pinned list is the registry you configure plus anything in `trustedRegistries`:

```typescript
import { ethers } from "ethers";
import { Notareum } from "@notareum/sdk";

const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);

const ntm = Notareum({
  provider,  // no signer: this client only reads
  contracts, // the addresses of the deployment you pin, as in the Quick Start
  trustedRegistries: [
    // Other deployments you accept files from, if any.
    { chainId: 84532, address: "0x92580851818Bd4CcAc7D622902c1e797b899Ce38" }, // Base Sepolia
  ],
});
```

A file that names any other registry makes `open` and `verify` throw `UntrustedRegistryError`. Pin the deployments you have chosen to trust and ship that list with your product. The registries published so far are on testnets: see [Contract Addresses](../reference/contract-addresses.md). Do not let a production build trust a testnet registry.

## Minimum viable integration

```typescript
import { UntrustedRegistryError } from "@notareum/sdk";

async function inspect(bytes: Uint8Array) {
  // A v1.0 JSON document is not a v1.1 file. Never show it as registered
  // or verified on the strength of its embedded "verification" block.
  if (ntm.nota.isLegacy(bytes)) {
    return { state: "invalid" as const, reason: "Legacy v1.0 document" };
  }

  try {
    const { file, standing } = await ntm.nota.verify(bytes);
    return {
      state: standing.state,          // what you may present
      label: standing.label,
      notes: standing.notes,
      level: standing.level,          // set while socially verified
      controlProof: standing.controlProof,
      canonical: standing.canonical,
      type: file.content.type,
      chain: file.content.chain,
      identifier: file.content.resource.identifier,
      name: file.content.resource.name,
      issuer: file.content.issuer,
    };
  } catch (err) {
    if (err instanceof UntrustedRegistryError) {
      return { state: "invalid" as const, reason: "Minted on a registry this app does not trust" };
    }
    return { state: "invalid" as const, reason: "Not a valid .nota file" };
  }
}
```

If the registry cannot be reached, `verify` does not throw. It returns `unconfirmed`, and `standing.notes` says why. Show "Not confirmed" and let the user retry.

## Accepting references and aliases

Because every file is on the registry, a file can be shared by reference where bytes are inconvenient:

```
nota:<registry-chain-id>/<notaId>
nota:<alias>
```

For example `nota:11155111/0x74820ee3...da95` or `nota:example-treasury.nota`. The SDK has no parser for these yet, so split the string yourself, then rebuild the file from the chain and verify it like any other:

```typescript
import { NOTA_ZERO_HASH } from "@notareum/sdk";

async function resolveReference(ref: string): Promise<Uint8Array> {
  const body = ref.slice("nota:".length);
  let notaId: string;

  if (body.includes("/")) {
    const [chainId, id] = body.split("/");
    const pinned = await ntm.registry.deployment();
    if (Number(chainId) !== pinned.chainId) {
      throw new Error("The reference names a registry chain this app does not trust.");
    }
    notaId = id;
  } else {
    notaId = await ntm.registry.resolveAlias(body);
    if (notaId === NOTA_ZERO_HASH) throw new Error("That alias is not registered.");
  }

  // Byte-identical to the file the issuer's SDK wrote.
  return ntm.registry.reconstruct(notaId);
}

const view = await inspect(await resolveReference("nota:example-treasury.nota"));
```

Resolving an alias is not verification. An alias is first come, first served, and it resolves to the current file of whoever registered it. Always show the state of the file it points to.

On a public RPC endpoint, pass the registry's deployment block as the start of the range, `reconstruct(notaId, { fromBlock })`, so the log search stays within what the endpoint allows.

## Looking up a bare address

Sometimes the user pastes a raw address and you want to know whether the registry has anything to say about it.

```typescript
import { NOTA_ZERO_HASH, ResourceType } from "@notareum/sdk";

async function lookupAddress(chainId: number, address: string) {
  const resourceId = ntm.registry.computeResourceId(ResourceType.ADDRESS, chainId, address);

  // The one socially verified, unexpired file for this resource, if any.
  const canonical = await ntm.registry.canonicalOf(resourceId);
  if (canonical === NOTA_ZERO_HASH) return null;

  return inspect(await ntm.registry.reconstruct(canonical));
}
```

The address must be spelled the way the gate requires, with its EIP-55 checksum, or the `resourceId` will not match.

`canonicalOf` returning zero does not mean nobody has minted a file for the address. It means no file for it is socially verified. Registered files may exist, from the owner or from anyone else, and by themselves they establish nothing about who controls the address unless their control proof is `self`.

## Working offline

When there is no network, `ntm.nota.read(bytes)` still tells you the file is well formed and signed by its issuer. The state is `unconfirmed`.

A file may carry an annex: a cached snapshot of its registry status, appended after minting. The SDK exposes the latest one as `file.statusSnapshot`. A snapshot is a hint, not a proof. It can be truthful when written and wrong a day later, after a revocation. If you show it, label it with its age (`asOfTime`), keep the state at "Not confirmed", and prefer the registry as soon as you can reach it.

## Integration patterns

### Wallets

1. Accept a `.nota` file, a `nota:` reference, or an alias wherever you accept an address.
2. Run `inspect` before the confirm screen.
3. Render the state:
   - Unconfirmed: neutral, "Not confirmed".
   - Registered, control `claimed`: neutral. "Registered. Not socially verified. The issuer claims this resource."
   - Registered, control `self`: "Registered. Minted by this address's own key. Not socially verified."
   - Socially verified: the positive treatment, with the level (Basic, Enhanced, Institutional).
   - Warning: a blocking warning that needs an explicit override.
4. Take the destination from `file.content.resource.identifier` and the chain from `file.content.chain`. Do not let the user edit them afterwards.

### Exchanges and custodians

An exchange can mint files for its deposit addresses so that a wallet can check a deposit destination before the user signs. Decide per surface what you require. For example, require a socially verified file at the Institutional level before treating an address as belonging to a named institution. See [Exchange Deposits](../use-cases/exchange-deposits.md).

### Block explorers

- Address page: look the address up as above and show the canonical file's name, issuer, and level. If you index mints, list registered files too, clearly marked as registered, with their control proof.
- Contract page: the same, for the type `contract`.
- File page: show a file by `notaId` with its full history: minted, superseded by, revoked.

### Payment requests

A merchant can publish a `.nota` file for its receiving address. A wallet reads it, shows the merchant's name and the file's state, and warns if the file is not on the registry or has been revoked. See [Payment Requests](../use-cases/payment-requests.md).

## Performance tips

- **Cache by `notaId`.** A record read is one call, but it is still a round trip. Cache the record with a short lifetime, for example 60 seconds.
- **Subscribe to registry events.** `StatusChanged`, `NotaRevoked`, and `CanonicalChanged` let you invalidate a cache entry the moment something changes, without polling. `NotaMinted` lets you index new files.
- **Batch reads.** If your UI renders a list, batch the registry reads with `Multicall3`. The SDK does not ship a multicall helper.

## Contracts that consume the registry

A contract can resolve an alias on-chain: `resolveAlias` gives a `notaId`, `getNota` gives the record and its `resourceId`, and `getResource` gives the identifier. Such a contract must check the record's status itself. Resolving an alias is not verification on-chain any more than it is off-chain.

## Security notes

- **Do not upgrade a state.** Never show "verified" for a file that is only registered, and never show "registered" for a file you have not confirmed on-chain.
- **Treat `claimed` as a claim.** Anyone can mint a file about any contract, NFT, or address they do not control.
- **Do not trust what the file says about itself.** Status comes from the registry. Annexes are stale by nature.
- **Check on every use.** A file that was verified yesterday may be disputed or revoked today. A stale cache that misses a revocation is a live security risk.
- **Respect the level.** Do not present Basic as Enhanced.
- **Render text as text.** A file has no active content. URLs that appear in metadata are data: show them as plain text and do not fetch them without a user action.
- **Reject legacy documents.** A file that starts with `{` is a v1.0 JSON document. It can be imported as a draft and minted by its issuer, and it must never be shown as registered or verified.

## Going further

- [.nota File Format](../protocol/nota-file-format.md) for the container and the trust rules in full.
- [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md) for what registration does and does not establish.
- [Use cases](../use-cases/wallet-address-sharing.md) for UX-oriented flows.
- [Smart Contracts overview](../smart-contracts/overview.md) for the full ABI surface.
- [Security](../protocol/security.md) for the threat model and operational recommendations.
