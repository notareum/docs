# Rust: .nota Files

`NotaFileClient` in the Rust SDK creates, signs, parses, validates, and serializes `.nota` files. Everything on this page is off-chain and synchronous: no network, no async, just local cryptography over `serde_json`. Access the client as `ntm.nota()`.

## Builder pattern

The builder is owned: each method consumes and returns `NotaBuilder`, which makes signing and validation ordering explicit in the type system.

```rust
use notareum_sdk::types::CreateNotaOptions;

let builder = ntm.nota().create(CreateNotaOptions {
    r#type: "address".into(),
    chain_name: "ethereum".into(),
    chain_id: 1,
    identifier: "0xabc...".into(),
    ..Default::default()
})?;

let signed = builder.validate()?.sign(&private_key_hex)?;
let file = signed.clone().build();       // NotaFile
let wire = signed.serialize()?;           // canonical JSON
```

`CreateNotaOptions` is `#[derive(Default)]`, so optional fields can be skipped with `..Default::default()`.

## `create(options)`

Starts a new builder:

```rust
pub fn create(
    &self,
    options: CreateNotaOptions,
) -> Result<NotaBuilder, SdkError>
```

`CreateNotaOptions` fields mirror the TS/Python SDKs: `r#type`, `chain_name`, `chain_id`, `network`, `identifier`, `name`, `alias`, `description`, `resource_metadata`, `issuer_name`, `issuer_entity_type`. All string fields accept `String` or `&str` via `Into`.

## `sign(private_key_hex)`

Signs the builder payload with a private key hex string. Produces a 65-byte ECDSA signature:

```rust
pub fn sign(
    mut self,
    private_key_hex: &str,
) -> Result<Self, SdkError>
```

The `mut self` receiver signals that the builder is consumed and replaced with a signed version. After signing, further mutation raises a validation error.

## `validate()`

Validates schema, field consistency, and signature (if any):

```rust
pub fn validate(self) -> Result<Self, SdkError>
```

## `parse(content)` and `serialize(&nota)`

On the client (not the builder):

```rust
pub fn parse(&self, content: &str) -> Result<NotaFile, SdkError>
pub fn validate(&self, nota: &NotaFile) -> Result<(), SdkError>
pub fn is_valid(&self, nota: &NotaFile) -> bool
pub fn serialize(&self, nota: &NotaFile) -> Result<String, SdkError>
```

`serialize` produces canonical JSON. The same input always produces the same bytes, so hashes line up across SDKs and platforms.

## End-to-end example

```rust
use notareum_sdk::{Notareum, types::CreateNotaOptions};

let ntm = Notareum::new(config)?;

// Producer
let signed = ntm.nota()
    .create(CreateNotaOptions {
        r#type: "address".into(),
        chain_name: "ethereum".into(),
        chain_id: 1,
        identifier: "0xabc...".into(),
        alias: Some("alice.eth".into()),
        issuer_name: Some("Alice".into()),
        ..Default::default()
    })?
    .validate()?
    .sign(&private_key_hex)?;

let wire = signed.serialize()?;

// Consumer
let parsed = ntm.nota().parse(&wire)?;
ntm.nota().validate(&parsed)?;
println!(
    "{} signed by {}",
    parsed.resource.identifier,
    parsed.signature.signer
);
```

## Errors

All fallible calls return `Result<T, SdkError>`. `SdkError` variants cover parsing failures, schema issues, signature mismatch, and invalid resource type references. Build against the `thiserror` display or pattern-match to branch on specific cases; see [Error Codes](../../reference/error-codes.md) for a cross-SDK mapping.

## Related

- [.nota File Format protocol page](../../protocol/nota-file-format.md)
- [Registry client](registry.md)
- [Your First .nota File guide](../../guides/your-first-nota-file.md)
