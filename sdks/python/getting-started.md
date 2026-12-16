# Python: Getting Started

> **Protocol v1.0 only.** The Python SDK implements protocol v1.0, in which a `.nota` file is a signed JSON document, a resource is registered with `register()`, and files are signed with EIP-191. It cannot create or read v1.1 files, which are binary containers created by minting, and it cannot call the v1.1 contracts. For protocol v1.1 (draft), use the [TypeScript SDK 2.x](../typescript/getting-started.md). This page documents the v1.0 API; the v1.0 specification is in the [protocol repository](https://github.com/notareum/protocol/tree/main/v1.0).

`notareum` is the official Python SDK for the Notareum Protocol. It supports Python 3.10+ and is built on top of `web3.py` (6.0 or newer) and `eth_account`. This page installs the package, configures a provider and account, and produces a signed v1.0 `.nota` document.

## Install

The package is not published on PyPI. Install version 0.1.0 from its git repository:

```bash
pip install git+https://github.com/notareum/notareum-py-sdk.git
# or with Poetry
poetry add git+https://github.com/notareum/notareum-py-sdk.git
# or with uv
uv pip install git+https://github.com/notareum/notareum-py-sdk.git
```

That pulls in `web3`, `eth-account`, `eth-utils`, and `pydantic`. `pip install notareum` does not install this SDK.

## Requirements

- Python 3.10 or newer (`|` union types and `match` statements are used internally).
- An Ethereum JSON-RPC endpoint.
- Optional: an `eth_account.Account` instance for write operations.

## Create a Notareum instance

```python
from notareum import Notareum
from web3 import Web3
from eth_account import Account
import os

w3 = Web3(Web3.HTTPProvider(os.environ["RPC_URL"]))
acct = Account.from_key(os.environ["PRIVATE_KEY"])

ntm = Notareum(
    provider=w3,
    contracts={
        "nota_token": os.environ["NOTA_TOKEN"],
        "ve_nota": os.environ["VE_NOTA"],
        "validator_staking": os.environ["VALIDATOR_STAKING"],
        "nota_registry": os.environ["NOTA_REGISTRY"],
        "verification_engine": os.environ["VERIFICATION_ENGINE"],
        "slashing_manager": os.environ["SLASHING_MANAGER"],
        "fee_manager": os.environ["FEE_MANAGER"],
        "access_manager": os.environ["ACCESS_MANAGER"],
    },
    account=acct,  # optional; only needed for writes
)
```

The SDK calls the v1.0 contract interface, so it needs a deployment of the v1.0 contracts, and no address of one is published. It does not work against the v1.1 testnet deployments in [Contract Addresses](../../reference/contract-addresses.md).

## Your first .nota file

`.nota` file creation is purely local. No network calls are made.

```python
nota = ntm.nota.create(
    type="address",
    chain_name="ethereum",
    chain_id=1,
    identifier=acct.address,
    name="My wallet",
    description="Primary hot wallet",
    issuer_name="Alice",
    issuer_entity_type="individual",
).validate().sign(acct.key.hex())

serialized = nota.serialize()
print(serialized)
```

The resulting string is a v1.0 JSON document. A recipient using a v1.0 SDK can parse it and check its signature. A v1.1 reader does not accept it as a `.nota` file; the TypeScript SDK 2.x can import it as a draft, which the issuer then signs and mints.

## Read a contract

No account is required for reads:

```python
info = ntm.registry.get_resource("0x1234...resourceIdHex...")
print(info.owner, info.verification_level, info.is_revoked)
```

## Write a contract

```python
tx_hash = ntm.registry.register_resource(
    resource_type=0,          # ADDRESS
    chain_id=1,
    identifier=acct.address,
    proof_hash="0x" + "0" * 64,
    alias="alice.eth",
)
print("Registered:", tx_hash)
```

The SDK sends the transaction, waits on the default behavior for the RPC, and returns the hash as a hex string. For advanced transaction management (gas pricing, nonce tracking, batching) use `web3.py` directly with the SDK's exposed contract addresses.

## Sync and async

The Python SDK is synchronous by design: it integrates naturally with FastAPI via threadpool offloading, Celery workers, Django views, and scripts. An explicit async wrapper ships with `notareum.asyncio.Notareum` for projects that prefer `async/await`.

## Next steps

- [Working with .nota files](nota-files.md)
- [Registering a resource on-chain](registry.md)
- [Full API reference](api-reference.md)
