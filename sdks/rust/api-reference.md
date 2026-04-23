# Rust: API Reference

Complete method surface for the `notareum-sdk` Rust crate. All `async` methods require a Tokio runtime; all write methods require a signer in the client configuration.

## Factory

```rust
use notareum_sdk::{Notareum, ClientConfig, ContractAddresses};

pub fn new(config: ClientConfig) -> Result<Notareum, SdkError>

pub struct ClientConfig {
    pub provider: /* alloy provider */,
    pub signer: Option<PrivateKeySigner>,
    pub contracts: ContractAddresses,
}

pub struct ContractAddresses {
    pub nota_token: String,
    pub ve_nota: String,
    pub validator_staking: String,
    pub nota_registry: String,
    pub verification_engine: String,
    pub slashing_manager: String,
    pub fee_manager: String,
    pub access_manager: String,
}
```

Each sub-client is reachable via its accessor: `ntm.nota()`, `ntm.registry()`, `ntm.verification()`, `ntm.staking()`, `ntm.governance()`, `ntm.fee()`.

## `NotaFileClient` (`ntm.nota()`)

```rust
impl NotaFileClient {
    pub fn create(&self, options: CreateNotaOptions) -> Result<NotaBuilder, SdkError>;
    pub fn parse(&self, content: &str) -> Result<NotaFile, SdkError>;
    pub fn validate(&self, nota: &NotaFile) -> Result<(), SdkError>;
    pub fn is_valid(&self, nota: &NotaFile) -> bool;
    pub fn serialize(&self, nota: &NotaFile) -> Result<String, SdkError>;
}

impl NotaBuilder {
    pub fn sign(self, private_key_hex: &str) -> Result<Self, SdkError>;
    pub fn validate(self) -> Result<Self, SdkError>;
    pub fn serialize(&self) -> Result<String, SdkError>;
    pub fn build(self) -> NotaFile;
}
```

## `RegistryClient` (`ntm.registry()`)

```rust
impl RegistryClient {
    pub async fn register_resource(
        &self,
        resource_type: u8,
        chain_id: u64,
        identifier: &str,
        proof_hash: &str,
        alias: Option<&str>,
    ) -> Result<String, SdkError>;

    pub async fn get_resource(&self, resource_id: &str) -> Result<ResourceInfo, SdkError>;
    pub async fn resolve_alias(&self, alias: &str) -> Result<String, SdkError>;
    pub async fn revoke_resource(&self, resource_id: &str) -> Result<String, SdkError>;

    pub fn compute_resource_id(
        &self,
        resource_type: u8,
        chain_id: u64,
        identifier: &str,
    ) -> Result<String, SdkError>;

    pub async fn add_resource_type(&self, type_id: u8, name: &str) -> Result<String, SdkError>;
    pub async fn remove_resource_type(&self, type_id: u8) -> Result<String, SdkError>;
    pub async fn is_valid_resource_type(&self, type_id: u8) -> Result<bool, SdkError>;
    pub async fn get_resource_type_name(&self, type_id: u8) -> Result<String, SdkError>;
}
```

## `VerificationClient` (`ntm.verification()`)

```rust
impl VerificationClient {
    pub async fn request_verification(
        &self,
        resource_id: &str,
        level: VerificationLevel,
    ) -> Result<String, SdkError>;

    pub async fn submit_attestation(
        &self,
        resource_id: &str,
        approved: bool,
    ) -> Result<String, SdkError>;

    pub async fn get_verification_request(
        &self,
        request_id: U256,
    ) -> Result<VerificationRequest, SdkError>;

    pub async fn get_verification_fee(
        &self,
        level: VerificationLevel,
    ) -> Result<U256, SdkError>;
}
```

## `StakingClient` (`ntm.staking()`)

```rust
impl StakingClient {
    pub async fn stake(&self, amount: U256) -> Result<String, SdkError>;
    pub async fn unstake(&self) -> Result<String, SdkError>;
    pub async fn claim_stake(&self) -> Result<String, SdkError>;

    pub async fn get_validator_info(&self, address: &str) -> Result<ValidatorInfo, SdkError>;
    pub async fn get_tier(&self, address: &str) -> Result<ValidatorTier, SdkError>;
    pub async fn get_daily_verifications_remaining(&self, address: &str) -> Result<U256, SdkError>;
}
```

## `GovernanceClient` (`ntm.governance()`)

```rust
impl GovernanceClient {
    pub async fn lock(&self, amount: U256, duration: U256) -> Result<String, SdkError>;
    pub async fn extend_lock(
        &self,
        lock_id: U256,
        additional_duration: U256,
    ) -> Result<String, SdkError>;
    pub async fn unlock(&self, lock_id: U256) -> Result<String, SdkError>;

    pub async fn get_voting_power(&self, address: &str) -> Result<U256, SdkError>;
    pub async fn get_lock(&self, lock_id: U256) -> Result<VeNotaLock, SdkError>;
    pub async fn get_total_supply(&self) -> Result<U256, SdkError>;
}
```

## `FeeClient` (`ntm.fee()`)

```rust
impl FeeClient {
    pub async fn get_verification_fee(&self, level: VerificationLevel) -> Result<U256, SdkError>;
    pub async fn get_alias_fee(&self) -> Result<U256, SdkError>;
    pub async fn get_dispute_bond(&self) -> Result<U256, SdkError>;
    pub async fn get_fee_collector(&self) -> Result<String, SdkError>;
    pub async fn get_fee_config(&self) -> Result<FeeConfig, SdkError>;

    // Governance only
    pub async fn set_verification_fee(
        &self,
        level: VerificationLevel,
        fee: U256,
    ) -> Result<String, SdkError>;
    pub async fn set_alias_fee(&self, fee: U256) -> Result<String, SdkError>;
}
```

## Enums

```rust
pub enum VerificationLevel { Basic, Enhanced, Institutional }
pub enum VerificationStatus { Pending, Approved, Rejected, Expired }
pub enum ValidatorTier { None, Bronze, Silver, Gold, Platinum }
```

The `ValidatorTier` variants map to protocol tiers `BASIC`, `PROFESSIONAL`, `ENTERPRISE`, `INSTITUTIONAL` (see [Staking and Tiers](../../protocol/staking-and-tiers.md)).

## Errors

All fallible calls return `Result<T, SdkError>`. `SdkError` is a `thiserror` enum covering provider errors, revert decoding, missing signer, schema failures, and local validation issues. See [Error Codes](../../reference/error-codes.md).
