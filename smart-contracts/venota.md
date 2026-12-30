# veNOTA

`NotareumVeNOTA` is the vote-escrow contract. A holder locks NOTA for between 91 days and 4 years and receives an ERC-721 token that represents the lock. The lock's voting power is highest when it is created and decays linearly to zero at expiry. After expiry the owner withdraws the NOTA and the token is burned.

veNOTA is carried over unchanged from v1.0 in protocol v1.1. The protocol-level explanation is in [Governance](../protocol/governance.md).

## Parameters

| Constant | Value | Meaning |
|---|---|---|
| `MIN_DURATION` | 91 days | Shortest lock |
| `MAX_DURATION` | 1,461 days (4 years) | Longest lock |
| `MAX_MULTIPLIER` | 10 | Voting power per NOTA at the maximum duration |

The token's name is `Notareum Vote-Escrow` and its symbol is `veNOTA`.

## Locks are NFTs

```solidity
contract NotareumVeNOTA is ERC721Enumerable, Pausable, AccessManaged
```

Each lock is one ERC-721 token. Token IDs start at 0 and increase by one per lock.

- An account can hold any number of locks, each with its own amount and expiry.
- A lock is controlled by whoever owns its token. The contract does not restrict transfers, so a lock can be transferred like any other ERC-721 token, and its voting power moves with it.
- An account's voting power is the sum over the locks it owns. `ERC721Enumerable` provides `balanceOf(owner)` and `tokenOfOwnerByIndex(owner, index)` to list them.

```solidity
struct LockPosition {
    uint256 amount;    // NOTA locked
    uint256 lockStart; // when the lock was created or last extended
    uint256 lockEnd;   // expiry
}
```

## Voting power

```solidity
function votingPower(uint256 tokenId) public view returns (uint256 power);
function totalVotingPower() external view returns (uint256 total);
```

```
votingPower = amount * timeRemaining * MAX_MULTIPLIER / MAX_DURATION
```

`timeRemaining` is `lockEnd - block.timestamp`, and the power is zero once the lock has expired.

| Time remaining | Voting power per NOTA locked |
|---|---|
| 1,461 days | 10 |
| 730 days | About 5 |
| 365 days | About 2.5 |
| 91 days | About 0.62 |
| 0 | 0 |

> **Note.** The governance specification describes the minimum lock as giving 1x voting power. The formula above, which the specification also gives and the contract implements, yields about 0.62 per NOTA at 91 days.

`totalVotingPower` sums `votingPower` over every existing lock. It loops over all tokens, so it is meant to be called off-chain.

## Functions

### `createLock`

```solidity
function createLock(uint256 amount, uint256 duration)
    external
    whenNotPaused
    returns (uint256 tokenId);
```

Transfers `amount` NOTA from the caller, who must have approved the veNOTA contract, and mints a lock token to the caller with `lockEnd = block.timestamp + duration`. `duration` is in seconds. Reverts with `ZeroAmount`, `DurationTooShort`, or `DurationTooLong`. Emits `LockCreated`.

### `increaseLockAmount`

```solidity
function increaseLockAmount(uint256 tokenId, uint256 amount) external whenNotPaused;
```

Adds `amount` NOTA to a lock the caller owns. The expiry does not change. Reverts with `NotLockOwner` or `ZeroAmount`. Emits `LockAmountIncreased`.

### `extendLock`

```solidity
function extendLock(uint256 tokenId, uint256 newDuration) external whenNotPaused;
```

Sets the expiry to `block.timestamp + newDuration`. `newDuration` is measured from now, not from the old expiry. It must be between `MIN_DURATION` and `MAX_DURATION`, and the new expiry must be later than the current one, otherwise the call reverts with `NewDurationNotLonger`. `lockStart` is reset to now. Emits `LockExtended`.

A lock can be made longer or larger. It can never be shortened or reduced before it expires.

### `withdraw`

```solidity
function withdraw(uint256 tokenId) external whenNotPaused;
```

After `lockEnd`, returns the locked NOTA to the token's owner and burns the token. Before `lockEnd` it reverts with `LockNotExpired`. There is no early withdrawal. Emits `Withdrawn`.

### `lockInfo`

```solidity
function lockInfo(uint256 tokenId)
    external
    view
    returns (uint256 amount, uint256 lockStart, uint256 lockEnd);
```

Returns the position behind a token. All three values are zero for a token that does not exist.

## Governance use

veNOTA measures commitment: the more NOTA locked and the longer it is locked for, the greater the voting power. The contracts repository contains no governor contract. Under the governance roadmap, veNOTA voting is used for signaling during the first phase, while a Foundation multisig holds the administrative roles. On-chain voting on parameters comes later. See [Governance](../protocol/governance.md).

A validator's stake in [ValidatorStaking](validator-staking.md) is separate. Staked NOTA carries no veNOTA voting power, and locked NOTA does not count toward a validator tier.

## Events

```solidity
event LockCreated(uint256 indexed tokenId, address indexed owner, uint256 amount, uint256 lockEnd);
event LockAmountIncreased(uint256 indexed tokenId, uint256 addedAmount, uint256 newTotal);
event LockExtended(uint256 indexed tokenId, uint256 newLockEnd);
event Withdrawn(uint256 indexed tokenId, address indexed owner, uint256 amount);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

The standard ERC-721 `Transfer`, `Approval`, and `ApprovalForAll` events are emitted as well.

## Errors

| Error | Raised when |
|---|---|
| `ZeroAmount()` | `createLock` or `increaseLockAmount` with an amount of zero. |
| `ZeroAddress()` | `initialize` was given a zero token address. |
| `DurationTooShort(uint256 provided, uint256 minimum)` | A duration below `MIN_DURATION`. |
| `DurationTooLong(uint256 provided, uint256 maximum)` | A duration above `MAX_DURATION`. |
| `NotLockOwner(uint256 tokenId, address caller)` | The caller does not own the lock token. |
| `LockNotExpired(uint256 tokenId, uint256 expiry, uint256 current)` | `withdraw` before `lockEnd`. |
| `NewDurationNotLonger(uint256 newEnd, uint256 currentEnd)` | `extendLock` would not move the expiry later. |
| `ERC721NonexistentToken(uint256 tokenId)` | The token does not exist, for example after it was withdrawn. |

## Access control

| Function | Role |
|---|---|
| `pause`, `unpause` | `ROLE_PAUSER` |
| `upgradeToAndCall` | `ROLE_UPGRADER`, with an execution delay of at least 7 days |

Every other function is open. While the contract is paused, `createLock`, `increaseLockAmount`, `extendLock`, and `withdraw` revert. That includes withdrawals of expired locks.

## SDK usage

The TypeScript SDK wraps the contract as `ntm.governance`. Write methods return the transaction hash.

```typescript
import { Contract } from "ethers";
import { Notareum } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });
const me = await signer.getAddress();

const DAY = 24 * 60 * 60;
const amount = 10_000n * 10n ** 18n;

// The veNOTA contract pulls the tokens, so approve it first.
const token = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 value) returns (bool)"],
  signer,
);
await (await token.approve(contracts.veNota, amount)).wait();

// Lock for two years.
await ntm.governance.createLock(amount, 730 * DAY);

// Each lock is an NFT. List the caller's locks.
const [lock] = await ntm.governance.getLocks(me);
console.log(lock.tokenId, lock.amount, lock.lockEnd, lock.votingPower);

// Push the expiry out to three years from now.
await ntm.governance.extendLock(lock.tokenId, 1095 * DAY);

// Voting power summed over the account's locks, and over all locks.
const mine = await ntm.governance.getVotingPower(me);
const total = await ntm.governance.getTotalVotingPower();

// After the lock expires.
await ntm.governance.withdraw(lock.tokenId);
```

## Related pages

- [NOTA Token](nota-token.md)
- [ValidatorStaking](validator-staking.md)
- [AccessManager](access-manager.md)
- [Governance](../protocol/governance.md)
- [TypeScript SDK: Governance](../sdks/typescript/governance.md)
