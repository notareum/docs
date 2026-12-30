# The Trust Layer

Notareum positions itself as a dedicated trust layer for Web3, sitting between users and the underlying blockchain infrastructure. Just as HTTPS added a trust layer on top of HTTP, Notareum adds a trust layer on top of raw blockchain resources. HTTPS did not replace HTTP. It wrapped every HTTP interaction in an envelope that software can check. Notareum does the same thing for blockchain identifiers.

This page describes protocol v1.1, the active version.

## Where the trust layer sits

```mermaid
flowchart TB
    subgraph User["User Experience"]
        A[Wallets / Dapps / Exchanges]
    end
    subgraph Trust["Notareum Trust Layer"]
        B[.nota File Format]
        C[Registry and Conformance Gate]
        D[Verification Engine]
        E[Validator Network]
    end
    subgraph Infra["Blockchain Infrastructure"]
        F[Ethereum / L2s / Solana / Bitcoin / Cosmos]
    end
    A --> B
    B --> C
    C --> D
    D --> E
    C --> F
    E --> F
```

Applications create and read `.nota` files through an SDK. The registry and its Conformance Gate admit files: a file exists only once its content has been minted through them. The Verification Engine and the validators behind it add social verification on top, for files whose issuers ask for it. The registry lives on one chain. The resources that files describe can live on any chain.

## Three roles in the layer

**Issuers** mint `.nota` files for resources they control or are associated with. An individual mints a file for their own wallet address. A DAO mints one for its treasury. A contract deployer mints one for its deployment. An exchange mints files for its deposit addresses. The issuer signs the content, and the issuer's account owns the registry record.

**Validators** stake NOTA and attest to minted files that are submitted for social verification. They check the things a contract cannot: that the resource exists, that the issuer controls it, that the name does not impersonate anyone, and that the resource is not known to be malicious. They earn verification fees for honest participation, and they lose stake through slashing if a dispute finds they approved a file that fails those checks.

**Consumers** are wallets, dapps, custodians, and end users who read `.nota` files and check their registry status before acting. Consumers never need to stake or mint anything. They need an SDK and read access to the registry chain.

## What can be checked offline, and what cannot

A reader establishes trust in a file in five steps:

1. **Parse strictly.** The container has exactly one valid byte representation. Anything else is rejected, with no lenient mode.
2. **Recompute.** Derive the file's `notaId` and `resourceId` from its content and compare them with the receipt.
3. **Check the signature.** The signer must be the issuer named in the content.
4. **Check the registry deployment.** The file must name a registry that the reader already trusts. A reader never trusts a registry just because a file names it.
5. **Confirm on-chain.** Ask that registry for the record. Its status and level are authoritative.

Steps 1 to 4 work offline. They show that the file is well formed, internally consistent, and signed by its issuer. They do not show that the file was minted, because a receipt can be fabricated. Only step 5 shows that.

```mermaid
flowchart LR
    A[.nota file] --> B[Strict parse]
    B --> C[Recompute identifiers]
    C --> D[Check signature]
    D --> E[Check pinned registry]
    E --> F{Registry reachable?}
    F -->|No| G[Not confirmed]
    F -->|Yes| H[Read the record]
    H --> I[Registered, socially verified, or warning]
    B -->|any failure| X[Invalid: refuse to load]
```

So a file that arrives by SMS, on paper, or in a QR code can be checked for integrity and authorship without a network. Until the reader has asked the registry, though, the most it may say is "Not confirmed". It must not show the file as registered or as verified, whatever the file itself claims.

## Trust is layered, not monolithic

The protocol separates levels of trust so that integrators can match the level to the action.

* **Unconfirmed.** The file parses and is signed by its issuer. The registry has not been consulted.
* **Registered.** The registry holds the file's record. The content passed the Conformance Gate. Nobody has vouched for what it says.
* **Registered, control `SELF`.** The gate also established on-chain that the issuer controls the address in the file.
* **Socially verified, Basic.** A quorum of 3 validators approved the file.
* **Socially verified, Enhanced.** A quorum of 7 validators approved it at a 75% threshold.
* **Socially verified, Institutional.** A quorum of 15 validators approved it at a 75% threshold.

Registration is automatic and comes with every file. Social verification is optional and costs the requester a fee: 100, 500, or 2,000 NOTA depending on the level. An integrator chooses what each surface requires. A consumer wallet might accept a registered file with control `SELF` for a small transfer to a saved contact. An institutional settlement system might require an Institutional-level file before releasing a large payment.

Whatever the requirement, the display must be honest. A registered file is not a verified one, and a reader that shows the two alike removes the protection the layers provide.

## Why this design is open

Notareum is an open protocol, not a product. The specifications are public. The reference contracts and SDKs are open source under the MIT license. Anyone can mint files, run a validator, and integrate verification without permission. The NOTA token coordinates the validator economy, and the file format itself is free for any use.

This matters for adoption. A chain-agnostic trust layer only works if it is adopted broadly, and broad adoption requires that no single party controls the protocol. Notareum Labs maintains the reference implementations and stewards the specification, but the protocol is designed to outlive any single steward.

Open does not mean ungoverned at the point of creation. Whoever controls the Conformance Gate and the registry's denylist can stop a resource or an issuer from minting. The protocol does not claim to be censorship-resistant there. It claims to be transparent: every denylist change is a public event, and the specification requires a seven-day delay before the gate can be replaced. The reference contracts do not enforce that delay yet.

## Next steps

* Read the [Protocol Overview](../protocol/overview.md) for the full architecture
* Skip to the [Quick Start](quickstart.md) to integrate
* Study the [.nota File Format](../protocol/nota-file-format.md) to understand the container
* Read [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md) to see what registration establishes
* Explore [Use Cases](../use-cases/wallet-address-sharing.md) for applied examples
