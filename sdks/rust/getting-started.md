# Rust: Getting Started

`notareum-sdk` is the official Rust SDK for the Notareum Protocol. It targets Rust 1.75+ and builds on `alloy` for Ethereum RPC, `tokio` for async runtime, and `serde` for typed serialization. This page adds the crate, wires up a provider and signer, and produces your first signed `.nota` file.

## Install

```bash
cargo add notareum-sdk
cargo add tokio --features "rt-multi-thread,macros"
cargo add alloy --features "provider-http,signer-local"
```

`alloy` is a direct dependency of the SDK. Downstream crates control exact provider and signer feature flags so your binary stays minimal.

## Requirements

- Rust 1.75 or newer (required for the async traits in use).
- A Tokio runtime for the async entry points.
- An Ethereum JSON-RPC endpoint.
- Optional: a `PrivateKeySigner` (or any `alloy::signers::Signer`) for write operations.

## Create a Notareum instance

```rust
use notareum_sdk::{Notareum, ClientConfig, ContractAddresses};
use alloy::{
    providers::ProviderBuilder,
    signers::local::PrivateKeySigner,
};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let rpc = std::env::var("RPC_URL")?;
    let key = std::env::var("PRIVATE_KEY")?;

    let provider = ProviderBuilder::new().on_http(rpc.parse()?);
    let signer: PrivateKeySigner = key.parse()?;

    let contracts = ContractAddresses {
        nota_token: std::env::var("NOTA_TOKEN")?,
        ve_nota: std::env::var("VE_NOTA")?,
        validator_staking: std::env::var("VALIDATOR_STAKING")?,
        nota_registry: std::env::var("NOTA_REGISTRY")?,
        verification_engine: std::env::var("VERIFICATION_ENGINE")?,
        slashing_manager: std::env::var("SLASHING_MANAGER")?,
        fee_manager: std::env::var("FEE_MANAGER")?,
        access_manager: std::env::var("ACCESS_MANAGER")?,
    };

    let config = ClientConfig {
        provider,
        signer: Some(signer),
        contracts,
    };

    let ntm = Notareum::new(config)?;
    // ...
    Ok(())
}
```

Deployed addresses live in [Contract Addresses](../../reference/contract-addresses.md).

## Your first .nota file

```rust
use notareum_sdk::types::CreateNotaOptions;

let signer_address = ntm.config().signer.as_ref().unwrap().address();
let private_key_hex = std::env::var("PRIVATE_KEY")?;

let builder = ntm.nota().create(CreateNotaOptions {
    r#type: "address".into(),
    chain_name: "ethereum".into(),
    chain_id: 1,
    network: None,
    identifier: format!("{:#x}", signer_address),
    name: Some("My wallet".into()),
    alias: Some("alice.eth".into()),
    description: None,
    resource_metadata: None,
    issuer_name: Some("Alice".into()),
    issuer_entity_type: Some("individual".into()),
})?;

let signed = builder.validate()?.sign(&private_key_hex)?;
let wire: String = signed.serialize()?;

println!("{}", wire);
```

`.nota` file signing is fully local, produces byte-identical output as the TypeScript and Python SDKs, and never touches the network.

## Read a contract

```rust
let info = ntm.registry()
    .get_resource("0x1234...resourceIdHex...")
    .await?;
println!("{} level={}", info.owner, info.verification_level);
```

## Write a contract

```rust
let tx_hash = ntm.registry()
    .register_resource(
        0u8,                            // ResourceType::Address
        1u64,                           // chain_id
        &format!("{:#x}", signer_address),
        "0x0000000000000000000000000000000000000000000000000000000000000000",
        Some("alice.eth"),
    )
    .await?;
println!("Registered: {}", tx_hash);
```

The SDK submits the transaction using the configured signer and returns the transaction hash as a `String`. Use your provider to wait for a receipt if your workflow requires it.

## Next steps

- [Working with .nota files](nota-files.md)
- [Registry client](registry.md)
- [Full API reference](api-reference.md)
