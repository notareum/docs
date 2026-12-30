# Contract Addresses

The v1.1 contracts are deployed on four public testnets. There is no mainnet deployment.

> **Testnet only.** No audit report has been published. These deployments are for testing: they can be replaced, files minted on them have no standing anywhere else, and test NOTA has no value.

## Testnet deployments

| Network | Chain ID | Deployed from block | Upgradeable |
|---|---|---|---|
| [Ethereum Sepolia](#ethereum-sepolia) | 11155111 | 12441891 | Yes |
| [BNB Smart Chain Testnet](#bnb-testnet-and-base-sepolia) | 97 | 151461993 | Yes |
| [Base Sepolia](#bnb-testnet-and-base-sepolia) | 84532 | 78488636 | Yes |
| [Polygon Amoy](#polygon-amoy) | 80002 | 55546548 | No |

The sources are verified on each block explorer. The same addresses are kept as JSON in the [contracts repository](https://github.com/notareum/contracts/tree/main/deployments).

> **Changed on 2026-12-30.** The contracts on Ethereum Sepolia, BNB testnet, and Base Sepolia were replaced by upgradeable ones at new addresses. If you pinned the earlier addresses, update them. Files, stakes, and balances on the earlier contracts were not carried over. Polygon Amoy still runs the earlier deployment for now.

An upgradeable contract is listed by the address of its proxy, which is the address to use. The explorer page of a proxy links to the implementation it runs. See [Upgrades](../smart-contracts/overview.md#upgrades).

### Ethereum Sepolia

| Contract | Address |
|---|---|
| `NotareumAccessManager` | [`0x432aD3CE16Fc6058e6fA6C730f40e7bBa0336959`](https://sepolia.etherscan.io/address/0x432aD3CE16Fc6058e6fA6C730f40e7bBa0336959#code) |
| `NotareumNOTAToken` | [`0xb20b635fA6ffb22524AA2c741b75Ff036f49E3D4`](https://sepolia.etherscan.io/address/0xb20b635fA6ffb22524AA2c741b75Ff036f49E3D4#code) |
| `NotareumVeNOTA` | [`0x467a6C975DA7bf8EFedA119e4BD36Cdc2257602B`](https://sepolia.etherscan.io/address/0x467a6C975DA7bf8EFedA119e4BD36Cdc2257602B#code) |
| `NotareumValidatorStaking` | [`0xdC3096A4ff8bb3D54391E4c098E2bD80F7837E8D`](https://sepolia.etherscan.io/address/0xdC3096A4ff8bb3D54391E4c098E2bD80F7837E8D#code) |
| `NotareumNotaRegistry` | [`0x958E9052b50C1b3a70AbFACEd6f58D806B63BEBE`](https://sepolia.etherscan.io/address/0x958E9052b50C1b3a70AbFACEd6f58D806B63BEBE#code) |
| `NotareumConformanceGate` | [`0xe1cD8f2d4257Ddba52bD733A3fC60aDa448ECe95`](https://sepolia.etherscan.io/address/0xe1cD8f2d4257Ddba52bD733A3fC60aDa448ECe95#code) |
| `NotareumFeeManager` | [`0x10a59BA9Bd853d253743655D20D38A365fd80D06`](https://sepolia.etherscan.io/address/0x10a59BA9Bd853d253743655D20D38A365fd80D06#code) |
| `NotareumSlashingManager` | [`0xdE83f3943E80318144EEEF9bc510C6d9b3E82261`](https://sepolia.etherscan.io/address/0xdE83f3943E80318144EEEF9bc510C6d9b3E82261#code) |
| `NotareumVerificationEngine` | [`0xfF4d06aeA585187c230796A3924Ce4e335F3FD30`](https://sepolia.etherscan.io/address/0xfF4d06aeA585187c230796A3924Ce4e335F3FD30#code) |

### BNB Testnet and Base Sepolia

These two networks share one set of addresses. They are still separate deployments: the chain ID is part of a file's identity, so a file minted on one is not a file of the other.

| Contract | Address | Explorers |
|---|---|---|
| `NotareumAccessManager` | `0x6F04c6f7671cb0f1Ae0EE363deaA65eC12f08b13` | [BNB](https://testnet.bscscan.com/address/0x6F04c6f7671cb0f1Ae0EE363deaA65eC12f08b13#code), [Base](https://sepolia.basescan.org/address/0x6F04c6f7671cb0f1Ae0EE363deaA65eC12f08b13#code) |
| `NotareumNOTAToken` | `0xE45cd178eA93E342eEBE146e0233E777c6369479` | [BNB](https://testnet.bscscan.com/address/0xE45cd178eA93E342eEBE146e0233E777c6369479#code), [Base](https://sepolia.basescan.org/address/0xE45cd178eA93E342eEBE146e0233E777c6369479#code) |
| `NotareumVeNOTA` | `0xb5AE56893aA630a0fC9AD96944620775915C598E` | [BNB](https://testnet.bscscan.com/address/0xb5AE56893aA630a0fC9AD96944620775915C598E#code), [Base](https://sepolia.basescan.org/address/0xb5AE56893aA630a0fC9AD96944620775915C598E#code) |
| `NotareumValidatorStaking` | `0xb979dD8b3e9635d3FC10dcE05C3C824833FDE7B3` | [BNB](https://testnet.bscscan.com/address/0xb979dD8b3e9635d3FC10dcE05C3C824833FDE7B3#code), [Base](https://sepolia.basescan.org/address/0xb979dD8b3e9635d3FC10dcE05C3C824833FDE7B3#code) |
| `NotareumNotaRegistry` | `0x5075990fFb6b59286138286EA60db06Bcc0c6156` | [BNB](https://testnet.bscscan.com/address/0x5075990fFb6b59286138286EA60db06Bcc0c6156#code), [Base](https://sepolia.basescan.org/address/0x5075990fFb6b59286138286EA60db06Bcc0c6156#code) |
| `NotareumConformanceGate` | `0xf21Ae21B8a5A6F48C27c8367740BbbA503fAC0C0` | [BNB](https://testnet.bscscan.com/address/0xf21Ae21B8a5A6F48C27c8367740BbbA503fAC0C0#code), [Base](https://sepolia.basescan.org/address/0xf21Ae21B8a5A6F48C27c8367740BbbA503fAC0C0#code) |
| `NotareumFeeManager` | `0xf383E5fc7E1083EDf7efd9c5FBD6EC901E9974b6` | [BNB](https://testnet.bscscan.com/address/0xf383E5fc7E1083EDf7efd9c5FBD6EC901E9974b6#code), [Base](https://sepolia.basescan.org/address/0xf383E5fc7E1083EDf7efd9c5FBD6EC901E9974b6#code) |
| `NotareumSlashingManager` | `0xb5804E99e066B87782A0575cA401CCEB95b4B062` | [BNB](https://testnet.bscscan.com/address/0xb5804E99e066B87782A0575cA401CCEB95b4B062#code), [Base](https://sepolia.basescan.org/address/0xb5804E99e066B87782A0575cA401CCEB95b4B062#code) |
| `NotareumVerificationEngine` | `0x1Ab7a90a8Bb683A47dB39a5C27121c94566743d0` | [BNB](https://testnet.bscscan.com/address/0x1Ab7a90a8Bb683A47dB39a5C27121c94566743d0#code), [Base](https://sepolia.basescan.org/address/0x1Ab7a90a8Bb683A47dB39a5C27121c94566743d0#code) |

### Polygon Amoy

This is the deployment of 2026-12-15. It follows the same protocol rules, and its contracts are not upgradeable.

| Contract | Address |
|---|---|
| `NotareumAccessManager` | [`0x9A51579F2D7A43Ec76037635B9500F1690aa1De1`](https://amoy.polygonscan.com/address/0x9A51579F2D7A43Ec76037635B9500F1690aa1De1#code) |
| `NotareumNOTAToken` | [`0x8e97fb4A4F789E5dDf90C55d7bd2251BF77bBdDE`](https://amoy.polygonscan.com/address/0x8e97fb4A4F789E5dDf90C55d7bd2251BF77bBdDE#code) |
| `NotareumVeNOTA` | [`0x7D46a0b09b93c45f722997cea2c37A9cd6B63707`](https://amoy.polygonscan.com/address/0x7D46a0b09b93c45f722997cea2c37A9cd6B63707#code) |
| `NotareumValidatorStaking` | [`0x0F7dc15E004b434bD5BDDF48782FeA483754047A`](https://amoy.polygonscan.com/address/0x0F7dc15E004b434bD5BDDF48782FeA483754047A#code) |
| `NotareumNotaRegistry` | [`0x92580851818Bd4CcAc7D622902c1e797b899Ce38`](https://amoy.polygonscan.com/address/0x92580851818Bd4CcAc7D622902c1e797b899Ce38#code) |
| `NotareumConformanceGate` | [`0xF716e410cCbD2eFd7b84b90894624cf778028db5`](https://amoy.polygonscan.com/address/0xF716e410cCbD2eFd7b84b90894624cf778028db5#code) |
| `NotareumFeeManager` | [`0xC234D4E38A42efeF680ED5557E7Ee9FB8F1a52d5`](https://amoy.polygonscan.com/address/0xC234D4E38A42efeF680ED5557E7Ee9FB8F1a52d5#code) |
| `NotareumSlashingManager` | [`0x41B970D04260024065A70Ab50B974EAF57079241`](https://amoy.polygonscan.com/address/0x41B970D04260024065A70Ab50B974EAF57079241#code) |
| `NotareumVerificationEngine` | [`0x0beCA40cb0fB42eF547ffc38aE2AF506AB65DEF8`](https://amoy.polygonscan.com/address/0x0beCA40cb0fB42eF547ffc38aE2AF506AB65DEF8#code) |

### What to expect on a testnet

- **Minting costs only gas.** `mintFee` is 0. Registering an alias costs 100 NOTA.
- **There is no faucet for test NOTA yet.** The deployer account holds the whole test supply, and it is also the admin, the fee collector, and the treasury of these deployments.
- **Social verification needs staked validators.** A Basic request resolves after three attestations from accounts with at least 10,000 test NOTA staked.
- **Public RPC endpoints limit event logs.** Listing files and rebuilding a file read `NotaMinted` events. Most free endpoints cap the block range of one request, and some are missing older logs, BNB testnet in particular. Start at the block above, read in pages, and use a provider with full history where you need one.

The [dApp](https://app.notareum.com) runs on all four networks. Pick one in the app.

## EVM treasury

The Notareum treasury has one address on every EVM network it uses:

```text
0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095
```

| Network | Chain ID | Explorer |
|---|---|---|
| Ethereum | 1 | [Etherscan](https://etherscan.io/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |
| Polygon | 137 | [PolygonScan](https://polygonscan.com/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |
| BNB Smart Chain | 56 | [BscScan](https://bscscan.com/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |
| Base | 8453 | [BaseScan](https://basescan.org/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |
| Arbitrum One | 42161 | [Arbiscan](https://arbiscan.io/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |
| OP Mainnet (Optimism) | 10 | [OP Etherscan](https://optimistic.etherscan.io/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |
| Linea | 59144 | [LineaScan](https://lineascan.build/address/0x6Da6fC91D98ccf6D2A85802B6bBD6bCC6a067095) |

The treasury is a smart contract vault. Its address is the same on each of these networks, and the contract is created on a network when the treasury first sends a transaction there. Until then an explorer shows the address without contract code. That is expected, and funds sent to it are held at the address.

Send funds only on a network in this table. The vault cannot be created on every EVM network, so funds sent to the same address elsewhere may not be recoverable.

The testnet deployments above do not pay into this account.

Check the address against this page before you send anything, and do not take a treasury address from a message or a social post.

## Why the registry address matters

Addresses are not only configuration in v1.1. A file's identity depends on them.

- A `notaId` is the EIP-712 digest of a file's content under the registry's domain: name `Notareum`, version `1.1`, the chain ID, and the registry's address. The same content minted on a different registry has a different `notaId`.
- Every `.nota` file carries a receipt that names the registry that minted it. A reader must check that registry against its own pinned list before it queries anything. A reader must not trust a registry merely because a file names it, since anyone can deploy a contract that reports every file as verified.

Pin the addresses of the deployments you use in your application. Do not take a registry address from a file, a link, or a message.

## The contracts of a deployment

A deployment consists of nine contracts:

| Contract | SDK configuration key |
|---|---|
| `NotareumAccessManager` | `accessManager` |
| `NotareumNOTAToken` | `notaToken` |
| `NotareumVeNOTA` | `veNota` |
| `NotareumValidatorStaking` | `validatorStaking` |
| `NotareumNotaRegistry` | `notaRegistry` |
| `NotareumConformanceGate` | `conformanceGate` (optional) |
| `NotareumFeeManager` | `feeManager` |
| `NotareumSlashingManager` | `slashingManager` |
| `NotareumVerificationEngine` | `verificationEngine` |

The gate's address is optional in the SDK because the registry names its current gate. Asking the registry stays correct after the gate is replaced.

## Getting addresses on a local node

Clone the contracts repository, start a Hardhat node, and run the deployment script against it. Node.js 18 or newer is required.

```bash
git clone https://github.com/notareum/contracts.git
cd contracts
npm install
```

```bash
npx hardhat node
```

In a second terminal:

```bash
npx hardhat run scripts/deploy-all.ts --network localhost
```

The script deploys all nine contracts in dependency order and prints every address in a summary when it finishes. Copy them from that output. The addresses belong to your local node only.

The script prints the proxy's address for each upgradeable contract. It leaves two things undone, both of which matter before the deployment does anything useful:

- **It grants no roles.** Until the VerificationEngine holds `ROLE_OPERATOR`, `requestVerification` reverts. The SlashingManager needs `ROLE_SLASHING_ARBITRATOR` before a guilty verdict can slash a stake. Grant them from the Hardhat console:

  ```js
  // npx hardhat console --network localhost
  const am = await ethers.getContractAt("NotareumAccessManager", "<access manager address>");
  await am.grantRole(6, "<verification engine address>", 0); // ROLE_OPERATOR
  await am.grantRole(3, "<slashing manager address>", 0);    // ROLE_SLASHING_ARBITRATOR
  ```

- **The deployer is the fee collector and the treasury.** Change both before using a deployment for anything real.

The Hardhat network starts at a fixed date, set by `initialDate` in `hardhat.config.ts`, so its clock does not match the wall clock.

## Using the addresses in the SDK

Pass the addresses to the client yourself. The SDK does not fetch or bundle any. This is Ethereum Sepolia:

```typescript
import { ethers } from "ethers";
import { Notareum } from "@notareum/sdk";

const provider = new ethers.JsonRpcProvider("https://ethereum-sepolia-rpc.publicnode.com");

const ntm = Notareum({
  provider,
  contracts: {
    accessManager:      "0x432aD3CE16Fc6058e6fA6C730f40e7bBa0336959",
    notaToken:          "0xb20b635fA6ffb22524AA2c741b75Ff036f49E3D4",
    veNota:             "0x467a6C975DA7bf8EFedA119e4BD36Cdc2257602B",
    validatorStaking:   "0xdC3096A4ff8bb3D54391E4c098E2bD80F7837E8D",
    notaRegistry:       "0x958E9052b50C1b3a70AbFACEd6f58D806B63BEBE",
    verificationEngine: "0xfF4d06aeA585187c230796A3924Ce4e335F3FD30",
    slashingManager:    "0xdE83f3943E80318144EEEF9bc510C6d9b3E82261",
    feeManager:         "0x10a59BA9Bd853d253743655D20D38A365fd80D06",
    // conformanceGate is optional: the registry names its current gate.
  },
});
```

The configured registry is the one deployment the client trusts when it reads a file. To accept files minted on further registries, list them in `trustedRegistries`. A file that names any other registry is refused with `UntrustedRegistryError`.

The Python and Rust SDKs implement protocol v1.0 and cannot be pointed at a v1.1 deployment.

## Other networks

`hardhat.config.ts` defines the four testnets above besides the local ones, and reads the deployer key from `PRIVATE_KEY` in `.env`. To deploy anywhere else, add a network entry of your own. A deployment you make yourself is yours: it has its own registry address, so its files have their own `notaId` values and are not recognized by any other deployment.

## If a registry is ever migrated

An [upgrade](../smart-contracts/overview.md#upgrades) keeps the registry's address, so it does not change any `notaId`. Moving the registry to a new address does: a `notaId` is bound to that address, so every file gets a new identity. The specification requires any registry migration to carry forward a mapping from old to new `notaId` and to be treated as a major protocol version.

## Related pages

- [Smart Contracts Overview](../smart-contracts/overview.md)
- [NotaRegistry](../smart-contracts/nota-registry.md)
- [Error Codes](error-codes.md)
- [SDK Overview](../sdks/overview.md)
- [Changelog](changelog.md)
