# Why Notareum

Blockchain addresses are broken as a user experience. Every day, people send funds to wrong addresses, lose assets to phishing, and fall for clipboard hijacking attacks. Partial fixes exist (ENS, QR codes, WalletConnect, chain-specific name services) but none of them solve the general problem: every resource you share on every chain should arrive at its destination with a verifiable, self-describing, cryptographically signed identity.

## The three failures of copy-paste

```mermaid
flowchart TD
    A[User receives address in chat] --> B{Trust the sender?}
    B -->|Maybe| C[Copy and paste to wallet]
    C --> D{Clipboard hijacked?}
    D -->|Yes| E[Funds lost forever]
    D -->|No| F{Typo on manual entry?}
    F -->|Yes| E
    F -->|No| G{Sender spoofed?}
    G -->|Yes| E
    G -->|No| H[Funds arrive]
```

The legacy flow fails in three distinct ways. **Input errors** happen when users type or paste incorrectly, or when malware substitutes the clipboard contents. **Semantic poverty** means hexadecimal strings carry no context, so users cannot tell a treasury address from a phishing address. **Missing trust anchors** mean there is no standard way for a recipient to confirm an address really belongs to the claimed sender.

A quick scan of the actual impact: billions of dollars in permanent loss per year, a significant share of which comes from address substitution and phishing. None of the existing partial solutions address the full problem.

## Where existing solutions fall short

**ENS and similar name services** map human names to addresses on a single chain. They are excellent within Ethereum, but they are not chain-agnostic, they do not carry signatures, and they do not attest to anything beyond the name registration. They answer "what does `alice.eth` resolve to" but not "is this resource really Alice's treasury multisig on Polygon".

**QR codes** are encoding, not verification. They faithfully transmit whatever was encoded. If the encoded address is wrong, the QR code is wrong.

**WalletConnect** is a session transport, not a resource identity layer. It authenticates a wallet to a dapp but does not help when two humans need to exchange a verified resource asynchronously.

**Chain explorers** are observability tools. They can confirm an address exists and has activity, but they do not sign anything, and they do not tell you that the address you see really belongs to the person who claims to own it.

## What a UTI changes

A Universal Transfer Interface (UTI) is a single standard that works across all of these concerns at once. The `.nota` file is the concrete instance of this interface. A single file carries:

* the raw resource (address, hash, CID, token, DID)
* the chain context (chain name, chain ID, network)
* human-readable metadata (name, alias, description, type-specific fields)
* a cryptographic signature proving the issuer owns the resource
* optional on-chain verification status

Every wallet, exchange, and dapp that integrates Notareum gets this for free across every supported chain. Users stop copy-pasting raw hex. Phishers lose their primary attack surface. Institutions gain a verifiable trust layer without surrendering control to a centralized identity provider.

## The trust reduction in numbers

The protocol uses a simple model for error probability. Let `P_input` be the probability of a user input error and `P_spoof` be the probability of address substitution. Legacy error probability is:

```
P_err_legacy = P_input + P_spoof
```

With Notareum and a validator trust coefficient `V_t`, the error probability becomes:

```
P_err_nota = (1 - V_t) * P_spoof
```

Input errors vanish because humans no longer type addresses. Spoofing probability is multiplied by `1 - V_t`. At `V_t = 0.98`, the protocol reduces error probability by more than 98% compared to legacy flows. The full derivation is in the [whitepaper](../resources/whitepaper.md).

## Why now

Crypto is entering an institutional phase. Custodians, exchanges, treasuries, and payment processors all need verifiable resource identity, not as a nice-to-have, but as a compliance and operational requirement. Consumer wallets are maturing past "paste the hex" UX. Layer 2 and multi-chain ecosystems make a chain-agnostic standard increasingly valuable. Notareum arrives at exactly the moment when the industry is ready for a dedicated trust layer.

## Related reading

* [What is Notareum](what-is-notareum.md) for the plain-language explanation
* [The Trust Layer](the-trust-layer.md) for the architectural positioning
* [Protocol Overview](../protocol/overview.md) for the full specification
