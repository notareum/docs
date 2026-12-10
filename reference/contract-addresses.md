# Contract Addresses

No contract addresses are published for protocol v1.1 (draft).

The v1.1 specification is still a draft, no audit report has been published, and the contracts repository defines no public network. There is no canonical deployment on any testnet or mainnet, so there is nothing to list here. An address you find elsewhere that claims to be the Notareum registry is not one this documentation vouches for.

This page will list addresses once a deployment is announced. Until then you can run the whole protocol on a local node.

## Why the registry address matters

Addresses are not only configuration in v1.1. A file's identity depends on them.

- A `notaId` is the EIP-712 digest of a file's content under the registry's domain: name `Notareum`, version `1.1`, the chain ID, and the registry's address. The same content minted on a different registry has a different `notaId`.
- Every `.nota` file carries a receipt that names the registry that minted it. A reader must check that registry against its own pinned list before it queries anything. A reader must not trust a registry merely because a file names it, since anyone can deploy a contract that reports every file as verified.

When addresses are published, pin them in your application. Do not take a registry address from a file, a link, or a message.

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

Pass the addresses to the client yourself. The SDK does not fetch or bundle any.

```typescript
import { ethers } from "ethers";
import { Notareum } from "@notareum/sdk";

const provider = new ethers.JsonRpcProvider("http://127.0.0.1:8545");

const ntm = Notareum({
  provider,
  contracts: {
    accessManager:      process.env.ACCESS_MANAGER!,
    notaToken:          process.env.NOTA_TOKEN!,
    veNota:             process.env.VE_NOTA!,
    validatorStaking:   process.env.VALIDATOR_STAKING!,
    notaRegistry:       process.env.NOTA_REGISTRY!,
    verificationEngine: process.env.VERIFICATION_ENGINE!,
    slashingManager:    process.env.SLASHING_MANAGER!,
    feeManager:         process.env.FEE_MANAGER!,
    // conformanceGate is optional: the registry names its current gate.
  },
});
```

The configured registry is the one deployment the client trusts when it reads a file. To accept files minted on further registries, list them in `trustedRegistries`. A file that names any other registry is refused with `UntrustedRegistryError`.

The Python and Rust SDKs implement protocol v1.0 and cannot be pointed at a v1.1 deployment.

## Other networks

`hardhat.config.ts` defines only the `hardhat` and `localhost` networks. To deploy anywhere else you add a network entry of your own. A deployment you make this way is yours: it has its own registry address, so its files have their own `notaId` values and are not recognized by any other deployment.

## If a registry is ever migrated

The contracts are not upgradeable. A `notaId` is bound to the registry's address, so moving the registry to a new address changes the identity of every file. The specification requires any registry migration to carry forward a mapping from old to new `notaId` and to be treated as a major protocol version.

## Related pages

- [Smart Contracts Overview](../smart-contracts/overview.md)
- [NotaRegistry](../smart-contracts/nota-registry.md)
- [Error Codes](error-codes.md)
- [SDK Overview](../sdks/overview.md)
- [Changelog](changelog.md)
