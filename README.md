<p align="center">
  <a href="https://notareum.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" />
      <img src="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" alt="Notareum" width="320" />
    </picture>
  </a>
</p>

<h1 align="center">Notareum Documentation</h1>

<p align="center">
  The source of <a href="https://docs.notareum.com">docs.notareum.com</a>:<br />
  guides, protocol explanations, SDK references, and contract documentation for the Notareum Protocol.
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/built%20with-Mintlify-0D9373" alt="Built with Mintlify" />
  <img src="https://img.shields.io/badge/content-Markdown-lightgrey" alt="Markdown" />
</p>

<p align="center">
  <a href="https://docs.notareum.com">Read the docs</a> ·
  <a href="https://notareum.com">Website</a> ·
  <a href="https://app.notareum.com">App</a> ·
  <a href="https://github.com/notareum/protocol">Protocol spec</a>
</p>

---

## About

Notareum is an open protocol for sharing blockchain resources as verified `.nota` files: portable, signed containers for a wallet address, a smart contract, a transaction, an NFT, or an IPFS CID. This repository holds the documentation site that explains it, for wallet and dApp developers, exchange and custodian teams, validator operators, and people who simply want to know what a `.nota` file is.

If you are looking for the documentation itself, read it at **[docs.notareum.com](https://docs.notareum.com)**. This README is for people who want to edit it.

> **Coverage.** The pages describe [protocol v1.1](https://github.com/notareum/protocol/tree/main/v1.1), which is still a draft: the binary container, minting through the Conformance Gate, and social verification of a minted file. The TypeScript SDK pages cover SDK 2.x, which implements that draft. The Python and Rust SDK pages document those SDKs as they are, and they still implement v1.0. Where the specification is ahead of the reference contracts, the page says so. The contracts are deployed on testnets only; the addresses are in [`reference/contract-addresses.md`](./reference/contract-addresses.md).

## What is in the docs

| Section | Directory | Covers |
| --- | --- | --- |
| Getting Started | [`getting-started/`](./getting-started) | What Notareum is, why it exists, and a quick start |
| Protocol | [`protocol/`](./protocol) | The `.nota` format, minting and the Conformance Gate, registry, verification engine, validators, staking, slashing, disputes, fees, governance, security |
| Token | [`token/`](./token) | NOTA, tokenomics, veNOTA, distribution |
| SDKs | [`sdks/`](./sdks) | TypeScript, Python, and Rust: getting started, `.nota` files, registry, API reference |
| Guides | [`guides/`](./guides) | Task-oriented walkthroughs: your first `.nota` file, registering a resource, requesting verification, becoming a validator, governance, integration |
| Use Cases | [`use-cases/`](./use-cases) | Address sharing, payment requests, contract verification, NFT provenance, cross-chain identity, exchange deposits, institutional treasuries |
| Smart Contracts | [`smart-contracts/`](./smart-contracts) | One page per contract |
| Reference | [`reference/`](./reference) | Glossary, error codes, contract addresses, FAQs, changelog |
| Resources | [`resources/`](./resources) | Whitepaper, brand assets, community, security disclosure |

The landing page is [`introduction.md`](./introduction.md).

## How the site is built

The site is built with [Mintlify](https://mintlify.com). Two things matter:

- **Pages are Markdown files.** A page's path is its URL: `guides/becoming-a-validator.md` is served at `/guides/becoming-a-validator`.
- **[`docs.json`](./docs.json) is the configuration.** It sets the theme, colours, logo, navbar, and footer, and its `navigation` lists every page in the sidebar, in order. A page that is not listed there is not in the sidebar.

`SUMMARY.md` and `.gitbook.yaml` belong to the site's earlier GitBook setup. Mintlify does not read them.

## Previewing locally

You need a recent Node.js LTS release.

```bash
git clone https://github.com/notareum/docs.git
cd docs
npx mint dev
```

The preview opens at [http://localhost:3000](http://localhost:3000) and reloads as you save.

To check for links that point nowhere:

```bash
npx mint broken-links
```

## Editing

**Change a page.** Edit its Markdown file. Each page starts with its title as a level-one heading.

**Add a page.**

1. Create the Markdown file in the directory of the section it belongs to.
2. Add its path, without the extension, to the right group under `navigation` in `docs.json`.
3. Preview it.

**Move or rename a page.** Update `docs.json` and every link to the old path. Run `npx mint broken-links` before you commit.

### Writing guidelines

- Write for someone meeting the protocol for the first time. Define a term where it first appears, and link to the [glossary](./reference/glossary.md).
- Keep facts in step with their source. Parameters, rules, and status names come from the [protocol specification](https://github.com/notareum/protocol); function names come from the [contracts](https://github.com/notareum/contracts) and the SDKs. If the docs and the specification disagree, the specification is right and the docs have a bug.
- Code samples should run as written against the SDK version the page names.
- Be exact about what has been established. A registered file is not a verified one, and a page should never blur the two.

## Contributing

Corrections and improvements are welcome, from a typo fix to a new guide.

1. For anything larger than a small fix, open an issue first to agree on the shape.
2. Branch, make the change, and preview it.
3. Use [Conventional Commits](https://www.conventionalcommits.org/), for example `docs(guides): explain unbonding`.
4. Open a pull request describing what changed and why.

To report a security issue in the protocol, follow [the disclosure page](./resources/security-disclosure.md) or email **security@notareum.com**. Please do not open a public issue.

## License

[MIT](./LICENSE) © Notareum Labs
