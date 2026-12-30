# Participating in Governance

Notareum's parameters are meant to be governed by the people with a long-term stake in the protocol: fee rates, the mint fee, the Conformance Gate, resource types, and treasury allocation among them. Governance weight comes from veNOTA: NOTA locked for a period of time. This guide shows how to lock NOTA, read your voting power, manage a lock, and withdraw once it expires.

Examples use the TypeScript SDK 2.x and reuse `provider`, `signer`, `contracts`, and `ntm` from the [Quick Start](../getting-started/quickstart.md).

## The veNOTA model in brief

- Lock NOTA for between 91 days and 1,461 days (4 years).
- Each lock is an NFT (ERC-721) held by the account that created it. One account can hold several locks.
- A lock's voting power is `amount * timeRemaining * 10 / 1,461 days`. A fresh 4-year lock has 10 times the locked amount. A fresh 2-year lock has about 5 times. A fresh 91-day lock has about 0.62 times.
- Voting power decays linearly to zero as the lock approaches its end.
- After the lock ends, the owner withdraws the NOTA and the NFT is burned.

More detail on the parameters is in [veNOTA](../token/venota.md).

## Step 1: Approve NOTA for the veNOTA contract

```typescript
import { Contract, parseUnits } from "ethers";

const amount = parseUnits("10000", 18); // 10,000 NOTA
const nota = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 amount) returns (bool)"],
  signer,
);
await (await nota.approve(ntm.governance.address, amount)).wait();
```

## Step 2: Create a lock

```typescript
const twoYears = 2n * 365n * 24n * 60n * 60n; // seconds
const txHash = await ntm.governance.createLock(amount, twoYears);
await provider.waitForTransaction(txHash);
```

The duration is in seconds and must be between 91 and 1,461 days. The new lock's token ID is in the transaction's `LockCreated` event. You can also list the locks you own:

```typescript
const me = await signer.getAddress();
const locks = await ntm.governance.getLocks(me);

for (const lock of locks) {
  console.log(lock.tokenId, lock.amount, new Date(Number(lock.lockEnd) * 1000), lock.votingPower);
}
const tokenId = locks[locks.length - 1].tokenId;
```

## Step 3: Check your voting power

```typescript
const power = await ntm.governance.getVotingPower(me);     // sum over the locks you own
const total = await ntm.governance.getTotalVotingPower();  // all locks together
console.log(`Voting power: ${power} of ${total}`);
```

For the fresh 2-year lock above you see roughly 5 times the locked amount: about 50,000 units of voting power for 10,000 NOTA. The figure shrinks continuously and reaches zero when the lock ends.

## Step 4: Add to a lock (optional)

```typescript
const more = parseUnits("5000", 18);
await (await nota.approve(ntm.governance.address, more)).wait();
await ntm.governance.increaseLockAmount(tokenId, more);
```

Adding NOTA does not change when the lock ends.

## Step 5: Extend a lock (optional)

Extending raises voting power without depositing more NOTA.

```typescript
const fourYears = 1461n * 24n * 60n * 60n;
await ntm.governance.extendLock(tokenId, fourYears);
```

`extendLock` re-locks the position for the given duration counted from now. The new end must be later than the current one, and the duration must again be between 91 and 1,461 days.

## Step 6: Take part in decisions

How a decision is made depends on where the protocol is on its governance roadmap. The specification describes three phases:

1. **Year 1, foundation leadership.** A foundation multisig holds the administrative roles. veNOTA voting is used for signalling and non-binding votes.
2. **Year 2, hybrid governance.** Administrative operations require a passing veNOTA vote and are executed by the foundation multisig. Economic parameters are voted on-chain.
3. **Year 3 and after, full decentralization.** A governor contract holds the protocol admin role, and community-elected councils hold administrative roles.

The reference contracts contain the veNOTA lock and its voting power, which is what any vote weighs you by. They do not include a proposal or governor contract, and the veNOTA contract has no delegation function. Where and how votes are held is announced through the channels on the [Community](../resources/community.md) page.

The parameters open to governance fall into three groups:

| Group | Examples |
|---|---|
| Critical | Quorum sizes and approval thresholds, minimum stakes, the unbonding period, the maximum burn rate, replacing the Conformance Gate |
| Economic | Burn rate, treasury rate, alias fee, verification fees, the mint fee (capped at 10 NOTA), maximum metadata size, the social verification request timeout |
| Operational | Treasury, burn, and fee collector addresses, pausing, removing denylist entries |

See [Governance](../protocol/governance.md) for the roles behind each group.

## Step 7: Withdraw after the lock ends

```typescript
await ntm.governance.withdraw(tokenId);
```

This returns the locked NOTA to the owner and burns the lock's NFT. Calling it before the lock has ended reverts.

## Good participation hygiene

- **Read proposals fully before voting.** A parameter change can move real economic outcomes. A replacement of the Conformance Gate changes what content every future mint must pass, and a contract upgrade can change any rule of that contract.
- **Check the delay.** The specification calls for a timelock on parameter changes and a delay of at least seven days on gate replacement and contract upgrades, so there is time to respond to a change you disagree with.
- **Follow the discussion.** Forum and community channels carry context that a proposal's on-chain description cannot.
- **Maintain a live lock.** A lock that has decayed to zero gives no voice. Extend it if you want sustained influence.

## See also

- [Governance protocol page](../protocol/governance.md)
- [veNOTA token page](../token/venota.md)
- [veNOTA contract](../smart-contracts/venota.md)
- [Distribution](../token/distribution.md)
