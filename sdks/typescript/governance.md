# TypeScript: Governance

`GovernanceClient`, reached as `ntm.governance`, wraps `NotareumVeNOTA`. Locking NOTA creates a veNOTA position with voting power. veNOTA is unchanged between protocol v1.0 and v1.1 (draft); what changed in SDK 2.x is that the methods now match the contract: every lock is its own NFT, and the calls take a token ID.

## The veNOTA model

- `NotareumVeNOTA` is an ERC-721 contract. Each lock is one token, identified by a `tokenId`. An account can own several locks.
- A lock lasts between 91 days and 1,461 days (4 years).
- A lock's voting power decays linearly to zero at its expiry:

```
votingPower = amount * timeRemaining * 10 / 1,461 days
```

A lock at the maximum duration starts at 10 times the locked amount, and a shorter lock starts proportionally lower. An account's voting power is the sum over the locks it owns.

See [veNOTA](../../token/venota.md).

## Write methods

Every write returns the transaction hash and simulates the call first.

### Creating a lock

```typescript
createLock(amount: bigint, duration: bigint | number): Promise<string>
```

Locks `amount` NOTA for `duration` seconds and mints the lock as an NFT to the caller. The veNOTA contract pulls the tokens, so approve `amount` to it first. The contract rejects a duration below 91 days or above 1,461 days.

The new token ID is emitted in the transaction's `LockCreated` event. You can also read the account's lock IDs with `getLockIds`.

### Adding to a lock

```typescript
increaseLockAmount(tokenId: bigint, amount: bigint): Promise<string>
```

Adds NOTA to a lock the caller owns. Requires a NOTA allowance for the veNOTA contract. The expiry does not change.

### Extending a lock

```typescript
extendLock(tokenId: bigint, newDuration: bigint | number): Promise<string>
```

Re-locks for `newDuration` seconds counted from now. The new expiry must be later than the current one, and `newDuration` must be within the same 91-day and 1,461-day bounds.

### Withdrawing

```typescript
withdraw(tokenId: bigint): Promise<string>
```

Withdraws the NOTA of an expired lock and burns its NFT. It reverts before the lock's expiry.

## Read methods

```typescript
getLock(tokenId: bigint): Promise<VeNOTALock>
getLockIds(owner: string): Promise<bigint[]>
getLocks(owner: string): Promise<VeNOTALock[]>
getLockVotingPower(tokenId: bigint): Promise<bigint>
getVotingPower(owner: string): Promise<bigint>
getTotalVotingPower(): Promise<bigint>
getLockCount(): Promise<bigint>
getLockOwner(tokenId: bigint): Promise<string>
```

```typescript
interface VeNOTALock {
  tokenId: bigint;
  amount: bigint;        // NOTA locked, in wei
  lockStart: bigint;     // Unix seconds when the lock was created or last extended
  lockEnd: bigint;       // Unix seconds when the NOTA can be withdrawn
  votingPower: bigint;   // current power; zero once the lock has expired
}
```

- `getLock` returns one position with its current voting power. A token ID that does not exist, or whose lock was withdrawn, returns zeros.
- `getLockIds` and `getLocks` list the locks an account owns.
- `getLockVotingPower` is the current power of one lock.
- `getVotingPower` is the current power of an account: the sum over its locks. It makes one call per lock.
- `getTotalVotingPower` is the current power of all locks together.
- `getLockCount` is the number of locks in existence. It is the ERC-721 `totalSupply`, a count of NFTs, not an amount of NOTA or of voting power.
- `getLockOwner` returns the account that owns a lock.

## Full example

```typescript
import { Contract, parseUnits } from "ethers";
import { Notareum, NotareumNOTATokenABI } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });
const me = await signer.getAddress();

// 1. Approve NOTA for the veNOTA contract
const amount = parseUnits("5000", 18);
const nota = new Contract(contracts.notaToken, NotareumNOTATokenABI, signer);
await (await nota.approve(ntm.governance.address, amount)).wait();

// 2. Lock for two years
const twoYears = 2 * 365 * 24 * 60 * 60;
const txHash = await ntm.governance.createLock(amount, twoYears);
await provider.waitForTransaction(txHash);

// 3. Find the lock and read its power
const [tokenId] = (await ntm.governance.getLockIds(me)).slice(-1);
const lock = await ntm.governance.getLock(tokenId);
console.log(lock.amount, lock.lockEnd, lock.votingPower);

console.log("my power:", await ntm.governance.getVotingPower(me));
console.log("all power:", await ntm.governance.getTotalVotingPower());

// 4. After lockEnd
await ntm.governance.withdraw(tokenId);
```

## What veNOTA governs in v1.1

The v1.1 draft adds governable parameters for minting: the mint fee (capped at 10 NOTA by a contract constant), the maximum metadata size, the social verification request timeout, and replacement of the Conformance Gate. The SDK reads voting power; it does not create proposals or cast votes. See [Governance](../../protocol/governance.md).

> **Specified, not yet implemented.** The specification assigns gate replacement to a dedicated `ROLE_GATE_ADMIN` with a 7-day execution delay. In the reference contracts `setConformanceGate` still answers to `ROLE_PROTOCOL_ADMIN`, and `setRequestTimeout` does not exist yet.

## Using the client on its own

```typescript
import { GovernanceClient } from "@notareum/sdk";

const governance = new GovernanceClient("0x...", provider, signer);
```

## Related pages

- [Staking](staking.md)
- [API Reference](api-reference.md)
- [veNOTA](../../token/venota.md)
- [Governance](../../protocol/governance.md)
- [Participating in Governance](../../guides/participating-in-governance.md)
