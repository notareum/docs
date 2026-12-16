# Contract Addresses

The v1.1 (draft) contracts are deployed on four public testnets. There is no mainnet deployment.

> **Testnet only.** The v1.1 specification is still a draft and no audit report has been published. These deployments are for testing: they can be replaced, files minted on them have no standing anywhere else, and test NOTA has no value.

## Testnet deployments

| Network | Chain ID | Deployed from block | Addresses |
|---|---|---|---|
| Ethereum Sepolia | 11155111 | 12344625 | [Ethereum Sepolia](#ethereum-sepolia) |
| Polygon Amoy | 80002 | 55546548 | [Shared set](#polygon-amoy-bnb-testnet-and-base-sepolia) |
| BNB Smart Chain Testnet | 97 | 148670718 | [Shared set](#polygon-amoy-bnb-testnet-and-base-sepolia) |
| Base Sepolia | 84532 | 72193467 | [Shared set](#polygon-amoy-bnb-testnet-and-base-sepolia) |

The sources are verified on each block explorer. The same addresses are kept as JSON in the [contracts repository](https://github.com/notareum/contracts/tree/main/deployments).

### Ethereum Sepolia

| Contract | Address |
|---|---|
| `NotareumAccessManager` | [`0x75A8431b6C1371A1388d82B2B55Cb454689615d4`](https://sepolia.etherscan.io/address/0x75A8431b6C1371A1388d82B2B55Cb454689615d4#code) |
| `NotareumNOTAToken` | [`0x1c8b99e850Ecf2dCEe1895D98eBC4f8f9fa51010`](https://sepolia.etherscan.io/address/0x1c8b99e850Ecf2dCEe1895D98eBC4f8f9fa51010#code) |
| `NotareumVeNOTA` | [`0xb8F446e4C6a2ac9dCae42dc9F87C73d6868b540f`](https://sepolia.etherscan.io/address/0xb8F446e4C6a2ac9dCae42dc9F87C73d6868b540f#code) |
| `NotareumValidatorStaking` | [`0xF8b94cb73dB1Ce15DFaC3Af055cC109d16c43ab1`](https://sepolia.etherscan.io/address/0xF8b94cb73dB1Ce15DFaC3Af055cC109d16c43ab1#code) |
| `NotareumNotaRegistry` | [`0xD3246f4524E97224ddEe101Cf17869515EB65B08`](https://sepolia.etherscan.io/address/0xD3246f4524E97224ddEe101Cf17869515EB65B08#code) |
| `NotareumConformanceGate` | [`0x36de4dc39e42ebe4A8FF2b66a453C9D6A8e87B84`](https://sepolia.etherscan.io/address/0x36de4dc39e42ebe4A8FF2b66a453C9D6A8e87B84#code) |
| `NotareumFeeManager` | [`0xF9E1bA65374Bf1190BAd900bc98AD7D10cc1A08A`](https://sepolia.etherscan.io/address/0xF9E1bA65374Bf1190BAd900bc98AD7D10cc1A08A#code) |
| `NotareumSlashingManager` | [`0xD887c7f4eC6493cE7a828676A06e0BD011AD7Bad`](https://sepolia.etherscan.io/address/0xD887c7f4eC6493cE7a828676A06e0BD011AD7Bad#code) |
| `NotareumVerificationEngine` | [`0x270EA2Da0dF1f63bEe78c3bED4921Ad5cf149978`](https://sepolia.etherscan.io/address/0x270EA2Da0dF1f63bEe78c3bED4921Ad5cf149978#code) |

### Polygon Amoy, BNB Testnet, and Base Sepolia

These three networks share one set of addresses. They are still separate deployments: the chain ID is part of a file's identity, so a file minted on one is not a file of the others.

| Contract | Address | Explorers |
|---|---|---|
| `NotareumAccessManager` | `0x9A51579F2D7A43Ec76037635B9500F1690aa1De1` | [Amoy](https://amoy.polygonscan.com/address/0x9A51579F2D7A43Ec76037635B9500F1690aa1De1#code), [BNB](https://testnet.bscscan.com/address/0x9A51579F2D7A43Ec76037635B9500F1690aa1De1#code), [Base](https://sepolia.basescan.org/address/0x9A51579F2D7A43Ec76037635B9500F1690aa1De1#code) |
| `NotareumNOTAToken` | `0x8e97fb4A4F789E5dDf90C55d7bd2251BF77bBdDE` | [Amoy](https://amoy.polygonscan.com/address/0x8e97fb4A4F789E5dDf90C55d7bd2251BF77bBdDE#code), [BNB](https://testnet.bscscan.com/address/0x8e97fb4A4F789E5dDf90C55d7bd2251BF77bBdDE#code), [Base](https://sepolia.basescan.org/address/0x8e97fb4A4F789E5dDf90C55d7bd2251BF77bBdDE#code) |
| `NotareumVeNOTA` | `0x7D46a0b09b93c45f722997cea2c37A9cd6B63707` | [Amoy](https://amoy.polygonscan.com/address/0x7D46a0b09b93c45f722997cea2c37A9cd6B63707#code), [BNB](https://testnet.bscscan.com/address/0x7D46a0b09b93c45f722997cea2c37A9cd6B63707#code), [Base](https://sepolia.basescan.org/address/0x7D46a0b09b93c45f722997cea2c37A9cd6B63707#code) |
| `NotareumValidatorStaking` | `0x0F7dc15E004b434bD5BDDF48782FeA483754047A` | [Amoy](https://amoy.polygonscan.com/address/0x0F7dc15E004b434bD5BDDF48782FeA483754047A#code), [BNB](https://testnet.bscscan.com/address/0x0F7dc15E004b434bD5BDDF48782FeA483754047A#code), [Base](https://sepolia.basescan.org/address/0x0F7dc15E004b434bD5BDDF48782FeA483754047A#code) |
| `NotareumNotaRegistry` | `0x92580851818Bd4CcAc7D622902c1e797b899Ce38` | [Amoy](https://amoy.polygonscan.com/address/0x92580851818Bd4CcAc7D622902c1e797b899Ce38#code), [BNB](https://testnet.bscscan.com/address/0x92580851818Bd4CcAc7D622902c1e797b899Ce38#code), [Base](https://sepolia.basescan.org/address/0x92580851818Bd4CcAc7D622902c1e797b899Ce38#code) |
| `NotareumConformanceGate` | `0xF716e410cCbD2eFd7b84b90894624cf778028db5` | [Amoy](https://amoy.polygonscan.com/address/0xF716e410cCbD2eFd7b84b90894624cf778028db5#code), [BNB](https://testnet.bscscan.com/address/0xF716e410cCbD2eFd7b84b90894624cf778028db5#code), [Base](https://sepolia.basescan.org/address/0xF716e410cCbD2eFd7b84b90894624cf778028db5#code) |
| `NotareumFeeManager` | `0xC234D4E38A42efeF680ED5557E7Ee9FB8F1a52d5` | [Amoy](https://amoy.polygonscan.com/address/0xC234D4E38A42efeF680ED5557E7Ee9FB8F1a52d5#code), [BNB](https://testnet.bscscan.com/address/0xC234D4E38A42efeF680ED5557E7Ee9FB8F1a52d5#code), [Base](https://sepolia.basescan.org/address/0xC234D4E38A42efeF680ED5557E7Ee9FB8F1a52d5#code) |
| `NotareumSlashingManager` | `0x41B970D04260024065A70Ab50B974EAF57079241` | [Amoy](https://amoy.polygonscan.com/address/0x41B970D04260024065A70Ab50B974EAF57079241#code), [BNB](https://testnet.bscscan.com/address/0x41B970D04260024065A70Ab50B974EAF57079241#code), [Base](https://sepolia.basescan.org/address/0x41B970D04260024065A70Ab50B974EAF57079241#code) |
| `NotareumVerificationEngine` | `0x0beCA40cb0fB42eF547ffc38aE2AF506AB65DEF8` | [Amoy](https://amoy.polygonscan.com/address/0x0beCA40cb0fB42eF547ffc38aE2AF506AB65DEF8#code), [BNB](https://testnet.bscscan.com/address/0x0beCA40cb0fB42eF547ffc38aE2AF506AB65DEF8#code), [Base](https://sepolia.basescan.org/address/0x0beCA40cb0fB42eF547ffc38aE2AF506AB65DEF8#code) |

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

Two things the script leaves undone, both of which matter before the deployment does anything useful:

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
    accessManager:      "0x75A8431b6C1371A1388d82B2B55Cb454689615d4",
    notaToken:          "0x1c8b99e850Ecf2dCEe1895D98eBC4f8f9fa51010",
    veNota:             "0xb8F446e4C6a2ac9dCae42dc9F87C73d6868b540f",
    validatorStaking:   "0xF8b94cb73dB1Ce15DFaC3Af055cC109d16c43ab1",
    notaRegistry:       "0xD3246f4524E97224ddEe101Cf17869515EB65B08",
    verificationEngine: "0x270EA2Da0dF1f63bEe78c3bED4921Ad5cf149978",
    slashingManager:    "0xD887c7f4eC6493cE7a828676A06e0BD011AD7Bad",
    feeManager:         "0xF9E1bA65374Bf1190BAd900bc98AD7D10cc1A08A",
    // conformanceGate is optional: the registry names its current gate.
  },
});
```

The configured registry is the one deployment the client trusts when it reads a file. To accept files minted on further registries, list them in `trustedRegistries`. A file that names any other registry is refused with `UntrustedRegistryError`.

The Python and Rust SDKs implement protocol v1.0 and cannot be pointed at a v1.1 deployment.

## Other networks

`hardhat.config.ts` defines the four testnets above besides the local ones, and reads the deployer key from `PRIVATE_KEY` in `.env`. To deploy anywhere else, add a network entry of your own. A deployment you make yourself is yours: it has its own registry address, so its files have their own `notaId` values and are not recognized by any other deployment.

## If a registry is ever migrated

The contracts are not upgradeable. A `notaId` is bound to the registry's address, so moving the registry to a new address changes the identity of every file. The specification requires any registry migration to carry forward a mapping from old to new `notaId` and to be treated as a major protocol version.

## Related pages

- [Smart Contracts Overview](../smart-contracts/overview.md)
- [NotaRegistry](../smart-contracts/nota-registry.md)
- [Error Codes](error-codes.md)
- [SDK Overview](../sdks/overview.md)
- [Changelog](changelog.md)
