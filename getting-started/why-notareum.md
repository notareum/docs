# Why Notareum

Blockchain addresses are broken as a user experience. Every day, people send funds to wrong addresses, lose assets to phishing, and fall for clipboard hijacking attacks. Partial fixes exist (ENS, QR codes, WalletConnect, chain-specific name services) but none of them solve the general problem: every resource you share on every chain should arrive at its destination as a self-describing, signed file with a public record that the recipient can check.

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

Every one of these failures is irreversible: a transfer to the wrong address cannot be recalled. None of the existing partial solutions address the full problem.

## Where existing solutions fall short

**ENS and similar name services** map human names to addresses on a single chain. They are excellent within Ethereum, but they are not chain-agnostic, they do not carry signatures, and they do not attest to anything beyond the name registration. They answer "what does `alice.eth` resolve to" but not "is this resource really Alice's treasury multisig on Polygon".

**QR codes** are encoding, not verification. They faithfully transmit whatever was encoded. If the encoded address is wrong, the QR code is wrong.

**WalletConnect** is a session transport, not a resource identity layer. It authenticates a wallet to a dapp but does not help when two humans need to exchange a verified resource asynchronously.

**Chain explorers** are observability tools. They can confirm an address exists and has activity, but they do not sign anything, and they do not tell you that the address you see really belongs to the person who claims to own it.

## What a UTI changes

A Universal Transfer Interface (UTI) is a single standard that works across all of these concerns at once. The `.nota` file is the concrete instance of this interface. A single file carries:

* the raw resource (address, hash, CID, token, URI)
* the chain context (chain name, chain ID, network)
* human-readable information (name, alias, description, type-specific metadata)
* the issuer's signature over the whole content
* the receipt of the mint transaction that put the file on the registry

Under protocol v1.1 (draft) a file is created by minting it, so every `.nota` file has a registry record that anyone can read. What the record says matters:

* Every file is **registered**: it passed the on-chain Conformance Gate, which checks that the content is well formed, inert, and signed by its issuer.
* A file can additionally be **socially verified**: a quorum of staked validators has checked that the resource exists, that the issuer controls it, and that it is not an impersonation or a known scam.

The signature proves who issued the file. It does not, by itself, prove that the issuer controls the resource. The registry records that separately as the file's control proof: `SELF` when the gate could establish control on-chain (an address minted by its own key), and `CLAIMED` in every other case.

Every wallet, exchange, and dapp that integrates Notareum reads the same file and the same record across every supported chain. Users stop copy-pasting raw hex. Institutions gain a way to publish their addresses that does not depend on a centralized identity provider.

## The trust reduction in numbers

The protocol uses a simple model for error probability. Let `P_input` be the probability of a user input error and `P_spoof` be the probability of address substitution. Legacy error probability is:

```
P_err_legacy = P_input + P_spoof
```

A `.nota` file removes `P_input`: nothing is retyped, and the container's integrity checks detect corruption. What remains is substitution, and how much of it remains depends on what the recipient's reader has established:

```
P_err_nota = (1 - V_t) * P_spoof
```

`V_t` is the trust coefficient of the file's position:

| Position | What bounds `V_t` |
|---|---|
| Registered, control `CLAIMED` | The gate only. `V_t` is low: the file is well formed and signed, and anyone could have minted it. |
| Registered, control `SELF` | The address in the file signed the file. Substitution requires the recipient to accept a different, equally self-signed file. |
| Socially verified | Validator consensus. At `V_t = 0.98`, error probability drops by more than 98% relative to legacy flows. |

The model is from the [whitepaper](../resources/whitepaper.md) and the protocol specification. The point of the table is that registration alone does little against substitution. The reduction comes from control proofs and social verification, and from readers that show the difference.

## Why now

Crypto is entering an institutional phase. Custodians, exchanges, treasuries, and payment processors all need verifiable resource identity as an operational requirement. Consumer wallets are maturing past "paste the hex" UX. Layer 2 and multi-chain ecosystems make a chain-agnostic standard increasingly valuable. Notareum arrives at exactly the moment when the industry is ready for a dedicated trust layer.

## Related reading

* [What is Notareum](what-is-notareum.md) for the plain-language explanation
* [The Trust Layer](the-trust-layer.md) for the architectural positioning
* [Protocol Overview](../protocol/overview.md) for the full specification
