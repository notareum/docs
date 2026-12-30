# Whitepaper

The Notareum Protocol whitepaper explains the design of the protocol: the `.nota` file format, how files are minted and verified, the economics of the validator network, and the distribution of the NOTA token. It is MIT-licensed, and its LaTeX source is at [github.com/notareum/whitepaper](https://github.com/notareum/whitepaper).

> **Current version: 1.1.1, December 2026.** It describes protocol v1.1, the active version. The paper explains and argues; it does not specify. The exact rules are in the [v1.1 specification](https://github.com/notareum/protocol/tree/main/v1.1), and where the two differ the specification is the authority.

## Download

| Version | Date | Pages | PDF | Describes |
|---|---|---|---|---|
| **1.1.1** | December 2026 | 15 | [Download](https://github.com/notareum/whitepaper/raw/main/notareum.v1.1.1.pdf) | Protocol v1.1. Corrects the slashing figures of version 1.1. |
| 1.1 | November 2026 | 15 | [Download](https://github.com/notareum/whitepaper/raw/main/notareum.v1.1.pdf) | Protocol v1.1. A `.nota` file is a binary container, created by minting it through the Conformance Gate. |
| 1.0 | February 2026 | 10 | [Download](https://github.com/notareum/whitepaper/raw/main/notareum.v1.0.pdf) | Protocol v1.0. A `.nota` file is a signed JSON document that can be registered and then verified. |

A released PDF keeps its version number and is never overwritten. The paper also has a page at [notareum.com/whitepaper](https://notareum.com/whitepaper/).

## What changed in version 1.1

- **The file format.** A `.nota` file is a structured binary container instead of a bare JSON document. JSON remains the content layer.
- **How a file is created.** A mint transaction passes the content through an on-chain Conformance Gate. Registration is no longer a separate, optional step, so every file is registered from the moment it exists.
- **Two stages of verification.** Registry verification is automatic and applies to every file. Verification by staked validators, the only kind in version 1.0, becomes the optional second stage and is called social verification.

The verification levels, the validator tiers, and the token economics of version 1.0 are unchanged.

**Version 1.1.1** corrects one paragraph of the paper. Version 1.1 gave a flat 50% slash for a false verification. The rate is 25% to 75% of the validator's stake, depending on its tier, and a full slash for repeated offenses or collusion takes a governance decision. The protocol itself did not change. See [Slashing](../protocol/slashing.md).

## Sections

1. **Introduction.** The problem, the vision, the paper's contributions, and the changes in version 1.1. The protocol is defined as the tuple `N = (U, V, F, G, Sigma, Gamma)`: issuers, validators, the mapping from issuers to the resources their files describe, the Conformance Gate, signatures, and the governance and slashing ruleset.
2. **The `.nota` file format.** Design principles, the container structure, the content layer, signature and file identity, resource types, and what a reader may conclude from a file. See [.nota File Format](../protocol/nota-file-format.md).
3. **Minting and the Conformance Gate.** The mint flow, the gate as a predicate, control proofs, and what the gate cannot decide. See [Minting and the Conformance Gate](../protocol/minting-and-conformance-gate.md).
4. **Social verification: the Verification Engine.** File status, validator tiers, consensus, security analysis, staking and slashing, and dispute resolution. See [Verification Engine](../protocol/verification-engine.md).
5. **Token economics.** Token utility, allocation, the goal-oriented distribution model, and burning. See [Tokenomics](../token/tokenomics.md) and [Fee Model](../protocol/fee-model.md).
6. **Use cases and trust model.** Address sharing, contract invocation, NFT and asset transfer, institutional verification, and payment requests.
7. **SDK and integration architecture.** The SDKs, their core modules, and integration by wallets and exchanges. For what each SDK supports today, see the [SDK Overview](../sdks/overview.md).
8. **Protocol security and risk assessment.** Contract architecture, the risk matrix, mitigations, and competitive positioning. See [Security](../protocol/security.md).
9. **Cross-chain expansion and future work.** The expansion roadmap, cross-chain identity, privacy, and the evolution of the format, of verification, and of governance.
10. **Conclusion.**

## Building from source

You need a TeX distribution with `pdflatex`, such as TeX Live or MacTeX.

```bash
git clone https://github.com/notareum/whitepaper
cd whitepaper
latexmk -pdf main.tex   # writes main.pdf
latexmk -c              # clears the build artifacts
```

Without `latexmk`, run `pdflatex main.tex` twice so that the cross-references resolve. The bibliography is written inline, so there is no BibTeX step.

## Citing

> Notareum Labs. "The Notareum Protocol: A Universal Transfer Interface for Verified Blockchain Resource Sharing." Working Paper v1.1.1, December 2026.

```bibtex
@techreport{notareum2026,
  title       = {The Notareum Protocol: A Universal Transfer Interface for Verified Blockchain Resource Sharing},
  author      = {{Notareum Labs}},
  institution = {Notareum Labs},
  type        = {Working Paper},
  number      = {v1.1.1},
  year        = {2026},
  month       = dec,
  url         = {https://github.com/notareum/whitepaper}
}
```

## Related pages

- [Protocol Overview](../protocol/overview.md)
- [Smart Contracts Overview](../smart-contracts/overview.md)
- [SDK Overview](../sdks/overview.md)
- [Community](community.md)
