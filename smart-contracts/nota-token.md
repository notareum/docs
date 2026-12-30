# NOTA Token

`NotareumNOTAToken` is NOTA, the ERC-20 utility and governance token of the protocol. It pays mint, alias, and social verification fees, it is what validators stake and reporters post as bonds, and it is what holders lock for veNOTA voting power. The contract is OpenZeppelin's ERC-20 with the permit, votes, burnable, and pausable extensions, and with mint and burn functions that answer to the access manager.

The token's rules are carried over unchanged from v1.0 in protocol v1.1. The contract became upgradeable.

## Key properties

| Property | Value |
|---|---|
| Name | Notareum |
| Symbol | NOTA |
| Decimals | 18 |
| Initial supply | 1,000,000,000 NOTA (`INITIAL_SUPPLY`, `1e27` wei) |
| Extensions | `ERC20Burnable`, `ERC20Pausable`, `ERC20Permit`, `ERC20Votes` |
| Upgradeable | Yes, through a UUPS proxy |
| Access control | `AccessManaged`, through `NotareumAccessManager` |

```solidity
contract NotareumNOTAToken is
    ERC20Upgradeable,
    ERC20BurnableUpgradeable,
    ERC20PausableUpgradeable,
    ERC20PermitUpgradeable,
    ERC20VotesUpgradeable,
    AccessManagedUpgradeable,
    UUPSUpgradeable
{
    uint256 public constant INITIAL_SUPPLY = 1_000_000_000 * 10 ** 18;

    function initialize(address initialAuthority, address initialHolder) external initializer;
}
```

`initialize` runs once, when the proxy is created, and mints the whole initial supply to `initialHolder`. The deployment script passes the deployer. The contract is [upgradeable](overview.md#upgrades), and an upgrade keeps every balance, allowance, and vote.

`INITIAL_SUPPLY` is the amount minted at deployment. It is not a cap: the contract does not limit total supply, and the restricted `mint` function can create more.

## Where NOTA is spent

| Use | Contract that pulls the tokens | Amount |
|---|---|---|
| Mint fee | NotaRegistry | `mintFee`, 0 at deployment, at most 10 NOTA |
| Alias fee | NotaRegistry | `aliasFee`, when a mint binds a new alias |
| Social verification fee | VerificationEngine | 100, 500, or 2,000 NOTA by level |
| Validator stake | ValidatorStaking | At least 10,000 NOTA |
| Dispute bond | SlashingManager | 1,000, 5,000, or 25,000 NOTA by level |
| Governance lock | veNOTA | Any amount, for 91 to 1,461 days |

Each of these contracts takes the tokens with `transferFrom`, so the payer approves that contract first, or signs a permit.

## Standard interface

### ERC-20

`transfer`, `transferFrom`, `approve`, `allowance`, `balanceOf`, `totalSupply`, `name`, `symbol`, `decimals`.

### Permit (EIP-2612)

```solidity
function permit(
    address owner,
    address spender,
    uint256 value,
    uint256 deadline,
    uint8 v,
    bytes32 r,
    bytes32 s
) external;

function nonces(address owner) external view returns (uint256);
function DOMAIN_SEPARATOR() external view returns (bytes32);
```

A holder signs an approval off-chain and anyone submits it. The permit's EIP-712 domain name is `Notareum`. This is the token's own domain and is unrelated to the registry domain that `notaId` is computed under.

### Votes

`ERC20Votes` adds delegation and checkpointed balances: `delegate`, `delegateBySig`, `delegates`, `getVotes`, `getPastVotes`, and `getPastTotalSupply`. A holder's balance counts as votes only after they delegate, to themselves or to another account.

Protocol governance weight is specified in terms of veNOTA lock positions, not raw NOTA balances. See [veNOTA](venota.md) and [Governance](../protocol/governance.md).

### Burn

```solidity
function burn(uint256 value) public;
function burnFrom(address account, uint256 value) public;
```

Any holder can burn their own tokens. `burnFrom` spends the caller's allowance from `account`.

## Restricted functions

```solidity
function mint(address to, uint256 amount) external restricted;
function burn(address from, uint256 amount) external restricted;
function pause() external restricted;
function unpause() external restricted;
```

| Function | Role | Effect |
|---|---|---|
| `mint(address,uint256)` | `ROLE_OPERATOR` | Mints `amount` to `to`. Reverts with `ZeroAddress` for the zero address. Emits `Minted`. |
| `burn(address,uint256)` | `ROLE_OPERATOR` | Burns `amount` from `from` without an allowance. Reverts with `InsufficientBalance` if the account holds less. Emits `Burned`. |
| `pause`, `unpause` | `ROLE_PAUSER` | While paused, every transfer, mint, and burn reverts. |
| `upgradeToAndCall(address,bytes)` | `ROLE_UPGRADER` | Replaces the implementation behind the proxy. See [Upgrades](overview.md#upgrades). |

The restricted `burn(address,uint256)` is an overload of the holder's `burn(uint256)`. Libraries that resolve functions by name need the full signature to tell them apart.

The deployment script grants `ROLE_OPERATOR` to no one. Whoever is later given that role can mint and burn NOTA, so who holds it is a governance decision. See [AccessManager](access-manager.md).

## Burning by the protocol

The fee manager and the slashing manager remove tokens from circulation by transferring them to a configured `burnAddress`. The deployment script sets it to the conventional dead address, `0x000000000000000000000000000000000000dEaD`, which no one holds a key for. Tokens sent there stay in `totalSupply` but can never move again.

## Events

Standard ERC-20 `Transfer` and `Approval`, the `ERC20Votes` events `DelegateChanged` and `DelegateVotesChanged`, and:

```solidity
event Minted(address indexed to, uint256 amount);
event Burned(address indexed from, uint256 amount);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

`Minted` and `Burned` are emitted only by the restricted functions, in addition to the standard `Transfer`.

## Errors

| Error | Raised when |
|---|---|
| `ZeroAddress()` | The restricted `mint` was given the zero address. |
| `InsufficientBalance(uint256 requested, uint256 available)` | The restricted `burn` asked for more than the account holds. |
| `ERC20InsufficientBalance(address sender, uint256 balance, uint256 needed)` | A transfer or holder burn exceeds the balance. |
| `ERC20InsufficientAllowance(address spender, uint256 allowance, uint256 needed)` | A `transferFrom` exceeds the allowance. This is the error a mint, stake, or verification request surfaces when the payer has not approved the contract. |
| `EnforcedPause()` | A transfer, mint, or burn while the token is paused. |
| `AccessManagedUnauthorized(address caller)` | A restricted function called without the required role. |

## SDK usage

The TypeScript SDK has no token client. It exports the token's ABI, which works with any ethers `Contract`.

```typescript
import { Contract, type InterfaceAbi } from "ethers";
import { NotareumNOTATokenABI } from "@notareum/sdk";

const token = new Contract(contracts.notaToken, NotareumNOTATokenABI as InterfaceAbi, signer);

const balance: bigint = await token.balanceOf(await signer.getAddress());
const supply: bigint = await token.totalSupply();

// Approve the registry for the fees of a mint that binds an alias.
const fees = await ntm.registry.quoteMintFees(draft); // { mintFee, aliasFee, total }
await (await token.approve(contracts.notaRegistry, fees.total)).wait();
```

## Related pages

- [veNOTA](venota.md)
- [FeeManager](fee-manager.md)
- [AccessManager](access-manager.md)
- [NOTA Token](../token/nota-token.md)
- [Tokenomics](../token/tokenomics.md)
